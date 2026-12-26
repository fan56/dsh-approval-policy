<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-approval-policy 图标">

  # dsh-approval-policy

  **无人值守审批门控：subagent / 定时 / cron 的审批请求限时等待——窗口内有人答就用人的答案，
  窗口耗尽按 fail-closed 默认裁决落定，turn 立即落地，不再无限挂起。交互会话默认零改动。**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-approval-policy.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-approval-policy)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  简体中文 | [English](README.en.md)
</div>

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-approval-policy/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

## 为什么需要它

没人盯着的时候（无浏览器、或浏览器闲置），审批的交互应答方注册着却永不应答——裁决不返回，
**approval 就一直挂着，turn 永远停在原地**。真正无人值守的来源（subagent 会话、定时任务、
cron 任务）天然如此：发起审批时，人根本不在电脑前。等一个永远不会到来的答案没有意义。

本插件把这一档做成**有界等待**：先试 N 秒，再拒。窗口内的人工应答仍然算数；超时按
fail-closed 默认裁决落定并记入会话审计；交互会话默认一字不变。

## 亮点

- **窗口内的人工应答仍然算数**——共用会话里人恰好顺手在（或刚插过一句），答案照样生效，不盲拒。
- **fail-closed 红线**：超时只落 `rejected` / `unavailable`，配置层**没有「本次放行」这一档**（schema 枚举就不含）——无人值守的默认裁决永远不会放行。
- **装好即生效**：默认门控 `subagent` + `scheduled`、窗口 60 秒、超时 `rejected`，不写任何配置也能用。
- **交互会话零改动**：未命中任何无人值守来源的请求立即透传下游，交互默认一字不变。
- **判定粒度到 turn**：subagent 看会话来源，scheduled / cron 看最后一条溯源消息——人插过话就不门控；宿主注入的合成上下文消息不会污染判定。
- **链首竞速，与加载顺序无关**：以 `prepend` 注册在宿主 `approval/request` waterfall——无论插件先后，无人值守请求都先被圈进窗口，窗口内仍能到达各个交互界面。
- **审计白送**：裁决（含超时拒绝）由宿主写 `approval/asked` + `approval/decided` 进会话日志，本插件不写日志、全程可追溯。
- **零落盘状态**：没有数据文件，卸载即干净，审批行为回到宿主原生。

## 安装

要求 **dsh >= 0.3.0-rc.1**（`peerDependencies` 声明）。

```bash
dsh plugin add @aiwayds/dsh-approval-policy   # 激活门控，bundle 自动挂载
```

profile 级操作用 `dsh plugin --profile <name> add @aiwayds/dsh-approval-policy`。
装好即按默认生效，无需先写配置；要把 `cron` 也纳入门控或调整窗口，见下表。

## 开启

| 场景 | 做什么 |
|---|---|
| 默认（装好即用） | 门控 `subagent` + `scheduled`，窗口 60 秒，超时 `rejected` |
| cron 任务也要门控 | 在 `cordis.patch.yml` 挂载块 `config:` 里写 `origins: [subagent, scheduled, cron]` |
| 点名某些会话 | `sessions` 按 agent id glob 写（如 `ops-*`），命中即门控该会话所有 turn |
| 调整窗口与超时裁决 | `windowSeconds`（0..86400，`0` = 立即拒绝且不问下游）与 `defaultOutcome` |
| 改配置 | 四个键全部 volatile：设置页热改即时生效；改 `cordis.patch.yml` 则重启 dsh |

## 更多细节

- **配置参考**（配置键全表、无人值守判定语义、门控机制、行为边界）——[简体中文](docs/configuration.md) · [English](docs/configuration.en.md)
- **随包技能**：`dsh-approval-policy-config`——让 agent 帮你调审批门控配置时，配置向导自动加载。

<div align="center">
  <h3>觉得有用？<a href="https://github.com/fan56/dsh-approval-policy/stargazers">去 GitHub 点个 Star</a><br>关注作者<a href="https://xhslink.cn/o/Qf1iWPJZiM">小红书主页</a></h3>
</div>

---

本项目基于 [Apache 2.0-NC 许可证](./LICENSE) 发布（标识：LicenseRef-Apache-2.0-NC；NC 指 No Claude，不是 Non-Commercial）。该许可证为 source-available 许可，不是 OSI 认可的开源许可证。许可证文本取自 [try-works/apachenc](https://github.com/try-works/apachenc)，仅删去了其中可选的自动化代理提示段。Copyright 2026 fan56。
