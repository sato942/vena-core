# Vena Core progress

**51% overall · 42 of 83 milestones verified** · 30 December 2026

[Stage summary](README.md#project-progress) · [Development queue](PLAN.md#remaining-work-independent-of-stage-4) · [Verification record](docs/compatibility.md#implementation-audit) · [Maintenance rules](AGENTS.md#maintain-the-progress-tracker)

The goal is to create a profile, communicate with an official SimpleX peer and recover after restart. **Live integration is on hold.** The next independent task is [forwarding rich links from ordinary groups into direct chats](#5-direct-conversations).

## How to read the percentages

Each checkbox represents one milestone from the [ten-stage plan](PLAN.md#build-order). A check applies only to the behavior described on that line. A supplied response can establish local behavior. A delivery claim requires independent evidence from a peer.

Each milestone has equal weight. Divide the number checked by the total in the stage. For the overall figure, pool the counts across all ten stages, including blocked work. Round to the nearest whole percent, with halves rounded up. Award 100% only when every milestone in scope has evidence.

Milestones vary in size. This shows how many planned outcomes have been demonstrated. It cannot predict remaining effort, percentage of SDK parity or production readiness. The [release criteria](PLAN.md#what-counts-as-complete) still apply.

## 1. Offline history

**67% · 4/6** · [Scope](PLAN.md#1-offline-history) · [Decoder evidence](docs/compatibility.md#offline-history)

- [x] Distinguish contacts, groups, notes and both support scopes even when [numeric IDs overlap](src/engine/chat_ref_tests.blood).
- [x] Format all [25 target and pagination combinations](src/engine/history_tests.blood), including filter and search placement.
- [x] Decode [empty and populated pages](docs/compatibility.md#offline-history) with exact IDs, statistics and optional navigation.
- [x] Reject [stale sessions, wrong scope, conflicting records and malformed replies](src/engine/history_tests.blood).
- [ ] Validate the remaining nested history records against the [pinned types](docs/sdk-7.1.3/records.md).
- [ ] Compare pages, errors and helper results with an isolated official controller.

## 2. Blood dependencies

**67% · 4/6** · [Scope](PLAN.md#2-blood-dependencies) · [Probe results](docs/feasibility.md#stage-2-results)

- [x] Verify the [locked regex dependency](docs/feasibility.md#message-filter-dependency) and its permissions on both target platforms.
- [x] Demonstrate [loopback reuse and task cancellation](probes/transport_tests.blood) on Windows and Debian.
- [x] Exercise [exclusive locks, protected replacement and explicit migration](probes/storage_tests.blood) with synthetic data.
- [x] Recover a complete old or new snapshot across the [176 simulated storage outcomes](docs/feasibility.md#stage-2-results).
- [ ] Verify the required Blood storage providers against the [backend requirements](docs/feasibility.md#provider-decisions) on supported platforms.
- [ ] Demonstrate compatible Blood providers for the outstanding [transport, agent and file protection needs](docs/compatibility.md#open-dependencies) with reference vectors.

## 3. Local engine and recovery

**63% · 5/8** · [Scope](PLAN.md#3-local-engine-and-recovery) · [State and storage](docs/local-engine.md)

- [x] Isolate [profiles, sessions and receive leases](src/engine/local_engine_tests.blood) by owner and generation.
- [x] Execute [scoped history queries](src/engine/local_history_tests.blood) and persist read markers and support attention.
- [x] Recover [history and both pending queues](src/engine/local_store_tests.blood) together after reopening or interrupted publication.
- [x] Require explicit [schema migration](docs/local-engine.md#conversion-to-schema-28) and reject damaged or incorrectly scoped stores.
- [x] Preserve confirmed [user changes](src/users/user_store_tests.blood) and [profile settings](src/profiles/profile_store_tests.blood) across restart.
- [ ] Reconcile uncertain user changes after restart, including a remaining roster of hidden users.
- [ ] Demonstrate shutdown with active workers and outstanding writes.
- [ ] Verify recovery after real power loss and protection against restoring an older snapshot.

## 4. Relay and agent

**29% · 2/7** · **Live work is on hold.** [Dependencies](PLAN.md#stage-4-blood-dependencies) · [Live prerequisites](docs/relay.md#live-prerequisites)

- [x] Inspect supplied [handshakes](docs/relay.md#endpoint-and-handshake) and [full invitations](docs/relay.md#full-invitation-inspection) offline.
- [x] Simulate [signed queue creation, subscriptions, retries and settlement](src/relay/smp_receiver_tests.blood) with disposable identities.
- [ ] Authenticate a disposable official relay and verify the required session binding.
- [ ] Exchange protected SMP blocks with the official relay.
- [ ] Complete agent key agreement for each supported negotiated mode.
- [ ] Demonstrate live queue creation, subscription, receipt and acknowledgment.
- [ ] Reconnect with pending acknowledgments and verify retry and queue retirement.

## 5. Direct conversations

**64% · 7/11** · [Scope](PLAN.md#5-direct-conversations) · [First peer demonstration](PLAN.md#first-peer-demonstration)

- [x] Prepare [connections](docs/independent.md#connection-plans) and reconcile supplied [contact decisions](docs/independent.md#recovering-direct-contact-decisions).
- [x] Apply [text batches and replies](docs/independent.md#direct-text-batches) with collision and replay checks.
- [x] Record [incoming batches](docs/independent.md#receiving-direct-batches) and reconcile [partial outcomes](docs/independent.md#partial-direct-results).
- [x] Preserve [edit history](docs/independent.md#retained-edit-history) and check [delayed changes](docs/independent.md#checking-delayed-direct-edits).
- [x] Apply scoped [deletion](docs/independent.md#direct-deletion), [reactions](docs/independent.md#direct-reactions) and [timed expiry](docs/independent.md#running-direct-expiry).
- [x] Create, edit, forward and remove [local notes](docs/independent.md#local-notes).
- [x] Forward rich links [between direct chats](docs/independent.md#forwarding-direct-links) and [into ordinary groups](docs/independent.md#forwarding-direct-links-into-ordinary-groups).
- [ ] Forward rich links from ordinary groups into direct chats with author, mention, replay and recovery checks.
- [ ] Handle remaining rich content, live edits and out-of-order reconciliation in the [independent queue](PLAN.md#remaining-work-independent-of-stage-4).
- [ ] Exchange invitations and messages with an official peer, with each side acting as inviter.
- [ ] Confirm exactly one recipient history item after offline delivery, reconnect and interruption during a send.

## 6. Client and bot behavior

**44% · 4/9** · [Scope](PLAN.md#6-client-and-bot-behavior) · [Client contract](docs/sdk-7.1.3/client.md)

- [x] Route supplied events across the [54 SDK event tags](docs/independent.md#receive-a-supplied-event).
- [x] Apply [message filters](src/client/client_pattern_tests.blood) and preserve original events through [middleware](src/client/client_middleware_tests.blood).
- [x] Exercise ordered [waiters](src/client/client_dispatch_tests.blood), [bounded subscriptions](src/client/client_subscriptions_tests.blood) and [shutdown](src/client/client_shutdown_tests.blood).
- [x] Prepare [bot profiles](src/client/bot_profile_tests.blood) and track [service responses](src/client/client_services_tests.blood) with supplied outcomes.
- [ ] Complete profile, address, sharing, welcome and domain operations for the pinned SDK.
- [ ] Validate remaining nested event payloads and compare complex filter behavior with the reference.
- [ ] Demonstrate a cancellable asynchronous receive loop and iterator under backpressure, timeouts and source failures.
- [ ] Reconcile uncertain service submissions after restart and confirm actual receipt independently.
- [ ] Compare remaining helper results, callback ordering and client lifecycle behavior against the reference.

## 7. Groups and channels

**55% · 6/11** · [Scope](PLAN.md#7-groups-and-channels) · [Group operations](docs/independent.md#group-operations)

- [x] Review [rosters and member authority](docs/independent.md#reviewed-group-members) and invalidate them after relevant events.
- [x] Apply supplied [group creation and profile updates](docs/independent.md#group-creation-and-profile-updates) and check [group links](docs/independent.md#group-links).
- [x] Handle supplied [membership changes](docs/independent.md#group-invitations-and-membership) and [member contact decisions](docs/independent.md#member-contacts).
- [x] Process [ordinary sends](docs/independent.md#ordinary-group-sends), [incoming messages](docs/independent.md#receiving-ordinary-group-messages), [mentions](docs/independent.md#composing-group-mentions) and [edits](docs/independent.md#ordinary-group-edits).
- [x] Verify scoped [support sends](docs/independent.md#private-support), [lists, reads and deletions](docs/independent.md#private-support-results).
- [x] Check supplied [public creation](docs/independent.md#public-group-creation), [channel changes](docs/independent.md#channel-profile-updates) and [posting permissions](docs/independent.md#posting-to-public-groups-and-channels).
- [ ] Handle incoming private support batches, changing scope and larger histories.
- [ ] Reconcile unresolved creation and relay requests, account-specific links and business profile variants.
- [ ] Resolve remaining moderation and invitation cases, including concurrent and replaced member contacts.
- [ ] Verify domains, sender identity and post signing with independent evidence.
- [ ] Confirm delivery, withheld content and privacy separately for each peer role.

## 8. Files and media

**44% · 4/9** · [Scope](PLAN.md#8-files-and-media) · [Incoming transfers](docs/independent.md#incoming-files)

- [x] Match [file, image, video and voice records](docs/independent.md#outgoing-attachments) and explicitly paired partial results.
- [x] Bind [captions](docs/independent.md#direct-attachment-captions) and [forward approvals](docs/independent.md#direct-attachment-forwarding) to reviewed media.
- [x] Require a separate [receive decision](docs/independent.md#incoming-files), destination and [deadline check](src/files/file_timing_tests.blood).
- [x] Reopen [transfer journals](src/files/file_store_tests.blood) and recover after [interrupted publication](src/files/file_interruption_tests.blood).
- [ ] Recover uncertain submissions and handle group timers, redirects, inline transfers and per-recipient changes.
- [ ] Complete restricted link detection and remaining live and channel media variants.
- [ ] Verify safe byte publication, destination aliases and cleanup in disposable directories.
- [ ] Protect, transfer and resume files through a relay.
- [ ] Verify received bytes, cancellation and access independently at the other peer.

## 9. Raw operations, remote control and platforms

**38% · 3/8** · [Scope](PLAN.md#9-raw-operations-remote-control-and-platforms) · [Native boundary](docs/sdk-7.1.3/native.md)

- [x] Execute the [25 scoped raw history cases](src/commands/raw_commands_tests.blood), item reads and markers locally.
- [x] Bind supported [raw message and group requests](docs/independent.md#local-raw-operations) to the same review as typed requests.
- [x] Read [network settings as scoped snapshots](src/commands/raw_commands_tests.blood) without mutating the host.
- [ ] Reconcile the remaining reachable [native parser branches and aliases](docs/sdk-7.1.3/raw.md) against the typed interface.
- [ ] Validate configuration changes, server discovery and rollback.
- [ ] Model pairing, denial, timeout and revocation locally.
- [ ] Verify remote sessions and revocation with official peers.
- [ ] Demonstrate the supported operating system and database combinations against the reference.

## 10. Release assessment

**38% · 3/8** · [Scope](PLAN.md#10-release-assessment) · [Completion criteria](PLAN.md#what-counts-as-complete)

- [x] Match the [15 pinned SDK modules](docs/sdk-7.1.3/README.md#module-audit) and inventory the [command, response and event contracts](docs/compatibility.md#reference-contract).
- [x] Verify [independent native builds](docs/compatibility.md#implementation-audit) on Windows and Debian, including the isolated build.
- [x] Measure [local history latency and allocation](docs/independent.md#local-load-evidence) with 1,000 and 100,000 rows.
- [ ] Reconcile every required feature, helper and raw operation with its documented differences and applicable local, peer and restart evidence.
- [ ] Repeat clean builds and recovery checks for the intended release revision on the declared targets.
- [ ] Measure the [remaining workloads](PLAN.md#performance) and compare equivalent operations against the official implementation.
- [ ] Resolve production security blockers and complete independent review of the integrated design and implementation.
- [ ] Complete licensing, packaging and distribution review for the release candidate.
