# Changelog

## 0.8.1 (2026-12-20)

DSH `0.3.0-rc.4` alignment. Per the
[DSH 0.3.0-rc.4 plugin upgrade guide](../deepseek-harness-dsh-v0.3.0-rc.2/DSH-0.3.0-rc.4-插件升级指南.md)
§4.2: no upstream surface this plugin consumes changed between `0.3.0-rc.2`
and `0.3.0-rc.4`, so there are no source changes; the host rewrite/stop
behavior and the Web client surfaces are unchanged.

- **deps**: the 11 consumed `@deepseek-ai/dsh-*` devDependencies are re-pinned
  exact to `0.3.0-rc.4`; the base devDependencies move to the target host
  versions `@deepseek-ai/cordis` `4.2.1` / `@deepseek-ai/schemastery`
  `3.20.1`. `pnpm-lock.yaml` was regenerated in place with
  `--no-frozen-lockfile --config.minimumReleaseAge=0`; no `0.3.0-rc.2`
  resolution remains.
- **peers**: unchanged at `^0.2.2-rc.3 || ^0.3.0-rc.2`. The `^0.2.2-rc.3`
  floor is still the detection floor, and `^0.3.0-rc.2` covers `0.3.0-rc.4`
  through `0.3.1` without admitting `0.4.0-rc.1`; `engines.dsh` stays absent,
  so the manifest remains peer-based.
- **host / client**: unchanged. Detection stays info-only on the persisted
  `ApprovalError` / `APPROVAL_REJECTED` identity; `ci:drift` still finds both
  strings in the rc.4 `@deepseek-ai/dsh-tools/src/error-codes.ts`.
- **compat**: the boot gate accepts the manifest on `0.3.0-rc.4` and still
  accepts `0.2.2-rc.3` (wide floor); the exact-previous controls are rejected.
- **CUA**: no default config change. Whether native CUA tool rejections carry
  the same `ApprovalError` / `APPROVAL_REJECTED` identity is not measured on
  Linux and remains to be confirmed on macOS/Windows.

Verified on `0.3.0-rc.4` devDeps (Node 26.15.0, pnpm 12.30.1):
`pnpm install`; host `typecheck`; client `typecheck:client`; `ci:drift`
(both identities found in the installed `dsh-tools/src/error-codes.ts`);
`test` (27/27 across 8 cases); `build` (host + client). Compatibility gate
with the target's own `app-boot@0.3.0-rc.4`: manifest PASS on `0.3.0-rc.4`
and PASS on `0.3.0-rc.2` (wide floor), controls REJECT (exact previous
`engines.dsh`, exact previous peer, exact target `engines.dsh` at the
previous runtime). Bundle patch `cordis.patch.yml` parses.

`lib/` is intentionally **not** in the alignment commit: per `AGENTS.md`, the
worktree build's `lib/client.js` differs only by the absolute-path-derived
CSS-module hash, so the worktree `lib/` is restored; the final `lib/` is
rebuilt from the main checkout after merge (no source change).

Still to verify live once the host moves to `0.3.0-rc.4`: cold start without
a boot-gate warning (and rejection on an old host); the Plugins-page Configure
card and composer chip; a volatile `mode` write from both surfaces; a real
approval rejection with `error.info` rewriting and stopping the turn; and the
CUA rejection path on macOS/Windows.

## 0.8.0 (2026-12-15)

DSH `0.3.0-rc.2` alignment. Per the
[DSH 0.3.0-rc.2 plugin upgrade guide](../deepseek-harness/DSH-0.3.0-rc.2-插件升级指南.md)
§4.4: no upstream surface this plugin consumes was removed or renamed; the host
half's detection and rewrite behavior is unchanged. The Web client half moves to
React 19 and the dynamic client-package subpaths, which is why this is a minor
bump from 0.7.0 (the `0.3.0` Web client contracts are React 19 plus the
`/client` subpaths; a `0.2.2` Web host must stay on 0.7.0 for the card and
chip).

- **deps**: the 11 consumed `@deepseek-ai/dsh-*` devDependencies (the full set
  already present on 0.7.0, including
  `@deepseek-ai/dsh-client-ui-conversation`) are re-pinned exact to
  `0.3.0-rc.2`; the base libraries move to the target host versions
  `@deepseek-ai/cordis` `4.2.0` / `@deepseek-ai/schemastery` `3.20.0`.
  `pnpm-lock.yaml` was regenerated in place with `--no-frozen-lockfile
  --config.minimumReleaseAge=0`; no `0.2.2-rc.3` / `0.2.1-rc.*` resolution
  remains.
- **peers**: every dsh peer range becomes
  `^0.2.2-rc.3 || ^0.3.0-rc.2`. The `^0.2.2-rc.3` floor remains the detection
  floor; `^0.3.0-rc.2` covers `0.3.0-rc.2` through `0.3.1`, and does not admit
  `0.3.0-rc.0/rc.1` or `0.4.0-rc.1`.
- **client (React 19)**: `react` / `react-dom` peers and devDeps are `^19.3.1`;
  `@types/react` / `@types/react-dom` are `~19.3`. `RejectPolicyCard.tsx` and
  `RejectPolicyDock.tsx` value-import from
  `@deepseek-ai/dsh-client-ui-primitives/client`; type imports and the
  `declare module` seat use `@deepseek-ai/dsh-client-ui-slots/client`. No
  React 19-removed API, `JSX.Element`, or no-argument `useRef` remains.
- **build**: `tsdown.config.ts` EXTERNAL lists the exact
  `@deepseek-ai/dsh-client-ui-primitives/client` specifier (the bare package no
  longer matches) and keeps the baseline React specifiers external. The built
  `lib/client.js` requires only `react`, `react/jsx-runtime`, and
  `@deepseek-ai/dsh-client-ui-primitives/client`.
- **host**: unchanged. Detection stays info-only on the persisted
  `ApprovalError` / `APPROVAL_REJECTED` identity; the literal fallback remains
  removed. Only the upstream line reference in the comment moved to
  `pipeline.ts:596` on `0.3.0-rc.2` (`:468` on `0.2.2-rc.3`).
- **compat**: the boot gate accepts `0.3.0-rc.2` with the new peers and still
  accepts `0.2.2-rc.3` (wide floor) while rejecting `0.2.2-rc.1`; `engines.dsh`
  is still absent, so the manifest stays peer-based. The Web card/chip need
  React 19 and the `0.3.0` `/client` dynamic rows; keep 0.7.0 when those
  surfaces must run on a 0.2.2 host.

Upstream contract check against the `0.3.0-rc.2` source tree:

- `packages/core/tools/src/error-codes.ts:9-12` — `ApprovalError` /
  `APPROVAL_REJECTED` values unchanged.
- `packages/core/tools/src/pipeline.ts:596` — the denial text is still
  `the user rejected tool "<name>"`; `pipeline.ts:628-633` rebuilds a blocked
  result as `{ message, ...decision.info }`, so `info` pass-through is still
  required.
- `packages/core/tools/src/events.ts:41` — `tools/post-execute` signature
  unchanged; `packages/core/agent/src/runtime-types.ts:139-148,351` —
  `agent/pre-step` still accepts `{ kind: 'reject' }`.
- `packages/settings/settings/src/index.ts:266` — `configure(presentation,
  owner)` unchanged.
- client contracts: `ui-plugin-manager/src/client/slot-contract.ts:182` still
  declares `plugins.row.config`; `:205-207` `ConfigPageForm`;
  `ui-settings/src/client/config-form-types.ts:8` `ConfigFormSnapshot`;
  `config-form.ts:308` `whileServed`; `ui-conversation/src/client/contract/slots.ts:324`
  still declares `conversation.input.left`.
- `packages/experimental/liveshare/src/endpoint-classification.ts:132,170` —
  `settings/describe` and `pluginManager/listBundles` remain `owner-only`.
- client package manifests still export `./client` (`ui-primitives`,
  `ui-slots`, `ui-conversation`); the browser module table aliases `/client` to
  the bare row. Root `engines.node` is `^24.22.3 || >=26.13.1`.
- Appendix B contract greps over `src` (removed tool APIs, React 19 removed
  APIs / `JSX.Element`, old client root imports, removed subagent selection
  projection) — 0 hits; the only client UI imports are the `/client` subpaths.

Verified on `0.3.0-rc.2` devDeps (Node 26.15.0, pnpm 11.28.5):
`pnpm install`; `ci:drift` (both identities found in the installed
`dsh-tools/src/error-codes.ts`); host `typecheck`; client `typecheck:client`;
`test` (27/27 across 8 cases); `build` (host + client). The worktree build's
`lib/client.js` externals were checked (only `react`, `react/jsx-runtime`,
`@deepseek-ai/dsh-client-ui-primitives/client`). Compatibility gate with the
target's own `app-boot`: manifest PASS on `0.3.0-rc.2`, PASS on `0.2.2-rc.3`
(wide floor), controls REJECT (exact previous `engines.dsh`, exact previous
peer, exact target `engines.dsh` at the previous runtime).

`lib/` is intentionally **not** in the alignment commit: per `AGENTS.md`, the
final `lib/` is rebuilt from the main checkout (the CSS-module hash embeds the
absolute source path) and committed separately before the tag. The worktree
`lib/` was only used for verification and was restored.

Still to verify live once the host moves to `0.3.0-rc.2`: cold start without a
boot-gate warning (and rejection on an old host); the Plugins-page Configure
card and composer chip under React 19, including `/client` module-table
resolution and `conversation.input.left` registration; a volatile `mode` write
from both surfaces; and a real approval rejection with `error.info` rewriting
and stopping the turn.

## 0.7.0 (2026-11-22)

The composer mode switch moves out of the dock strip into the composer's
tool row, where the other mode chips live.

- **feat(client)**: the persistent `mode` switch re-registers from
  `conversation.input.dock` (order 15 strip above the composer) to
  `conversation.input.left` (order 20, trailing the third-party approval-mode
  chip at order 10 in the same row as the permission/plan seats). Toggle
  semantics are unchanged: the same shared `configForms` form the Plugins-page
  card edits, one-click in-place toggling, unset-on-base, optimistic pending,
  `role="alert"` retryable failure, and the always-reachable read-only
  tooltip.
- **feat(client)**: the switch renders as a 28px chip in the official
  tool-row family (the `PermissionSelect` `.trigger` spec: transparent until
  hover, radius-sm, box-shadow focus ring, narrow-composer `@container`
  collapses the label keeping the shield glyph). Chip copy is label + value
  (zh 即停/继续, en Stop/Continue).
- UX history: the dock strip originally spanned the whole composer row
  (`3762a3f` first shrank it to a content-sized capsule on the family's
  centered alignment line); on wide windows the standalone placement still
  read as a floating island, so the switch now lives in the tool row
  (`b2def66`). Both rejected placements are recorded in `DESIGN.md` §7.
- docs: README three-edit-paths, `AGENTS.md` architecture + pitfall wording,
  `DESIGN.md` §7 rewritten for the tool-row chip.

## 0.6.0 (2026-11-21)

Detection is now info-only: the literal-text fallback is removed, and the
peer floor is narrowed to the detection floor — hosts whose approval denial
carries no `error.info` are rejected at install time.

- **breaking(peers)**: the 10 `@deepseek-ai/dsh-*` peer ranges narrow from
  `^0.2.1-rc.1 || ^0.2.2-rc.1` to `^0.2.2-rc.3`, making the install-time floor
  equal the detection floor: the boot compatibility gate now rejects
  installation/activation on `0.2.1-rc.*` / `0.2.2-rc.1`–`rc.2` hosts instead
  of accepting a plugin that could never trigger there. `devDependencies`
  stay pinned at `0.2.2-rc.3`; `pnpm-lock.yaml` is unchanged (root peers do
  not enter the lockfile).
- **breaking(host)**: `isRejectionResult` matches only the persisted
  structured identity `error.info = { name: 'ApprovalError', code:
  'APPROVAL_REJECTED' }`. Hosts whose approval denial carries no `error.info`
  (`0.2.1-rc.*` / `0.2.2-rc.1`–`rc.2`) are **not supported** — the narrowed
  peers reject the install outright. The removed
  literal `OFFICIAL_REJECTION_TEMPLATE` match was the only signal those hosts
  could produce — but it guarded a non-contract (the human-readable message)
  and was stricter than what `ci:drift` actually asserts (the message prefix):
  an upstream rewording that only appended to the message would leave the
  guard green while the fallback died silently. Dropping the non-contract
  signal is cleaner than patching it.
- chore(guard): `pnpm ci:drift` now asserts the two identity strings the
  plugin duplicates — `ApprovalError` (name) and `APPROVAL_REJECTED` (code) —
  instead of the message prefix + code; candidates gain `src/error-codes.ts`
  (where 0.2.2-rc.3 defines the values). The message-text assertion is gone:
  the text is no longer a runtime signal.
- chore(host): the one-shot startup warning now states info-only detection and
  the unsupported old-host floor.
- test: fixture rejection results carry the structured identity by default
  (0.2.2-rc.3+ shape); `info: null` simulates an old host. New case 8e: an
  info-less result with the exact official message no longer triggers
  (behavior change vs 0.5.x). 27 assertions across 8 cases.
- docs: `DESIGN.md` §4, README detection/installation paragraphs, `AGENTS.md`
  updated to info-only; the prefix-match alternative is recorded as rejected
  in DESIGN §10.

## 0.5.3 (2026-11-14)

DSH `0.2.2-rc.3` alignment. Per the
[DSH 0.2.2-rc.3 plugin upgrade guide](../deepseek-harness/DSH-0.2.2-rc.3-插件升级指南.md)
§4.4: no upstream surface this plugin consumes was removed or renamed, but the
guide's recommended structured rejection identity is adopted — detection no
longer rests on one upstream sentence alone.

- feat(host): rejection detection is now **structurally first**. `0.2.2-rc.3`
  writes `error.info = { name: 'ApprovalError', code: 'APPROVAL_REJECTED' }` on
  the denied tool result (`packages/core/tools/src/error-codes.ts:9-12`,
  `pipeline.ts:468`), so `isRejectionResult` checks that identity before falling
  back to the literal `OFFICIAL_REJECTION_TEMPLATE` match. A future upstream
  rewording no longer silently disables the plugin on rc.3+ hosts; the literal
  stays as the fallback for hosts whose approval denial carries no `error.info`
  (`0.2.1-rc.*` / `0.2.2-rc.1` — other failure paths already carried `info`
  there, only the approval denial did not). Only `APPROVAL_REJECTED` counts:
  `APPROVAL_CANCELLED` (the user cancelled the approval dialog) and
  `APPROVAL_UNAVAILABLE` (no approval channel) are neither rewritten nor made to
  stop the turn.
- feat(host): the `{ kind: 'block' }` decision now passes the upstream
  `error.info` through (`PostToolDecision.block.info` is new on rc.3). Without
  it a rewritten denial lost the structured "this was an approval rejection"
  identity, because the registry rebuilds the failed result from the block
  feedback (`pipeline.ts:501-505`). Older hosts ignore the extra field.
- chore(deps): the 10 `@deepseek-ai/dsh-*` devDependencies are pinned exactly to
  `0.2.2-rc.3` (was `0.2.2-rc.1`); `pnpm-lock.yaml` regenerated — all 29 dsh
  package snapshots now resolve to `0.2.2-rc.3` (162 lockfile lines reference
  it), with zero `0.2.2-rc.1` left. `@deepseek-ai/cordis` `4.1.0` /
  `@deepseek-ai/schemastery` `3.19.0` unchanged (same on both sides of the
  corridor).
- chore(deps): the dsh peer ranges are **unchanged** at
  `^0.2.1-rc.1 || ^0.2.2-rc.1`. One artifact now serves `0.2.1-rc.*`,
  `0.2.2-rc.1` … `rc.3`: the second alternative admits `0.2.2-rc.3` under
  node-semver's default prerelease rules (same major/minor/patch tuple) and under
  the boot gate's `includePrerelease` check; the floor still rejects
  `0.2.0-rc.*`.
- chore(repo): `lib/` rebuilt against the `0.2.2-rc.3` type surface (host +
  client bundles and `lib/types/`). This release also carries the two commits
  that landed after the `v0.5.2` tag (`295514b` docs, `5c0c539` fix(ci)).
- fix(build): the inlined CSS-module class map is now emitted in sorted key
  order (`tsdown.config.ts`). lightningcss returns the class exports in an
  unstable order, so identical sources used to produce a different
  `lib/client.js` on every rebuild (the hash values themselves were stable).
  Two consecutive `pnpm run build` runs now emit byte-identical
  `lib/client.js` / `lib/index.js` / `lib/types/index.js`.
- test(ci): `pnpm run ci:drift` now asserts **two** contracts — the rejection
  text prefix and the `APPROVAL_REJECTED` code — so the structured identity the
  plugin duplicates locally is guarded as well.
- **wording**: the shipped `cordis.patch.yml` messages are deliberately
  unchanged — rewording the denial feedback is a separate product decision, not
  part of this alignment.

Upstream contract check against the `0.2.2-rc.3` source tree:

- `packages/core/tools/src/pipeline.ts:468` — the denial text is still
  `the user rejected tool "${exec.name}"`, now paired with
  `info={ name: 'ApprovalError', code: 'APPROVAL_REJECTED' }`.
  `pipeline.ts:501-505` rebuilds a blocked result as `{ message,
  ...decision.info }`, which is why the pass-through above keeps the identity.
- `packages/core/tools/src/contracts.ts:271-276,283,377,389,417` — new
  `ToolErrorInfo { name, code, reason? }` plus optional `info` on
  `ToolFailure`, `PreToolDecision.deny` and `PostToolDecision.block`. `reason`
  is durable-only: its comment says model-facing content does not include it, so
  this plugin must keep rewriting `message` — the structured channel does not
  reach the model.
- `packages/interaction/user-approval/src/index.ts:152-160` — the upstream
  `user-approval` Config still exposes only `policy: 'ask' | 'never'`; there is
  no upstream message override or stop-on-reject option, so both behaviors of
  this plugin remain unimplemented upstream.
- `packages/core/agent/src/runtime-types.ts:140` — `agent/pre-step` still
  accepts `{ kind: 'reject' }`.
- `packages/settings/settings/src/index.ts:266` — `ctx.settings.configure({
  auto }, owner)` is unchanged.
- Client contracts: `plugins.row.config` / `ConfigPageForm` /
  `ConfigFormSnapshot` / `ConfigForms.whileServed` / `ctx.slots.inject` and
  `register` are unchanged. The rc.3 client additions (`SlotKind 'hoc'`,
  `openSettings(sectionId?)`, `ProcessActivity.context`, the css-anchored `Menu`
  primitives) are additive and not consumed here — the card still passes only
  the inline `anchor` prop, which the new `Menu` keeps.
- Guide §2 Step 4 contract scan (all 8 pattern groups over `src` and `docs`):
  0 hits.
- Packaging note: `@deepseek-ai/dsh-tools@0.2.2-rc.3`'s `package.json#files`
  now includes `src`, so the drift guard's first candidate (`src/pipeline.ts`)
  fires for a normal install; through rc.1 the tarball shipped only `lib/` and
  `locale/`. The layout-independent fallback is unchanged.

Verified on `0.2.2-rc.3` devDeps (Node 24.18.0, pnpm 11.28.5): `ci:drift`
(both assertions: the literal and `APPROVAL_REJECTED`, found in the installed
`dsh-tools/src/pipeline.ts`), host `typecheck`, client `typecheck`, `test`
(25/25 — case 8 covers the info hit with drifted text, the info pass-through,
`APPROVAL_CANCELLED` / `APPROVAL_UNAVAILABLE` not counting, and a
no-false-positive check for a drifted message without `info`; the positive
literal fallback is covered by cases 1–7), `build`. Boot-gate real computation
with the `0.2.2-rc.3` tree's own `app-boot`
(`packages/boot/app-boot/lib/index.js`): PASS on `0.2.2-rc.3`, `0.2.2-rc.1` and
`0.2.1-rc.5`; REJECT on `0.2.0-rc.5`; the control group (one peer pinned to
exact `0.2.2-rc.1`) is REJECT — the check is not vacuous.

Still to verify live once the host moves to `0.2.2-rc.3`: a cold start without
`dsh: disabling profile plugin row`, the Plugins-page Configure card, a volatile
save, and one real rejection whose persisted result carries
`error.info.code === 'APPROVAL_REJECTED'`.

## 0.5.2 (2026-11-05)

DSH `0.2.2-rc.1` alignment. Per the
[DSH 0.2.2-rc.1 plugin upgrade guide](../deepseek-harness/DSH-0.2.2-rc.1-插件升级指南.md)
§4.4: no `src/**` runtime change was required — every upstream surface this
plugin consumes stayed source-compatible (one client component gained optional
props and new internals; nothing this plugin calls was removed or renamed) — but
the dependency declaration, the drift guard, and the test's volatile-write
simulation needed work.

- chore(deps): the 10 `@deepseek-ai/dsh-*` packages this plugin consumes are now
  explicit `devDependencies` pinned exactly to `0.2.2-rc.1`. The repo had none:
  `typecheck`/`build` leaned on pnpm's auto-installed peers, which resolved the
  previous train. Base libraries pinned the same way:
  `@deepseek-ai/cordis` `4.1.0`, `@deepseek-ai/schemastery` `3.19.0`.
- chore(deps): peer ranges widened two-sidedly. `@deepseek-ai/dsh-*` peers
  `^0.2.1-rc.1` → `^0.2.1-rc.1 || ^0.2.2-rc.1`; `@deepseek-ai/cordis` `~4.0.5`
  → `^4.0.5`; `@deepseek-ai/schemastery` `~3.18.5` → `^3.18.5` (`~3.18.5` never
  admits 3.19.0, the 0.2.2-rc.1 minor). The OR form matters off-gate too:
  node-semver's default prerelease rules do not let `0.2.2-rc.1` satisfy
  `^0.2.1-rc.1`, so a pnpm profile install would report an unmet peer without
  it; the boot gate's `includePrerelease` check accepts either form.
- fix(ci): `scripts/check-official-template.ts` follows the 0.2.2-rc.1 package
  layout. `dsh-tools` moved the rejection literal out of `src/index.ts` into the
  execution pipeline (`src/pipeline.ts:460`; in the published tarball
  `lib/index.js` → `lib/pipeline.js`, reachable as the
  `@deepseek-ai/dsh-tools/pipeline` sub-entry). The published package has never
  shipped `src/` in the 0.2.x line — `package.json#files` lists only `lib/` and
  `locale/`, even though `exports` maps `./src/*` — so the old `src/index.ts` +
  `lib/index.js` candidate pair would have false-failed. The guard now checks
  both layouts, then falls back to scanning every top-level `lib/*.js` chunk.
- test: the volatile-write simulation now reads the schema-resolved Config from
  `fiber.effectiveConfig`. cordis `4.1.0` keeps the raw input in `fiber.config`
  and moved the resolved object aside — the same split the Loader's
  `_commitVolatile` follows (`vendor/loader/src/config/entry.ts`). On 4.1.0
  `fiber.config` is the raw patch input, so `fiber.config.mode` is `undefined`
  when the fixture patch omits `mode`; the old fixture's volatile write then
  threw before any assertion ran. Still 18/18 across the 7 cases.
- chore(repo): `lib/` rebuilt against the `0.2.2-rc.1` type surface (host +
  client bundles and `lib/types/`).
- **compat**: the floor is unchanged (still rejected on `0.2.0-rc.*` and older).
  One artifact now serves `0.2.1-rc.*` and `0.2.2-rc.1`: the boot gate accepts
  this manifest on `0.2.1-rc.1` / `rc.2` / `rc.5` / `0.2.2-rc.1`, so rolling the
  host back does not need a plugin re-release.
- **note (host behavior, no plugin change)**: on `0.2.2-rc.1` the whole Plugins
  page is wrapped in `remoteAccess.whenAccess('pluginManager/listBundles')`
  (`ui-plugin-manager/src/client/index.ts`), and that endpoint is classified
  `owner-only`
  (`packages/experimental/liveshare/src/endpoint-classification.ts:144`), so
  only an owner session mounts the `plugins.row.config` page; any non-owner
  Peer — restricted or unrestricted — does not.

Upstream contract check against the `0.2.2-rc.1` source tree:

- `packages/core/tools/src/pipeline.ts:460` — the approval denial still writes
  `the user rejected tool "${exec.name}"`, and `pipeline.ts:213-222` copies
  `decision.reason` into `error.message` — exactly the value the plugin matches.
  The literal's line moved from `src/index.ts:1755` on `0.2.0-rc.*` to `1763` on
  `0.2.1-rc.*`, then into `pipeline.ts` on `0.2.2-rc.1`.
- `packages/core/tools/src/contracts.ts:367-370` — `PostToolDecision` still
  carries `{ kind: 'block'; feedback }`; `events.ts:41` keeps the
  `tools/post-execute` waterfall shape `(exec, result, next)`.
- `packages/core/agent/src/runtime-types.ts:139-140` — `agent/pre-step` still
  accepts `{ kind: 'reject' }`.
- `packages/settings/settings/src/index.ts:266` —
  `ctx.settings.configure({ auto }, owner)` is unchanged.
- Client contracts: `plugins.row.config`
  (`ui-plugin-manager/src/client/slot-contract.ts:150`), `ConfigPageForm`
  (`:172-177`), `ConfigFormSnapshot`, `ConfigForms.whileServed`,
  `ctx.slots.inject/register` and `LocaleNamespaceMap` are unchanged. `Menu`
  and `IconChevronDownOutlineRegular` are source-compatible but not unchanged:
  `Menu` gained optional `contextual` / `exiting` / `returnFocus` props, its
  `submenu` type widened from `MenuItem[]` to `MenuEntry[]`, and positioning /
  refocus internals were rewritten; the chevron is now produced by the
  `productIcon(...)` glyph factory instead of hand-written SVG. This plugin
  passes only props that survived (`open`, `anchor`, `items`, `selectedId`,
  `onSelect`, `onClose`, `align`, `side`) and renders the chevron with no
  props.
- Guide §3 checklist: 0 hits in this plugin — no `tools` row composition (so no
  executor / `mode` / `maxParallelSubCalls` surface), no `list-agents`
  sub-entry patch, no `modelSelectionSettings`, no `assembly.tools` read, no
  renamed menu / chat / composer client symbol, and no import of a removed
  package (`dsh-invariants`, `ui-deepseek-model-label-1017`) or of the moved
  bundle lists.

Verified on `0.2.2-rc.1` devDeps (Node 24.18.0, pnpm 11.28.5): `ci:drift`
(literal found in the published `lib/pipeline.js`), host `typecheck`, client
`typecheck`, `test` (18/18), `build`. Boot-gate real computation with the local
host's `evaluatePluginCompatibility`: PASS on `0.2.2-rc.1` and on `0.2.1-rc.5`,
while the control group (peer pinned to exact `0.2.1-rc.5`) is REJECT — the check
is not vacuous. This is the in-repo (L1) layer only: the local host is still
`0.2.1-rc.5`, so a `0.2.2-rc.1` cold start (boot stderr), the Plugins-page
Configure card, a volatile save, and one real rejection are still to be
verified live.

Corrections after the `v0.5.2` tag (no runtime or `lib/` change): an earlier
copy of this section said `dsh-tools` "no longer publishes `src/`" and that
`Menu` / `IconChevronDownOutlineRegular` were "unchanged"; both claims were
inaccurate and are corrected above, and the upstream line numbers are now stated
per train. `scripts/check-official-template.ts` also now derives the package
root from `@deepseek-ai/dsh-tools/package.json` instead of assuming the entry
lives under `lib/` (dev tooling only). The tag is immutable, so `main` carries
the corrected text.

## 0.5.1 (2026-11-02)

Packaging fix for GitHub-source installs; no `src/**` change, behavior is
identical to 0.5.0.

- fix(repo): commit the built `lib/` output (remove it from `.gitignore`).
  GitHub-source installs
  (`dsh plugin --profile <name> add "github:<owner>/dsh-reject-policy#main"`)
  get no build step, so the previously ignored `lib/index.js` was missing and
  the host failed to activate the plugin with
  `ERR_MODULE_NOT_FOUND: .../dsh-reject-policy/lib/index.js`. Rebuild
  (`pnpm run build`) before every tag from now on.

## 0.5.0 (2026-10-19)

DSH `0.2.1-rc.1`+ alignment (target train `0.2.1-rc.2`). Per the
[DSH 0.2.1-rc.2 plugin upgrade guide](../deepseek-harness/DSH-0.2.1-rc.2-插件升级指南.md):
this train's boot compatibility gate rejects every `0.2.0-rc.*` peer range, so
the peer floor moves and **no `src/**` change was required** — every upstream
surface this plugin consumes is unchanged (see below).

- chore(deps): every `@deepseek-ai/dsh-*` peer range `^0.2.0-rc.1` →
  `^0.2.1-rc.1` (10 entries). `^0.2.1-rc.1` admits `0.2.1-rc.1/rc.2` under
  node-semver's prerelease rules *and* the boot gate's `includePrerelease`
  check, so later rc builds of this train need no further bump.
- chore(deps): raise the base libraries to the 0.2.1 train's floors:
  `@deepseek-ai/cordis` `^4.0.4` → `~4.0.5`, `@deepseek-ai/schemastery`
  `^3.18.4` → `~3.18.5` (the published `dsh-*` packages peer on those exact
  minors; `~` keeps one copy in the dev tree).
- chore(deps): `pnpm-lock.yaml` regenerated from scratch; it resolves
  `@deepseek-ai/dsh-*` at `0.2.1-rc.2`, cordis `4.0.5`, schemastery
  `3.18.5`, with no `0.2.0-rc.*` entries and no
  `@deepseek-ai/dsh-invariants`.
- chore(repo): upgrade work moved onto a nested git worktree
  (`.worktrees/`, git-ignored) so the main checkout stays untouched until
  merge.
- **compat**: the raised floor is one-directional — this version is now
  rejected on an `0.2.0-rc.*` (or older) host (`disabling profile plugin row`
  / `incompatible-version` at install). Ship it in the same batch as the host
  upgrade.

Upstream contract check against the `0.2.1-rc.2` source tree (no
plugin-facing change on any consumed surface):

- `packages/core/tools/src/index.ts` — `serviceAsk` still denies with
  `the user rejected tool "<name>"` (text unchanged; line drifted
  `1755` → `1763`); the `tools/post-execute` waterfall and its
  `PostToolDecision` (`accept` / `block`) are unchanged.
- `packages/core/agent/src/runtime-types.ts` — `agent/pre-step` and
  `PreStepDecision` (still includes `{ kind: 'reject' }`) are unchanged.
- `packages/settings/settings/src/index.ts` — `ctx.settings.configure({
  auto }, owner)` is unchanged.
- Client contracts: `plugins.row.config` + `PluginConfigViewProps` /
  `ConfigPageForm { state, mutate }`, `ConfigFormSnapshot`,
  `ConfigForms.whileServed`, `ctx.slots.inject/register`,
  `LocaleNamespaceMap`, `Menu` / `IconChevronDownOutlineRegular` are all
  unchanged.
- Guide §3 checklist: no hit in this plugin (no `./invariant`, no
  `mode: both`, no removed client symbols, no web-provider / model-label
  slot usage, no removed composition keys).

Verified on `0.2.1-rc.2` devDeps: `ci:drift` (prefix found in the published
`dsh-tools` bundle), host `typecheck`, client `typecheck`, `test` (18/18),
`build`, and client bundle purity (externals are only `react`,
`react/jsx-runtime`, `@deepseek-ai/dsh-client-ui-primitives` — no
schemastery/cordis leak). This is the in-repo (L1) layer only; a real
`0.2.1-rc.2` host cold-start (boot-gate stderr), the Plugins-page Configure
card, volatile save, and a real rejection are still to be verified live.

## 0.4.0 (2026-10-02)

DSH `0.2.0-rc.1`+ alignment (target train `0.2.0-rc.2`). Per the
[DSH 0.2.0 upgrade plan](../deepseek-harness/DSH-0.2.0-UPGRADE-PLAN.md) §2.2:
this train's boot compatibility gate rejects every `0.1.7-*` peer range, so
the peer floor moves and nothing else. **No `src/**` change was required** —
the two upstream surfaces this plugin consumes are byte-identical between
`0.1.7-rc.2` and `0.2.0-rc.2` (see below).

- chore(deps): every `@deepseek-ai/dsh-*` peer range `^0.1.7-rc.1` →
  `^0.2.0-rc.1` (10 entries). `^0.2.0-rc.1` admits `0.2.0-rc.1/rc.2/0.3/0.4…`
  and rejects `0.3.0`, so later rc builds of this train need no further bump.
  `@deepseek-ai/cordis` (`^4.0.4`) and `@deepseek-ai/schemastery` (`^3.18.4`)
  are untouched — the gate skips non-`dsh-*` names and both libraries are
  unchanged across the corridor.
- chore(deps): `pnpm-lock.yaml` regenerated from scratch; all 10
  `@deepseek-ai/dsh-*` resolutions moved `0.1.7-rc.2` → `0.2.0-rc.2`.
- **compat**: the raised floor is one-directional — this version is now
  rejected on an `0.1.7-rc.*` host (`disabling profile plugin row` /
  `incompatible-version` at install). Ship it in the same batch as the host
  upgrade.

Upstream contract check for this plugin (both trees verified byte-identical):

- `packages/core/tools/src/**` — `OFFICIAL_REJECTION_TEMPLATE` still
  `the user rejected tool "<name>"` at the same line (`index.ts:1755`); the
  `tools/post-execute` and `agent/pre-step` waterfalls are unchanged.
- `packages/client/ui-plugin-manager/src/client/{slot-contract,config-ledger}.ts`
  — the `plugins.row.config` slot, `PluginConfigViewProps` and
  `ConfigPageForm` are unchanged; the corridor's two reverted
  `rowSwitches`/`bundle-switch` features never existed in `0.1.7-rc.2`.
- `packages/client/ui-settings/src/**` — zero diff, so `ctx.configForms` and
  the `whileServed` gating are unchanged.

Verified on `0.2.0-rc.2` devDeps: `ci:drift` (prefix found in the published
`dsh-tools` bundle), host `typecheck`, client `typecheck`, `test` (18/18),
and `build` all pass; client bundle purity holds (externals are only
`react`, `react/jsx-runtime`, `@deepseek-ai/dsh-client-ui-primitives` — no
schemastery/cordis leak). This is the in-repo (L1) layer only; a real
`0.2.0-rc.2` host cold-start (boot-gate stderr), Plugins-page Configure card,
volatile save, and the plan's `[unverified]` `config-editor` inheritance
change still need live verification.

## 0.3.0 (2026-09-XX)

DSH `0.1.7-rc.1`+ alignment (target train `0.1.7-rc.2`). Per the
[DSH 0.1.7 upgrade plan](../deepseek-harness/DSH-0.1.7-UPGRADE-PLAN.md):
the settings transport was replaced by volatile Config fields, the client
card moved from the retired Settings Plugins section onto the Plugins page,
and the peer floor was raised to the rc.2 train.

- **breaking(host)**: drop `settings.installSection` / the settings-section
  transport. `mode` and `stopOnRejectTools` are now **volatile Config fields**
  (schema `.volatile()`); runtime edits write `<profile>/cordis.patch.yml`
  and land in the running plugin without a remount. `apply` now receives the
  resolved `RuntimeConfig` shape (`Volatile<T>` wrappers); the public
  `Config` type keeps the patch-facing shape from 0.2.2.
- **breaking(client)**: `ctx.settingsScope` → `ctx.configForms`
  (`set/unset/mutate` return `Promise<boolean>`); the card leaves the retired
  `settings.plugin.item` seat and registers into the Plugins page's
  `plugins.row.config` slot (key `dsh-reject-policy#reject-policy`), giving
  the bundle's row a **Configure** page.
- feat: `ctx.settings.configure({ auto: false })` registered for the plugin,
  mirroring the official custom-page plugins (ui-theme / ui-chat).
- chore(deps): every `@deepseek-ai/dsh-*` peer range `^0.1.5-rc.1` →
  `^0.1.7-rc.1`; drop the retired `@deepseek-ai/dsh-client-ui-settings-plugins`
  peer; add `@deepseek-ai/dsh-client-ui-plugin-manager`; raise
  `@deepseek-ai/cordis` to `^4.0.4` and `@deepseek-ai/schemastery` to
  `^3.18.4` (the rc.2 train's transitive peers require them — earlier
  versions lack the `.volatile()` API).
- style(client): `IconChevronDownOutline14` → `IconChevronDownOutlineRegular`
  (J1-26 icon rename); the disclosure card chrome is removed — the Plugins
  page owns title/crumb/description now.
- test: `tests/reject-policy-check.mts` drives runtime mode switches by
  writing the volatile references directly (`Symbol.for('cosmokit.volatile.write')`),
  the same in-place update the Loader's `_commitVolatile` performs; still
  18/18 across the 7 cases.

Verified on `0.1.7-rc.2`: `ci:drift` (upstream message unchanged at
`packages/core/tools/src/index.ts:1755`), host `typecheck`, client
`typecheck`, `test` (18/18), `build` all pass; client bundle purity holds
(no `@deepseek-ai/schemastery` leak). Consumer-side live verification on
the `dev_web` profile also passed: rejection rewrite, Plugins-page
Configure card, volatile save into `cordis.patch.yml` (`mode: default`),
and an immediate `stop`→`default` behavior change with no remount — see
[docs/UPGRADE-0.1.7-LESSONS.md](./docs/UPGRADE-0.1.7-LESSONS.md).

## 0.2.2 (2026-09-11)

DSH `0.1.5-rc.1` alignment. Per the
[DSH 0.1.5 upgrade audit](../deepseek-harness/DSH-0.1.5-UPGRADE-AUDIT.md),
`@deepseek-ai/dsh-client-runtime` was removed in 0.1.5 (split into
`dsh-client-ui-settings` / `ui-renderer` / `ui-slots`), and prerelease
semver does not float `^0.1.0-rc.1` forward to later `0.1.x-rc.y` —
so the lockfile had been stuck at `0.1.0-rc.8` against an audit
target of `0.1.5-rc.1`.

- fix(client): `SettingsScope` now imported from
  `@deepseek-ai/dsh-client-ui-settings/client` (was
  `@deepseek-ai/dsh-client-runtime/client`, no longer published in
  0.1.5).
- chore(deps): bump every `@deepseek-ai/dsh-*` peer range from
  `^0.1.0-rc.1` to `^0.1.5-rc.1`; drop the dead
  `@deepseek-ai/dsh-client-runtime` peer.
- docs(AGENTS): correct the "peer range is the only anchor" bullet
  with the prerelease-semver rule; document the pnpm 11
  read-only-system-store install quirk (`--store-dir=.pnpm-store` +
  `CI=true`).

Verified on `0.1.5-rc.1`: `ci:drift`, host `typecheck`, client
`typecheck`, `test` (18/18), `build` all pass; client bundle purity
holds (no `@deepseek-ai/schemastery` leak).

## 0.2.1 (2026-09-06)

Patch release. Cleanup since `v0.2.0`.

- fix: move `@deepseek-ai/cordis` and `@deepseek-ai/schemastery` to `peerDependencies` so the host's copies are not shadowed.
- feat: one-time startup warning surfaces the upstream-drift detection coupling.
- refactor: test fixture imports `OFFICIAL_REJECTION_TEMPLATE` from the plugin instead of duplicating the literal.
- chore: wire `ci:drift` into `pnpm run test` and `pnpm run build`; drop the standalone GitHub Actions workflow.
- docs: add `AGENTS.md` for future agent sessions.

## 0.1.0 (2026-09-05)

Initial standalone release. Migrated from `deepseek-harness/plugin-reject-policy/`.

Features (unchanged from monorepo version):

- Custom denial messages via `messages[name]` or `defaultMessage` template.
- Optional turn stop after rejection (`mode: 'stop'`).
- Per-tool scoping via `stopOnRejectTools`.
- Runtime `mode` toggle via `ctx.settings`.
