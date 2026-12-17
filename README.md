# dsh-reject-policy

DSH plugin that rewrites the message a model receives when a user rejects a tool call, and optionally ends the turn after that rejection.

## Contents

- [What it does](#what-it-does)
- [Behavior modes](#behavior-modes)
- [Installation](#installation)
- [Configuration](#configuration)
- [Runtime editing](#runtime-editing)
- [Model Experience](#model-experience)
- [Known Limitations and Deferred Work](#known-limitations-and-deferred-work)
- [Reference](#reference)
- [Verification](#verification)

## What it does

DSH's approval flow (`serviceAsk`) denies a tool call when the user rejects it. The model receives the denial as the tool result, and the turn normally continues. The plugin adds two behaviors around that result without changing DSH source code; both attach to existing waterfalls (`tools/post-execute` and `agent/pre-step`):

- **Rewrite the denial text.** Replace the upstream `the user rejected tool "<name>"` text with a per-tool override (`messages[toolName]`) or a template (`defaultMessage`).
- **End the turn (optional).** After a matching rejection, the plugin sets a per-session pending flag. The next `agent/pre-step` returns `{ kind: 'reject' }`, so the turn closes with `kind: 'blocked'` and no further model request is made.

A rejection is recognized only by the structured identity DSH records on the denied tool result, starting in `0.2.2-rc.3`:

```ts
error.info = { name: 'ApprovalError', code: 'APPROVAL_REJECTED' }
```

Only `APPROVAL_REJECTED` counts. `APPROVAL_CANCELLED` (the user cancelled the approval prompt) and `APPROVAL_UNAVAILABLE` (no approval channel is available) are different outcomes and are left untouched. Hosts whose approval denials carry no `error.info` (`0.2.2-rc.1` to `rc.2`, `0.2.1-rc.*`, and older) are not supported and cannot install the plugin; see [Installation](#installation).

## Behavior modes

`mode` is a volatile Config field, so it can be changed at runtime. `stopOnRejectTools` limits both behaviors to the listed tool names; an empty list (the default) means every tool.

| `mode` | A message matches the tool | Denial text in the tool result | Turn after the rejection |
|---|---|---|---|
| `'default'` | no | upstream text | continues (same as stock DSH) |
| `'default'` | yes | configured text | continues |
| `'stop'` | no | upstream text | ends with `kind: 'blocked'` |
| `'stop'` | yes | configured text | ends with `kind: 'blocked'` |

`mode` defaults to `'stop'`, so the first rejection ends the turn. Set `mode: 'default'` to rewrite messages only; you can also flip it at runtime from the composer chip or the Plugins page.

## Installation

Requires DSH `^0.2.2-rc.3 || ^0.3.0-rc.2` (that is, `0.2.2-rc.3` and later in the `0.2` line, or `0.3.0-rc.2` through `0.3.1`). Builds and tests target `0.3.0-rc.2`.

The `0.2.2-rc.3` floor is the detection floor: older approval denials carry no `error.info`, so the boot compatibility gate rejects the install there. Install the plugin in the same batch as the host upgrade.

The **Web client half** requires React 19 (`react` / `react-dom` `^19.3.1`) and the `0.3.0` dynamic client subpaths (`@deepseek-ai/dsh-client-ui-primitives/client`, `@deepseek-ai/dsh-client-ui-slots/client`). On a `0.2.2` host the host half still loads, but the Plugins card and composer chip do not; use `0.7.0` if you need those surfaces on a `0.2.2` host.

From a local checkout:

```sh
dsh plugin --profile web add "link:/path/to/dsh-reject-policy"
```

From GitHub:

```sh
dsh plugin --profile web add "github:R-LEI2536/dsh-reject-policy#main"
```

The package ships its own `cordis.patch.yml` (referenced from `package.json#dsh.bundle.patch`), so no extra patch wiring is needed. `lib/` is committed because GitHub-source installs do not run a build step.

## Configuration

The plugin's `Config` is a schemastery schema. A consumer `cordis.patch.yml` entry looks like this:

```yaml
- insert:
    - id: reject-policy
      name: 'dsh-reject-policy'
      config:
        mode: 'stop'                    # optional; 'stop' (default) | 'default'
        stopOnRejectTools: []           # empty = every rejected tool
        messages:                       # per-tool override; falls back to defaultMessage
          bash: 'The user rejected your bash call. ...'
        defaultMessage: 'The user rejected your {tool} call. Explain your motivation, then ask the user.'
```

The bundled `cordis.patch.yml` sets `stopOnRejectTools` and the message examples and leaves `mode` out, so the volatile default `'stop'` applies.

The row id and the settings namespace are both `reject-policy`; the package name is `dsh-reject-policy`.

| key | type | default | meaning |
|---|---|---|---|
| `mode` | `'default' \| 'stop'` | `'stop'` | Volatile. `'stop'` rewrites the denial and ends the turn; `'default'` rewrites only. |
| `stopOnRejectTools` | `string[]` | `[]` | Volatile. Tool names the plugin acts on. Empty means all tools. |
| `messages` | `Record<string, string>` | `{}` | Per-tool denial text. Patch-only. |
| `defaultMessage` | `string` | none | Template for tools not in `messages`. Supports `{tool}` and `{name}`. Patch-only. |

Resolution order: `messages[toolName]` → `defaultMessage` (placeholders replaced) → upstream denial text. Empty or omitted values fall through to the next step.

`messages` and `defaultMessage` are not volatile. A change to them takes effect when the plugin is reloaded.

## Runtime editing

`mode` and `stopOnRejectTools` are volatile Config fields. An edit writes the profile patch (`<profile>/cordis.patch.yml`), and the running plugin reads the new value on the next rejection without a restart or remount. Runtime edits are profile-wide, not per session.

Three edit paths:

1. **Composer chip.** A persistent chip in the composer's tool row (`conversation.input.left`, the row with the permission and approval-mode chips) shows the live `mode` and toggles `stop` ↔ `default` in one click, with no page navigation and no Save. The chip renders nothing while the Host does not serve the `reject-policy` namespace. A read-only settings provider keeps it visibly inert with an explanatory tooltip.
2. **Plugins page.** Open the Plugins page and use the `reject-policy` row's configure control. The page shows the `mode` dropdown with Save / Discard; the card registers through the `plugins.row.config` slot.
3. **Host API:**

   ```ts
   import { REJECT_POLICY_SETTINGS_NAMESPACE } from 'dsh-reject-policy'

   await ctx.settings.update(REJECT_POLICY_SETTINGS_NAMESPACE, { mode: 'default' })
   ```

The chip and the Plugins card read and write the same shared settings form, so they cannot disagree. The Host API updates the same settings document. Every write is validated through the plugin's Config schema; an invalid write is refused without touching the patch.

## Model Experience

The plugin changes no system prompt, tool schema, or model-visible configuration. It changes the error text of one rejected tool result and, in `stop` mode, prevents the next model step.

### Denial text in a rejected tool result

#### What the model sees

The `error.message` of the rejected tool result is replaced with the configured text. With the bundled `cordis.patch.yml`, a rejected `bash` call reads:

```
The user rejected your bash call. Before using bash again, consider whether a dedicated tool could replace it. If so, switch to that tool. Otherwise, explain your motivation, then ask the user.
```

If no message is configured, the upstream denial text stays unchanged. In `default` mode the model receives this text in its next step and can continue. In `stop` mode the text is recorded in the session history, but the turn ends before the next model step; a later turn that includes the result shows it to the model.

#### Token effect

Replaces the upstream denial text in the rejected tool result with the configured text. It adds no messages and no model requests; the only difference is the length of the denial text. In `stop` mode no further model request is made in that turn.

#### KV Cache effect

Append-only, prefix-stable: the rewritten text is part of a new tool result appended after the existing conversation prefix. The plugin does not modify earlier prompt content or tool schemas, so it does not invalidate an already-reusable prefix. Cache availability and eviction remain governed by the provider. The plugin makes no independent model requests.

## Known Limitations and Deferred Work

- **Detection is coupled to upstream identity strings.** Detection reads only `error.info.name === 'ApprovalError'` and `error.info.code === 'APPROVAL_REJECTED'` (defined in `@deepseek-ai/dsh-tools` `src/error-codes.ts`). There is no message-text fallback; the upstream wording is not a contract. If upstream renames either string, the plugin stops triggering silently. Run `pnpm run ci:drift` (also part of `pnpm test` and `pnpm build`) after upgrading `@deepseek-ai/dsh-tools` to catch drift.
- **Older hosts are unsupported.** Approval denials before `0.2.2-rc.3` carry no `error.info`, so the plugin cannot see them; the peer floor rejects the install. See [Installation](#installation).
- **The rewrite targets `error.message`.** Upstream `ToolErrorInfo.reason` is not model-facing, so changing the message is the only way to change what the model reads. The plugin passes the original `error.info` through on its `block` decision so downstream consumers still see the approval identity.
- **Coverage is limited to agent-loop tool calls.** Tool calls that bypass the agent loop, such as harness-internal bash, are not visible to the plugin.
- **`mode` defaults to `'stop'`.** The first rejection ends the turn. Set `mode: 'default'` at install time if you want message rewriting only.
- **Only `mode` has a UI.** `stopOnRejectTools`, `messages`, and `defaultMessage` can be set in the profile patch; `stopOnRejectTools` is also runtime-editable through `ctx.settings.update`. The card and chip do not expose them.
- **Writes are profile-wide.** A runtime toggle edits the profile patch and affects every session that uses the profile.
- **UI availability in shared sessions.** In a liveshare session, `settings/describe` and `pluginManager/listBundles` are owner-only, so a non-owner Peer sees neither the Plugins card nor the composer chip. Message rewriting and turn stopping still work. The `writable === false` branch is for read-only settings providers; the shipped provider always reports writable.
- **Web client on a `0.2.2` host.** The client half needs React 19 and the `0.3.0` `/client` packages. If those surfaces must work on a `0.2.2` host, keep `0.7.0`.

## Reference

- [docs/DESIGN.md](./docs/DESIGN.md) — design rationale, implementation mechanism, rejected alternatives.
- [docs/UPGRADE-0.1.7-LESSONS.md](./docs/UPGRADE-0.1.7-LESSONS.md) — the `0.1.7-rc.2` migration retrospective, live-test matrix, and upgrade checklist.
- [CHANGELOG.md](./CHANGELOG.md) — release history.
- Upstream `@deepseek-ai/dsh-tools`: `src/error-codes.ts` defines the two identity strings; `src/pipeline.ts` builds the approval denial and applies `tools/post-execute` decisions. Line numbers shift between DSH releases; the identity strings are the contract.

## Verification

Building and testing against the `0.3.0-rc.2` devDependencies requires Node `^24.22.3 || >=26.13.1` (that train's `engines.node`). The published plugin has no Node floor of its own and runs on whatever Node the host runs.

```sh
pnpm install
pnpm run typecheck
pnpm run typecheck:client
pnpm run ci:drift
pnpm run test
pnpm run build
```

`pnpm run test` runs `ci:drift` first, then the 27 assertions in `tests/reject-policy-check.mts` across 8 cases: mode toggles, message resolution, template substitution, tool scoping, and the structured rejection identity (a matching `info` triggers, `info` is passed through, `APPROVAL_CANCELLED` / `APPROVAL_UNAVAILABLE` do not count, and results without `info` never trigger).
