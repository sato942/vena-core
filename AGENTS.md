# Working on Vena Core

**Check instruction loading first.** If you cannot confirm full loading, read this entire file from disk before working. Identify the active tool and version. Check which files it selects and what limits apply after configuration and command-line overrides. In Codex, `project_doc_max_bytes` defaults to 32 KiB shared across selected project files. Report truncation or unknown limits.

Before and after editing instructions, measure the selected files in the tool’s units (UTF-8 bytes for Codex). Stay below each applicable limit, including shared limits. Verify full loading when possible. Do not rely on a larger personal override. When restructuring, preserve every rule, link any relocated instructions as required reading and verify nothing was lost or weakened.

[Start here](#start-every-development-cycle-with-blood) · [Adopt Blood capabilities](#adopt-every-applicable-blood-capability) · [Blood only](#blood-only) · [Progress](#maintain-the-progress-tracker) · [Documents](#document-map) · [Source and tests](#source-and-test-map) · [Verification](#demonstrate-and-document) · [Public changes](#public-changes)

**In Vena Core, Blood is the new general-purpose programming language developed at [anomalyco/blood](https://github.com/anomalyco/blood).** We write this SDK in `.blood` files and use the `blood` compiler. The language is in early pre-alpha, so keep [package.blood](package.blood) aligned with the latest release and verify syntax and APIs on that compiler.

Vena Core is an independent SimpleX Chat SDK. Match the [pinned SDK and core](docs/sdk-7.1.3/README.md#source-identity) and record what can be demonstrated locally. **Stage 4 live integration is on hold.** Use synthetic envelopes and disposable data. Keep UI, bot policy, servers and hosting administration outside this repository.

The [root package](package.blood) covers [src/](src), including its sibling test files. Run Blood commands from the root unless you are explicitly running the separate [probe package](probes/package.blood). The [SDK guide](docs/guide.md#project-layout) maps the feature directories. Read the [progress tracker](PROGRESS.md) and follow its [maintenance rules](#maintain-the-progress-tracker). Use the [implementation audit](docs/compatibility.md#implementation-audit) for test results and the [plan](PLAN.md#remaining-work-independent-of-stage-4) for current priorities.

## Start every development cycle with Blood

**Upgrade to the latest published Blood release and test it before continuing development.** Do this at the start of each new development task and whenever work resumes. A previous release check, a matching pin or a successful install alone cannot establish compatibility.

1. **Identify the release.** Check the [official latest release](https://github.com/anomalyco/blood/releases/latest) and [release history](https://github.com/anomalyco/blood/releases) live. Record the published version and date. Exclude prereleases and unreleased changes. Read the tagged guide, bundled Blood skill, API diff, migration instructions and intervening release notes. Review platform limits, security warnings and [every capability introduced or changed](#adopt-every-applicable-blood-capability).
2. **Compare both packages.** Run `git status -sb --untracked-files=all` and preserve existing work. Check [the SDK pin](package.blood), [the probe pin](probes/package.blood), [the lockfile](package.lock) and the actual `blood version` from each package on Windows and Debian under WSL. Report the check date, release link, pins, active compilers and any material changes in the first update.
3. **Upgrade when behind.** Install the official builds outside version control and verify their published checksums. Keep the prior compiler available for comparison. Follow the release-specific migration order, preview rewrites and review the changes before applying them. Update both manifests and refresh first-party dependencies with `blood pkg update` under the new compiler. Inspect the resulting lock and dependency tree against [Blood only](#blood-only). Preserve production capability limits. Resolve incompatibilities before feature work.
4. **Verify on the latest compiler even when already current.** Confirm `blood version` without an override in both packages. Run `blood pkg fetch` at the root, then `blood check`, `blood lint` and `blood test --engine native` at the root and separately in [probes](docs/feasibility.md#run-the-probes) on both platforms. The probes use disposable storage and local loopback only. Compare discovered and executed tests. Use `blood guide`, `blood map --sig` or `blood show` to confirm APIs.
5. **After a version change**, repeat the native suites with `--release`. Check the [isolated build](docs/compatibility.md#implementation-audit) without the held relay code, the [SDK guide examples](docs/guide.md#examples), and recovery of disposable stores from the previous compiler. Review silent behavior changes even if compilation succeeds. Refresh [setup instructions](README.md#build-and-test), [dependency notes](docs/feasibility.md) and [test evidence](docs/compatibility.md#implementation-audit) with the observed results.
6. **Complete adoption.** Follow the [capability review](#adopt-every-applicable-blood-capability) for every update. When resuming on the same version, check the [adoption record](docs/blood-adoption.md) for unresolved work and changes in applicability.

If the release cannot be verified or a required run fails, investigate the upgrade and report exactly what remains unverified. Resume feature work only after the latest release passes. Never skip tests, weaken checks or change languages to make a release pass. This policy leaves Stage 4 on hold and does not authorize publication.

## Adopt every applicable Blood capability

**For every Blood update, adopt all capabilities that apply to a complete, independent translation of the [pinned SimpleX SDK and core behavior](docs/sdk-7.1.3/README.md#source-identity) into Blood.** Updating pins, resolving breakage and passing the existing tests establish compatibility only. Finish the applicable implementation, test and tooling changes as part of the upgrade.

1. **Review every version crossed.** Compare the official release, API additions, changes and removals, migration notes, tagged guide and bundled skill with the previous baseline. Include defaults, diagnostics, security guidance, standard library, first-party packages, performance, build tools, tests and platform behavior. Carry forward open items from earlier versions. Revisit exclusions when the SDK gains a relevant path or Blood removes a blocker.
2. **Trace each capability to the SDK.** Check production and sibling tests, probes, guide examples, both manifests and locked dependencies. Look for equivalent hand-written logic, missing SDK behavior and blocked work as well as direct symbol uses. Match each candidate to a pinned declaration, protocol requirement or concrete project need. Group items only when the same evidence and decision cover all of them.
3. **Implement and demonstrate.** Use applicable native Blood facilities throughout the affected paths. Preserve exact wire values, identity, ordering, input bounds, ownership, cancellation, restart behavior and public contracts. Demonstrate edge cases on the new compiler, compare with the previous behavior where it matters, then repeat the relevant upgrade checks on the final tree. Distinguish automatic compiler effects from SDK changes. Require comparable measurements for speed claims.
4. **Record the outcome.** Update [Blood adoption](docs/blood-adoption.md) with the version, official sources, affected paths, decision and evidence. Identify automatic changes, implemented uses, outstanding work, blocked items and exclusions. For each gap give the reason, next action and verification needed. A planned use or a passing probe alone cannot close an implementation gap. Report incomplete adoption explicitly.

Use `blood pkg graph` in each package to check the resolved tree against the lock and manifests. Run the [optional lexicon review](docs/blood-adoption.md#lint-review) separately from normal lint. Inspect new diagnostics against the pinned contracts before changing public names or serialized values.

Keep [Blood-only constraints](#blood-only), empty production grants, synthetic data and the separate [Stage 4 hold](#daily-stage-4-check). Do not enable a host permission, introduce an unrelated dependency, change SDK semantics or add UI, bot policy or server administration just to exercise a new API. A release review does not trigger another issue check or authorize publication.

## Daily Stage 4 check

Use the [Stage 4 tracker](PLAN.md#stage-4-blood-dependencies) as the single record of upstream status. **Live work stays on hold.** Track the required behavior even if Blood resolves several requests through one API.

| Required for | Blood threads |
| --- | --- |
| Authenticating the relay | [#9193](https://github.com/anomalyco/blood/issues/9193) verification policy ([our comment](https://github.com/anomalyco/blood/issues/9193#issuecomment-8174898099)), [#5896](https://github.com/anomalyco/blood/issues/5896) identity certificate pinning ([our comment](https://github.com/anomalyco/blood/issues/5896#issuecomment-8174905215)) and [#2227](https://github.com/anomalyco/blood/issues/2227) peer certificates and leaf key ([our comment](https://github.com/anomalyco/blood/issues/2227#issuecomment-8174907692)). [#11358](https://github.com/anomalyco/blood/issues/11358) covers the client Finished comparison. |
| Protecting relay blocks | [#11360](https://github.com/anomalyco/blood/issues/11360) XSalsa20-Poly1305 secretbox. Check SimpleXMQ compatibility separately. |
| Exchanging agent keys | [#11361](https://github.com/anomalyco/blood/issues/11361) X448 for the agent. [#11363](https://github.com/anomalyco/blood/issues/11363) sntrup761 only for the negotiated post-quantum mode. |

Run **one combined check per Dubai calendar day**. The scheduled check runs at 09:00 (`Asia/Dubai`). Read the last attempt in the plan first. If it is already today, reuse the result, including a partial check. Otherwise record today’s attempt before querying GitHub. Check the seven threads, relevant replies, linked changes and releases together. Keep the last confirmed evidence for any unavailable thread. No same-day retries, catch-up runs or separate checks per issue.

Update the existing tracker in place. Report only new information that affects a dependency or calls for a response. Skip repeated summaries and unchanged reminders. The development-cycle release check above does not trigger another issue review. Tracking never authorizes GitHub replies, upgrades or live relay tests.

## Maintain the progress tracker

**Keep [PROGRESS.md](PROGRESS.md) and the [README summary](README.md#project-progress) current in the same change as the work.** Read the relevant stage before starting. Before finishing any task, check whether new evidence, a regression, a changed plan or a new blocker affects a milestone.

1. Treat the checkboxes in [PROGRESS.md](PROGRESS.md) as the source of truth. Use one item per distinct outcome in the [build order](PLAN.md#build-order). Check an item only when its entire claim has been demonstrated. Link each checked item to its test or [recorded evidence](docs/compatibility.md#how-to-record-a-result). Reopen it if that evidence no longer holds. Record partial work in the audit and leave the item unchecked.
2. Keep local, peer and restart evidence separate. A supplied response, an upstream issue closure or a passing test count cannot establish peer delivery. Include blocked and on-hold work in the denominator. Preserve the separate [daily dependency check](#daily-stage-4-check).
3. Recount checked and total items in each stage. Calculate `100 × checked / total` per stage and again from the pooled counts for the whole project. Round once to the nearest whole percent, halves up. Reserve 100% for a fully checked scope. Never average rounded percentages or assign partial credit.
4. Update stage counts, percentages, overall totals, date and next task in both documents whenever they change. Match the next task to the [independent queue](PLAN.md#remaining-work-independent-of-stage-4). If scope changes, explain the denominator change in the tracker and update the plan. Avoid counting one outcome twice or splitting milestones just to gain points.
5. Verify the two summaries against the checkboxes, confirm the evidence links resolve, and report any change to the overall count. Keep the [release criteria](PLAN.md#what-counts-as-complete) separate. When nothing changed, leave the figures and date alone.

## Document map

Start with the [implementation audit](docs/compatibility.md#implementation-audit) for current evidence and the [independent work queue](PLAN.md#remaining-work-independent-of-stage-4) for the next task. Check the working tree before using an older test count or store format. Distinguish the full offline suite, the temporary build without relay code and the opt-in probes. Check the source and lockfile at the revision you are reporting.

### Project guides

| Document | When to use it |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Begin with the [Blood version and capability check](#start-every-development-cycle-with-blood), then follow the [Blood-only rule](#blood-only), [design rules](#design-rules) and [verification instructions](#demonstrate-and-document). |
| [Source and test map](SOURCE_MAP.md) | Follow the [reading instructions](#source-and-test-map) for the affected features, tests and implementation boundaries. |
| [Blood adoption](docs/blood-adoption.md) | Review each compiler release, the SDK evidence, outstanding adoption work and the [next verification steps](docs/blood-adoption.md#work-in-order). |
| [handover.md](handover.md) | **Rewrite from scratch only when the user explicitly requests an end-of-conversation handover.** Leave it untouched during routine work, compiler upgrades and general documentation updates. Record where work stopped, what was verified and what to do next so a new conversation can resume. When resuming, check the snapshot against the working tree and current plan. |
| [README.md](README.md) | [Build and test](README.md#build-and-test) the library and check the [stage summary](README.md#project-progress). Keep this page short. |
| [PROGRESS.md](PROGRESS.md) | Review checked milestones, outstanding work and [how percentages are calculated](PROGRESS.md#how-to-read-the-percentages). Follow the [maintenance rules](#maintain-the-progress-tracker). |
| [SDK guide](docs/guide.md) | Find the [directory map](docs/guide.md#project-layout), [examples](docs/guide.md#examples), [direct text](docs/guide.md#prepare-and-apply-direct-text) and [event dispatch](docs/guide.md#dispatch-a-supplied-event). |
| [PLAN.md](PLAN.md) | Check the [current position](PLAN.md#current-position), [Stage 4 tracker](PLAN.md#stage-4-blood-dependencies), [architecture](PLAN.md#architecture), [stage status](PLAN.md#build-order), [peer demonstration](PLAN.md#first-peer-demonstration), [benchmarks](PLAN.md#performance) and [completion criteria](PLAN.md#what-counts-as-complete). |
| [docs/compatibility.md](docs/compatibility.md) | Review [verified behavior](docs/compatibility.md#verified-behavior), [command coverage](docs/compatibility.md#capability-map), [open dependencies](docs/compatibility.md#open-dependencies) and [protocol sources](docs/compatibility.md#protocol-references). Use the [evidence format](docs/compatibility.md#how-to-record-a-result) for new results. |
| [docs/python-sdk-7.1.3.json](docs/python-sdk-7.1.3.json) | Look up the pinned Python SDK and core versions, command names, response and event tags, and async helpers. This inventory describes the reference SDK. |
| [docs/feasibility.md](docs/feasibility.md) | Check [Stage 2 results](docs/feasibility.md#stage-2-results), [opt-in probes](docs/feasibility.md#run-the-probes) and [provider decisions](docs/feasibility.md#provider-decisions) before storage or network changes. |
| [docs/local-engine.md](docs/local-engine.md) | Understand [session ownership](docs/local-engine.md#session-ownership), [history selection](docs/local-engine.md#history-selection) and [protected recovery](docs/local-engine.md#protected-recovery) on synthetic profiles. |
| [Raw command coverage](docs/raw-coverage.md) | Look up the [pinned branches](docs/sdk-7.1.3/core-index.md#commands), local routes and [remaining comparisons](docs/raw-coverage.md#what-still-needs-comparison). Keep the route and its evidence current when extending the allowlist. |
| [docs/relay.md](docs/relay.md) | Check the [SMP handshake](docs/relay.md#endpoint-and-handshake), [relay information](docs/relay.md#relay-information), [signed exchange](docs/relay.md#signed-exchange), [queue transactions](docs/relay.md#queue-and-transaction-boundaries), [receiver lifecycle](docs/relay.md#receiving-queue-lifecycle), [invitation parser](docs/relay.md#full-invitation-inspection) and [missing live prerequisites](docs/relay.md#live-prerequisites). |
| [docs/independent.md](docs/independent.md) | Check [connection commands](docs/independent.md#connection-intent-and-message-batches), [direct text batches](docs/independent.md#direct-text-batches), [direct captions](docs/independent.md#direct-attachment-captions), [direct deletion](docs/independent.md#direct-deletion), [direct reactions](docs/independent.md#direct-reactions), [group reactions](docs/independent.md#reactions-to-ordinary-group-text), [ordinary group sends](docs/independent.md#ordinary-group-sends), [group sources](docs/independent.md#forwarding-from-ordinary-groups), [group item details](docs/independent.md#ordinary-group-item-details), [mixed sends](docs/independent.md#mixed-message-batches), [dispatch](docs/independent.md#client-and-bot-behavior), [group actions](docs/independent.md#group-operations), [incoming batches](docs/independent.md#receiving-direct-batches), [attachments](docs/independent.md#outgoing-attachments), [transfer observations](docs/independent.md#incoming-files), [raw operations](docs/independent.md#local-raw-operations) and [load measurements](docs/independent.md#local-load-evidence). |

### Pinned reference

Use this directory for upstream declarations. Confirm Vena behavior in the linked Blood files and tests. The Python package, native chat core and messaging protocol have separate revisions.

| Document | When to use it |
| --- | --- |
| [SDK 7.1.3 source map](docs/sdk-7.1.3/README.md) | Start here for exports, coverage, the exact package and core commits, source hashes and verification limits. |
| [Callable signatures](docs/sdk-7.1.3/signatures.md) | Look up parameters, defaults, overloads and result annotations by module. |
| [ChatApi behavior](docs/sdk-7.1.3/helpers.md) | Trace lifecycle, each helper, raw exceptions and return transformations. |
| [Client and Bot](docs/sdk-7.1.3/client.md) | Check profile synchronization, dispatch, filters, middleware, waiters and utilities. |
| [Generated commands](docs/sdk-7.1.3/commands.md) | Find each input record, formatter template, network label and response alternatives. |
| [Serialization](docs/sdk-7.1.3/syntax.md) | Read the template notation, type formatters, role restrictions and serializer differences. |
| [Responses and events](docs/sdk-7.1.3/messages.md) | Look up the two tag namespaces and exact payload fields. |
| [Event meanings](docs/sdk-7.1.3/events.md) | Distinguish asynchronous signals, correlation and observation limits. |
| [Record fields](docs/sdk-7.1.3/records.md) | Find required and optional keys, type annotations and nested records. |
| [Unions and literals](docs/sdk-7.1.3/variants.md) | Resolve alternatives, enumerations and discriminators. |
| [Native boundary](docs/sdk-7.1.3/native.md) | Review errors, envelopes, migration, file and image operations and loader behavior. |
| [Raw parser guide](docs/sdk-7.1.3/raw.md) | Find raw command families, scope, default values and side effects beyond generated commands. |
| [Native constructor index](docs/sdk-7.1.3/core-index.md) | Cross-reference native commands, responses and events with parser alternatives and Python declarations. |

When adding, renaming, moving or removing a document or reference inventory, update this map in the same change. Check that every project document has a direct relative link here and that all links and section anchors resolve.

Keep project-wide rules here and put feature-specific instructions in [SOURCE_MAP.md](SOURCE_MAP.md).

## Blood only

**Write 100% of project code in Blood.** This rule applies throughout the repository and to temporary work created for it.

- Use `.blood` for every implementation, test, example, fixture generator, migration tool, benchmark, fuzz target, code generator, comparison harness, build helper and release tool. All generated source must also be Blood. Use the package and namespace `vena_core`.
- Never add scripts, embedded snippets, native shims, alternate backends or temporary helpers in another language. Do not port a difficult part to another language, vendor foreign source, hide code in data files or invoke an external process to run SDK logic.
- Project dependencies must respect the same rule. Check transitive dependencies and manifest changes for foreign source, FFI, callbacks and native build steps. Do not add `ffi`, `allow_ffi`, `allow_callbacks`, bundled binaries or a native fallback. No Python, Haskell or official SimpleX engine in the build or runtime.
- Markdown, static configuration, inert test data and declarative manifests can describe the project. Write executable examples in Blood. Direct compiler, Git and file-management commands are fine. Keep CI configuration declarative and put any custom logic in Blood. The compiler, linker, OS and externally running test peers are tools or infrastructure.
- The official SDK and core are external references only. Read their declarations and compare against sanitized observations or isolated official peers. Never write a Python adapter to drive them. Default builds and tests must work with the reference implementation absent.
- If a capability lacks a safe Blood implementation, document the precise gap in [compatibility](docs/compatibility.md), keep that capability unavailable and continue independent work. Do not invent crypto, weaken security or change languages to pass a test.

## After the Blood check

1. Run `git status -sb --untracked-files=all` in this repository. Preserve uncommitted work. Do not edit sibling projects.
2. Use the [document map](#document-map) to read the relevant guidance before editing. Follow the user's current scope. A planned feature does not authorize deployment or additional work.
3. Consult [the pinned inventory](docs/python-sdk-7.1.3.json), the [versioned source map](docs/sdk-7.1.3/README.md) and the relevant upstream declarations before making a compatibility claim. Keep each new reference version separate.

### Source and test map

Follow the [project layout](docs/guide.md#project-layout) when adding files. Keep the root package manifest and lockfile at the repository root. Put SDK code under [src](src) in the relevant feature directory, with sibling tests in the same `vena_core` namespace. The [opt-in probes](probes) have their own manifest. [Channel relay management](src/channels) belongs to the offline client. [Stage 4 transport](src/relay) stays on hold.

**[SOURCE_MAP.md](SOURCE_MAP.md) is part of these instructions.** Before changing code or tests, identify every affected feature and read each relevant section in full. Include related sections when a change crosses feature boundaries. If the scope is unclear, read the entire map before proceeding.

Follow every applicable rule in the **Check this boundary** column. Update the map in the same change whenever implementation paths, tests or boundaries change.

[Engine and profiles](SOURCE_MAP.md#engine-and-profiles) · [Sending and receiving](SOURCE_MAP.md#sending-and-receiving) · [Notes and forwarding](SOURCE_MAP.md#notes-and-forwarding) · [Group messages and media](SOURCE_MAP.md#group-messages-and-media) · [Direct changes and timing](SOURCE_MAP.md#direct-changes-and-timing) · [Connections and contacts](SOURCE_MAP.md#connections-and-contacts) · [Client and events](SOURCE_MAP.md#client-and-events) · [Groups and member contacts](SOURCE_MAP.md#groups-and-member-contacts) · [Channels and public groups](SOURCE_MAP.md#channels-and-public-groups) · [Support and invitations](SOURCE_MAP.md#support-and-invitations) · [Files, commands and probes](SOURCE_MAP.md#files-commands-and-probes)

## Design rules

- Keep the public API idiomatic Blood. Separate typed operations, local command text, protocol bytes and durable state. A local command string must never become a relay payload.
- Require profile and conversation scope on every read, mutation and event. Distinguish group, member support and direct targets. Reject stale or unauthorized operations. Never fall back from private support to the public group.
- Keep deterministic logic free of host access. Use explicit Blood services for storage, time, randomness and transport. Production grants remain empty. Root test grants cover temporary files, temporary-directory lookup, randomness and the scheduler for worker cancellation. Add only the minimum grants a working feature requires and explain each change.
- Bound queues, input lengths and work per request. Define who owns a task and how it stops. Preserve ordering where observable. Test cancellation, duplicate delivery and restart at persistence boundaries before claiming reliable delivery.
- Keep credentials, identifiers, keys, invitation links, chat content, databases and raw traces out of logs, fixtures and commits. Use synthetic examples, disposable profiles and isolated relays. Never open a personal or bot profile. Leave existing processes and installations alone.

## Demonstrate and document

On a fresh compiler cache, use `blood pkg fetch` to verify the first-party [image and regex dependencies](package.lock) before checking the library. Keep [both toolchain pins](#start-every-development-cycle-with-blood) and the lockfile in sync. Leave unrelated dependencies alone.

For source changes build the behavior, demonstrate it with focused Blood tests and run these commands from the root. Put tests beside their source in `*_tests.blood`. Select a file by its repository-relative path, for example `blood test --engine native src/engine/chat_ref_tests.blood`.

```text
blood test --engine native
blood check
blood lint
```

For documentation-only edits, verify the affected material. Any toolchain change still requires the full [upgrade checks](#start-every-development-cycle-with-blood). Verify paths, anchors, examples and factual claims. Default tests are offline. Run the local probes separately during compiler verification. Keep external network exercises opt-in. If the same attempt fails twice, explain the blocker and choose a simpler way to establish the behavior.

Report exactly what was observed. Keep declared, locally exercised, peer-confirmed and restart-confirmed behavior distinct. Compare performance on identical inputs with equivalent durability and security. Follow the [measurement plan](PLAN.md#performance).

Update the [SDK guide](docs/guide.md) when the public surface changes, the plan when the design changes and the evidence record when a claim changes. Keep this file for stable instructions. When moving files, update the [directory guide](docs/guide.md#project-layout), the source map above and all relative paths in affected documents. Compare test discovery before and after a move.

## Public changes

Publish only on explicit user instruction. Review the staged file list as well as the diff. In particular, a move can leave the old path deleted and the replacement untracked. Include the root lockfile and keep local toolchains, temporary verification copies, real profiles, credentials and raw captures out of Git.

Keep examples runnable with the pinned compiler and synthetic input. Describe local execution, restart recovery and peer delivery separately. After an authorized public push, verify the public repository, branch and commit against the local revision.
