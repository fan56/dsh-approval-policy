# 配置与参考

dsh-approval-policy 的技术参考：配置键全表、无人值守判定语义、门控机制、与宿主既有机制的关系、安装卸载、测试与行为边界。事实以远端 `main` 分支为准（核对日期 2026-12-21）。

## 配置（挂载块 `config:` 段）

配置持久化在 `cordis.patch.yml`（`~/.dsh/cordis.patch.yml` 或某个 profile 的同名文件）里
dsh-approval-policy 挂载块的 `config:` 段（id = `dsh-approval-policy`，entry id 同时就是
settings 命名空间）。四个键**全部 volatile**：可在设置页热改（即时生效）；改
`cordis.patch.yml` 则重启 dsh 生效。schema 定义见 `src/index.ts` 的 `Config`。

| 键 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `origins` | `(subagent\|scheduled\|cron\|all)[]` | `[subagent, scheduled]` | 判定为无人值守的来源；`all` 是 opt-in 的全门控逃生舱 |
| `sessions` | `string[]`（glob） | `[]` | 按 agent id glob 点名会话，命中即门控该会话**所有** turn（与 `origins` 取并集）。非法 glob 按不命中处理（编译失败不抛），名单写错也不会打断审批 |
| `windowSeconds` | `number` 0..86400 | `60` | 应答窗口（秒）；`0` = 立即拒绝且**不**问下游 |
| `defaultOutcome` | `rejected \| unavailable` | `rejected` | 超时落定值；**配置层没有 allowed-once**（fail-closed 红线，schema 枚举就不含） |

环境要求（`package.json`）：dsh peer `>=0.3.0-rc.1 <0.4.0`（optional peer）；Node
`^24.22.3 || >=26.13.1`（`engines`）。

### 配置示例

```yaml
# ~/.dsh/cordis.patch.yml（或某个 profile 的 cordis.patch.yml）
- insert:
    - id: dsh-approval-policy
      name: '@aiwayds/dsh-approval-policy'
      config:
        origins: [subagent, scheduled, cron]   # cron 需 dsh-cron 的 source kind 补丁版
        windowSeconds: 60
        defaultOutcome: rejected
```

- `defaultOutcome` 只有 `rejected` 和 `unavailable` 两个值，**没有 `allowed-once`（本次放行）这一档**——无人值守的默认裁决必须 fail-closed，超时就是拒。要「窗口内放行」请让窗口内真的有人答。
- bundle 方式安装（`dsh plugin add` 或列在 profile `bundles`）自动挂载，无需手写 patch。
- 调配置的完整向导见随包技能 `dsh-approval-policy-config`（`skills/dsh-approval-policy-config/SKILL.md`）。

## 无人值守判定（v1）

### 判定粒度

| 来源 | 粒度 | 判定依据 |
|---|---|---|
| `sessions` 名单命中 | 会话级 | agent id 命中 glob → 该会话**所有** turn 都门控（与 `origins` 取并集） |
| `all` | 全局 | 所有审批请求都门控（opt-in 的全门控逃生舱） |
| `subagent` | 会话级 | `session.header.origin === 'subagent'`（子代理会话是专用于委派的） |
| `scheduled` | turn 级 | 会话**最后一条溯源** user 消息的 `source.kind === 'schedule'`（宿主 dsh-schedule） |
| `cron` | turn 级 | 最后一条溯源 user 消息 `source.kind === 'cron'`（dsh-cron ≥ 补丁版） |

判定顺序：`sessions` 命中 → `all` → `subagent` → `scheduled` / `cron`（`src/index.ts` 的
`shouldGate`）。

### 溯源读取与合成注入

`scheduled` / `cron` 取的是**最后一条溯源** user 消息（`user` / `schedule` / `cron` /
`user-question-reply` 四种 `source.kind`），**跳过合成注入**：宿主在 turn 启动后会往 user
消息流里注 `runtime-context` 快照、`skill-catalog` 提醒这类 `role='user'` 的合成消息，它们
永远压在触发消息后面——不跳过的话每条 cron turn 都会被误判成交互（真机测试抓到的坑，回归
单测钉死）。也不取「任一条」或「首条」：这些会话和人是共用的，**人插过话就不门控**——
「有没有人在看」正是无人值守判定的语义。cron 任务跑完后人 steer 了一句澄清，最后一条溯源
就是人的 → 交互默认保留；dsh 0.2.0 的 timed ask（实验）超时后迟到回答
（`source.kind === 'user-question-reply'`）同理算人在场，不算合成注入。无 `source.kind`
的历史消息按人（`user`）处理。

两次事实读取（`session.header.origin` 与最后一条溯源消息）都是 best-effort：读不到活跃
session 时返回空事实，此时只有 `sessions` 名单与 `all` 能门控。

## 机制

本插件挂在宿主的 `'approval/request'` cordis waterfall 上，以
`ctx.on('approval/request', …, { prepend: true })` **prepend 注册**，因此无论插件加载顺序如何，
门控器都排在交互应答方（web 远程应答、dsh-feishu 卡片……）**之前**。无人值守的请求在被人
的界面认领之前就被圈进窗口；被门控的请求在窗口内**仍然通过 `next()` 到达那些界面**。

```text
approval/request（宿主 waterfall）
  │
  └─ dsh-approval-policy（prepend 注册，链首）
       │
       ├─ shouldGate(request)？
       │    ├─ 否（交互会话）→ next() 立即透传 ──► 交互默认不变
       │    │
       │    └─ 是（无人值守）
       │         │
       │         └─ raceGate：Promise.race( next() , 窗口计时器 )
       │              ├─ 下游在窗口内答了 ──► 用下游的答案
       │              │     （空链瞬间 fail-closed 'unavailable' 原样透传，
       │              │       没有东西可等，不必吃掉窗口）
       │              ├─ 窗口耗尽 ────────► defaultOutcome 落定
       │              │     （turn 立即落地：被拒或 unavailable，绝不挂起）
       │              │
       │              └─ turn 中止 ───────► 宿主信号竞速收 'cancelled'
       │                    （迟到的窗口到期被直接忽略）
       │
       └─ 交互应答方（web 远程应答 / dsh-feishu 卡片 / …）仍在链上，
          只是排在门控之后：先 next() 才轮得到它们
```

竞速语义（`raceGate`，`src/index.ts`）：

- **窗口内下游答了** → 用下游的答案。空链时宿主瞬间回的 fail-closed `'unavailable'` 原样透传，不吃掉窗口。
- **窗口耗尽** → `defaultOutcome` 落定，turn 立即落地。过期后到达的迟到回答（含中止路径解析出的 `'cancelled'`）与下游 rejection 统一**降级为门控默认裁决**，不会覆盖已落定的结果。
- **`windowSeconds: 0`** → 立即按 `defaultOutcome` 落定，**不调用下游**（镜像宿主 `approval/policy: never` 的形态）。
- **turn 中止** → 宿主对请求 abort 信号的竞速收到 `'cancelled'`，迟到的窗口到期被忽略。
- **窗口计时器按需持有**：窗口开着说明宿主还欠一个裁决，计时器有意 REF 住事件循环；竞速落定（答案/拒绝/到期）即清除，快速回答不会留下悬挂计时器。
- **`approvalGateExpiry` 描述符（0.3.1 起）**：门控在调用 `next()` 前给同一 request 对象挂可选描述符（`windowMs` / `defaultOutcome` / 门控自有的 `AbortSignal`），供**同链进程内** bridge 监听到期、结算并取消挂起的 ask，无需自建定时器。不是宿主协议字段：重建 request 参数的 bridge 看不到它；请求不可扩展/冻结时静默降级为扩展前行为，裁决不受影响。

## 与宿主既有机制的关系

- **审计白送**：宿主自己落 `approval/asked` + `approval/decided` 到会话日志，**本插件不写日志**。无论哪个应答方做的裁决都在 transcript 里可追溯，**超时拒绝同样查得到**。
- **会话级 `approval/policy`（ask | never）短路在 waterfall 之前**：宿主自己的策略先生效，`never` 直接 auto-reject，与本插件**零冲突**——那是宿主既有机制，本插件是「**先试 N 秒再拒**」的时间窗形态。
- **交互会话（未命中任何来源）立即 `next()` 透传**：交互默认一字不变。
- **零落盘状态**：没有数据文件，配置之外不额外占位（entry id 本身就是 settings 命名空间）。

## 安装与卸载

```bash
dsh plugin add @aiwayds/dsh-approval-policy           # 全局（默认 profile）
dsh plugin --profile <name> add @aiwayds/dsh-approval-policy   # 指定 profile
dsh plugin remove @aiwayds/dsh-approval-policy        # 卸载
```

装好即按默认生效。本地开发用 link 时，bundles 里把它放在交互 UI 之前或之后都可以
（`prepend` 保证门控永远在链首，不依赖加载顺序）：

```jsonc
{
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base",
    "@aiwayds/dsh-approval-policy",
    "@aiwayds/dsh-tui-pi"
  ]}}
}
```

卸载后宿主自动清掉 profile `bundles` 条目与插件的 patch 层；本插件**零落盘状态**，没有残留。
审批行为**回到宿主原生（无窗口）**：会话级 `approval/policy` 的 `ask` / `never` 照旧生效，
交互应答方照旧应答；「无人值守且没人答」那一档重新变回**可能永不落地**。想保留拒绝保障又
不装本插件，可以把相关会话设成 `approval/policy: never`（立即拒，无窗口）。

## 测试

```bash
npm test        # node --test test/*.test.mjs：
                #   test/gate.test.mjs — 27 个纯逻辑单测：
                #     glob 编译 / 事实读取（最后一条溯源 user 消息、合成注入跳过、
                #     user-question-reply 算人在场）/ 判定粒度（subagent、scheduled、
                #     cron、all、sessions 名单与并集）+ 竞速语义（窗口 0 立即拒且不委托、
                #     瞬间 unavailable 原样透传、窗口内答案胜出、挂死应答方输给窗口、
                #     过期后迟到结果降级）+ apply() 以 prepend 注册单个 listener 并在
                #     dispose 时释放
                #   test/packaged-upgrade.test.mjs — npm 打包升级回归（装发布的基线包、
                #     打本仓 tarball、升级后断言无 install hook、bundle patch 与挂载
                #     完整、consumer 目录不受扰动）；需访问 registry.npmjs.org

npm run smoke   # scripts/smoke-boot.mjs：真宿主 dump-config + boot + 卸载腿
```

## 行为边界

- 判定只看审批**发起时**的会话与消息事实；门控不改变审批内容本身，也不拦截非 `approval/request` 瀑布的流程。
- `sessions` 名单的非法 glob 按不命中处理；glob 只有 `*` 通配（其余字符字面匹配）。
- `windowSeconds` 超出 0..86400 会被 schema 拒绝；窗口按整秒计。
- `approvalGateExpiry` 描述符只对**同一 waterfall 链上的进程内 bridge** 可见，不是宿主协议字段——不构成对外兼容承诺。
- timed ask（dsh 0.2.0 实验）的迟到回答按「人在场」处理，该 turn 保持交互默认。

## 设计出处

- 诉求出处：Nemuritor01 在 deepseek-ai/deepseek-harness discussion #2544 提出的 **unattended policy, per session or per origin, interactive default unchanged**。
- 方案取舍（为什么是竞速门、为什么不用宿主 policy / 路由器形态）：`docs/adr/0001-racing-gate-answerer.md`。

---

本项目基于 [Apache 2.0-NC 许可证](../LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
