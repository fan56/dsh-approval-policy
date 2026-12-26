# @aiwayds/dsh-approval-policy

## 0.3.3 (2026-12-15)

### Changed
- **0.3.0-rc.2 wave**: devDependencies exact pins `0.3.0-rc.1` -> `0.3.0-rc.2`; peer ranges unchanged; CI/release host pins and canary PIN moved to `0.3.0-rc.2`; lockfile regenerated from origin/main for the rc.2 closure. Zero runtime/code changes.


## 0.3.1 (2026-11-25)

### Fixed

- **审批窗口到期时通知并取消下游 ask**：门控在 `approval/request` waterfall 上给同一 request 对象挂可选 `approvalGateExpiry` 描述符（`windowMs` / `defaultOutcome` / 门控自有的 `AbortSignal`），供进程内 bridge 监听到期、结算并取消挂起的 ask，无需自建定时器或触碰宿主信号。`raceGate` 新增可选第 4 参 `onExpire`，到期严格按「标记过期 → 用 `defaultOutcome` 落定 race → 再 abort」的顺序回调；迟到回答（含 abort 监听器解析出的 `cancelled`）与下游 rejection 在过期后统一降级为门控默认裁决，不会被迟到结果覆盖。
- **保持 `defaultOutcome` 语义**：窗口耗尽仍按配置的 fail-closed 裁决落定；窗口内回答与交互透传路径不变，`windowMs <= 0` 立即拒绝且不问下游的行为保持原样。
- **兼容旧 bridge**：描述符为可选附加字段，请求不可扩展/冻结时静默降级为扩展前行为；不读取该字段的旧 bridge 仍走原路径。既有导出签名与默认行为不变，属纯 patch 升级。
- 回归：`test/gate.test.mjs` 新增 T1–T7 竞速/回调顺序用例及到期 abort、普通值/同步抛错回归；本地 27/27 通过，T8 差分验证通过。

## Unreleased

### Added

- **npm packaged upgrade regression test.** `test/packaged-upgrade.test.mjs` installs the published 0.3.0 baseline in a scratch consumer, packs the repo, then upgrades that consumer to the tarball and asserts the package carries no `preinstall`/`install`/`postinstall` hook, still ships its bundle patch and entry, and leaves the consumer tree untouched — the pnpm 11 `strictDepBuilds` / `ERR_PNPM_IGNORED_BUILDS` class (see dsh-subagent-registry#10). No product change.

### Changed

- **0.2.2-rc.2 wave**: ride the host closure — the type-only dev pin `@deepseek-ai/dsh-user-approval` moves `0.2.2-rc.1` → `0.2.2-rc.2` (lockfile re-resolved from the official registry; the old lock's auto-installed peer tower is dropped via the new `.npmrc` `legacy-peer-deps=true`, same as dsh-feishu / dsh-cron). CI/release host-closure installs already resolve newest-of(latest,next) live with a prerelease-aware compare — no workflow change. Peer floor `>=0.2.0-rc.2` unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.2). Verified against a real 0.2.2-rc.2 host closure (scratch `dsh@0.2.2-rc.2` install, DSH_CLOSURE_DIR relink): typecheck clean, 18/0 tests, boot smoke pass (mount + config-layer merge + clean boot + removal reconciles the stock tree).

- Switch license from MIT to Apache 2.0-NC (source-available, No Claude exclusion; see LICENSE).

## 0.3.0 (2026-11-06)

### Changed

- **0.2.2-rc.1 wave**: zero code changes — the plugin declares no `@deepseek-ai/*` dev pins, CI's host closure install already resolves newest-of(latest,next) with a prerelease-aware compare (it adopts 0.2.2-rc.1 on its next run), and the peer floor `>=0.2.0-rc.2` is unchanged (pre-flight `includePrerelease` already matches 0.2.2-rc.1). Verified against a real 0.2.2-rc.1 host closure (scratch `dsh@0.2.2-rc.1` install, cordis 4.1.0 / schemastery 3.19.0): typecheck clean, 18/0 tests, boot smoke pass. Also regenerated `package-lock.json` against registry.npmjs.org — the committed lock still captured the pre-0.2.1 hard-peer tower; with every peer optional the fresh install collapses it to the real dependency graph.
- **release.yml picks the host closure with ci.yml's prerelease-aware compare** — the leftover `sort -V` decision (which ranks an rc above a same-version stable once one lands on `latest`) is replaced by the same node comparator ci.yml uses, so the release gates against exactly the closure CI installs. Review hardening on top: the rc segments compare NUMERICALLY per dot segment (`rc.10` > `rc.2` — the plain string compare would pick the OLDER rc once an index reaches two digits; latent only, `latest` has always been a stable, and the pre-existing ci.yml copies keep the string form, so the two agree in practice today).

## 0.2.1 (2026-10-26)

### Fixed
- Every `@deepseek-ai` peer is now optional (`peerDependenciesMeta.optional: true`) — npm-class profile installs auto-resolve hard peers from the stable tower, and those exact-pinned copies shadow the host closure so the host pre-flight gate disables the plugin rows (the 10-26 cron 0.6.0 failure class, first seen 10-19). Surfaced by the new peer-meta audit in fan56/dsh-subagent-registry's weekly `e2e install`. No code change.


0.2.1-rc.2 wave: CI closure tower restored to newest-of(latest,next) with a prerelease-aware compare (the 10-17 pin-to-latest hunk is undone); zero code changes — peer floor `>=0.2.0-rc.2` unchanged (pre-flight `includePrerelease` already matches 0.2.1-rc.2); typecheck clean, 18/0 tests, boot smoke pass against a 0.2.1-rc.2 host closure.

raise dsh host floor to 0.2.0-rc.2（peer `@deepseek-ai/dsh` `>=0.1.7-rc.1` → `>=0.2.0-rc.2`；dev 闭包重链 0.2.0-rc.2 全局闭包，真机 smoke 于 0.2.0-rc.2 宿主装载/卸载全通过）。

### Fixed

- **`PROVENANCE_KINDS` 增补 `'user-question-reply'`**：0.2.0 引入 timed ask（实验特性，默认关）——
  超时问题的迟到回答以 user 角色消息回流（`source.kind='user-question-reply'`），是「人在场」的铁证。
  竞速门的后向溯源扫描现在把它认作溯源消息并停在其上（同 `'user'` steer 语义，turn 保持交互默认、
  不进窗）；此前它会被当合成注入跳过，扫描错落到更早的 cron/schedule 触发上——人在场却被判
  无人值守进窗。回归单测 +1（readFacts 停扫描 + shouldGate 即使 cron 门控部署也不门控该 turn），
  共 18 例全绿。

## 0.1.1

真机测试（2026-09-25，tui profile 实测）抓到的判定 bug 修复：

### Fixed

- **turn 级判定被合成注入污染**：宿主在 turn 启动后会往 `user/message` 流里注入
  `runtime-context` 快照、`skill-catalog` 提醒等 `role='user'` 的合成消息，它们永远压在真实
  触发消息（`cron` fire / `schedule` 投递 / 人手敲）后面——原实现取「最后一条 user 消息」导致
  **每条 cron/scheduled turn 都被误判成交互、透传不过窗**（真机 cron 腿 outcome 出
  `unavailable` 而非 `rejected` 才暴露）。`readFacts` 改为**只认溯源消息**（`user` / `schedule`
  / `cron`，缺省 kind 视作 `user`），向后扫描跳过合成注入与其他非溯源 kind（`webhook`、
  `agent-message` 等）。Q7 的「人插话就不门控」语义不变（人 steer 仍是最末溯源消息）。
- 回归单测 +5（合成注入不遮蔽触发、人 steer 胜出、缺省 kind 计为 user、非溯源 kind 跳过），
  共 17 例；README 双语 / 配置 skill / ADR 0001 的判定粒度描述同步更正。

## 0.1.0

首个版本：无人值守审批门控（unattended approval gate）。

### Added

- **门控机制**：作为竞速应答者挂在宿主 `'approval/request'` cordis waterfall 上，
  `ctx.on('approval/request', …, { prepend: true })` 永远排在交互 answerer 之前。判定为无人值守
  的请求先 `next()` 交给下游链，同时用有界窗口竞速：下游在窗口内答了就用下游的答案（空链瞬间
  fail-closed `'unavailable'` 原样透传）；窗口耗尽则按 fail-closed 默认裁决落定，turn 立即落地不再
  挂起；turn 中止由宿主信号竞速收 `'cancelled'`，迟到的窗口到期被忽略。交互会话（未命中任何来源）
  立即 `next()` 透传，交互默认不变。
- **四个配置键**（`cordis.patch.yml` 挂载块 `config:` 段，id = `dsh-approval-policy`，全部 volatile
  可热改）：
  - `origins`（`(subagent|scheduled|cron|all)[]`，默认 `[subagent, scheduled]`）——判定为无人值守的
    来源，`all` 是 opt-in 的全门控；
  - `sessions`（`string[]` glob，默认 `[]`）——按 agent id glob 点名会话，命中即门控该会话**所有**
    turn（与 `origins` 取并集），非法 glob 按不命中处理；
  - `windowSeconds`（`number` 0..86400，默认 `60`）——应答窗口（秒），`0` = 立即拒绝且不问下游；
  - `defaultOutcome`（`rejected | unavailable`，默认 `rejected`）——窗口耗尽时落定的 fail-closed 裁决。
    **配置层没有放行档**（fail-closed 红线，schema 枚举就不含）。
- **判定粒度（v1）**：`sessions` glob 命中为会话级（命中即门控）；`all` 全局；`subagent` 会话级
  （`session.header.origin === 'subagent'`）；`scheduled` 与 `cron` 为 turn 级——取会话**最后一条**
  user 消息的 `source.kind`（分别是 `schedule` / `cron`），而不是「任一」或「首条」：这些会话和人是
  共用的，人插过话就不门控（cron 任务后人 steer 澄清 → 最后一条是人的 → 交互默认保留）。
- **审计由宿主落**：宿主自己写 `approval/asked` + `approval/decided` 到会话日志，本插件不写日志；
  无论哪个 answerer 做的裁决（含超时拒绝）都在 transcript 里可追溯。宿主会话级
  `approval/policy`（ask|never）短路在 waterfall 之前，与本插件零冲突。
- 16 个纯逻辑单测（`npm test`，`node --test`）覆盖 glob 编译、事实读取、判定粒度、竞速语义与
  `apply()` 的 prepend 注册/释放；boot smoke（`npm run smoke`，`scripts/smoke-boot.mjs`）走真宿主
  dump-config + boot + 卸载腿。
- dsh 地板 `>= 0.1.7-rc.1`，以 `package.json` 的 `peerDependencies` 声明。
