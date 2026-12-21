### Find this useful? [Give it a GitHub Star](https://github.com/fan56/dsh-approval-policy/stargazers) · Follow the author on [Xiaohongshu](https://xhslink.cn/o/Qf1iWPJZiM)

![Example feature preview](preview.svg)

Unattended approval gate: approval requests from subagent / scheduled / cron sources wait a bounded window — a human answer inside the window wins, an expired window settles with a fail-closed default, and the turn lands immediately instead of hanging forever; interactive sessions are unchanged by default.

## Highlights

- **A human answer inside the window still counts**: if someone happens to be at a shared session (or just interjected), their answer wins — no blanket denial.
- **Fail-closed red line**: on timeout the gate settles with `rejected` / `unavailable` only — there is no "allow this one" tier, so an unattended default can never grant.
- **Live with defaults on install**: gates subagent + scheduled, 60-second window, `rejected` on timeout — usable with zero configuration.
- **Interactive sessions untouched**: requests matching no unattended source are delegated immediately.
- **Turn-level detection**: subagent reads the session origin; scheduled / cron read the last provenance-bearing message — once a human has spoken the turn is not gated, and synthetic context injections never skew the verdict.
- **Chain-head race**: registered with `prepend` on the host's `approval/request` waterfall — unattended requests are windowed before any human surface claims them, regardless of plugin load order, and still reach those surfaces inside the window.
- **Audit comes for free**: every decision (including a timeout denial) lands in the session log by the host (`approval/asked` + `approval/decided`) and stays traceable.
- **Zero on-disk state**: no data files; uninstall leaves nothing behind.

## Install

Requires dsh >= 0.3.0-rc.1.

```bash
dsh plugin add @aiwayds/dsh-approval-policy
```

It is live with the defaults once installed (subagent + scheduled, 60-second window, `rejected` on timeout) — no configuration needed.

## Getting started

| Scenario | What to do |
|---|---|
| Default | works out of the box, zero configuration |
| Gate cron tasks too | set `origins: [subagent, scheduled, cron]` in the mount block's `config:` in `cordis.patch.yml` |
| Name specific sessions | list agent id globs in `sessions` (e.g. `ops-*`) |
| Tune window and outcome | `windowSeconds` (0..86400; `0` = deny immediately without asking downstream) and `defaultOutcome`; hot-change from the settings page, or restart dsh after editing the patch file |

The full configuration key table, unattended detection semantics and gate mechanics live in the [configuration reference](https://github.com/fan56/dsh-approval-policy/blob/main/docs/configuration.en.md) on GitHub.
