### 觉得有用？[去 GitHub 点个 Star](https://github.com/fan56/dsh-approval-policy/stargazers) · 关注作者[小红书主页](https://xhslink.cn/o/Qf1iWPJZiM)

![功能预览](preview.zh.svg)

无人值守审批门控：subagent / 定时 / cron 来源的审批请求限时等待——窗口内有人答就用人的答案，窗口耗尽按 fail-closed 默认裁决落定，turn 立即落地，不再无限挂起；交互会话默认零改动。

## 亮点

- **窗口内的人工应答仍然算数**：共用会话里人恰好顺手在（或刚插过一句），答案照样生效，不盲拒。
- **fail-closed 红线**：超时只落 `rejected` / `unavailable`，没有「本次放行」这一档——无人值守的默认裁决永远不会放行。
- **装好即生效**：默认门控 subagent + scheduled、窗口 60 秒、超时 `rejected`，零配置可用。
- **交互会话零改动**：未命中无人值守来源的请求立即透传下游。
- **判定粒度到 turn**：subagent 看会话来源，scheduled / cron 看最后一条溯源消息——人插过话就不门控，合成注入的上下文消息不污染判定。
- **链首竞速**：prepend 注册在宿主 `approval/request` waterfall，无论插件加载顺序，无人值守请求都先被圈进窗口，窗口内仍能到达各个交互界面。
- **审计白送**：裁决（含超时拒绝）由宿主写进会话日志（`approval/asked` + `approval/decided`），全程可追溯。
- **零落盘状态**：没有数据文件，卸载即干净。

## 安装

要求 dsh >= 0.3.0-rc.1。

```bash
dsh plugin add @aiwayds/dsh-approval-policy
```

装好即按默认生效（subagent + scheduled、60 秒窗口、超时 `rejected`），无需先写配置。

## 开启

| 场景 | 做什么 |
|---|---|
| 默认 | 装好即用，零配置 |
| cron 任务也要门控 | `cordis.patch.yml` 挂载块 `config:` 里 `origins: [subagent, scheduled, cron]` |
| 点名某些会话 | `sessions` 按 agent id glob 写（如 `ops-*`） |
| 调整窗口与裁决 | `windowSeconds`（0..86400，`0` = 立即拒绝且不问下游）与 `defaultOutcome`；设置页热改即时生效，改 patch 文件重启 dsh |

配置键全表、无人值守判定语义与门控机制，见 GitHub 仓库的[配置参考](https://github.com/fan56/dsh-approval-policy/blob/main/docs/configuration.md)。
