# Vena Core implementation plan

[Public API](README.md) · [Blood-only rules](AGENTS.md) · [Compatibility record](docs/compatibility.md) · [Reference names](docs/python-sdk-7.1.3.json)

## Goal

A Blood application can create a profile, talk to an official SimpleX client, handle the full set of supported bot and client operations, stop and recover after a restart. It needs only Vena Core and its Blood dependencies on the client side. Existing SMP and XFTP servers stay independent.

The initial target is **capability parity with `simplex-chat==7.1.3` using `core-7.1.3.0`**. Use Blood types and idioms. A Python import replacement, the official database layout, desktop UI parity and a server rewrite are separate concerns. Track compatibility with newer clients in a second column of evidence so an upstream upgrade cannot change the original result.

Today the repository contains one working component, [local chat references](chat_ref.blood). Everything below describes planned work unless the [evidence record](docs/compatibility.md#verified-behavior) says otherwise.

## First change

**Build one complete offline history request.** It extends the existing type, exercises the distinction between public and private chats and requires no new dependencies or host permissions.

1. Add `history.blood` and `history_tests.blood` beside `chat_ref.blood`. Model the five pagination choices as a Blood enum. Only `before`, `after` and `around` carry an item ID. Keep IDs signed and 64-bit.
2. Model the `APIGetChat` input with a `ChatRef`, pagination, optional content tag and optional search text. Preserve omitted fields separately from empty values. Keep argument formatting independent of executing a read.
3. Check the five target forms against all five pagination choices. Include a 64-bit item ID, spaces, Unicode, a literal command-like search value and the combination of content filtering and search. Document unsupported input instead of silently changing it.
4. Compare with the pinned serializer. The following examples are expected output from the reference declaration. A last-page request uses `count` while an initial page uses `initial`.

| Request | Expected local command |
| --- | --- |
| Last 20 items for contact 42 | `/_get chat @42 count=20` |
| Initial 20 items in group 42 | `/_get chat #42 initial=20` |
| Member 17's support thread before item 81 | `/_get chat #42(_support:17) before=81 count=20` |

5. Decode a synthetic `apiChat` response with and without `navInfo`, a `chatCmdError` and an unexpected response. Check the profile and target before returning any history. Record exactly what the decoder accepts. No store query or network behavior can be inferred from this exercise.

**Stop expanding the command formatter here until the engine can execute a real operation.** Prove one usable path through the system early. The largest uncertainties are secure transport, persistence and recovery.

## Architecture

Keep one library while the boundaries settle. Introduce a module when a working path needs it. Each row describes a proposed responsibility.

| Boundary | Responsibility | Invariant |
| --- | --- | --- |
| Public SDK | Typed operations, client and bot lifecycle, event subscriptions, typed errors | A caller can distinguish local completion, delivery and a later event. |
| Compatibility | Translate local command text, response envelopes and event payloads | Typed and raw requests enter the same authorization and execution path. |
| Chat engine | Profiles, contacts, chats, group roles, message state, permissions and history | Every operation carries the owning profile and exact conversation scope. |
| Messaging agent | Persistent connections, send and receive state, retries, acknowledgments and reconnection | Retrying work must preserve the logical operation and its scope. |
| Protocol clients | Negotiate supported versions and encode and decode bounded SMP, chat and XFTP messages | Unknown or unsupported inputs cannot silently trigger another operation. |
| Storage and host services | Transactions, protected storage, clocks, randomness, network I/O and shutdown | Deterministic tests can substitute each service. Secrets stay outside diagnostics. |

Keep a single owner for each mutable profile session. Route typed requests and incoming events through bounded queues. Persist the changes a successful response promises before emitting it. If delivery is uncertain, expose that state and reconcile it after reconnect. Cancel and drain outstanding work before closing a store. A slow subscriber must have a defined recovery path when it falls behind.

Separate **local IDs**, **protocol identifiers** and **test aliases**. A local group ID is meaningful only with its owning profile. The other peer can assign a different ID to the same conversation. Use explicit mappings in comparisons and never identify a peer by display name.

## Build order

| Stage | Deliverable | Evidence to advance |
| --- | --- | --- |
| 1. Reference and first request | Complete the [history request](#first-change). Inventory raw commands, errors, nested types and lifecycle behavior alongside the existing manifest. | Reviewable examples link a reference version, input, expected result and native Blood test. Missing behavior stays visible. |
| 2. Prove the hard dependencies | In parallel with the offline work, investigate Blood-only transport, security providers, persistence and task cancellation. Use the [feasibility checks](#feasibility-checks). | Each boundary has a working disposable example or a specific documented limitation. Continue independent work if a provider is missing. |
| 3. Local engine | Implement create, open, start, stop, reopen and scoped history on synthetic profiles. Introduce a durable outbox and inbox. | A second owner cannot open the same store. Two profiles can reuse local IDs without leakage. Interrupted writes recover to a consistent state. |
| 4. Relay and agent | Implement the smallest supported SMP connection, queue lifecycle and agent session needed for an invitation. Add authentication, version handling and reconnect. | A disposable relay accepts the expected operations. A changed endpoint identity or unsupported version fails safely. No official engine runs inside Vena Core. |
| 5. Direct conversations | Connect the SDK, agent and store. Exchange invitations, send text, receive events, read history and restart. | Pass the [first peer demonstration](#first-peer-demonstration) with Vena Core in both roles. |
| 6. Client and bot behavior | Expand direct messaging, identity management, settings, address handling, command helpers, filters, middleware, reply waits and service requests. | Equivalent requests produce the expected response, event sequence and durable result. Exercise failures, deadlines and cancellation too. |
| 7. Groups and channels | Implement invitations, links, membership, approval, roles, support scope, moderation operations, public groups and relay management. | An owner, member and uninvolved observer independently confirm who received each event. A stale role or group cannot authorize an action. |
| 8. Files and media | Add XFTP, encrypted file helpers, attachment lifecycle, image helpers and media metadata. This can proceed alongside groups after direct delivery works. | Compare received bytes in both directions. Test interrupted transfers, cancellation races, rejected relays, existing destinations and cleanup. |
| 9. Remaining surface | Close outstanding networking, remote control, backend, raw command and compatibility gaps. Exercise the platform and backend combinations the pinned SDK supports. | Account for all [capability families](docs/compatibility.md#capability-map). Record every difference instead of declaring parity from counts. |
| 10. Release assessment | Reproduce builds from a clean checkout. Repeat interoperability, restart and load tests. Review dependency provenance, security, licensing and distribution. | Publish a version-specific support record with unresolved limitations. Production use requires a suitable reviewed security stack and independent review of the integrated engine. |

## Feasibility checks

Run these early, before accumulating features that depend on an unproven foundation. Keep all probes, harnesses and generated source in Blood.

- **Transport and scheduling.** On the pinned Windows compiler, open and close a loopback connection, handle split reads and a stalled peer, cancel outstanding work and return to idle. Repeat on a Linux target before depending on platform-specific behavior.
- **Security providers.** Map the requirements of the targeted protocol versions to available Blood implementations for authenticated transport, secure randomness, key handling, message protection and encrypted storage. Check provenance, review status and published interoperability vectors. [Blood's own guidance](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) warns that its crypto and TLS libraries are unaudited. The [Blood 0.0.25 release notes](https://github.com/anomalyco/blood/releases/tag/v0.0.25) retain that warning. Treat this as a production blocker. Keep work on synthetic fixtures or isolated labs. Never substitute plaintext, skip verification or implement new primitives to get a successful demo.
- **Storage.** Demonstrate atomic commit, rollback, exclusive profile ownership, reopen after interruption, schema evolution and bounded history paging. Use an in-memory Blood store for deterministic behavior first. Validate each durable backend separately. The reference offers SQLite and PostgreSQL on different target sets. Track any unsupported combination.
- **Dependencies.** Review source and transitive requirements before adding a package. A Blood API over a foreign implementation fails the project rule. When no suitable implementation exists, record the missing capability, affected milestones and the smallest evidence needed to reconsider it.

## First peer demonstration

Use one isolated SMP relay, one Vena Core client and one separately running official peer. Give each participant its own disposable identity and store. Establish the same scenario between two official peers first to distinguish a broken fixture from an implementation difference.

1. Record both client builds, relay version, negotiated versions, OS and scenario. Keep invitations and raw traffic ephemeral.
2. Create an invitation on the official side and join from Vena Core. Observe connection completion on both sides. Exchange distinct synthetic text in each direction. Check the receiver's event and independently reload its history.
3. Stop Vena Core normally. Have the official peer send another item. Reopen the same disposable Vena Core store, reconnect and check that the queued item appears exactly once in history.
4. Disconnect during a send and repeat around persistence boundaries. Distinguish an ambiguous send outcome from a failed one. Check for missing items, double display, stale events and unintended duplicate replies.
5. Repeat with a fresh pair and Vena Core as inviter. Reverse the offline role. Keep Vena-to-Vena tests as a separate regression case.

Record sender acceptance, recipient observation and post-restart history separately. A single successful run demonstrates that version pair and scenario only. If the official control also fails, record the run as inconclusive.

## Performance

Start measurement with the first working path. Use a release build for comparisons. Keep debug diagnostics out of timing runs and include all helper processes. Record the CPU, OS, compiler flags, data shape, security settings, storage durability, relay placement and sample count.

| Workload | Measure | Correctness check |
| --- | --- | --- |
| Cold open and warm reopen | Time to usable session and first readable page, peak memory | Same profile, messages and unread state |
| Five minutes idle with a connected peer | CPU time, wakeups and resident memory | A new item still arrives after idle |
| History with 1,000 and 100,000 synthetic items | Median and p95 page latency, allocations and peak memory | Identical ordered page IDs, including support scope |
| Burst of 1,000 direct messages | Throughput, p50/p95/p99 latency, queue depth and recovery time | No missing or duplicate logical items after reconnect |
| Group updates and a large file transfer | Time to visible change, bytes per second and peak memory | Correct recipients, permissions and byte-for-byte file equality |

These are proposed workloads. Compare the same operation on the same machine, with warmup separated, repeated paired runs and raw sample counts. Report SDK overhead separately from end-to-end latency. Change one thing at a time. A faster result obtained by dropping work, changing security or relaxing durability is invalid.

## What counts as complete

A release can claim full capability parity only for the named reference version, platforms and backends. Every declared operation and supported raw command needs an implementation, applicable success and failure evidence and checks for all applicable responses, events and persisted effects. Verify helper behavior, ordering, error propagation and recovery across the supported matrix. Keep unresolved cases explicit. If a behavior cannot be established, describe the verified subset.

Track protocol interoperability, feature coverage, security review and performance separately. Before any production recommendation, resolve open security blockers and have the integrated design and implementation reviewed independently. A recommendation to release is separate from permission to publish.
