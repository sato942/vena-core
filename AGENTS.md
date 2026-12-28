# Working on Vena Core

This repository has one purpose. Build a complete, independent SimpleX client SDK in Blood. Match the capabilities of the pinned Python SDK and interoperate with official peers. Preserve privacy, correctness and recovery while improving performance. Keep UI, bot policy, server implementations and hosting administration outside this repository.

## Start every development cycle with Blood

**Check Blood upstream before planning, coding, debugging or choosing a dependency.** Repeat this at the start of each new task and whenever resuming a development cycle. Never rely on a previous session's version check.

1. **Check upstream live.** Open the [latest official release](https://github.com/anomalyco/blood/releases/latest) and the [release history](https://github.com/anomalyco/blood/releases). Identify the latest published version and date. Distinguish prereleases and unreleased development work from features available in a release.
2. **Compare versions.** Read the toolchain pin in [package.blood](package.blood) and run `blood version` from the repository root. Record the actual compiler separately from the pin and upstream. On Windows, if needed, use `.tools\blood-<pin>\bin\blood.exe` with the pinned version in place of `<pin>`. Keep the compiler outside version control.
3. **Check capabilities for the task, even when the versions match.** Read the relevant tagged documentation, bundled Blood skill and release notes, including intervening releases, API changes and migration notes. Look for new Blood features or packages, fixes, breaking changes, platform limits and security warnings that affect the work. Revisit previous blockers before building a workaround.
4. **Verify locally.** Use `blood guide`, `blood map --sig` or `blood show` to check the selected toolchain. If behavior is uncertain, use a small isolated Blood example. Distinguish documented support from behavior demonstrated on the target platform. Apply the [Blood-only rule](#blood-only) to every candidate.
5. **Report briefly.** In the first update after checking, give the check date, upstream release link, pin, active compiler and any finding that changes the approach. If upstream is unreachable, report the latest version as unverified, continue work supported by local evidence and retry before relying on a newer capability.

The check is read-only. Keep builds on the project pin unless an upgrade is in scope. If an upgrade would help, explain the benefit, migration impact and required checks. Never update the compiler, dependencies or pin as a side effect of this check.

## Document map

While the live relay is on hold, use the [independent stage record](docs/independent.md) for local client behavior, test boundaries and deferred peer checks.

| Document | When to use it |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Begin with the [Blood version and capability check](#start-every-development-cycle-with-blood), then follow the [Blood-only rule](#blood-only), [design rules](#design-rules) and [verification instructions](#demonstrate-and-document). |
| [README.md](README.md) | Check what works today, [build and test](README.md#build-and-test) the library or try the [chat reference](README.md#address-a-conversation) and [offline history](README.md#request-and-decode-history) examples. |
| [PLAN.md](PLAN.md) | Find the [first change](PLAN.md#first-change), [architecture](PLAN.md#architecture), [build order](PLAN.md#build-order), [peer demonstration](PLAN.md#first-peer-demonstration), [benchmarks](PLAN.md#performance) and [completion criteria](PLAN.md#what-counts-as-complete). |
| [docs/compatibility.md](docs/compatibility.md) | Review [verified behavior](docs/compatibility.md#verified-behavior), [command coverage](docs/compatibility.md#capability-map), [open dependencies](docs/compatibility.md#open-dependencies) and [protocol sources](docs/compatibility.md#protocol-references). Use the [evidence format](docs/compatibility.md#how-to-record-a-result) for new results. |
| [docs/python-sdk-7.1.3.json](docs/python-sdk-7.1.3.json) | Look up the pinned Python SDK and core versions, command names, response and event tags, and async helpers. This inventory describes the reference SDK. |
| [docs/feasibility.md](docs/feasibility.md) | Check [Stage 2 results](docs/feasibility.md#stage-2-results), [opt-in probes](docs/feasibility.md#run-the-probes) and [provider decisions](docs/feasibility.md#provider-decisions) before storage or network changes. |
| [docs/local-engine.md](docs/local-engine.md) | Understand [session ownership](docs/local-engine.md#session-ownership), [history selection](docs/local-engine.md#history-selection) and [protected recovery](docs/local-engine.md#protected-recovery) on synthetic profiles. |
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

For the current implementation, see [chat references](chat_ref.blood) and [their tests](chat_ref_tests.blood), then [offline history](history.blood), the [25-case matrix and decoder tests](history_tests.blood) and [the verified limits](docs/compatibility.md#offline-history).

The [local engine](local_engine.blood) owns [history queries](local_history.blood) and pending work. Use the [store](local_store.blood) only with disposable data. Check the [recovery tests](local_store_tests.blood) before changing the transaction boundary.

## Design rules

- Keep the public API idiomatic Blood. Separate typed operations, local command text, protocol bytes and durable state. A local command string must never become a relay payload.
- Require profile and conversation scope on every read, mutation and event. Distinguish group, member support and direct targets. Reject stale or unauthorized operations. Never fall back from private support to the public group.
- Keep deterministic logic free of host access. Use explicit Blood services for storage, time, randomness and transport. Production grants remain empty. Root test grants cover temporary files, temporary-directory lookup and randomness. Add only the minimum grants a working feature requires and explain each change.
- Bound queues, input lengths and work per request. Define who owns a task and how it stops. Preserve ordering where observable. Test cancellation, duplicate delivery and restart at persistence boundaries before claiming reliable delivery.
- Keep credentials, identifiers, keys, invitation links, chat content, databases and raw traces out of logs, fixtures and commits. Use synthetic examples, disposable profiles and isolated relays. Never open a personal or bot profile. Leave existing processes and installations alone.

## Demonstrate and document

For source changes build the behavior, demonstrate it with focused Blood tests and run these commands from the root. Put tests beside their source in `*_tests.blood`.

```text
blood test --engine native
blood check
blood lint
```

Run only relevant checks for documentation edits. Verify paths, anchors, examples and factual claims. Default tests are offline. Keep network exercises opt-in and separate from unit tests. If the same attempt fails twice, explain the blocker and choose a simpler way to establish the behavior.

Report exactly what was observed. Keep declared, locally exercised, peer-confirmed and restart-confirmed behavior distinct. Compare performance on identical inputs with equivalent durability and security. Follow the [measurement plan](PLAN.md#performance).

Update the README when the public surface changes, the plan when the design changes and the evidence record when a claim changes. Keep this file for stable instructions. Check the final diff for non-Blood code, private data and unintended files. Publish only on explicit user instruction.
