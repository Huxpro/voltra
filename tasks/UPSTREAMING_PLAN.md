# Upstreaming Plan: voltra-lynx → callstackincubator/voltra

Status: proposal (2026-07-09)

This document lays out how to contribute the Lynx port back to upstream
Voltra. It is grounded in an audit of this fork's actual diff against its
fork point and of upstream's current state.

---

## 1. Where we are

### The fork

- Forked from upstream at exactly **v1.4.0** (`f0e5e85`); **96 commits ahead**,
  441 files changed, ~44k insertions.
- **The port is 100% additive.** No file under upstream's `packages/` or
  `example/` was modified (LYNX_PORT.md principle P1 held). Fork changes are
  confined to the new `voltra-lynx/` directory, the fork-branded `website/`,
  `presentation/` (hackathon deck), `tasks/`, `docs/superpowers/`, README,
  and two `.github` workflow tweaks.

### What the port actually consists of

| Piece | Size | Nature |
|---|---|---|
| `voltra-lynx/packages/lynx/src/bridge/` | 662 LoC | **Genuinely new.** Callback→Promise module adapter, GlobalEventEmitter adapter, platform detection. |
| `voltra-lynx/packages/lynx/src/{ios,android}-client/` | ~1,275 LoC | **Vendored** from upstream v1.4 `ios-client`/`android-client` business logic, plus new per-platform `VoltraModule.ts`/`events.ts` bridge files. |
| `host/ios/.../VoltraLynxModule.swift` | 230 LoC | **Genuinely new.** LynxModule protocol registration; bodies delegate to upstream native code. |
| `host/android/voltra/.../VoltraLynxModule.kt` | 558 LoC | **Genuinely new.** `@LynxMethod` registration; same delegation pattern. |
| Native rendering (Swift + Kotlin/Glance) in both hosts | ~32k LoC | **Byte-identical copies** of upstream `packages/voltra/{ios,android}` at v1.4.0 (verified by diff). |
| `voltra-lynx/packages/example-app/` | ~9.4k LoC | Lynx port of upstream's Testing Grounds example (VoltraPreview custom element, all screens). |
| `voltra-lynx/host/{ios,android}` | — | Reference host apps (XcodeGen + CocoaPods `Lynx` pod; Gradle modules). |
| `LYNX_PORT.md`, website Lynx pages | — | Architecture doc, Lynx CSS gotchas, host embedding guides. |

Net new logic: **~1,450 LoC** (bridge + native module registration) carrying
~32k LoC of reused native rendering to a new host runtime.

### Upstream today

- Current release: **v2.1.0 (2026-07-03)** — the fork targets **v1.4.0**.
- **v2.0.0 was a breaking rewrite of exactly the layer this port bridges**:
  Expo Modules dependency removed, refactor to Turbo Modules, package
  decomposition (now: `core`, `ios`, `android`, `server`, `ios-client`,
  `android-client`, `ios-server`, `android-server`, `cli`, `compiler`,
  `generator`, `metro`, `expo-plugin`). Native Swift now ships inside
  `packages/ios-client` with a `Voltra.podspec`; the old `packages/voltra`
  umbrella is gone.
- v2.1.0 added experimental Dynamic Widgets (native-side JS VM rendering) —
  the surface is still moving.
- `CONTRIBUTING.md`: **open an issue before starting any feature work**;
  conventional-commit PR titles; tests + lint + format + payload-size
  snapshots gate merges. No RFC process.
- **No existing Lynx/LynxJS issue, PR, or discussion upstream.** This is a
  greenfield conversation.

---

## 2. The two facts that shape the whole plan

1. **The v1.4 → v2.x gap is the critical path.** Upstream rewrote the bridge
   layer (Expo → Turbo Modules) after we forked. A PR based on v1.4-vendored
   client code is dead on arrival. Everything upstreamable must first be
   rebased onto v2.1 semantics: re-diff the vendored client logic against
   v2's `-client` packages, re-align the native module method surface, and
   re-verify payload snapshots.

2. **Upstream will not accept the port in its current shape.** Two forms of
   duplication were the right hackathon trade-off but are wrong for a
   monorepo contribution:
   - ~1,275 LoC of client business logic vendored verbatim (drifts every
     upstream release);
   - ~32k LoC of native rendering copy-pasted into host apps.

   The upstreamable form is the *inverse*: refactor upstream so its client
   logic and native core are host-agnostic and consumable, then the Lynx
   layer shrinks to the ~1,450 LoC that is genuinely new.

There is also a strategic consideration: Voltra is a Callstack (React
Native consultancy) incubator project, and Lynx is a competing runtime.
Maintainer appetite for in-tree Lynx support is unknown. The plan below is
sequenced so the first PR has standalone value to upstream even if they
decline Lynx in-tree, and so a satellite-repo fallback stays cheap.

---

## 3. Disposition map

| Fork asset | Upstream destination |
|---|---|
| `bridge/` adapter (662 LoC) | New `@use-voltra/lynx-client` package (in-tree) or satellite repo |
| Vendored `ios-client`/`android-client` logic | **Deleted** — replaced by consuming upstream's client core after the host-agnostic refactor (PR 1) |
| `VoltraLynxModule.swift` / `.kt` (788 LoC) | Ships with the Lynx package (podspec source / Gradle module) |
| Copied native rendering in hosts | **Deleted** — hosts consume upstream's published pod / AAR instead |
| Host apps (`host/ios`, `host/android`) | Example/template repo (satellite) or `examples/lynx-host-*`; maintainer call |
| `example-app` (9.4k LoC) | Same as hosts — too big for the main repo's blast radius; propose satellite |
| `LYNX_PORT.md` + website Lynx guides | Upstream `website/` docs section: "Using Voltra with Lynx" |
| Fork-branded website, deck, `tasks/` PRDs, `CLAUDE.md`, superpowers docs, Pages workflow | **Stay in the fork** — not upstreamable |

---

## 4. Phased plan

### Phase 0 — Open the conversation (required by upstream's CONTRIBUTING)

Open a single upstream issue: *"Proposal: Lynx (LynxJS) as a second host
runtime"*. Content:

- The core observation: Live Activities/Widgets render out-of-process from
  a JSON payload; the renderer doesn't care which JS runtime produced it.
  Working proof: fork link, demo site, before/after LoC table (95.6% reuse).
- What we're offering, in increasing order of commitment:
  1. a host-agnostic client-core refactor (valuable to upstream regardless —
     it hardens the bare-RN story v2.0 started and any future host);
  2. a thin `@use-voltra/lynx-client` package;
  3. docs + reference hosts (satellite repo if preferred).
- Explicit questions for maintainers: in-tree vs. satellite repo
  (e.g. `callstackincubator/voltra-lynx`); package naming; where the
  example/hosts should live; appetite for publishing the Android native
  core as a plain AAR.

Do **not** start PR work before maintainers respond — their in-tree vs.
satellite answer forks the plan (§6).

### Phase 1 — Rebase the port onto v2.1 (in the fork; prerequisite for everything)

1. Bump `@use-voltra/*` deps from `^1.4.0` to `^2.1.0` in
   `voltra-lynx/packages/*`.
2. Re-vendor: three-way diff of our vendored client files against upstream
   `-client` packages at v1.4.0 vs v2.1.0; port the deltas (v2.0's Turbo
   Module refactor will have moved/renamed the native-call seam).
3. Re-align `VoltraLynxModule.swift`/`.kt` with v2's native method surface
   and re-sync the copied rendering code to v2.1 (last time as a copy —
   Phase 2/PR 3 eliminates it).
4. Re-verify: typecheck, payload snapshot equivalence (Lynx-rendered JSON ==
   RN-rendered JSON for every example screen), manual Live Activity/Widget
   smoke test on both hosts.

Output: a `v2-rebase` branch in the fork that becomes the basis for all PRs.
This also de-risks the fork itself: staying on 1.4 while upstream ships 2.x
compounds the merge debt monthly.

**Measured difficulty (from diffing published npm tarballs, v1.4.0 vs
v2.1.1 — see appendix): days, not weeks.** The v2 migration changed the
*transport* (Expo → Turbo Modules), not the module API: the iOS native
method surface is essentially identical to what our bridge already types,
and v2's seam is cleaner than v1.4's — all business logic now reaches
native through a single Promise-based `getNativeVoltra()` accessor, which
is exactly the shape our adapter produces. Real churn in the files we
vendor is ~85 lines (iOS) and ~520 lines (Android, incl. ~8 new
ongoing-notification/widget methods to add to the Kotlin Lynx module). Our
native rendering copies carry zero local patches (verified byte-identical
to v1.4), so re-syncing to v2.1.1 is a wholesale re-copy regardless of
upstream churn. Out of scope for the rebase: v2.1's experimental Dynamic
Widgets (coupled to upstream's new `compiler`/`metro` packages — a
separate research project on Lynx).

### Phase 2 — The PR stack (each lands independently, ordered by dependency)

**PR 1 — `refactor(client): host-agnostic client core`.**
Extract the framework-agnostic business logic in `ios-client` /
`android-client` behind an injected native-binding interface
(`VoltraNativeBinding`: method table + event subscription). The default
binding is the existing Turbo Module — zero behavior change, proven by the
existing payload/size snapshots. This is the enabling refactor and is
useful to upstream on its own (bare-RN, testing with mock bindings, any
future host). *Exact seam must be confirmed against v2 internals during
Phase 1 — v2's decomposition may already be 80% of the way there.*

**PR 2 — `feat(lynx): @use-voltra/lynx-client package`.**
The 662-LoC bridge (callback→Promise adapter, `GlobalEventEmitter` adapter,
platform detection) + a binding implementing PR 1's interface + re-exports.
No vendored logic left. Includes unit tests and a payload-equivalence test
(the reviewer-facing proof of correctness). npm publishing stays with
upstream — we don't own the `@use-voltra` scope, which is another reason
in-tree beats vendoring.

**PR 3 — `feat(native): host-agnostic native core + Lynx modules`.**
- iOS: split `Voltra.podspec` into a `Voltra/Core` subspec (rendering +
  services, no React dependency) and the existing RN module on top; add
  `VoltraLynxModule.swift` (Lynx hosts take `Voltra/Core` + the Lynx
  module, `pod 'Lynx'` style).
- Android: publish the native core as a plain Gradle artifact (AAR) or a
  documented source include, independent of RN autolinking; add
  `VoltraLynxModule.kt`.
This PR is what deletes the 32k LoC of copied rendering from our hosts.

**PR 4 — `docs(website): Using Voltra with Lynx`.**
Port LYNX_PORT.md + the fork site's Lynx guide into upstream's website:
setup, bridge architecture, the Lynx CSS gotchas table (flex vs linear,
`borderRadius` strings, `<scroll-view>` rules), and iOS/Android host
embedding walkthroughs. Links to the example repo.

**PR 5 — example + reference hosts (likely a satellite repo, not a PR).**
The 9.4k-LoC example app and the two host apps (XcodeGen project, Gradle
project) are too heavy for upstream's main-repo CI. Propose
`callstackincubator/voltra-lynx-example` (or keep under `huxpro/` with an
upstream docs link) containing `example-app` + `host/ios` + `host/android`,
depending only on published upstream artifacts after PR 3.

### Phase 3 — CI, release, maintenance

- Wire the new package into upstream's turbo pipeline (`build`, `typecheck`,
  `lint`, `test`) and CI matrix; add a changeset; conventional-commit titles.
- Add the Lynx payload-equivalence snapshot to the merge-gating test suite
  so upstream refactors can't silently break the Lynx binding.
- Nominate ourselves as maintainers for the Lynx package (incubator projects
  accept features faster when review burden comes with an owner).

---

## 5. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Maintainers decline in-tree Lynx (competing runtime, review burden) | Issue-first before writing code. PR 1 is valuable standalone. Fallback path (§6) is pre-planned and cheap. |
| Upstream keeps moving (Dynamic Widgets v2.1 is experimental) | Land PR 1 (the seam) early; everything after it is insulated from churn. Keep the fork's `v2-rebase` branch tracking upstream releases. |
| v2 internals may not expose a clean native-call seam | Phase 1 step 2 is explicitly a discovery task; the PR 1 design is written only after that diff. |
| `@use-voltra` npm scope not owned by us | All publishing flows through upstream; nothing in the plan requires us to publish. |
| Payload divergence between Lynx and RN renders | Equivalence snapshots are a hard gate in PR 2 and Phase 3; this matches upstream's existing payload-snapshot culture. |
| Workspace mismatch (fork's nested pnpm workspace vs upstream npm workspaces) | Dissolved naturally: PRs add `packages/lynx-client` to upstream's existing npm workspace; the nested `voltra-lynx/` dir never lands upstream. |

## 6. Fallback: satellite repo

If maintainers prefer not to host Lynx in-tree, the plan degrades
gracefully — only the destination changes:

- Still pursue **PR 1** (host-agnostic client core) and the **PR 3 native
  packaging** upstream; both are justifiable as bare-RN/testability/
  modularity improvements.
- `@use-voltra/lynx-client` + hosts + example live in a standalone repo
  (ideally under `callstackincubator/`, else `huxpro/voltra-lynx` slimmed
  to just the Lynx layer), consuming upstream via npm + pod/AAR — no
  vendored or copied code remains.
- Ask upstream for a docs page or README link ("Community: Lynx support").

## 7. Immediate next actions

1. [ ] Draft and open the Phase 0 upstream issue (owner: @huxpro).
2. [ ] Start Phase 1 rebase onto v2.1 in parallel — required on every path.
3. [ ] During rebase, write up the v2 native-seam findings; turn them into
       the PR 1 design and post it on the issue thread for early feedback.
4. [ ] Slim the fork's public-facing README to clarify the fork targets
       v1.4.0 until the rebase lands (avoids confusing early adopters).

---

## Appendix: measured v1.4.0 → v2.1.1 deltas (npm tarball diffs, 2026-07-09)

| Layer | Delta | Impact on port |
|---|---|---|
| Layer 0 (`core`/`ios`/`android`) | Payload protocol explicitly unchanged (release notes: same payload decodes on old and new) | Version bump |
| `ios-client` JS src | 13 files, +253/−93 — of which +169 are two new files we don't vendor (`native/NativeVoltra.ts` Turbo spec, `VoltraRNNativeComponent.ts`). Business-logic churn ≈ 85 lines | Re-vendor diffs; hours |
| `android-client` JS src | 15 files, +254/−269; new APIs: notification capabilities/status, `openAndroidNotificationSettings`, `requestPinGlanceAppWidget`, `getActiveWidgets`, `setWidgetConfiguration` | Re-vendor + add ~8 methods to `VoltraLynxModule.kt` and the adapter |
| Native seam | v1.4: Expo `requireNativeModule` DSL → v2: `getNativeVoltra(): Spec` (Promise-based Turbo spec, 2-line `VoltraModule.ts`) | Cleaner than v1.4; our adapter conforms to `Spec` directly |
| iOS native (`ios/`) | 52 files, +1975/−824; RN coupling confined to ~6 glue files (`NativeVoltra.h/.mm`, `VoltraViewComponentView.h/.mm`, `VoltraModule.swift`, `VoltraModuleImpl.swift`); service classes we delegate to all survive | Re-copy wholesale (our copies verified byte-identical to v1.4, zero local patches); exclude the RN glue files as before |
| Android native (`android/`) | 48 files, +3054/−1154 | Same wholesale re-copy |
| Sync-return methods | v2 has more sync queries (`isHeadless`, notification status/capabilities) | Verify Lynx Android sync module calls; else cached-state fallback (already designed in bridge) |
| Dynamic Widgets (v2.1, experimental) | Renders in native-side JS VM; coupled to new `compiler`/`metro` packages | Out of rebase scope; Lynx equivalent = separate investigation |
