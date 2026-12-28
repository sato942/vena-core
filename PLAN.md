# Vena Core implementation plan

[Public API](README.md) · [Blood-only rules](AGENTS.md) · [Compatibility record](docs/compatibility.md) · [SDK source map](docs/sdk-7.1.3/README.md) · [Reference names](docs/python-sdk-7.1.3.json)

## Goal

A Blood application can create a profile, talk to an official SimpleX client, handle the full set of supported bot and client operations, stop and recover after a restart. It needs only Vena Core and its Blood dependencies on the client side. Existing SMP and XFTP servers stay independent.

The initial target is **capability parity with `simplex-chat==7.1.3` using `core-7.1.3.0`**. Use Blood types and idioms. A Python import replacement, the official database layout, desktop UI parity and a server rewrite are separate concerns. Track compatibility with newer clients in a second column of evidence so an upstream upgrade cannot change the original result.

## Current position

**Stages 1 through 3 are complete for local, disposable inputs. Stage 4 is on hold.** Continue [independent work](docs/independent.md) in stage order. Resume the live relay when Blood providers support validated TLS peer evidence and client Finished, compatible block protection and invitation key agreement. The [provider findings](docs/feasibility.md#provider-decisions) define the gaps.

On 2026-12-28 all 15 installed Python modules matched the [published package revision](docs/sdk-7.1.3/README.md#module-audit). Use the [separate package and core commits](docs/sdk-7.1.3/README.md#source-identity) for comparisons. The application tag `v7.1.3` selects a different SDK.

Vena formats [five local chat targets](chat_ref.blood) and [history requests](history.blood). The [native tests](history_tests.blood) cover all 25 target and page combinations with empty and populated synthetic responses. The [local engine](docs/local-engine.md) executes all 25 combinations and reopens protected test stores. See the [verification boundary](docs/compatibility.md#local-execution) and [provider decisions](docs/feasibility.md#provider-decisions). Peer delivery, real power-loss recovery and performance remain unverified.

### How to measure parity

Follow one operation from the caller to its observable effects. Record each comparison in the [evidence record](docs/compatibility.md#how-to-record-a-result) as it becomes possible. Keep these [source inventories](docs/sdk-7.1.3/README.md#coverage-and-limits) separate.

| Surface | What each stage must account for |
| --- | --- |
| [SDK entry points](docs/sdk-7.1.3/signatures.md) | The 56 `api_*` helpers cover 50 generated operations, five compositions and one raw-only operation. Include the six other public async `ChatApi` methods, Client, Bot, filters and utilities. Compare defaults, exceptions and what the helper actually returns. |
| [Generated commands](docs/sdk-7.1.3/commands.md) | Cover all 75 inputs, including the [25 without an `api_*` helper](docs/sdk-7.1.3/helpers.md#commands-without-a-convenience-method). Compare declared fields, emitted text, selected parser branch and effective options. |
| [Results and events](docs/sdk-7.1.3/messages.md) | Check 73 response tags and 54 event tags in their own contexts. Follow the [715 records](docs/sdk-7.1.3/records.md) and [195 aliases](docs/sdk-7.1.3/variants.md) as operations need them. Verify the outer envelope separately. |
| [Native core](docs/sdk-7.1.3/core-index.md) | Classify the 357 commands, 158 responses and 110 events by reachability, platform and backend. The [405 parser alternatives](docs/sdk-7.1.3/raw.md) include aliases, conditional branches and capabilities outside the generated SDK. Identify internal cases and explain exclusions. |

## First change

**Build the full [`APIGetChat` request](docs/sdk-7.1.3/commands.md#apigetchat) offline.** The [`api_get_chat` helper](docs/sdk-7.1.3/helpers.md#chats-and-custom-data) takes only type, ID and count and returns just `chat`. Compare the helper only for that subset. Keep user, exact target and navigation available through the typed operation.

1. Add `history.blood` and `history_tests.blood` beside `chat_ref.blood`. Bind a synthetic profile and session to each request. Keep that context outside the local command, which relies on the active user.
2. Pair a `ChatRef` with a [page](docs/sdk-7.1.3/variants.md#chatpagination), optional content tag and optional search. All five page modes take a count. Only `before`, `after` and `around` take an item ID. Keep IDs signed and 64-bit through formatting and JSON decoding.
3. Exercise all 25 target and page combinations. Check the maximum ID, overflow, Unicode, spaces, omitted and empty search, and a command-like search string. Preserve the order of content, page and search. Reject embedded NUL and flag lossy trailing whitespace at the [parser boundary](docs/sdk-7.1.3/raw.md#input-boundaries).

Use these [declaration-derived examples](docs/sdk-7.1.3/syntax.md#worked-history-trace) as expected local text. No host permissions or external SDK are needed.

| Request | Expected local command |
| --- | --- |
| Last 20 items for contact 42 | `/_get chat @42 count=20` |
| Initial 20 items in group 42 | `/_get chat #42 initial=20` |
| Member 17's support thread before item 81 | `/_get chat #42(_support:17) before=81 count=20` |
| Same page with a text filter and literal search | `/_get chat #42(_support:17) content=text before=81 count=20 search=/help now` |

Then demonstrate three outcomes with bounded synthetic inputs.

- **Accepted page.** Decode [`apiChat`](docs/sdk-7.1.3/messages.md#response-apichat) with its user, chat info, ordered items and statistics. Test both absent `navInfo` and present `afterUnread` and `afterTotal`, including zero.
- **Wrong scope.** Check the session, user, target kind and ID before exposing any item. For a group, inspect [`groupChatScope`](docs/sdk-7.1.3/records.md#chatinfo_group) and the [optional member](docs/sdk-7.1.3/records.md#groupchatscopeinfo_membersupport). Distinguish a public group, support without a member and support for a specific member. Reject a missing or different requested member, a stale session and a page from another profile with the same local chat ID. Never fall back to the public group.
- **Failure.** Distinguish an [outer `error`](docs/sdk-7.1.3/native.md#request-and-event-envelopes), a `chatCmdError` result, an unexpected tag and malformed input. Keep `chatError` on the event path. The two singular tags are generated declarations with no matching native constructors. Label those fixtures accordingly.

**Stop expanding the formatter until the local engine can execute this read.** Stage 1 establishes encoding, decoding and scope checks only. Stage 3 owns query results and changes to stored attention.

## Architecture

Keep one library while the boundaries settle. Introduce a module when a working path needs it. Each row describes a proposed responsibility.

| Boundary | Responsibility | Invariant |
| --- | --- | --- |
| Public SDK | Typed operations, client and bot lifecycle, event subscriptions, typed errors | A caller can distinguish local completion, delivery and a later event. |
| Compatibility | Translate local command text, response envelopes and event payloads | Typed and raw requests share authorization and execution. Local command text never goes to a relay. |
| Chat engine | Profiles, contacts, chats, group roles, message state, permissions and history | Every operation carries the owning profile and exact conversation scope. |
| Messaging agent | Persistent connections, send and receive state, retries, acknowledgments and reconnection | Retrying work must preserve the logical operation and its scope. |
| Protocol clients | Negotiate supported versions and encode and decode bounded SMP, chat and XFTP messages | Unknown or unsupported inputs cannot silently trigger another operation. |
| Storage and host services | Transactions, protected storage, clocks, randomness, network I/O and shutdown | Deterministic tests can substitute each service. Secrets stay outside diagnostics. |

Keep a single owner for each mutable profile session. Route typed requests and incoming events through bounded queues. Persist the changes a successful response promises before emitting it. If delivery is uncertain, expose that state and reconcile it after reconnect. Cancel and drain outstanding work before closing a store. A slow subscriber must have a defined recovery path when it falls behind.

Separate **local IDs**, **protocol identifiers** and **test aliases**. A local group ID is meaningful only with its owning profile. The other peer can assign a different ID to the same conversation. Use explicit mappings in comparisons and never identify a peer by display name.

Bind incoming work to the session that received it. [Eight event tags](docs/sdk-7.1.3/events.md#transport-services-remote-control-and-errors) lack a required top-level `user`. Keep transport notices at session scope. Require a verified association before routing anything to a profile or conversation. Switching the active user must never redirect a queued event, reply or write.

## Build order

Stage numbers match the [command families](docs/compatibility.md#capability-map). Start the feasibility checks alongside the offline request. Continue in-memory work if a provider is missing. Durable recovery and external messaging each require their own working dependencies.

### 1. Offline history

Completed offline on 2026-12-28. Keep the [first change](#first-change) covered by the [native matrix and rejection cases](history_tests.blood). The [evidence record](docs/compatibility.md#offline-history) links the reference declarations and observed outcomes. Keep the default suite offline.

### 2. Blood dependencies

Completed the [feasibility checks](#feasibility-checks) on 2026-12-28. See [results and provider decisions](docs/feasibility.md) for the Windows and Linux probes, simulated crash outcomes and remaining security blockers. Repeat the affected checks when the pin, dependency or target changes.

### 3. Local engine and recovery

Completed locally on 2026-12-28. The [controller](local_engine.blood) uses a single synchronous poller. There are no background workers to join in this stage. The [query](local_history.blood) and [protected store](local_store.blood) share one state. See [recovery evidence](docs/local-engine.md#protected-recovery) for the limits of this implementation. Repeat shutdown and outstanding-work checks when the relay worker exists.

1. **Execute history in memory.** Seed synthetic profiles with overlapping IDs. Select the active user, authorize the exact target and query ordered pages. Check filters, navigation, unread counts, item details, read markers and deletion. Recheck ownership before committing changes.
2. **Exercise the [support read](docs/sdk-7.1.3/raw.md#history-and-tags).** When the returned member has support data, count consecutive `rcvNew` items from that member at the end of the returned page. Stop at the first other item. If `memberAttention` differs, persist the correction and return updated group and member data. Test a truncated page, a run of zero, unchanged attention, missing support data and an interrupted write. Keep this distinct from marking items read.
3. **List chats separately.** A failed preview can produce a `chatErrors` event alongside an `apiChats` result containing the successful previews. Show both outcomes without losing successful entries or misreporting a complete list.
4. **Add protected persistence.** Cover [migration and open](docs/sdk-7.1.3/native.md#opening-a-store) for chat and agent state, exclusive ownership, and a durable inbox and outbox. Recover from an interruption between writes. Reopen and verify page order, attention, read state and pending work independently.
5. **Exercise the [controller lifecycle](docs/sdk-7.1.3/helpers.md#controller-lifecycle).** Open, fetch or create the active user, then start. Test an already-running session and [effective startup flags](docs/sdk-7.1.3/syntax.md#differences-to-retain). Allow one receive loop. On shutdown, stop, settle waits, join workers and close. A failed stop leaves the store open. Preserve a retry path after failed stop or close and verify that another owner cannot enter prematurely.

### 4. Relay and agent

Use the [protocol references](docs/compatibility.md#protocol-references) to build the smallest authenticated SMP connection, queue lifecycle and agent session needed for an invitation. On a disposable relay, verify negotiated versions, effective server settings, reconnect and outstanding acknowledgments. Reject changed endpoint identity and unsupported versions. Check that retries resume the same operation after reopening.

### 5. Direct conversations

Exchange invitations and text, reload history and restart in the [first peer demonstration](#first-peer-demonstration). Exercise both roles. Distinguish [`newChatItems` returned to the sender](docs/sdk-7.1.3/messages.md#response-newchatitems) from [the event](docs/sdk-7.1.3/messages.md#event-newchatitems) and the recipient's history.

Test the [ambiguous connection routes](docs/sdk-7.1.3/raw.md#ambiguous-routes) before adding convenience methods. Bare `/connect` or an omitted prepared link can select invitation creation. Require an explicit intent. [`Connect.incognito` and `APIRejectContact.notify`](docs/sdk-7.1.3/syntax.md#differences-to-retain) are absent from the generated text. Verify both options at the peer and reject any requested guarantee the engine cannot honor.

### 6. Client and bot behavior

- **Profiles and helpers.** Expand identity, preferences, prepared connections, addresses, custom data, edits, deletion, reactions, batches, quotes and timers. Check [address setup before profile synchronization](docs/sdk-7.1.3/client.md#profile-and-address-synchronization). Compare [helper return values](docs/sdk-7.1.3/helpers.md#messages-and-files) with full results. Reject any shorthand that would discard support scope.
- **Dispatch.** Follow [event order](docs/sdk-7.1.3/client.md#event-dispatch). Resolve eligible connection waits, then run exact-tag handlers. Only incoming `rcvMsgContent` in `newChatItems` enters message dispatch. Try a direct reply waiter first, then command handlers, then message handlers. The first match runs through middleware. Exercise filters, utilities, batch ordering, callback failures and a paused subscriber.
- **Waits.** The [reference queues](docs/sdk-7.1.3/client.md#connection-and-reply-waits) match connections by arrival order and direct replies by contact ID. Test simultaneous links, reused IDs, unsolicited messages, timeouts, cancellation and late arrivals. Expose ambiguous matches and prevent cross-profile delivery. Ending a wait cannot retract an accepted send.
- **Services.** Enable requests explicitly. Use the incoming `requestId` to respond and the accepted `connectionId` to match [`serviceReplySent`](docs/sdk-7.1.3/events.md#transport-services-remote-control-and-errors). Verify receipt at the requester.

### 7. Groups and channels

Cover invitations, links, approvals, membership, support, moderation, public groups, relays and domains. Compare [roles visible in records with assignable roles](docs/sdk-7.1.3/syntax.md#role-and-scope-limits). Test stale permissions and verify private delivery with an owner, intended member and uninvolved observer.

Include [`api_accept_member_contact`](docs/sdk-7.1.3/raw.md#member-contact-acceptance) even though the generated lists omit the command and result. Confirm `memberContactAccepted`, the helper's returned contact, rejection of a repeated acceptance and the chat-info update on connection failure.

### 8. Files and media

After direct delivery works, this can proceed alongside groups. Implement XFTP, attachment state, [encrypted file and image helpers](docs/sdk-7.1.3/native.md#files-and-images) and media metadata. The [receive helper](docs/sdk-7.1.3/helpers.md#messages-and-files) sets relay approval to true. Require explicit authorization and test refusal. Distinguish [acceptance, start and completion](docs/sdk-7.1.3/events.md#files). Compare bytes both ways, preview limits, existing destinations, interruption, cancellation races, restart and cleanup.

### 9. Raw operations, remote control and platforms

Reconcile the [native index](docs/sdk-7.1.3/core-index.md) with the implemented paths. Cover network configuration, remote pairing, refused verification, revocation, timeout and shutdown. Distinguish a scoped read such as `/_get tags` from a host mutation such as `/_temp_folder`. Keep unauthorized store queries, process control and extension hooks inaccessible. Record every unsupported route and its effect on parity.

Exercise each [reference backend and platform](docs/sdk-7.1.3/native.md#native-loader-and-installation) separately. Normal resolution lists SQLite on Windows x64, Linux x64 and arm64, and macOS x64 and arm64. PostgreSQL is limited to Linux x64. Record published availability, successful open and recovery as separate observations.

### 10. Release assessment

Reproduce the build from a clean checkout with the official engine absent. Repeat interoperability, restart and load tests. Review dependency provenance, security, licensing and distribution. Prepare a version-specific support record using the [completion criteria](#what-counts-as-complete).

## Feasibility checks

Run these early, before accumulating features that depend on an unproven foundation. Keep all probes, harnesses and generated source in Blood.

- **Decoding.** Exercise `std.json` on the history fixtures. Check exact 64-bit IDs, missing fields, unknown variants, malformed envelopes and input limits. Bound page size, nesting and work before accepting untrusted data.
- **Transport and scheduling.** On the pinned Windows compiler, open and close a loopback connection, handle split reads and a stalled peer, cancel outstanding work and return to idle. Check that a full queue or blocked receive cannot strand a worker during shutdown. Repeat on Linux. [Windows support is experimental](https://github.com/anomalyco/blood/blob/v0.0.25/README.md).
- **Security providers.** Map the targeted protocol versions to available Blood implementations for authenticated transport, secure randomness, key handling, message protection and encrypted storage. Check provenance, review status and published interoperability vectors. The [Blood 0.0.25 release notes](https://github.com/anomalyco/blood/releases/tag/v0.0.25) warn that its crypto and TLS libraries are unaudited. Treat this as a production blocker. Keep work on synthetic fixtures or isolated labs. Never substitute plaintext, skip verification or implement new primitives to get a successful demo.
- **Storage.** Demonstrate atomic commit, rollback, exclusive profile ownership, reopen after interruption, schema evolution and bounded history paging. Use an in-memory Blood store for deterministic behavior first. Validate each durable backend separately. The reference offers SQLite and PostgreSQL on different target sets. Track any unsupported combination.
- **Dependencies.** Review source and transitive requirements before adding a package. A Blood API over a foreign implementation fails the project rule. When no suitable implementation exists, record the missing capability, affected milestones and the smallest evidence needed to reconsider it.

## First peer demonstration

Use one isolated SMP relay, one Vena Core client and one separately running official peer. Give each participant its own disposable identity and store. Establish the same scenario between two official peers first to distinguish a broken fixture from an implementation difference.

1. Record both client builds, relay version, negotiated versions, OS and scenario. Keep invitations and raw traffic ephemeral.
2. Create an invitation on the official side and join from Vena Core. Confirm the intended contact and readiness on both sides. Exchange distinct synthetic text in each direction. Record the sender's local outcome, match the receiver's event to the correct profile and independently reload the receiver's history. On Vena Core, use the history path from stage 3.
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
| History with 1,000 and 100,000 synthetic items | Median and p95 page latency, allocations and peak memory by page mode | Same scope, ordered item IDs, filters, navigation and unread counts |
| Member support with and without an attention correction | Page latency and committed writes, resetting the starting state for each run | Same returned member state and stored attention after reopening |
| Burst of 1,000 direct messages | Throughput, p50/p95/p99 latency, queue depth and recovery time | No missing or duplicate logical items after reconnect |
| Group updates and a large file transfer | Time to visible change, bytes per second and peak memory | Correct recipients, permissions and byte-for-byte file equality |

These are proposed workloads. Compare the same operation on the same machine, with warmup separated, repeated paired runs and raw sample counts. Report SDK overhead separately from end-to-end latency. Change one thing at a time. A faster result obtained by dropping work, changing security or relaxing durability is invalid.

## What counts as complete

A release can claim full capability parity only for the named reference version, platforms and backends. For each operation, keep the [evidence](docs/compatibility.md#how-to-record-a-result) at the level demonstrated.

| Evidence | What it establishes |
| --- | --- |
| Source declaration | Expected inputs, defaults, execution branches and possible outcomes. |
| Local exercise | The tested Blood path and its success and failure behavior. Mark synthetic fixtures separately from comparisons with an official run. |
| Peer observation | What each independent participant actually received or was prevented from receiving, for the named builds and roles. |
| Restart observation | What persisted, resumed or was deduplicated after a clean stop or interruption. |

Reconcile every [capability family](docs/compatibility.md#capability-map), helper and reachable raw operation with its applicable results, errors, event order, side effects and recovery cases. Document deliberate differences, unsupported combinations and inconclusive comparisons. If a required behavior is missing or unverified, claim only the verified subset.

Track protocol interoperability, feature coverage, security review and performance separately. Before any production recommendation, resolve open security blockers and have the integrated design and implementation reviewed independently. A recommendation to release is separate from permission to publish.
