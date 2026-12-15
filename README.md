# `dsh-reject-policy`

DSH plugin that rewrites denial messages and optionally stops the turn when a tool call is rejected by the user.

## What & Why

When the official `serviceAsk` rejects a tool call, the model receives a fixed denial message and the turn continues. This plugin layers two extensions on top of that:

1. **Rewrite the message** — replace the default `the user rejected tool "<name>"` text with a configured per-tool override or a `{tool}` / `{name}` template.
2. **Stop the turn** (optional) — after a rejection, the next `agent/pre-step` returns `{ kind: 'reject' }`. The turn closes with `kind: 'blocked'`; the LLM is not called again.

The plugin does not modify DSH source code. Both behaviors attach to existing waterfalls (`tools/post-execute`, `agent/pre-step`).

A rejection is recognized by the structured identity `error.info = { name: 'ApprovalError', code: 'APPROVAL_REJECTED' }` that DSH `0.2.2-rc.3`+ records on the denied tool result — the only detection signal. Hosts whose approval denial carries no `error.info` (`0.2.1-rc.*` / `0.2.2-rc.1`–`rc.2`) are **not supported**: the `^0.2.2-rc.3` host peer floor makes the boot compatibility gate reject the install there. Version 0.8.0 also covers the `0.3.0` train from `0.3.0-rc.2` (`^0.3.0-rc.2`).

## Behavior modes

`mode` is a **volatile Config field** (see [Configuration](#configuration)); the settings namespace (entry id) is `REJECT_POLICY_SETTINGS_NAMESPACE` (`reject-policy`).

| `mode` | message configured | message overridden | turn stopped |
|---|---|---|---|
| `'default'` | no | no | no — equivalent to stock DSH |
| `'default'` | yes | yes | no — model continues |
| `'stop'` | no | no (original text kept) | yes |
| `'stop'` | yes | yes | yes |

`mode` defaults to `'stop'`. Set it to `'default'` at install time if you want stock DSH plus message rewriting only.

## Installation

Requires DSH `0.2.2-rc.3`+ or the `0.3.0` train from `0.3.0-rc.2` (`@deepseek-ai/dsh-*` peers `^0.2.2-rc.3 || ^0.3.0-rc.2`); built, typechecked and tested against `0.3.0-rc.2`. Approval denials carry `error.info` — the only detection signal — from `0.2.2-rc.3`, so the boot compatibility gate rejects the plugin on any older host (`0.2.2-rc.1`–`rc.2`, `0.2.1-rc.*`, `0.2.0-rc.*` or below); install it in the same batch as the host upgrade.

The **Web client half** targets the `0.3.0-rc.2` client packages: React 19 (`react` / `react-dom` peers `^19.3.1`) and the dynamic `@deepseek-ai/dsh-client-ui-primitives/client` and `@deepseek-ai/dsh-client-ui-slots/client` subpaths. On a `0.2.2` host the host half still activates under the peer range, but the Plugins-page card and composer mode chip require the `0.3.0` Web composition; use `0.7.0` when those surfaces must work on a `0.2.2` host.

```sh
dsh plugin --profile web add "link:/path/to/dsh-reject-policy"
```

The plugin carries its own `cordis.patch.yml` (referenced from `package.json#dsh.bundle.patch`); no extra patch wiring is required.

To install from a GitHub checkout:

```sh
dsh plugin --profile web add "github:<owner>/dsh-reject-policy#main"
```

The repository ships the built `lib/` directory (it is committed, not
git-ignored) because GitHub-source installs do not run a build step.

## Configuration

The plugin's `Config` is the schemastery schema for the patch entry. The consumer's `cordis.patch.yml` carries:

```yaml
- insert:
    - id: reject-policy
      name: 'dsh-reject-policy'
      config:
        mode: 'stop'                    # optional; 'stop' (default) | 'default'
        stopOnRejectTools: []           # empty = every rejected tool triggers this plugin
        messages:                       # per-tool override; falls back to defaultMessage
          bash: 'The user rejected your bash call. ...'
        defaultMessage: 'The user rejected your {tool} call. Explain your motivation, then ask the user.'
```

| key | type | default | meaning |
|---|---|---|---|
| `mode` | `'default' \| 'stop'` | `'stop'` | volatile: `'stop'` rewrites + halts the turn; `'default'` rewrites only when a message is configured. |
| `stopOnRejectTools` | `string[]` | `[]` | volatile: tool names whose rejection triggers the plugin. Empty = all. |
| `messages` | `Record<string, string>` | `{}` | Per-tool override for the denial text. |
| `defaultMessage` | `string` | `undefined` | Template applied when `messages[toolName]` is missing. Supports `{tool}` and `{name}` placeholders. |

Resolution order: `messages[toolName]` → `defaultMessage` (template expansion) → official original text.

## Runtime editing

`mode` and `stopOnRejectTools` are **volatile Config fields**: they can be edited at runtime without
restarting DSH. The edit is written to the profile patch (`<profile>/cordis.patch.yml`) and the running
plugin picks the new value up on the next rejection (the Loader updates the volatile references in place).

Three ways to edit:

1. **Composer tool-row chip** — a persistent chip in the composer's tool row (`conversation.input.left`,
   the row that also carries the permission chip and the approval-mode chip) shows the live `mode` and
   toggles it in place: one click flips `stop` ↔ `default`, no page navigation, no Save. The chip renders
   nothing while the Host does not serve the `reject-policy` namespace; a read-only settings document (not
   the shipped one) keeps the switch visibly inert with an explanatory tooltip.
2. **Plugins page** — open Plugins > `dsh-reject-policy` > **Configure** on the `reject-policy` row (this
   registers the row's configuration page through the `plugins.row.config` slot). The page exposes the
   `mode` dropdown with Save / Discard.
3. **Host API** — mirror of the settings service:

   ```ts
   ctx.settings.update(REJECT_POLICY_SETTINGS_NAMESPACE, { mode: 'default' })
   ```

All three paths read and write the same shared settings form, so the dock and the Plugins-page card can
never disagree; every write validates through the plugin's Config schema, and an invalid write is
refused without touching the patch.

## Model Experience

The plugin does not change system prompts, tool schemas, or model-visible configuration. It only:

- rewrites the `error.message` field of one rejected tool result;
- sets a per-session "stop pending" flag that closes the turn at the next `agent/pre-step`.

The model sees only the rewritten text and the absence of a next turn.

**What the model sees** (rewrite case):

```
The user rejected your bash call. Before using bash again, consider whether a dedicated tool
could replace it. If so, switch to that tool. Otherwise, explain your motivation, then ask
the user.
```

**Token impact**: one extra short user-role message per rejected tool call (the rewritten error). The token cost is bounded by the configured text length, not by tool execution.

**KV-cache effect**: `Does not invalidate`. The plugin preserves the existing turn prefix; no prompt or schema owned by this package changes across turns. Cache availability and eviction remain governed by the LLM provider.

**Independent model requests**: none. The plugin never issues LLM calls.

## Known Limitations and Deferred Work

- **Rejection detection** relies solely on the structured identity `error.info = { name: 'ApprovalError', code: 'APPROVAL_REJECTED' }` that DSH `0.2.2-rc.3`+ records on the denied tool result (`packages/core/tools/src/error-codes.ts:9-12`); only `APPROVAL_REJECTED` counts, not `APPROVAL_CANCELLED` / `APPROVAL_UNAVAILABLE`. Hosts whose approval denial carries no `error.info` (`0.2.1-rc.*` / `0.2.2-rc.1`–`rc.2`) are **not supported** — the narrowed `^0.2.2-rc.3` peers make the boot compatibility gate reject the install there; the old literal-text fallback (`OFFICIAL_REJECTION_TEMPLATE`) was removed because the human-readable message is not a contract. `pnpm run ci:drift` (wired into `pnpm test` / `pnpm build`) scans the installed `@deepseek-ai/dsh-tools` package (`src/error-codes.ts` first, then published `lib/*.js` chunks as a layout fallback) for both identity strings — `ApprovalError` and `APPROVAL_REJECTED` — and exits 1 if either has drifted; run `pnpm test` or `pnpm build` after upgrading DSH to catch this locally.
- **The rewrite still targets `error.message`.** Upstream's `ToolErrorInfo.reason` is durable-only — its comment states that model-facing content does not include it — so changing what the model reads still requires rewriting the message. The plugin passes the original `error.info` through on its `block` decision, so downstream consumers keep seeing the approval identity after a rewrite.
- **Coverage** is limited to tool calls that go through the agent loop. Harness-internal bash and other out-of-loop tool calls are not observable here.
- **`mode` defaults to `'stop'`**, which closes the turn on the very first rejection. Consumers that want "rewrite only, never halt" should set `mode: 'default'` at install time or flip it with the composer tool-row chip (or the Plugins page).
- **The card exposes only `mode`.** `stopOnRejectTools` is runtime-editable through `ctx.settings.update` but has no UI control on the row page yet.
- **Plugins page availability** (host behavior on `0.2.2-rc.1`+): the page is gated by `remoteAccess.whenAccess('pluginManager/listBundles')`, so the row's Configure page (`plugins.row.config`) only mounts for the owner session — that endpoint is `owner-only` (`packages/experimental/liveshare/src/endpoint-classification.ts:144` on `0.2.2-rc.1`, `:147` on `0.2.2-rc.3`, `:170` on `0.3.0-rc.2`), and any non-owner Peer (restricted or unrestricted) lacks it. In that case message rewriting still works — only the settings card is absent. The composer dock switch is **not** gated by that endpoint, but it is gated on `settings/describe` — which liveshare also classifies `owner-only` (`:111` on `0.2.2-rc.3`, `:132` on `0.3.0-rc.2`) — so a non-owner Peer does not see the chip either; the switch's `writable === false` branch is a defensive path for read-only settings providers (the shipped one is always writable). Runtime edits through `ctx.settings.update` are unaffected.
- **Web client on a 0.2.2 host.** The 0.8.0 client half requires React 19 and the `0.3.0` dynamic client packages (`ui-primitives/client`, `ui-slots/client`). On a `0.2.2-rc.3` host the host half still loads, but the Plugins card and composer chip do not; pin `0.7.0` for those surfaces.

## Reference

- [docs/DESIGN.md](./docs/DESIGN.md) — design rationale, implementation mechanism, rejected alternatives.
- [docs/UPGRADE-0.1.7-LESSONS.md](./docs/UPGRADE-0.1.7-LESSONS.md) — the 0.1.7-rc.2 migration retrospective: live-test matrix, pitfalls (version floors, volatile typing, the retired Settings entry), and a reusable upgrade checklist.
- `@deepseek-ai/dsh-tools` — upstream approval rejection flow that this plugin detects (`packages/core/tools/src/pipeline.ts:596` on `0.3.0-rc.2`, `:468` on `0.2.2-rc.3`, `:460` on `0.2.2-rc.1`; `src/index.ts:1763` on `0.2.1-rc.*`, `1755` on `0.2.0-rc.*`).

## Verification

Building and verifying against the `0.3.0-rc.2` devDeps requires Node `^24.22.3 || >=26.13.1` (that train's `engines.node`). The published plugin has no separate Node floor of its own — it runs on whatever Node the host runs.

```sh
pnpm install
pnpm run typecheck
pnpm run typecheck:client
pnpm run ci:drift
pnpm run test
pnpm run build
```

`pnpm run test` runs the in-tree smoke test (`tests/reject-policy-check.mts`); it asserts 27 checks across 8 cases covering mode toggles, message resolution, template substitution, tool-scope filtering, and the structured rejection identity (`error.info` hit, `info` pass-through, `APPROVAL_CANCELLED` / `APPROVAL_UNAVAILABLE` not counting, and info-less results never triggering).
