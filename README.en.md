<div align="center">
  <img src="icon.svg" width="72" height="72" alt="dsh-approval-policy icon">

  # dsh-approval-policy

  **Unattended approval gate for dsh: approval requests from subagent / scheduled / cron sources
  wait a bounded window — a human answer inside the window wins, an expired window settles with a
  fail-closed default, and the turn lands immediately instead of hanging forever. Interactive
  sessions are unchanged by default.**

  [![npm version](https://img.shields.io/npm/v/@aiwayds/dsh-approval-policy.svg?label=npm)](https://www.npmjs.com/package/@aiwayds/dsh-approval-policy)
  [![requires dsh](https://img.shields.io/badge/dsh-%3E%3D0.3.0--rc.1-2A7BFF.svg)](https://github.com/deepseek-ai/deepseek-harness)

  [简体中文](README.md) | English
</div>

<div align="center">
  <h3>Find this useful? <a href="https://github.com/fan56/dsh-approval-policy/stargazers">Give it a GitHub Star</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

## Why

When nobody is watching (no browser, or an idle one), the interactive approval answerer stays
registered but never answers — no outcome is returned and **the approval hangs, parking the turn
forever**. Genuinely unattended sources (subagent sessions, scheduled tasks, cron tasks) are like
that by nature: when the request fires, the human is simply not at the machine. Waiting for an
answer that will never come is pointless.

This plugin turns that case into a **bounded wait**: try for N seconds, then deny. A human answer
inside the window still counts; on expiry the request settles with a fail-closed default that is
audited in the session log; interactive sessions are not touched.

## Highlights

- **A human answer inside the window still counts** — if someone happens to be at a shared session (or just interjected), their answer wins; no blanket denial.
- **Fail-closed red line**: on timeout the gate settles with `rejected` / `unavailable` only — the config layer has **no "allow this one" tier** (the schema enum doesn't contain one), so an unattended default can never grant.
- **Live with defaults on install**: gates `subagent` + `scheduled`, 60-second window, `rejected` on timeout — usable with zero configuration.
- **Interactive sessions untouched**: requests matching no unattended source are delegated immediately; the interactive default is unchanged.
- **Turn-level detection**: subagent reads the session origin; scheduled / cron read the last provenance-bearing message — once a human has spoken, the turn is not gated, and synthetic context injections never skew the verdict.
- **Chain-head race, load order irrelevant**: registered with `prepend` on the host's `approval/request` waterfall — unattended requests are windowed before any human surface claims them, and still reach those surfaces inside the window.
- **Audit comes for free**: every decision (including a timeout denial) is written to the session log by the host (`approval/asked` + `approval/decided`); this plugin writes no log of its own.
- **Zero on-disk state**: no data files; uninstall leaves nothing behind and approval behavior returns to the host's native shape.

## Install

Requires **dsh >= 0.3.0-rc.1** (declared via `peerDependencies`).

```bash
dsh plugin add @aiwayds/dsh-approval-policy   # activate the gate; the bundle mounts itself
```

For profile-scoped work use `dsh plugin --profile <name> add @aiwayds/dsh-approval-policy`.
It is live with the defaults above — no configuration needed; to gate `cron` as well or tune the
window, see the table below.

## Getting started

| Scenario | What to do |
|---|---|
| Default (works out of the box) | gates `subagent` + `scheduled`, 60-second window, `rejected` on timeout |
| Gate cron tasks too | set `origins: [subagent, scheduled, cron]` in the mount block's `config:` in `cordis.patch.yml` |
| Name specific sessions | list agent id globs in `sessions` (e.g. `ops-*`); a hit gates every turn of that session |
| Tune window and timeout outcome | `windowSeconds` (0..86400; `0` = deny immediately without asking downstream) and `defaultOutcome` |
| Changing config | all four keys are volatile: hot-change from the settings page; editing `cordis.patch.yml` needs a dsh restart |

## More

- **Configuration reference** (full key table, unattended detection semantics, gate mechanics, behavior boundaries) — [简体中文](docs/configuration.md) · [English](docs/configuration.en.md)
- **Bundled skill**: `dsh-approval-policy-config` — the setup wizard loads automatically when an agent tunes the gate for you.

<div align="center">
  <h3>Find this useful? <a href="https://github.com/fan56/dsh-approval-policy/stargazers">Give it a GitHub Star</a><br>Follow the author on <a href="https://xhslink.cn/o/Qf1iWPJZiM">Xiaohongshu</a></h3>
</div>

---

Licensed under the [Apache 2.0-NC License](./LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
