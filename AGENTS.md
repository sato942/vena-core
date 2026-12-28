# Working on Vena Core

This repository has one purpose. Build a complete, independent SimpleX client SDK in Blood. Match the capabilities of the pinned Python SDK and interoperate with official peers. Preserve privacy, correctness and recovery while improving performance. Keep UI, bot policy, server implementations and hosting administration outside this repository.

## Blood only

**Write 100% of project code in Blood.** This rule applies throughout the repository and to temporary work created for it.

- Use `.blood` for every implementation, test, example, fixture generator, migration tool, benchmark, fuzz target, code generator, comparison harness, build helper and release tool. All generated source must also be Blood. Use the package and namespace `vena_core`.
- Never add scripts, embedded snippets, native shims, alternate backends or temporary helpers in another language. Do not port a difficult part to another language, vendor foreign source, hide code in data files or invoke an external process to run SDK logic.
- Project dependencies must respect the same rule. Check transitive dependencies and manifest changes for foreign source, FFI, callbacks and native build steps. Do not add `ffi`, `allow_ffi`, `allow_callbacks`, bundled binaries or a native fallback. No Python, Haskell or official SimpleX engine in the build or runtime.
- Markdown, static configuration, inert test data and declarative manifests can describe the project. Write executable examples in Blood. Direct compiler, Git and file-management commands are fine. Keep CI configuration declarative and put any custom logic in Blood. The compiler, linker, OS and externally running test peers are tools or infrastructure.
- The official SDK and core are external references only. Read their declarations and compare against sanitized observations or isolated official peers. Never write a Python adapter to drive them. Default builds and tests must work with the reference implementation absent.
- If a capability lacks a safe Blood implementation, document the precise gap in [compatibility](docs/compatibility.md), keep that capability unavailable and continue independent work. Do not invent crypto, weaken security or change languages to pass a test.

## Start here

1. Run `git status -sb --untracked-files=all` in this repository. Preserve uncommitted work. Do not edit sibling projects.
2. Read [README.md](README.md) for the public surface, [PLAN.md](PLAN.md) for implementation order and [docs/compatibility.md](docs/compatibility.md) for evidence and open questions. Follow the user's current scope. A planned feature does not authorize deployment or additional work.
3. Check [package.blood](package.blood) and `blood version`. Use Blood 0.0.23 and its bundled skill or `blood guide` for syntax. On Windows the optional local executable is `.tools\blood-0.0.23\bin\blood.exe`. Keep the compiler outside version control.
4. Consult [the pinned inventory](docs/python-sdk-7.1.3.json) and the relevant upstream declarations before making a compatibility claim. Keep each new reference version in a separate file.

## Design rules

- Keep the public API idiomatic Blood. Separate typed operations, local command text, protocol bytes and durable state. A local command string must never become a relay payload.
- Require profile and conversation scope on every read, mutation and event. Distinguish group, member support and direct targets. Reject stale or unauthorized operations. Never fall back from private support to the public group.
- Keep deterministic logic free of host access. Use explicit Blood services for storage, time, randomness and transport. The current manifest grants no host capabilities. Add only the minimum grants a working feature requires and explain each change.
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
