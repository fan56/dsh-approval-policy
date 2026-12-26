# Configuration and reference

Technical reference for dsh-approval-policy: the full configuration key table, unattended detection semantics, gate mechanics, relationship to the host's own mechanisms, install/uninstall, tests, and behavior boundaries. Facts reflect the remote `main` branch (verified 2026-12-21).

## Configuration (mount block `config:` section)

Configuration persists in the `config:` section of the dsh-approval-policy mount block in
`cordis.patch.yml` (`~/.dsh/cordis.patch.yml` or a profile's copy; id = `dsh-approval-policy`,
the entry id doubles as the settings namespace). All four keys are **volatile**: hot-changeable
from the settings page (effective immediately); edits to `cordis.patch.yml` take effect after a
dsh restart. The schema lives in `Config` in `src/index.ts`.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `origins` | `(subagent\|scheduled\|cron\|all)[]` | `[subagent, scheduled]` | which sources count as unattended; `all` is the opt-in gate-everything escape hatch |
| `sessions` | `string[]` (glob) | `[]` | name sessions by agent id glob; a hit gates **every** turn of that session (unioned with `origins`). A malformed glob is treated as a miss (compile failures don't throw), so a typo can never break approvals |
| `windowSeconds` | `number` 0..86400 | `60` | the answer window in seconds; `0` = deny immediately and **not** ask downstream |
| `defaultOutcome` | `rejected \| unavailable` | `rejected` | what settles when the window expires; **there is no allow-once value at the config layer** (fail-closed red line — the schema enum doesn't contain one) |

Environment requirements (`package.json`): dsh peer `>=0.3.0-rc.1 <0.4.0` (optional peer); Node
`^24.22.3 || >=26.13.1` (`engines`).

### Example

```yaml
# ~/.dsh/cordis.patch.yml (or a profile's cordis.patch.yml)
- insert:
    - id: dsh-approval-policy
      name: '@aiwayds/dsh-approval-policy'
      config:
        origins: [subagent, scheduled, cron]   # cron needs the dsh-cron source-kind patch release
        windowSeconds: 60
        defaultOutcome: rejected
```

- `defaultOutcome` has exactly two values, `rejected` and `unavailable` — **there is no `allowed-once` ("allow this one") tier**, because an unattended default must fail closed: a timeout is a denial. To "allow once" inside the window, let a human actually answer during it.
- Bundle installs (`dsh plugin add` or a profile `bundles` entry) mount the patch automatically — no hand-written patch needed.
- A full setup wizard ships with the plugin as the `dsh-approval-policy-config` skill (`skills/dsh-approval-policy-config/SKILL.md`).

## Unattended detection (v1)

### Detection granularity

| Source | Granularity | Test |
|---|---|---|
| `sessions` list hit | session-level | agent id matches a glob → **every** turn of that session is gated (unioned with `origins`) |
| `all` | global | every approval request is gated (the opt-in gate-everything escape hatch) |
| `subagent` | session-level | `session.header.origin === 'subagent'` (a subagent session is dedicated to delegation) |
| `scheduled` | turn-level | the **last provenance-bearing** user message's `source.kind === 'schedule'` (the host's dsh-schedule) |
| `cron` | turn-level | the last provenance user message's `source.kind === 'cron'` (dsh-cron ≥ the patched release) |

Evaluation order: `sessions` hit → `all` → `subagent` → `scheduled` / `cron` (`shouldGate` in
`src/index.ts`).

### Provenance reading and synthetic injections

`scheduled` / `cron` look at the last **provenance** user message (`source.kind` is one of `user`
/ `schedule` / `cron` / `user-question-reply`), **skipping synthetic injections**: the host writes
`role='user'` context messages (`runtime-context` snapshots, `skill-catalog` reminders) into the
stream after a turn starts, always after the trigger — without the skip, every cron turn
misclassifies as interactive (a bug caught on a live host and pinned by a regression test). Not
"any" and not "the first" either: those sessions are shared with humans, so **once a human has
spoken the turn is not gated** — "is anyone watching" is exactly the semantics of unattended
detection. A human steering a clarification after a cron fire makes the last provenance message a
human one, and the interactive default is kept; dsh 0.2.0's timed ask (experimental) late answer
(`source.kind === 'user-question-reply'`) counts as human presence the same way, not as a
synthetic injection. Legacy messages without a `source.kind` count as human (`user`).

Both fact reads (`session.header.origin` and the last provenance message) are best-effort: with
no live session readable the facts come back empty, and only a `sessions` hit or `all` can gate.

## Mechanics

The plugin registers on the host's `'approval/request'` cordis waterfall with
`ctx.on('approval/request', …, { prepend: true })`, so the gate sits **ahead of the interactive
answerers** (web remote answerer, dsh-feishu cards, …) regardless of plugin load order. An
unattended request is windowed before any human surface can claim it — and gated requests still
reach those surfaces **through `next()`** inside the window.

```text
approval/request (host waterfall)
  │
  └─ dsh-approval-policy (prepend, chain head)
       │
       ├─ shouldGate(request)?
       │    ├─ no (interactive session) → next() immediately ──► interactive default unchanged
       │    │
       │    └─ yes (unattended)
       │         │
       │         └─ raceGate: Promise.race( next(), window timer )
       │              ├─ downstream answers inside the window ──► that answer wins
       │              │     (an instant fail-closed 'unavailable' from an empty
       │              │      chain passes through untouched — nothing to wait for)
       │              ├─ window expires ─────────► defaultOutcome settles
       │              │     (the turn lands immediately: denied or unavailable, never hanging)
       │              │
       │              └─ turn aborted ──────────► the host's signal race yields 'cancelled'
       │                    (a late window expiry is simply ignored)
       │
       └─ interactive answerers (web remote answerer / dsh-feishu card / …) are still on the
          chain, just behind the gate: next() is what gets them their turn
```

Race semantics (`raceGate` in `src/index.ts`):

- **A downstream answer inside the window wins.** An instant fail-closed `'unavailable'` from an empty chain passes through untouched and does not burn the window.
- **On expiry, `defaultOutcome` settles and the turn lands immediately.** A late answer arriving after expiry (including a `'cancelled'` resolved by the abort path) and a downstream rejection both degrade to the gate default — they never overwrite the settled outcome.
- **`windowSeconds: 0`** → settles with `defaultOutcome` immediately and **never calls downstream** (mirroring the host's `approval/policy: never` shape).
- **Turn abort** → the host's race on the request's abort signal yields `'cancelled'`; a late window expiry is ignored.
- **The window timer holds the event loop on purpose while open**: an open window means the host turn is still owed an outcome; it is cleared as soon as the race settles (answer, rejection, or expiry), so a fast answer never leaves a stray timer.
- **The `approvalGateExpiry` descriptor (since 0.3.1)**: before calling `next()`, the gate attaches an optional descriptor to the same request object (`windowMs` / `defaultOutcome` / a gate-owned `AbortSignal`) so an **in-process bridge on this same chain** can listen for expiry, settle and cancel the pending ask without building its own timer. It is not a host protocol field: a bridge that rebuilds its request params will not see it; on a non-extensible/frozen request the attachment silently degrades to pre-extension behavior and the verdict is unaffected.

## Relationship to the host's own mechanisms

- **Audit comes for free**: the host itself writes `approval/asked` + `approval/decided` into the session log, and **this plugin writes no log of its own**. Whichever answerer made the decision, it is traceable in the transcript, **including a timeout denial**.
- **The session-level `approval/policy` (ask | never) short-circuits before the waterfall**: the host's own policy applies first and `never` auto-rejects outright, with **zero conflict** with this plugin — that is the host's existing mechanism, while this plugin is the "**try for N seconds, then deny**" time-window shape of the same idea.
- **Interactive sessions (matching no source at all) call `next()` immediately**: the interactive default is not touched.
- **Zero on-disk state**: no data files and nothing outside the config itself (the entry id doubles as the settings namespace).

## Install and uninstall

```bash
dsh plugin add @aiwayds/dsh-approval-policy           # default profile
dsh plugin --profile <name> add @aiwayds/dsh-approval-policy   # profile-scoped
dsh plugin remove @aiwayds/dsh-approval-policy        # uninstall
```

It is live with the defaults once installed. For local development with a link, the bundle may
sit before or after the interactive UIs (`prepend` keeps the gate at the chain head regardless of
load order):

```jsonc
{
  "dsh": { "profile": { "bundles": [
    "@deepseek-ai/dsh-base",
    "@aiwayds/dsh-approval-policy",
    "@aiwayds/dsh-tui-pi"
  ]}}
}
```

Uninstalling drops the profile `bundles` entry and the plugin's patch layer; this plugin keeps
**zero on-disk state**, so nothing is left behind. Approval behavior **returns to the host's
native shape (no window)**: the session-level `approval/policy` `ask` / `never` still applies,
interactive answerers still answer, and the "unattended with nobody answering" case becomes
**possibly-never-landing** again. If you want the denial guarantee without this plugin, set those
sessions to `approval/policy: never` (immediate deny, no window).

## Tests

```bash
npm test        # node --test test/*.test.mjs:
                #   test/gate.test.mjs — 27 pure-logic unit tests:
                #     glob compilation / fact reading (last provenance user message,
                #     synthetic-injection skip, user-question-reply as human presence) /
                #     detection granularity (subagent, scheduled, cron, all, sessions list
                #     and its union) + race semantics (window 0 denies without delegating,
                #     an instant unavailable passes through, an in-window answer wins, a
                #     stuck answerer loses to the window, late results degrade after expiry)
                #     + apply() registers ONE prepend listener and disposes it
                #   test/packaged-upgrade.test.mjs — npm packaged-upgrade regression
                #     (installs the published baseline, packs the repo, upgrades the
                #     consumer and asserts no install hook, bundle patch and mount intact,
                #     consumer tree untouched); needs access to registry.npmjs.org

npm run smoke   # scripts/smoke-boot.mjs: real-host dump-config + boot + uninstall leg
```

## Behavior boundaries

- Detection reads session and message facts **at request time**; the gate never alters the approval's content and does not intercept flows outside the `approval/request` waterfall.
- Malformed globs in the `sessions` list count as misses; the glob syntax is a single `*` wildcard (everything else is literal).
- `windowSeconds` outside 0..86400 is rejected by the schema; the window counts whole seconds.
- The `approvalGateExpiry` descriptor is visible only to **in-process bridges on the same waterfall chain**; it is not a host protocol field and carries no cross-repo compatibility promise.
- A timed ask (dsh 0.2.0 experimental) late answer counts as human presence; that turn keeps the interactive default.

## Design provenance

- The ask: Nemuritor01 in deepseek-ai/deepseek-harness discussion #2544 — **unattended policy, per session or per origin, interactive default unchanged**.
- Option trade-offs (why a racing gate, and not the host policy or a router shape): `docs/adr/0001-racing-gate-answerer.md`.

---

Licensed under the [Apache 2.0-NC License](../LICENSE) (identifier: LicenseRef-Apache-2.0-NC; NC = No Claude, not Non-Commercial). Source-available, not OSI-approved open source. The license text comes from [try-works/apachenc](https://github.com/try-works/apachenc) with its optional automated-agent notice removed. Copyright 2026 fan56.
