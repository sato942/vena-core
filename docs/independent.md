# Local client operations

[Plan](../PLAN.md#build-order) · [Compatibility](compatibility.md) · [SDK reference](sdk-7.1.3/README.md)

The live relay is on hold pending [compatible providers](feasibility.md#provider-decisions). This record follows each independent part of stages 5 through 9. Test inputs are synthetic. Full stage completion still requires the original peer, restart and platform checks. Stage 10 remains open.

## Stage 5 · Connection intent and message batches

[ConnectionIntent](../connections.blood) selects invitation creation, a target, a prepared link, prepared contact or group, contact via address, or rejection. Call `LocalEngine.connection_command` with a running session. Existing chat destinations require the exact registered scope. The output is sensitive local controller text. No link is opened. Prepared links are checked as tokens, without validating their contents. Optional prepared messages and group owner options remain outside this subset.

The [pinned parser](sdk-7.1.3/raw.md#ambiguous-routes) can turn an omitted target into invitation creation. Empty and whitespace-bearing tokens fail, as do bare option tokens in a target. The [generated commands](sdk-7.1.3/syntax.md#differences-to-retain) omit the incognito flag on `Connect` and the notify flag on rejection. Requests for those guarantees fail explicitly.

[LocalEngine.decode_send and decode_event](../client_events.blood) decode separate [response](sdk-7.1.3/messages.md#response-newchatitems) and [event](sdk-7.1.3/messages.md#event-newchatitems) envelopes. The caller identifies the source. A send result requires outgoing message content for one chat. Event batches can mix registered scopes, incoming and outgoing items, and system records. Nested message text and preview text remain distinct. Both paths preserve the original item. A malformed or unauthorized item rejects the entire batch. A connection event requires a registered direct chat. These projections establish no remote receipt.

[Native cases](../client_events_tests.blood) exercise explicit command choices, option refusal, ordered batches, member support isolation, inactive users, duplicate fields, remote envelopes and stale receive leases. Live invitation exchange in both roles, actual delivery and redelivery after restart are deferred.

## Stage 6 · Local client and bot behavior

Use [LocalEngine.start_dispatch](../client_waits.blood) to acquire the only receive lease. Decode a batch with that receiver and call [dispatch](../client_dispatch.blood) with monotonic milliseconds and a synchronous visitor. The visitor uses registration IDs and item indexes. Release the lease with `finish`, including during a pending stop. Pausing returns `PendingWork` before consuming any item. The caller keeps the batch and can advance time independently with `expire`.

- [Dispatch order](sdk-7.1.3/client.md#event-dispatch) resolves contact candidates, invokes all exact event handlers, then visits incoming message content in order. Direct reply candidates take priority over case-sensitive commands, followed by ordinary handlers. The first match wins. Middleware enters in registration order and leaves in reverse. A failed predicate stops that batch. Callback failures are counted without payloads. Exact text, content, chat kind, group, contact and exact target filters combine. A predicate visitor can add application conditions.
- [Waits](sdk-7.1.3/client.md#connection-and-reply-waits) use FIFO within the receiver for connections or per direct contact for replies. Register before submitting. Mark acceptance separately to start the timeout. Cancellation and expiry report prior acceptance. A candidate exposes the count of eligible waits. Even one candidate could be unsolicited. A new receive lease invalidates old events. Limits are 256 waits, 128 handlers and 32 middleware registrations.
- [Service replies](../client_services.blood) require explicit startup enablement. The request supplies `requestId`. Only the matching synchronous call can supply the accepted `connectionId`. A subsequent userless `serviceReplySent` must match that ID and source lease. Outstanding service slots are bounded to 128. A sent event cannot establish requester receipt.
- [Bot setup](../bot_profile.blood) computes the next local action using a fresh address read before profile synchronization. After creation, read again. Compare settings before preparing the profile update. Omitted and empty command parameters remain distinct. [Utilities](../client_utilities.blood) preserve scoped reply targets, project public fields, merge one custom field, select a preferred link, check image prefixes and format labels. Keep labels and all payloads private.

[Dispatcher](../client_dispatch_tests.blood), [service](../client_services_tests.blood), [bot](../bot_profile_tests.blood) and [utility](../client_utilities_tests.blood) cases use synthetic sessions. No background poller, network service, live profile update, address publication, edit, reaction delivery or timer execution is implied. The callbacks are synchronous. Regex filters, replacement messages in middleware, structured welcome messages and complete event coverage remain open.

## Stage 7 · Group operations

[GroupRoster.prepare](../group_roles.blood) checks a trusted, session-bound snapshot for invitations, approvals, role changes, blocking, removal and moderation. Advance the revision whenever membership changes. `GroupAction.command` rechecks the revision, current actor and targets before producing local text. Batches reject invalid members together. Only a public group can issue group-wide operations. Moderation resolves authors from the exact stored conversation and requires higher authority. This is a local preflight. Only an authoritative peer can establish delivery and group effects.

The [role parser](sdk-7.1.3/syntax.md#role-and-scope-limits) accepts five of seven observed roles. The [approval path](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L2940-L2976) uses a [distinct threshold](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Internal.hs#L1396-L1399) that permits a moderator to approve up to member under the applicable review conditions. [Role changes](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3011-L3030), [blocking](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3101-L3112) and [removal](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3150-L3161) use separate checks. Channel roster changes require the owner. Relay targets and channel invitations or approvals remain unavailable. Roster signing and the server roster limit remain unverified.

[Member contact acceptance](../member_contact.blood) takes a trusted invitation mapping to a registered contact. It follows the [raw-only helper](sdk-7.1.3/raw.md#member-contact-acceptance). The local tracker accepts one matching contact result or records the direct chat-info update on the failure path. A failure update requires reconciliation. Reuse is refused within the lease. The tracker is transient. It cannot establish the remote invitation state after restart.

[Native cases](../group_roles_tests.blood) include stale authority, batch failures, channel restrictions, private support, disappeared items, wrong contact IDs, success, replay and failure updates. Peer membership, link and domain operations, delivery privacy and durable contact reconciliation remain open.

## Stage 8 · Receive consent and file observations

[IncomingFile](../incoming_file.blood) captures an incoming SMP or XFTP attachment from a decoded event. It binds the receive lease, profile, target, author direction, item, file ID, size and protocol. A prohibited offer fails. The [reference helper](sdk-7.1.3/helpers.md#messages-and-files) approves relays automatically. Vena requires a decision before returning any local receive text. Refusal leaves the original state intact. The caller can omit encryption and inline flags or select each explicitly. No supplied file name becomes a local path.

The [event catalogue](sdk-7.1.3/events.md#files) distinguishes acceptance, transfer start, completion, warnings, errors and cancellation. A cancel request remains pending until a terminal result. Repeated observations do not cause another transition. A late acceptance cannot move a started transfer backwards. Terminal outcomes cannot replace one another. A completion observation reports the supplied controller state only. No bytes were verified.

[Native cases](../incoming_file_tests.blood) cover refusal, approval, prohibited offers, repeated acceptance, sender cancellation, opposite race orders, mismatched tags, identities, support scope and stale leases. The tracker is transient. XFTP transport, encrypted file helpers, previews, destination checks, resume, actual cancellation and cleanup await their dependencies.

## Stage 9 · Local raw operations

[LocalCommands](../raw_commands.blood) belongs to one active receiver. Run `execute` inside a `LocalStore.transaction` for a protected store. The following is the entire accepted raw surface. Every other route in the [native index](sdk-7.1.3/core-index.md) remains unavailable to this executor, including SQL, host paths, shell and extension hooks, remote control and network mutations. No fallback forwards text to a different process or a relay.

| Input | Local behavior |
| --- | --- |
| `/_get chat` | Parse canonical `HistoryRequest.command` output only. Preserve the entire search remainder. Apply the typed engine's ownership, query, support attention and [filter limits](local-engine.md#history-selection). |
| `/_get item info` | Return the stored local item for the exact scope. Native version history and delivery details are outside this projection. |
| `/_read chat items` | Validate every ID before marking items read. Return the number changed. No receipt is sent. |
| `/_get tags` | Require the session's numeric user ID. `record_tags` accepts a [chatTags result](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L705-L707) with distinct [tag IDs](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Types.hs#L2242-L2247), text and optional emoji. |
| `/network` and `/net` | Return only a [recorded configuration](../network_settings.blood) from this receiver. [The native alternatives](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L6866-L6871) also include setters and reconnect. These are unavailable. |

Snapshots are in memory. Unobserved tags and network settings return `Unavailable`. A rejected update preserves the last accepted value. Do not log network configuration. This code cannot establish running host, proxy or relay policy. The [native tests](../raw_commands_tests.blood) compare all 25 raw and typed history cases, check canonical parsing, enforce the allowlist and verify marker rollback and persistence through a disposable store reopen. The tags and network results are synthetic. Pairing, remote sessions, real backend configuration, SQLite and PostgreSQL remain open.

## Stage 10 · Local load evidence

[History load test](../history_load_tests.blood) · [Measurement plan](../PLAN.md#performance). This exercise covers the direct in-memory history path. It excludes relay work, insertion, disk, encryption, startup and end-to-end delivery. The test creates ordered synthetic text rows with half unread, validates the state and checks the scope, all item IDs, text content type, unread flags, counts and navigation after each query. Last, before and after return 20 items. Around and initial take ten either side of the pivot and return 21. No filters were enabled.

On 2026-12-28 the Windows x64 worktree used Blood 0.0.25 in native release mode on an AMD Ryzen 9 9950X3D, Windows build 26100. Each cell uses 31 measured calls after three warmups. Timings are median and nearest-rank p95 in microseconds. Allocation counts and bytes are median per query. Peak process memory is the cumulative high-water mark sampled after each mode, including fixture setup. It cannot isolate an individual query.

| Rows | Page | Median µs | p95 µs | Allocations | Allocated bytes | Peak process bytes |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1,000 | Last | 0.2 | 0.3 | 11 | 3,784 | 5,279,744 |
| 1,000 | Before | 0.3 | 0.3 | 11 | 3,784 | 5,283,840 |
| 1,000 | After | 0.3 | 0.3 | 7 | 3,248 | 5,283,840 |
| 1,000 | Around | 0.9 | 1.0 | 10 | 3,520 | 5,283,840 |
| 1,000 | Initial | 1.6 | 1.7 | 10 | 3,520 | 5,283,840 |
| 100,000 | Last | 0.2 | 0.3 | 11 | 3,784 | 15,839,232 |
| 100,000 | Before | 22.0 | 22.2 | 11 | 3,784 | 15,839,232 |
| 100,000 | After | 22.1 | 25.8 | 7 | 3,248 | 15,839,232 |
| 100,000 | Around | 84.3 | 86.3 | 10 | 3,520 | 15,839,232 |
| 100,000 | Initial | 150.6 | 153.2 | 10 | 3,520 | 15,839,232 |

To reproduce, create `.check` at the root and set `VENA_HISTORY_METRICS=1` and `BLOOD_NO_VERDICT_CACHE=1` for `blood test --engine native --release -k "offline history load"`. The opt-in run replaces the ignored `.check/history-load.tsv` with aggregate results. Default tests check the pages once without writing a report. This is a single-machine baseline. Submicrosecond observations are sensitive to clock resolution. There is no comparison with an official engine.

### Release boundary

The manifest pins Blood 0.0.25, declares no external dependencies and grants no production host capabilities. The [opt-in probes](feasibility.md#run-the-probes) are a separate package. The release assessment remains open for peer interoperability, independent security review, durability and load tests beyond history, licensing, other platforms and distribution. No release or publication is authorized by these results.

### Verification on 2026-12-28

The table records the cumulative native development suite from an isolated copy of each Git index on Windows x64. Each copy excluded the uncommitted Stage 4 files. Check and lint passed at each checkpoint. These commits complete the indicated local work only.

| Commit | Independent work | Tests passed |
| --- | --- | ---: |
| `89295e4` | Connection intent and message envelopes | 32 |
| `6cc13c5` | Dispatch, waits, service matching and bot setup | 43 |
| `64c7f68` | Group permissions and member contact outcomes | 47 |
| `7b184ab` | Receive consent and attachment state | 51 |
| `ec4f643` | Local raw operations and scoped snapshots | 57 |
| `28fba3d` | History load scenarios | 58 |

A fresh local clone of `28fba3d6c82370e61c2f927f186e8329a9bd1d50` contained only Blood source, project documents, the reference JSON and Git metadata. Using separate fresh compiler caches with verdict caching disabled, `blood test --engine native --release` passed 58 of 58 on Windows x64 and Debian x64 under WSL. Both used Blood 0.0.25, store vintage `e480e909`. Both passed `blood check` and `blood lint` with zero findings. The clone remained clean. This establishes independence from the Stage 4 worktree and an in-tree official engine. The installed SDK was never invoked.

With the held changes present, the root suite passed 96 of 96 on Windows in native development and release modes and on Debian under WSL in native development mode. Both passed check and lint. The additional 38 cases cover the 37 relay tests and the schema 2 migration. The committed checkout retains the Stage 3 store format. Keep disposable snapshots from the uncommitted schema 3 work separate. The nested probe package is outside these counts.
