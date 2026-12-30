# Vena Core implementation plan

[Project](README.md) · [Milestones](PROGRESS.md) · [Project layout](docs/guide.md#project-layout) · [Blood-only rules](AGENTS.md#blood-only) · [Compatibility record](docs/compatibility.md) · [SDK source map](docs/sdk-7.1.3/README.md) · [Reference names](docs/python-sdk-7.1.3.json)

[Current position](#current-position) · [Next work](#remaining-work-independent-of-stage-4) · [Stage 4 dependencies](#stage-4-blood-dependencies) · [Build order](#build-order) · [Performance](#performance) · [Implementation history](#implementation-history)

## Goal

Build a Blood SDK that can create a profile, communicate with an official SimpleX client and recover after restart. Compare capabilities with `simplex-chat==7.1.3` and `core-7.1.3.0`. Keep newer clients in a separate comparison. Vena owns its client engine and storage format. Desktop UI, server administration, Python import compatibility and reuse of an official database are outside the goal.

## Current position

**30 December 2026 · [49 of 83 milestones verified (59%)](PROGRESS.md) · Stage 4 live integration on hold.** The [group reader](docs/independent.md#groups-and-members-in-history-and-events) checks members across senders, quotes, moderation and support scopes. The next task is [complete history records](#next-change).

The [SDK](package.blood) and [probes](probes/package.blood) pin Blood 0.0.27. The [lockfile](package.lock) contains only Blood’s `regex` 0.1.0 from `v0.0.27`. Production capability grants are empty. Follow the [compiler checks](AGENTS.md#start-every-development-cycle-with-blood) when resuming development.

The [implementation audit](docs/compatibility.md#implementation-audit) records these passing counts **per platform** on Windows x64 and Debian x64 under WSL.

| Suite | Native development | Native release |
| --- | ---: | ---: |
| Offline SDK including relay files | 1,239 | 1,239 |
| Isolated SDK without relay code or sender/recipient state | 1,201 | 1,201 |
| Separate storage, scheduler and loopback probes | 5 | 5 |

Check and lint passed on both platforms. The [0.0.27 baseline](handover.md#compiler-upgrade) also covered the five guide examples, a Debian AddressSanitizer run and schema 34 recovery across compiler versions. The [schema 36 checks](src/messages/links/direct_card_edit_store_tests.blood) cover migration from schema 35, interrupted card edits and restart. Delivery to an official peer remains unverified.

## Remaining work independent of Stage 4

### Next change

**Validate complete history pages across all five supported targets.** Compare [AChat](docs/sdk-7.1.3/records.md#achat) and [ChatItem](docs/sdk-7.1.3/records.md#chatitem) with the current partial observations.

1. Check required fields on a complete supplied page, including user, chat, member, connection and item metadata. Keep the existing projection reader available.
2. Exercise omissions and malformed nested records across direct chats, groups, notes and both support scopes. Preserve opaque extension data only where supported.
3. Reconcile the offline history checklist with the pinned declarations. Keep the independent controller comparison separate.

### Later local work

Use synthetic inputs and disposable stores. The [build order](#build-order) describes what each stage already covers and which checks require a peer.

| Order | Remaining local work | Demonstration |
| --- | --- | --- |
| 1 · Stages 5–6 | Extend rich content, live edits and out-of-order reconciliation beyond the [covered direct cases](#5-direct-conversations). | Compare response variants, helper returns and event order. Reject stale changes, mixed scopes and repeated effects after reopen. |
| 2 · Stages 3 and 6 | Cover remaining profile, address, share, welcome, domain and contact variants. | Exercise concurrent changes, partial sends, repeated synchronization and recovery from uncertain results. Treat domain claims as supplied observations. |
| 3 · Stages 1 and 6 | Validate remaining nested history, event, group and transfer records. Compare filters, helpers, callback order and lifecycle behavior with the pinned client. | Reject malformed records before returning pages or dispatching events. Check Unicode and assertion differences, handler order and uncertain service submissions after restart. |
| 4 · Stage 7 | Resolve uncertain ordinary and public group creation, related relay requests after an allowance, account-specific links, business profiles and alternate profile size encodings. Extend moderation, member details and later invitations on established contacts. | Check withheld fields, role and identity changes, failure events, missing confirmations and abandoned attempts. Keep relay and signing claims unverified. |
| 5 · Stage 8 | Recover unresolved file submissions after restart. Cover group timers, restricted links, remaining live and channel media, redirects, inline transfers and per-recipient changes. | Exercise stale identities, unsupported metadata and retry. Check exclusive byte publication, path aliases and cleanup separately in private directories. |
| 6 · Stage 9 | Expand the scoped raw allowlist as typed operations land. | Compare raw and typed results, errors and stored effects. Keep host changes, SQL and process execution inaccessible. Track platform and backend support only where independently exercised. |
| 7 · Stages 2, 3 and 10 | Evaluate providers, power-loss recovery and rollback protection. Measure the [remaining local workloads](#performance) and review dependencies, licensing and packaging. | Compare identical fixtures and durability. Separate the 16 MiB snapshot limit from the 100,000-row memory run. Repeat clean builds and recovery at the intended release revision, including a build without relay files. |

As each family lands, update the [capability map](docs/compatibility.md#capability-map) against the [pinned inventory](docs/python-sdk-7.1.3.json). Record command formatting, local execution, decoding, restart and peer observations separately. Check all referenced tags and raw aliases before closing a family. Keep unsupported variants and missing providers visible.

**Still on hold.** Resume Stage 4 only when the [live prerequisites](docs/relay.md#live-prerequisites) are available in Blood. Authenticated SMP traffic, invitation exchange, recipient delivery, live service replies, peer permission checks, actual file transfer, remote pairing and end-to-end comparisons remain outside this queue. A local test cannot close a peer milestone.

## Stage 4 Blood dependencies

**Live integration remains on hold.** The first three threads cover complementary parts of relay authentication. One Blood API could satisfy several of them. A closed issue or merged PR alone cannot unlock the stage. Use the [live prerequisites](docs/relay.md#live-prerequisites) and [provider decisions](docs/feasibility.md#provider-decisions) to assess any candidate.

**Last attempt (Asia/Dubai)** 2026-12-30 · complete, seven threads checked. No new replies or linked changes affected the requirements. [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26) was current at the time of that check. The later [0.0.27 upgrade](docs/compatibility.md#implementation-audit) did not repeat the issue review.

| Blood issue and contribution | Status | Required for | Evidence needed in Blood |
| --- | --- | --- | --- |
| [#9193 Verification policy](https://github.com/anomalyco/blood/issues/9193) · [our comment](https://github.com/anomalyco/blood/issues/9193#issuecomment-8174898099) | Open | Relay authentication | Authenticate the relay on first contact with an explicit pinned policy. Reject a missing decision, bad chain or wrong pin. Preserve TLS handshake verification. |
| [#5896 Certificate fingerprint](https://github.com/anomalyco/blood/issues/5896) · [our comment](https://github.com/anomalyco/blood/issues/5896#issuecomment-8174905215) | Open | Relay authentication | Check the SHA-256 fingerprint of the second certificate in the presented leaf-first chain of two to four. Accept valid leaf rotation under the pinned identity. |
| [#2227 Peer inspection](https://github.com/anomalyco/blood/issues/2227) · [our comment](https://github.com/anomalyco/blood/issues/2227#issuecomment-8174907692) | Open | Relay authentication | Obtain the ordered peer certificates and authenticated leaf key from the same connection to verify the signed relay key. Only this part of the proposal is needed. |
| [#11358 Client Finished](https://github.com/anomalyco/blood/issues/11358) | Open | SMP session binding | Compare the session identifier with this connection’s client Finished `verify_data` after authentication. An exporter or the server Finished gives different bytes. |
| [#11360 XSalsa20-Poly1305 secretbox](https://github.com/anomalyco/blood/issues/11360) | Open | Protected SMP traffic | Verify standard vectors, then compare SimpleXMQ block protection in both directions, including key and nonce handling, padding and rejection of modified blocks. |
| [#11361 X448](https://github.com/anomalyco/blood/issues/11361) | Open | Agent invitations and key agreement | Verify the [RFC 7748 example](https://www.rfc-editor.org/rfc/rfc7748.html#section-6.2) and the agent’s encoded public keys. The initial relay handshake can be assessed independently. |
| [#11363 sntrup761](https://github.com/anomalyco/blood/issues/11363) | Open | Negotiated post-quantum mode only | Verify encapsulation and decapsulation against an independent peer in both directions. Leave this mode unavailable until verified. Never silently downgrade a session. |

**When to revisit Stage 4.** The pinned SimpleXMQ client selects the [identity certificate](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/src/Simplex/Messaging/Transport/Shared.hs#L29-L49), checks [the client Finished](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/src/Simplex/Messaging/Transport.hs#L370-L377) and verifies [the signed relay key](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/src/Simplex/Messaging/Transport.hs#L784-L795). Confirm these checks and protected blocks before attempting authenticated relay traffic. The [agent parameters](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/agent-protocol.md#L513-L519) distinguish required X448 keys from optional KEM data. Check the selected Blood toolchain and its dependencies against the [Blood-only rule](AGENTS.md#blood-only). Completion still requires the [official peer demonstration](#first-peer-demonstration), including reconnect and recovery.

**Daily review.** Follow the [single daily check](AGENTS.md#daily-stage-4-check). Replace the last attempt and update affected rows with dated links to relevant replies, changes, releases or local results. Keep a proposal, a merge, a published API, local verification and peer evidence distinct. A request for further information is actionable even if the issue remains open.

## How to measure parity

Track an operation from caller input to observable effects. Keep untested steps open even when a neighboring step works. The [source audit](docs/sdk-7.1.3/README.md#module-audit) matched 15 installed files to the published package revision. The application tag `v7.1.3` selects a different SDK.

| Reference | What to compare |
| --- | --- |
| [ChatApi](docs/sdk-7.1.3/helpers.md) and [signatures](docs/sdk-7.1.3/signatures.md) | The 56 `api_*` helpers include 50 generated operations, five compositions and one raw-only operation. Account for the six other public async methods and for client, bot, filter and utility behavior. |
| [Generated commands](docs/sdk-7.1.3/commands.md) | Compare all 75 input shapes, serialized text, parser branch, defaults and effective options. Include the 25 commands without a convenience method. |
| [Results and events](docs/sdk-7.1.3/messages.md) | Check 73 response and 54 event tags in separate contexts. Trace the required subset of 715 records and 195 aliases. Check the outer envelope independently. |
| [Native core](docs/sdk-7.1.3/core-index.md) | Classify 357 command, 158 response and 110 event constructors by reachability, platform and backend. The 405 parser alternatives include aliases and conditional paths. Record unsupported operations explicitly. |

## Architecture

The [root package](package.blood) is a single `vena_core` library. A trusted caller owns the engine, supplies registered scopes, events and clocks, and pairs commands with their responses. The caller can run a [receive loop](docs/independent.md#polling-a-supplied-source) and [expiry worker](docs/independent.md#running-direct-expiry). Neither opens a transport.

| Boundary | Implemented | Remaining integration |
| --- | --- | --- |
| Requests and results | [Local command text](src/engine/history.blood), [bounded JSON projections](src/client/client_events.blood) and a [small raw executor](src/commands/raw_commands.blood) | More typed operations, complete error paths and helper return semantics |
| State and recovery | [Profile and receiver ownership](src/engine/local_engine.blood), [history](src/engine/local_history.blood), [protected snapshots](src/engine/local_store.blood), [staged user changes](src/users/user_change.blood), [contact decisions](docs/independent.md#recovering-direct-contact-decisions), [outgoing invitations](src/groups/invitations/invitation_submissions.blood) and [service reservations](src/client/service_recovery.blood) | Unresolved file submissions, provider evaluation, power loss and rollback protection |
| Client behavior | [Polling](src/client/client_stream.blood), [dispatch](src/client/client_receive.blood), [waits](src/client/client_waits.blood), [subscribers](src/client/client_subscriptions.blood), [bot decisions](src/client/bot_profile.blood) and [group preflight](src/groups/group_roles.blood) | Remaining event payloads, callback ordering, live sources and independent confirmation of service receipt |
| Messaging agent | [Synthetic queue and acknowledgment transitions](docs/relay.md#queue-and-transaction-boundaries) | Authenticated transport, protected messages, delivery, reconnect and replay reconciliation |
| Attachments | [Reviewed sends](src/files/outgoing_file.blood), [destination checks](src/files/file_actions.blood), [scoped events](src/files/file_events.blood) and [durable jobs](src/files/file_journal.blood) | Exclusive publication, protected bytes, XFTP, file cleanup and peer confirmation |

Keep controller text separate from protocol bytes. A local ID belongs to its owner, profile and conversation. Use explicit aliases to compare peers that assign different IDs. Bind events to the lease that received them, particularly the [eight tags without a required user](docs/sdk-7.1.3/events.md#transport-services-remote-control-and-errors). Preserve uncertainty after a failed commit or interrupted send.

## Build order

Stage numbers correspond to the [capability map](docs/compatibility.md#capability-map). They describe feature families. The [progress tracker](PROGRESS.md) records the evidence for each stage. Use the [independent queue](#remaining-work-independent-of-stage-4) for execution order while Stage 4 is on hold.

### 1. Offline history

**Implemented for synthetic input.** [ChatRef](src/engine/chat_ref.blood) and [HistoryRequest](src/engine/history.blood) format all 25 combinations and decode both empty and populated supplied pages. The typed result keeps the user, item records, statistics and optional navigation. The [reference helper](docs/sdk-7.1.3/helpers.md#chats-and-custom-data) returns only the chat. The [boundaries](docs/compatibility.md#offline-history) include stale sessions, wrong owners, private scope, unknown directions, malformed JSON and error families. The [page structure and identity checks](docs/independent.md#item-directions-and-page-structure) and [nested item checks](docs/independent.md#history-and-event-records) run before returning a page. These include [groups and members](docs/independent.md#groups-and-members-in-history-and-events), [contacts](docs/independent.md#contacts-and-connections-in-history-and-events) and [users and note folders](docs/independent.md#users-and-note-folders-in-history-and-events). Checking complete SDK records and comparing with an official controller remain open.

### 2. Blood dependencies

**Five opt-in probes passed on both platforms.** [Transport tests](probes/transport_tests.blood) cover cancellation and loopback reuse. [Storage tests](probes/storage_tests.blood) cover exclusive handles, protected replacement, migration and [176 simulated outcomes](docs/feasibility.md#stage-2-results). The [locked regex package](docs/feasibility.md#message-filter-dependency) requires no host capabilities. Storage backends and the missing transport, agent and file protection [providers](docs/feasibility.md#provider-decisions) still need independent verification.

### 3. Local engine and recovery

**The [local engine](docs/local-engine.md) owns profiles, targets and one exclusive receive lease.** [History queries](src/engine/local_history_tests.blood) cover five targets and five page modes. The [store](src/engine/local_store.blood) publishes history, read markers, support attention and both pending queues in one [protected snapshot](docs/local-engine.md#protected-recovery) of at most 16 MiB. The full build also includes experimental relay records.

[Schema 36](docs/local-engine.md#conversion-to-schema-36) keeps observed cards in prior versions. Schemas 1–35 require explicit migration. Existing [invitation reservations](docs/local-engine.md#conversion-to-schema-35) and [batched reaction times](docs/local-engine.md#conversion-to-schema-34) survive migration. Older displays cannot establish a card identity.

[User changes](src/users/user_change_store_tests.blood), [contact decisions](docs/independent.md#recovering-direct-contact-decisions), [member-contact reservations](src/groups/member_contacts/member_chat_store_tests.blood) and [service replies](docs/independent.md#recovering-service-replies) have separate recovery paths. Reopen requires a new review. The dispatcher, its lease and outstanding command handles expire.

[Mixed results](src/messages/message_store_tests.blood) and [incoming batches](src/messages/direct/incoming_messages_store_tests.blood) preserve quoted media and transfer state in one publication. [Note publication](src/messages/notes/note_store_tests.blood) includes local file identities and contact attribution. [Note mutations](src/messages/notes/note_change_store_tests.blood) persist earlier bodies, observed stamps and retired item and file IDs. [Worker shutdown](src/engine/worker_shutdown_tests.blood) covers both commit and rejection of a pending application write. [Interruption tests](src/engine/local_store_tests.blood) exercise simulated failures. Physical power loss, rollback protection and official backends remain open.

### 4. Relay and agent

**On hold.** See the [seven Blood threads](#stage-4-blood-dependencies) for required and conditional capabilities. [Offline relay code](docs/relay.md) inspects offers and handshakes. Private tests simulate signing, queue creation, subscription, retries and retirement. The [live prerequisites](docs/relay.md#live-prerequisites) cover verified TLS evidence and client Finished, compatible block protection and agent key agreement. Keep this stage open until authenticated traffic, reconnect and outstanding acknowledgments have been observed on a disposable official relay.

### 5. Direct conversations

**Direct messaging uses supplied results.** [Connection intents](src/connections/connections.blood) separate invitation creation from connecting. [Text](src/messages/direct/text_batch.blood) and [mixed batches](src/messages/message_batch.blood) can include one [quoted reply](src/messages/direct/text_quote.blood) and a TTL. [Direct links](docs/independent.md#outgoing-direct-links) can share the batch with text and attachments. [Text, file and voice replies](docs/independent.md#quoted-direct-links) retain a quoted link preview.

[Edits](src/messages/edits/text_edit.blood) preserve saved quotes and have a clock-aware path. [Direct link edits](docs/independent.md#direct-link-edits) compare the text and the full preview across each version. [Direct captions](docs/independent.md#direct-attachment-captions) share edit history and check the original media and any transfer on sent or received updates. [Deletion](docs/independent.md#direct-deletion), [reactions](docs/independent.md#direct-reactions), [item versions](docs/independent.md#direct-item-versions) and [reconciliation](docs/independent.md#partial-direct-results) cover direct text and attachments. Incoming reactions require a [separate review](src/messages/direct/received_reaction.blood). [Expiry](docs/independent.md#timed-direct-messages) also handles sent and received direct files once their jobs finish.

[Native note creation](src/messages/notes/local_notes.blood) accepts untimed text and media. [Note changes](src/messages/notes/note_changes.blood) reuse the edit and history APIs. [Folder removal](src/messages/notes/note_removal_tests.blood) supports all four modes with explicit removal semantics.

[Forwarding](src/messages/forwarding/direct_forward.blood) between direct chats, note folders and [ordinary groups](docs/independent.md#forwarding-from-ordinary-groups) validates the reviewed pair and [results](src/messages/forwarding/forward_results.blood) before publishing text, attachment, caption or preview copies. [Direct link forwards](docs/independent.md#forwarding-direct-links) check the full preview on both partial comparisons for direct chats and [ordinary group destinations](docs/independent.md#forwarding-direct-links-into-ordinary-groups). [Rich links from ordinary groups](docs/independent.md#forwarding-rich-links-from-ordinary-groups) can be copied to direct chats and ordinary groups with updated visible names. A [public post](docs/independent.md#forwarding-from-public-groups-and-channels) can also be a source for supported text and media. [Public destinations](docs/independent.md#posting-to-public-groups-and-channels) require an explicit sender. [Group mentions](docs/independent.md#forwarding-group-mentions) bind visible names to member identities through successive copies. [Original reads](src/messages/forwarding/forward_info.blood) require both scopes and an identity match, including the source transfer for media.

[Received text, links and invitations](src/messages/direct/incoming_messages.blood) preserve first-read deadlines on replay. [Received changes](src/messages/edits/received_change.blood) require an active lease and an exact review. The application supplies current contact settings and owns [expiry scheduling](docs/independent.md#running-direct-expiry).

[Plan decoding](docs/independent.md#connection-plans), [preparation](docs/independent.md#prepared-connections) and [contact reads and decisions](docs/independent.md#contact-observations-and-decisions) work with supplied data. Registration, recorded metadata and [direct decisions](docs/independent.md#recovering-direct-contact-decisions) survive a receiver change. Command handles expire with their lease. [Customer-side business links](docs/independent.md#customer-side-business-links) require the supplied progress and join events plus approval for both targets.

[Missing direct originals](docs/independent.md#direct-edits-without-a-local-original) have a separate recovery path for text, links and [attachment captions](docs/independent.md#recovering-direct-captions). [Missing ordinary group text, links and captions](docs/independent.md#group-edits-without-a-local-original) also require independent history evidence.

[Live direct text](docs/independent.md#live-direct-text) separates body revisions from the live and edited flags. [Live direct links](docs/independent.md#live-direct-links) support preview changes and transitions between text and links. [Live direct captions](docs/independent.md#live-direct-attachment-captions) preserve the original transfer and keep receipt consent separate.

[Received chat links](docs/independent.md#received-direct-chat-links) preserve supplied profiles and unverified owner evidence. [Prepared sends](docs/independent.md#sending-a-prepared-share) check a single supplied result. [Full card quotes](docs/independent.md#full-chat-link-quotes) and [card reactions](src/messages/links/chat_reaction_tests.blood) preserve shared profiles and owner evidence. [Deletion](docs/independent.md#deleting-direct-chat-cards) retains independent quotes. [Card detail reads](docs/independent.md#direct-chat-card-details) check the current and synthetic copies of an unedited card. [Direct card edits](docs/independent.md#direct-chat-card-edits) compare complete cards across text and preview changes. Stored versions preserve the original observation separately from the core’s rendered display. [Missing originals](docs/independent.md#recovering-direct-card-edits) start with a stamped observation at revision one. Recovery accepts a paired update or an explicitly reviewed reaction.

[Delayed reactions](docs/independent.md#checking-delayed-direct-reactions) require a separate current item, including [multiple peer choices](docs/independent.md#checking-several-delayed-reactions) and [live drafts](docs/independent.md#reactions-while-composing). [Early peer counts](docs/independent.md#reactions-on-arrival) can arrive with a new message. [Earlier rich bodies](docs/independent.md#reactions-on-earlier-previews-captions-and-drafts) need complete stamped history. [Forwarded copies](docs/independent.md#reactions-on-forwarded-copies) require the current original. [Recovery of a missing received item](docs/independent.md#recovering-messages-from-peer-reactions) requires a separate current read and an explicit decision. [Earlier cards](docs/independent.md#reactions-on-earlier-chat-cards) need an exact, unique match across a fully stamped history. A rendered gap or missing original cannot establish that match.

Remaining cases include richer content, live edits and out-of-order changes. Invitation exchange, recipient history and reconnect in both roles await the [peer demonstration](#first-peer-demonstration).

### 6. Client and bot behavior

**The client dispatches supplied events synchronously or in caller-owned tasks.** [Dispatch](docs/independent.md#client-and-bot-behavior) covers the 54 SDK event tags, selected payload fields, [message filters](docs/independent.md#message-pattern-search), middleware, bounded subscriptions and FIFO waiter candidates. [Error events](src/client/event_errors.blood) check the diagnostic family before dispatch. The [receive loop and iterator](docs/independent.md#polling-a-supplied-source) distinguish timeouts, source failures and handler errors.

[User operations](docs/independent.md#sdk-users), [profile and address changes](src/profiles/profile_results.blood), [auto-replies](docs/independent.md#address-auto-replies) and [chat metadata](src/chats/metadata_changes.blood) use caller-supplied observations. [Share preparation](docs/independent.md#preparing-direct-chat-shares), [welcome cards](docs/independent.md#welcome-chat-cards) and [contact domain claims](docs/independent.md#contact-domain-claims) cover selected variants. Domain ownership remains unverified.

[Service reservations](src/client/service_recovery.blood) survive reopen. A new receiver can record a late, paired acceptance. Only the original receiver can match the sent notice. Uncertain submissions, independent requester receipt, remaining nested fields, filter differences, helper returns and callback order still need work.

### 7. Groups and channels

**A current roster determines what a caller may do locally.** [Roster reads](src/groups/roster_reads.blood) and [member records](src/groups/group_members.blood) support [group actions](docs/independent.md#group-operations). [Sixteen notifications](src/client/event_groups.blood) invalidate a review. [Result checks](src/groups/member_results_tests.blood) distinguish partial batches and pending review from completed admission. [Creation](src/groups/group_creation.blood), [profile changes](src/groups/group_update.blood) and [group links](src/groups/links/group_links.blood) use supplied results.

[Outgoing invitation staging](src/groups/invitations/invitation_submissions.blood) blocks duplicate typed and raw requests across restart. [Recovery](docs/independent.md#recovering-outgoing-group-invitations) can establish a new direct invitation or a role change on a known invitee from a matching list. A first via-group association or a same-role reissue still needs a paired reply. [Joining and leaving](src/groups/invitations/group_transition.blood) require matching responses and a roster refresh. [Named joins](docs/independent.md#joining-by-local-name) require an unambiguous name. Check notification settings after refreshing the roster.

[Member contacts](src/groups/member_contacts/member_chat.blood) have their own saved reservations for creation, sending and [acceptance](src/groups/member_contacts/member_acceptance.blood). [Crossed invitations](docs/independent.md#crossed-member-invitations) and [older contacts](docs/independent.md#older-member-invitations) require separate inspection.

[Ordinary sends](src/messages/groups/group_send.blood) check membership and permissions for text, [rich links](docs/independent.md#outgoing-group-link-previews), files and forwards from other chats. [Composed mentions](docs/independent.md#composing-group-mentions) bind up to three distinct members per item. [Incoming group messages](docs/independent.md#receiving-ordinary-group-messages) require an active receiver lease and a current group author. [Received rich links](docs/independent.md#received-group-link-previews) check the sender’s role and any mentions. [Incoming edits](docs/independent.md#received-group-link-edits) retain the original author and link filter. [Group item details](src/messages/groups/group_item_info.blood) check supplied member statuses and copy versions.

**[Private support intake](src/groups/support/support_messages.blood) is implemented for text and file invitations in one registered thread.** [Batch tests](src/groups/support/support_messages_tests.blood) cover replay, mixed scopes, access changes and multi-page history. [Recovery tests](src/groups/support/support_messages_store_tests.blood) cover reopen, pending cancellation and interrupted writes. Receiving bytes requires separate consent. [Sends](src/groups/support/support_access.blood), [lists](src/groups/support/support_list.blood) and [read or delete results](src/groups/support/support_change.blood) require reviewed access and matching observations.

[Channel views](src/channels/channel_views.blood) separate subscriber details from the public roster. [Public post capture](src/channels/public_capture.blood) and [forwarding](docs/independent.md#forwarding-from-public-groups-and-channels) require fresh roster evidence. [Relay and domain reports](src/channels/channel_queries.blood) are read-only. [Public group creation](src/channels/public_group_creation.blood) checks the link and relay batch before registration. [Adding relays](src/channels/relay_addition.blood) requires the current owner. [Operator allowance](src/channels/relay_allowance.blood) preserves the departed membership. [Owner edits](src/channels/channel_profile.blood) cover relayed profiles and public access. [Public sends and forwards](docs/independent.md#posting-to-public-groups-and-channels) check posting permissions and reported signing status.

Open cases include moderation, later invitations on established contacts, uncertain creation and relay requests, account-specific links and business profiles. Domain ownership, sender identity, signing, delivery and role-specific privacy still require independent evidence.

### 8. Files and media

**Local transfer tracking implemented.** [Outgoing attachments](docs/independent.md#outgoing-attachments) match returned file, image, video and voice records. [Partial sends](src/files/attachment_partial.blood) require explicit error pairing. [File forwards](src/messages/forwarding/forward_plan.blood) require a reviewed plan. [Mixed sends](src/messages/message_batch.blood) share the direct timer and attachment checks. Direct attachments can carry [a quote](src/messages/message_quote_tests.blood). [Caption changes](src/messages/edits/direct_caption.blood) preserve the reviewed media and transfer state. [Direct deletion](docs/independent.md#direct-deletion) can stop or retire a local job. [Reactions](docs/independent.md#direct-reactions) verify the job without changing it. A direct destination can apply timers.

[Ordinary groups](src/messages/groups/group_send_tests.blood) and [public destinations](docs/independent.md#posting-to-public-groups-and-channels) check file and voice permissions independently. [Group captions](docs/independent.md#forwarding-group-mentions) support reviewed mentions on [new sends](docs/independent.md#composing-group-mentions), full copies, previews and text fallbacks. [Note files](src/messages/notes/note_media_tests.blood) stay stored locally and reject network actions.

[Transient offer tests](src/files/incoming_file_tests.blood) check the exact file ID, descriptor, progress and warnings independently. [Timed receipt](src/files/file_timing.blood) checks a caller clock against the first-read deadline. [Receive decisions](docs/independent.md#incoming-files) check relay consent and caller-chosen destinations. [Journal tests](src/files/file_store_tests.blood) cover restart, progress, cancellation and local cleanup. [Simulated interruptions](src/files/file_interruption_tests.blood) cover atomic publication of history and metadata.

Open local cases include uncertain submissions, group timers, restricted links, live and channel media variants, redirects, inline transfers, per-recipient changes and safe destination handling. Protected byte transfer, resumption and recipient verification require a relay and a peer.

### 9. Raw operations, remote control and platforms

**The [raw allowlist](docs/independent.md#local-raw-operations) distinguishes local execution from preparing a command.** [Local operations](src/commands/raw_commands.blood) cover history, item lookup, read markers, saved rosters, tags and network configuration snapshots.

[Mixed sends and notes](src/commands/raw_messages.blood) require independently reviewed file inputs. [Item-info preparation](src/commands/raw_forward.blood) checks the chosen group or both scopes of a forward. [Raw edits](src/commands/raw_edit.blood) for direct messages, ordinary groups and notes, [deletion requests](src/commands/raw_direct.blood), [plain notes](src/messages/notes/local_notes.blood) and [forwards](src/commands/raw_forward.blood) bind the current receiver. A [public source](src/messages/forwarding/group_source.blood) needs the same independent review as the typed operation. [Public destinations](docs/independent.md#posting-to-public-groups-and-channels) require a separate sender decision.

[Canonical profile and address commands](src/commands/raw_profile.blood), [group changes and named joins](src/commands/raw_groups.blood) including `/join` and `/j` with optional mute, [group profiles](src/commands/raw_group_profiles.blood), [links](src/commands/raw_group_links.blood), [support operations](src/groups/support/support_change.blood) and [channel queries](src/channels/channel_queries.blood) prepare typed requests. [Member contact commands](src/commands/raw_member_chat.blood) reserve changes before returning command text.

[Network changes and rollback](src/commands/network_changes.blood) and [server discovery](src/commands/user_servers.blood) compare supplied observations without changing host settings. [Controller pairing](src/client/remote_pairing.blood) applies supplied responses and events to a local review. Code approval, denial, timeout and revocation grant no device access. [Shutdown](src/client/remote_pairing_store_tests.blood) discards that review.

Remaining parser branches and aliases, live pairing and revocation, and official platform and database combinations remain open. The [reference platform matrix](docs/sdk-7.1.3/native.md#native-loader-and-installation) describes upstream packaging only.

### 10. Release assessment

**Release assessment remains open.** The [reference inventory](docs/compatibility.md#reference-contract) and [Blood 0.0.27 builds](docs/compatibility.md#implementation-audit) cover the pinned contracts and the current working tree. The [earlier clean builds](docs/independent.md#verification-on-2026-12-28) and [load figures](docs/independent.md#local-load-evidence) apply to their recorded revisions. Repeat clean builds and recovery for the intended release revision and complete the [interoperability, security, licensing, packaging and performance reviews](#what-counts-as-complete).

## Feasibility checks

Repeat the affected [probe or measurement](docs/feasibility.md) when a compiler, dependency, platform or storage boundary changes. Inspect direct and transitive dependencies for foreign source, callbacks and native build steps. Keep synthetic test fixtures independent of the official engine. Verify provider capabilities with published vectors and a separate peer exercise where applicable. The [Blood security warning](https://github.com/anomalyco/blood/releases/tag/v0.0.27) remains a production blocker.

## First peer demonstration

**Deferred until Stage 4 resumes.** Use one isolated SMP relay, a Vena Core client and a separately running official peer with disposable identities and stores. First establish the same scenario between two official peers to check the fixture.

1. Record both client builds, relay version, negotiated versions, OS and scenario. Keep invitations and raw traffic ephemeral.
2. Create an invitation on the official side and join from Vena Core. Confirm the intended contact and readiness on both sides. Exchange distinct synthetic text in each direction. Record the sender's local outcome, match the receiver's event to the correct profile and independently reload the receiver's history. On Vena Core, use the history path from stage 3.
3. Stop Vena Core normally. Have the official peer send another item. Reopen the same disposable Vena Core store, reconnect and check that the queued item appears exactly once in history.
4. Disconnect during a send and repeat around persistence boundaries. Distinguish an ambiguous send outcome from a failed one. Check for missing items, double display, stale events and unintended duplicate replies.
5. Repeat with a fresh pair and Vena Core as inviter. Reverse the offline role. Keep Vena-to-Vena tests as a separate regression case.

Record sender acceptance, recipient observation and post-restart history separately. A single successful run demonstrates that version pair and scenario only. If the official control also fails, record the run as inconclusive.

## Performance

The [Windows release measurements](docs/independent.md#local-load-evidence) cover query time and allocations for the five direct-history page modes. The [compiler comparison](docs/independent.md#compiler-comparison-on-2026-12-30) used `80268a8` with Blood 0.0.25 and 0.0.26. It gives no timing for the current 0.0.27 tree. The [in-memory workload](src/engine/history_load_tests.blood) excludes insertion, persistence and network work. Measure filtered queries, queue pressure and shutdown separately. Record the CPU, OS, compiler flags, data shape, security settings, durability, relay placement and sample count for each comparison.

| Workload | Measure | Correctness check |
| --- | --- | --- |
| Cold open and warm reopen | Time to usable session and first readable page, peak memory | Same profile, messages and unread state |
| Five minutes idle with a connected peer | CPU time, wakeups and resident memory | A new item still arrives after idle |
| History with 1,000 and 100,000 synthetic items | Median and p95 page latency, allocations and peak memory by page mode | Same scope, ordered item IDs, filters, navigation and unread counts |
| Member support with and without an attention correction | Page latency and committed writes, resetting the starting state for each run | Same returned member state and stored attention after reopening |
| Burst of 1,000 direct messages | Throughput, p50/p95/p99 latency, queue depth and recovery time | No missing or duplicate logical items after reconnect |
| Group updates and a large file transfer | Time to visible change, bytes per second and peak memory | Correct recipients, permissions and byte-for-byte file equality |

Compare the same operation on the same machine in release mode. Separate warmup, use repeated paired runs and include all helper processes. Report SDK overhead separately from end-to-end latency. Exclude comparisons that change security, durability or the amount of work.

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

## Implementation history

These notes record earlier changes in sequence. Each schema number, test count and limitation describes that step. Use the [build order](#build-order) for current coverage, the [storage guide](docs/local-engine.md#conversion-to-schema-36) for migration and the [audit](docs/compatibility.md#implementation-audit) for verification results.

<details>
<summary>History, profiles, groups, channels and private support</summary>

The strongest path is history. The same five targets and five page modes run through [request and response checks](src/engine/history_tests.blood), [local queries](src/engine/local_history_tests.blood) and [raw execution](src/commands/raw_commands_tests.blood). [Protected store tests](src/engine/local_store_tests.blood) cover reopen and simulated interruptions. [Load measurements](docs/independent.md#local-load-evidence) cover in-memory reads only. No official peer has verified delivery.

The [direct text path](docs/independent.md#direct-text-batches) connects a typed request to stored history. [Batch tests](src/messages/direct/text_batch_tests.blood) cover supplied results, collisions, replay and interrupted publication. [Quote tests](src/messages/direct/text_quote_tests.blood) cover one reply per batch, source checks, ID reuse and migration. [Edit tests](src/messages/edits/text_edit_tests.blood) cover changed and unchanged results, stale requests and revision recovery. The caller supplies the response. Pending operations stay in memory.

[Direct deletion](src/messages/direct/direct_delete.blood), [reactions](src/messages/direct/direct_reaction.blood), [timers](src/messages/direct/direct_timer.blood) and [version reads](src/messages/edits/direct_versions.blood) now accept scoped synthetic inputs. [Partial results](src/messages/direct/direct_partial.blood) require explicit pairing with error events. [Raw preparations](src/commands/raw_direct.blood) can produce typed requests without changing history. The [reopen tests](src/messages/direct/direct_store_tests.blood) cover durable effects and restrictions on replay.

[File and media batches](docs/independent.md#outgoing-attachments), [incoming offers](docs/independent.md#incoming-files) and [journal recovery](docs/local-engine.md#conversion-to-schema-17) work with supplied observations. [Attachment reconciliation](docs/independent.md#partial-attachment-results) checks partial successes and multi-item refusals. Direct sends check explicit and observed default timers. [Incoming direct text](docs/independent.md#receiving-direct-text) can now start timers on read. [Contact timing](src/messages/direct/direct_preferences.blood) checks the default or requested TTL against a supplied result.

[Text](docs/independent.md#direct-text-forwarding) and [attachment forwarding](docs/independent.md#direct-attachment-forwarding) cover plan checks, explicit access to both chats and partial outcomes. The [reply projection](docs/independent.md#received-replies) preserves text and media references without reopening a source. [Received edits and deletions](docs/independent.md#received-text-changes) and [version retention](docs/independent.md#retained-edit-history) work across disposable store reopens.

[SDK user operations](docs/independent.md#sdk-users) now check active-user and list responses, [profile creation](src/users/user_profile_creation_tests.blood), activation and removal. The [store tests](src/users/user_store_tests.blood) confirm that local profile IDs and selection survive reopen. A deletion response needs a matching roster before local removal. [Profile storage](docs/local-engine.md#conversion-to-schema-17) also saves reviewed profiles, preferences, addresses, selected contact and group details and custom data. [Setup](docs/independent.md#profiles-and-addresses) resumes after address creation. [Metadata changes](docs/independent.md#chat-metadata-and-custom-data) need a scoped result or confirmation read. [Staged user changes](docs/independent.md#recovering-a-user-change) survive restart. Ordinary request handles stay in memory.

[Client dispatch](docs/independent.md#client-and-bot-behavior) now routes supplied events for all 54 SDK tags plus three native tags. The [event map](docs/sdk-7.1.3/events.md#which-events-vena-can-consume) distinguishes notification, tracked observation and local state change. [Subscriber limits](src/client/client_subscriptions.blood) apply before delivery. [Shutdown](src/client/client_shutdown.blood) reports outstanding work.

[Reviewed rosters](docs/independent.md#reviewed-group-members) now bind the public group, actor, members and profile. [Member results](src/groups/member_results.blood) check changes by ID, retain omissions in a transient report and require a fresh list. [Reopen](src/groups/roster_store_tests.blood) and [interruption tests](src/groups/roster_interruption_tests.blood) cover roster migration, stale authority and retired identities. The canonical raw member-list command reads the saved projection.

[Group invitations and membership](docs/independent.md#group-invitations-and-membership) now cover direct and via-group sources, reissues, explicit registration, joining and leaving. [Schema 17](docs/local-engine.md#conversion-to-schema-17) saves invitation origins separately from member authority. [Raw preparations](src/commands/raw_groups.blood) recheck the typed permissions. Pending commands and reports remain transient.

[Group creation and profile updates](docs/independent.md#group-creation-and-profile-updates) now check the active profile, scope, owner, names and effective preferences. [Local publication](src/groups/group_profile_store_tests.blood) covers migration and recovery with an incognito creator. [Prepared links](src/connections/link_preparation.blood) check rich ordinary group profiles and welcome text.

[Group links](docs/independent.md#group-links) now cover creation, inspection, role changes, short-link updates and deletion for ordinary groups. [Raw aliases](src/commands/raw_group_links.blood) resolve against a separately chosen group. [A reported lost reply](src/groups/links/group_link_errors.blood) invalidates outstanding commands. [Reopen](src/groups/links/group_link_store_tests.blood) requires a fresh lookup. Only a scoped missing result for that lookup confirms absence.

[Member contacts](docs/independent.md#member-contacts) now cover creation, invitations with optional content, explicit review of a proposed direct chat and acceptance. [Reservations](src/groups/member_contacts/member_chat_state.blood) survive restart. A [new list](src/groups/member_contacts/member_chat_recovery.blood) can resolve a missing creation response. An ambiguous send or acceptance remains blocked until a matching contact observation confirms progress.

[Private support](docs/independent.md#private-support) now binds the active profile, group membership, settings and exact thread to history, plain text and attachment operations. [Permission checks](src/groups/support/support_review_tests.blood) cover six roles, pending membership and disabled support. [Reopen and interruption tests](src/groups/support/support_store_tests.blood) require a new roster before private rows become visible again.

[Channel metadata](docs/independent.md#channel-metadata) now separates public identities, claims and advertised counts from ordinary group profiles. [Role checks](src/channels/channel_metadata_tests.blood) limit access to subscriber details and contact mappings. [Relay and domain queries](src/channels/channel_queries.blood) compare supplied observations against a fresh review. [Reopen](src/channels/channel_store_tests.blood) requires a new member list.

[Channel link management](docs/independent.md#group-links) now binds a supplied owner link to the advertised short link. [Conflict tests](src/channels/channel_links_tests.blood) cover rotated invitations, changed roles, deletion, event invalidation, demotion and recovery. An observed conflict requires inspection. Nothing here prevents another client from changing a link at the controller.

[Public group creation](docs/independent.md#public-group-creation) now checks the selected profile, incognito identity, channel link and ordered relay outcomes. Only a complete result registers a chat. [Relay management](docs/independent.md#channel-relay-management) covers owner additions, partial failures, reported lost replies, channel departure and clearing an operator rejection. [Recovery cases](src/channels/relay_management_store_tests.blood) keep permissions separate from the last observed status.

[Channel profile updates](docs/independent.md#channel-profile-updates) now check the complete proposed public identity, link, settings and access fields. The [access-only path](src/channels/channel_profile.blood) applies the separate domain-report rule. [Recovery checks](src/channels/channel_profile_store_tests.blood) cover both replacements and a lost response. The default compact profile budget is exercised locally. Differences in controller encoding and configuration still need independent comparison.

[Private support results](docs/independent.md#private-support-results) now cover the core-only member list, whole-thread reads and deletion of a current member's thread. [Scope checks](src/groups/support/support_results_tests.blood) keep item-by-item read replies without a thread identity from changing private rows. [Recovery](src/groups/support/support_change_store_tests.blood) preserves local attention, rows and revoked authority together.

</details>

<details>
<summary>Media, notes, group messaging, permissions and contact decisions</summary>

[Direct attachment forwarding](src/messages/forwarding/forward_files.blood) now checks the selected transfer, destination policy and [four confirmation variants](src/messages/forwarding/forward_plan.blood). [Mixed results](src/messages/forwarding/forward_copies.blood) distinguish text, captions, previews and new jobs. [Recovery tests](src/messages/forwarding/forward_media_store_tests.blood) cover complete and partial publication. The application supplies file availability. Copying, file protection and network delivery remain on hold.

[Timed incoming files](src/files/file_timing.blood) now use the journal for direct offers. [Recovery cases](src/files/file_timing_tests.blood) preserve the first-read deadline across replay and reopen, block new receipt at expiry and keep cancellation pending until a terminal result. Expiry retires IDs without touching caller files.

[Mixed sends](docs/independent.md#mixed-message-batches) now combine text and all four attachment types in direct chats and reviewed private support threads. [Result matching](src/messages/message_results.blood) keeps input order. [Partial results](src/files/attachment_partial.blood) need a unique match. [Direct receipt](src/messages/direct/incoming_messages.blood) saves text, links and invitations together without approving transfers. [Send](src/messages/message_store_tests.blood) and [receive](src/messages/direct/incoming_messages_store_tests.blood) tests cover reopen and 30 simulated interruptions.

[Original-item reads](docs/independent.md#forwarded-media-originals) now check the copy and source chats, the original transfer identity and the supplied copy or fallback. [Read tests](src/messages/forwarding/forward_media_info_tests.blood) and [reopen tests](src/messages/forwarding/forward_read_state_tests.blood) cover re-forwarding, changed jobs, transfer ID reuse protection and expiry. The result gives a count of supplied server strings. It grants no transfer authority.

[Local note creation](docs/independent.md#local-notes) and [forwarding](docs/independent.md#forwarding-notes) now cover text, files, images, video and voice with supplied results. Direct chats and note folders can be sources or destinations. [Recovery cases](src/messages/notes/note_store_tests.blood) cover replay and interrupted publication of the note and both forwards. Local files stay in the journal without a network transfer.

[Note edits and versions](docs/independent.md#note-edits-and-versions) now cover text, file captions, images, video, voice and preview-only copies. [Note removal](docs/independent.md#note-removal) checks both error lists and retires the item and file IDs. All four local mode tokens remove the row. [Storage checks](src/messages/notes/note_change_store_tests.blood) cover reopen and 30 simulated interruptions. Vena does not delete physical files.

[Ordinary group sends](docs/independent.md#ordinary-group-sends) now require a full roster, an active author or higher and the relevant file, voice and link permissions. [Mixed batches](src/messages/groups/group_message_tests.blood) and [forwards into groups](src/messages/forwarding/group_forward_tests.blood) check every supplied result. [Reopen and 20 simulated interruptions](src/messages/groups/group_send_store_tests.blood) cover history, file jobs and expired authority. Restricted groups conservatively withhold possible link schemes. This ordinary group path excludes timers, signing and live mode. [Public destinations](docs/independent.md#posting-to-public-groups-and-channels) require a separate sender choice.

[Ordinary group sources](docs/independent.md#forwarding-from-ordinary-groups) now require a matching public observation, stored items and a current author review. [Original reads](src/messages/forwarding/forward_info.blood) bind both scopes and preserve the first known author through repeated forwards. [Sent group item details](docs/independent.md#ordinary-group-item-details) decode supplied member statuses without recording delivery. [Reopen](src/messages/forwarding/group_source_store_tests.blood) and [ten additional simulated interruptions](src/messages/groups/group_send_store_tests.blood) cover outgoing group copies.

[Direct attachment captions](docs/independent.md#direct-attachment-captions) now support non-live edits of original sent files and ordered incoming updates. [Version reads](src/messages/edits/direct_versions.blood) check the transfer, preview and duration for each body. [Copies and timers](src/messages/edits/direct_caption_state_tests.blood) retain their original values. [Reopen and ten simulated interruptions](src/messages/edits/direct_caption_store_tests.blood) cover the stored job, caption and prior versions.

[Direct deletion](docs/independent.md#direct-deletion) now covers mixed text and attachment batches, incoming changes and the [directional broadcast policy](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L899-L916). A mark retains the latest body and stops unfinished local jobs. Removal retires the item and file IDs. [Reopen and 20 simulated interruptions](src/messages/direct/direct_delete_store_tests.blood) cover both outcomes. Vena leaves files untouched.

[Direct reactions](docs/independent.md#direct-reactions) now cover local commands and [ordered incoming events](src/messages/direct/received_reaction.blood) on stored text, links, attachments and copies. A running timer requires a clock. [Reopen and ten simulated interruptions](src/messages/direct/direct_reaction_store_tests.blood) cover both actors' counts, retained versions and the job.

[Incoming ordinary group batches](docs/independent.md#receiving-ordinary-group-messages) now save text, [link previews](docs/independent.md#received-group-link-previews) and file offers on the current receiver. [Forwarded mentions](docs/independent.md#forwarding-group-mentions) refresh visible names and keep references only in the same group. [Reopen and thirty simulated interruptions](src/messages/mentions/group_mention_store_tests.blood) cover both operations.

[Explicit group mentions](docs/independent.md#composing-group-mentions) now work in typed and raw text, attachment and mixed sends. [Text checks](src/messages/mentions/send_mentions_tests.blood) and [media checks](src/messages/mentions/send_mention_media_tests.blood) distinguish identical labels by membership, including partial results. The [store tests](src/messages/groups/group_send_store_tests.blood) cover reopen and ten additional simulated interruptions.

[Public group and channel sources](docs/independent.md#forwarding-from-public-groups-and-channels) now support capture and forwarding into direct chats, notes, ordinary groups and other public destinations. [Attribution checks](src/channels/public_post_tests.blood) preserve the visible author or its absence, reject hidden members and distinguish a relay from a sender. [Schema 17](docs/local-engine.md#conversion-to-schema-17) preserves the observation across reopen. [Twenty simulated interruptions](src/messages/groups/group_send_store_tests.blood) cover capture and forwarding.

[Public group and channel destinations](docs/independent.md#posting-to-public-groups-and-channels) now support text, media and forwards. [Send tests](src/channels/public_send_tests.blood) cover role and content permissions, explicit sender choice, signing reports and partial results. [Forward tests](src/channels/public_forward_tests.blood) keep the destination sender distinct from the first origin. [Reopen](src/channels/public_send_store_tests.blood) and [twenty simulated interruptions](src/messages/groups/group_send_store_tests.blood) cover publication and replay. Signing, verification, submission and peer receipt remain open.

[Received group reports](docs/independent.md#received-group-attribution) now survive intake and later copies. [Tests](src/messages/forwarding/remote_origin_tests.blood) distinguish a link, a withheld name and a group reference without a local original. [Schema 18](docs/local-engine.md#conversion-to-schema-18) keeps only the reported name, optional kind and relevant digests. [Recovery tests](src/messages/forwarding/remote_origin_store_tests.blood) cover explicit migration, damaged input and replay. Incoming reports with a local item ID remain unsupported. A report cannot authorize access, establish identity or trigger a connection.

[Ordinary group edits](docs/independent.md#ordinary-group-edits) now cover non-live [outgoing text](src/messages/edits/group_edit_tests.blood) and [attachment captions](src/messages/edits/group_caption_tests.blood). The typed and raw paths recheck the author, item, mentions and any transfer. [Schema 19](docs/local-engine.md#conversion-to-schema-19) retains the original identity and history. [Store checks](src/messages/edits/group_edit_store_tests.blood) and [twenty simulated interruptions](src/messages/groups/group_send_store_tests.blood) cover migration, reopen and atomic publication.

[Received group edits](docs/independent.md#received-group-edits) now cover original text and captions. [Event tests](src/messages/edits/received_group_edit_tests.blood) check the author and shared ID, competing revisions, mention substitutions, replay and file consent. [Recovery tests](src/messages/edits/group_edit_store_tests.blood) retain earlier bodies after reopen and check retired identities. [Twenty additional interruptions](src/messages/groups/group_send_store_tests.blood) exercised text and voice updates. The event carries no edit sequence number.

[Delayed group edits](docs/independent.md#checking-delayed-group-edits) pair an event with a current item and ordered versions. [Sequence tests](src/messages/edits/group_edit_check_tests.blood) distinguished a return to an earlier body, an unchanged current message and a gap before an unstamped revision. [Store tests](src/messages/edits/group_edit_store_tests.blood) and [ten interruptions](src/messages/groups/group_send_store_tests.blood) covered replay, stale reviews, changed stamps and recovery.

[Delayed direct edits](docs/independent.md#checking-delayed-direct-edits) use the same [history comparison](src/messages/edits/edit_check.blood) with a [separate direct review](src/messages/edits/received_edit_check.blood). [Text and caption cases](src/messages/edits/received_edit_check_tests.blood) checked contact identity, the original quote, read marker, deadline and all four file types. [Storage cases](src/messages/edits/received_edit_check_store_tests.blood) checked exact replay after reopen and ten simulated interruptions.

[Contact preference refresh](docs/independent.md#contact-preference-refresh) pairs an observed `contactUpdated` event with a known previous contact. [Permission and timing tests](src/contacts/contact_update_tests.blood) checked equal timestamps, the next send, an existing deadline, role of the local allow choice, profile changes and reduced notifications. [Store checks](src/contacts/contact_update_store_tests.blood) covered exact replay, reopen and ten interruption points.

[Inherited permissions](docs/independent.md#refreshing-inherited-permissions) now use a scoped contact read for every stale projection. [Tests](src/chats/preference_refresh_tests.blood) covered seven choices, contacts omitted by the update summary, explicit overrides and running timers. [Store checks](src/chats/preference_refresh_store_tests.blood) recovered partial progress and either complete contact revision after ten interruptions.

[Direct expiry](docs/independent.md#running-direct-expiry) can now run as a caller-owned task or one batch at a time. [Tests](src/messages/direct/expiry_worker_tests.blood) covered rotation, queue and transfer blocking, cancellation, stale sessions and clock boundaries. [Store cases](src/messages/direct/expiry_worker_store_tests.blood) checked restart, a late terminal result and ten interrupted publications. The application still controls startup, shutdown and the trusted clock.

[Prepared contact profiles](docs/independent.md#prepared-contact-profiles) now check direct, invitation and business-group results against a reviewed plan. [Tests](src/connections/contact_link_profile_tests.blood) cover exact rich commands, layouts, menus, absent versus empty business preferences, substituted welcomes, stale profiles and unchanged snapshots across preview and reopen.

[Public link preparation](docs/independent.md#prepared-public-links) checks the public profile and identity, direct setting, advertised relays, optional public count and welcome sender. [Name plans](docs/independent.md#reported-name-plans) and [owner reports](docs/independent.md#link-owner-reports) use supplied data only. Neither route can prepare or register a chat. The [tests](src/connections/plan_signature_tests.blood) reject stale work after reopening the store.

[Prepared welcome messages](docs/independent.md#prepared-welcome-messages) cover eight known content types on direct, invitation and business pages. The [cases](src/connections/link_welcome_tests.blood) distinguish message bodies from display text, reject conflicting shared IDs and keep file records out of previews.

[Contact badges](docs/independent.md#contact-badge-observations) are observations on short links and prepared contacts. The [status cases](src/connections/contact_link_badge_tests.blood) cover three kinds, five statuses, an absent display badge and a business-group welcome. Issuance, credential handling and verification remain outside this path.

[Incoming business requests](docs/independent.md#incoming-business-requests) require an active business owner, matching customer join and explicit group approval. [Tests](src/contacts/business_request_tests.blood) distinguish omitted preferences from an empty object for both sessions and moderator deletion. [Recovery](src/contacts/business_request_store_tests.blood) covers reopen and ten interrupted registrations.

[Direct decision recovery](docs/independent.md#recovering-direct-contact-decisions) now keeps the original command on its lease and a replay guard in [schema 20](docs/local-engine.md#conversion-to-schema-20). A new receiver can match an explicit rejection or a ready contact in a scoped list. Registration needs the approved chat and a separate matching connection event. [Tests](src/contacts/contact_recovery_tests.blood) cover competing identities, missing results and abandonment. [Reopen](src/contacts/contact_recovery_store_tests.blood) and [sixty interruptions](src/contacts/contact_decision_interruption_tests.blood) cover the journal and registration. Older stores have no prior decision evidence to recover.

[Customer-side business links](docs/independent.md#customer-side-business-links) now pair a registered card with the host and a separate customer join. [Eight cases](src/contacts/business_link_tests.blood) including [recovery](src/contacts/business_link_store_tests.blood) check both approvals, connection identity, original history, incognito membership, pressure and ten interrupted writes. The card becomes unavailable only on registration.

</details>

<details>
<summary>Recovering missing originals, editing links and forwarding previews</summary>

[Direct edits without a local original](docs/independent.md#direct-edits-without-a-local-original) now use a saved contact and a separate item-info response. [Identity and timing cases](src/messages/edits/missing_direct_edit_tests.blood) distinguish a single observed update from an unedited original. [Storage cases](src/messages/edits/missing_direct_edit_store_tests.blood) cover migration, clean reopen and twenty interrupted writes. [Schema 21](docs/local-engine.md#conversion-to-schema-21) records when an original was unseen and retains fingerprints of retired direct identities.

[Group edits without a local original](docs/independent.md#group-edits-without-a-local-original) pair a received event with the current item and supplied versions. [Behavior checks](src/messages/edits/missing_group_edit_tests.blood) covered competing originals, same-name mentions, member-scoped shared IDs, later edits and interrupted reviews. [Storage checks](src/messages/edits/missing_group_edit_store_tests.blood) covered a fresh roster after reopen and ten simulated interruptions. Local history maintenance now cancels outstanding direct and group recovery in the affected chat.

[Received direct links](docs/independent.md#received-direct-links) now share ordered batches with text and file invitations. The [preview cases](src/messages/links/received_link_tests.blood) distinguish absent, page, image, video and unfamiliar content. [Schema 22](docs/local-engine.md#conversion-to-schema-22) retains display metadata and fingerprints. [Store cases](src/messages/links/received_link_store_tests.blood) cover migration, reopen, expiry and ten interrupted writes.

[Outgoing direct links](docs/independent.md#outgoing-direct-links) support supplied page, image and video previews or no content tag. [Typed and raw cases](src/messages/links/outgoing_link_tests.blood) check the complete preview, text-only quote reduction, partial results, contact identity and clocks. [Reopen and twenty interruptions](src/messages/links/outgoing_link_store_tests.blood) cover complete and reconciled writes under schema 22. Unknown content is receive-only.

[Quoted direct links](docs/independent.md#quoted-direct-links) retain the preview on text, file and voice replies. Link, image and video replies still reduce it to text. [Quote cases](src/messages/links/quoted_link_tests.blood) cover partial results, missing sources, altered previews, edits and file completion. [Schema 23](docs/local-engine.md#conversion-to-schema-23) keeps older quotes without a preview. [Store cases](src/messages/links/quoted_link_store_tests.blood) cover migration, reopen and twenty simulated interruptions.

[Reactions on direct links](docs/independent.md#direct-reactions) preserve the full preview, quote and read clock. [Command and event cases](src/messages/links/direct_link_reaction_tests.blood) cover both directions, shared identity, opaque content and actor permissions. [Reopen and twenty interrupted writes](src/messages/links/direct_link_reaction_store_tests.blood) use the existing schema 23 fields.

[Deletion of direct links](docs/independent.md#deleting-direct-links) supports marks, removals and partial results in mixed batches. [Entry checks](src/messages/links/direct_link_delete_tests.blood) preserve the preview, quote and reactions on a mark. [Authority checks](src/messages/links/direct_link_delete_state_tests.blood) distinguish local IDs, broadcast windows and incoming broker times. [Reopen and twenty interrupted writes](src/messages/links/direct_link_delete_store_tests.blood) cover both local and incoming changes.

[Direct link edits](docs/independent.md#direct-link-edits) preserve the original quote and link filter across text and link changes. [Sent](src/messages/links/direct_link_edit_tests.blood) and [received](src/messages/links/received_link_edit_tests.blood) cases distinguish preview-only edits, delayed events, replay and stale authority. [Schema 24](docs/local-engine.md#conversion-to-schema-24) stores earlier previews alongside version stamps. [Store cases](src/messages/links/direct_link_edit_store_tests.blood) cover migration from schema 23, reopen and twenty interrupted writes.

[Direct link updates without a local original](docs/independent.md#direct-edits-without-a-local-original) now require matching event and item-info observations. The [core writer](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L2626-L2634) stores rendered text even for links and captions. [Behavior cases](src/messages/links/missing_link_edit_tests.blood) distinguish the full current item from prior displays. [Schema 25](docs/local-engine.md#conversion-to-schema-25) preserves observed previews and records when only the display is known. [Reopen cases](src/messages/links/missing_link_edit_store_tests.blood) and [interrupted writes](src/messages/edits/missing_direct_edit_store_tests.blood) cover replay, expiry and retirement.

[Group captions without a local original](docs/independent.md#recovering-group-captions) distinguish a recreated update with no file from a reviewed invitation. [Behavior tests](src/messages/edits/missing_group_caption_tests.blood) cover four kinds, sender permissions, mentions, display versions, identity changes, replay, separate receipt and file ID retirement. [Schema 26](docs/local-engine.md#conversion-to-schema-26) retains the media identity without granting file access. [Reopen cases](src/messages/edits/missing_group_caption_store_tests.blood) and [twenty interrupted writes](src/messages/edits/missing_group_edit_store_tests.blood) cover both forms.

[Direct captions without a local original](docs/independent.md#recovering-direct-captions) follow the [recreated and existing direct item branches](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Subscriber.hs#L2069-L2109). [Ten cases](src/messages/edits/missing_direct_caption_tests.blood) check the active contact, incoming voice permission, media, quotes, deadlines, versions, subsequent edits, deletion, reactions and file consent. [Schema 27](docs/local-engine.md#conversion-to-schema-27) retains the recovered identity through [migration and reopen](src/messages/edits/missing_direct_caption_store_tests.blood). [Thirty interrupted writes](src/messages/edits/missing_direct_edit_store_tests.blood) cover both insertion forms and expiry.

[Received group link previews](docs/independent.md#received-group-link-previews) now share a batch with ordinary text and file invitations. [Eight cases](src/messages/links/received_group_link_tests.blood) check exact preview fields, sender permissions, visible mentions, separate file consent, stale work, collisions and replay. [Schema 28](docs/local-engine.md#conversion-to-schema-28) binds the preview to the member and item. [Three storage cases](src/messages/links/received_group_link_store_tests.blood) and [ten additional interrupted writes](src/messages/mentions/group_mention_store_tests.blood) cover migration, restart and mixed publication. The connection-link check recognizes possible paths and can reject incomplete links.

[Outgoing ordinary group links](docs/independent.md#outgoing-group-link-previews) use the same supplied preview as direct links and support explicit mentions. [Typed and raw cases](src/messages/links/outgoing_group_link_tests.blood) check sender permissions, plain URLs, full preview identity, ambiguous results, shared IDs and separate file approval. [Reopen cases](src/messages/links/outgoing_group_link_store_tests.blood) and [twenty interruptions](src/messages/groups/group_send_store_tests.blood) cover complete and partial batches under schema 28.

[Sent group link edits](docs/independent.md#sent-group-link-edits) now cover preview-only changes and conversion between plain text and a link. [Seven behavior cases](src/messages/links/group_link_edit_tests.blood) cover raw and typed edits, current permissions, the clock, mentions, item reuse and retained version stamps. The original sender, original kind and link flag survive every change. [Three storage cases](src/messages/links/group_link_edit_store_tests.blood) and [forty interrupted writes](src/messages/groups/group_send_store_tests.blood) cover complete and damaged histories under schema 28.

[Received group link edits](docs/independent.md#received-group-link-edits) now handle preview-only changes and conversion to or from plain text for a known original. [Five ordered cases](src/messages/links/received_group_link_edit_tests.blood) and [three paired reads](src/messages/links/received_group_link_check_tests.blood) check the author, current roster, opaque numbers, read state, mentions, link permissions, stale observations, delayed previews and projected history. [Two storage cases](src/messages/links/received_group_link_edit_store_tests.blood) and [forty interruptions](src/messages/groups/group_send_store_tests.blood) verify that the current row and its previous versions survive together.

[Group link edits without a local original](docs/independent.md#recovering-group-link-edits) require two matching current items and preserve the first stamp at revision one. [Five scope cases](src/messages/links/missing_group_link_tests.blood) and [five history cases](src/messages/links/missing_group_link_history_tests.blood) cover exact opaque values, member permissions, competing originals, delayed observations, conversions and the 1,000-version limit. [Three store cases](src/messages/links/missing_group_link_store_tests.blood) and [twenty interruptions](src/messages/edits/missing_group_edit_store_tests.blood) cover migration from schema 27, replay, subsequent edits, damaged snapshots and atomic insertion.

[Rich links between direct chats](docs/independent.md#forwarding-direct-links) use the native ID list and preserve the complete preview on a copy. [Five direct cases](src/messages/forwarding/forward_link_tests.blood) and [five batch and lifecycle cases](src/messages/forwarding/forward_link_batch_tests.blood) cover both directions, changed originals, opaque numbers, re-forwarding, permissions, partial results, timers, reactions and removal. [Two store cases](src/messages/forwarding/forward_link_store_tests.blood) and [twenty interrupted writes](src/messages/forwarding/forward_media_store_tests.blood) cover complete and reconciled results with a neighboring file.

[Direct link forwards into ordinary groups](docs/independent.md#forwarding-direct-links-into-ordinary-groups) check the roster, visible connection links and each returned actor. [Four request cases](src/messages/forwarding/group_forward_link_tests.blood) and [five original and outcome cases](src/messages/forwarding/group_forward_link_info_tests.blood) cover direct credit, literal names, edited and expired sources, member status reports, opaque preview values and ambiguity. [Three mixed and store cases](src/messages/forwarding/group_forward_link_store_tests.blood) and [twenty interruptions](src/messages/groups/group_send_store_tests.blood) check file approval, partial publication, replay and recovery.

[Rich links forwarded from ordinary groups](docs/independent.md#forwarding-rich-links-from-ordinary-groups) retain the full preview and first attribution. [Source checks](src/messages/forwarding/group_source_link_tests.blood) bind the author, refreshed names and destination timer. [Original reads](src/messages/forwarding/group_source_link_info_tests.blood) check the current or retained preview after edits and further copies. [Mixed results and reopen](src/messages/forwarding/group_source_link_store_tests.blood) and [twenty interruptions](src/messages/groups/group_send_store_tests.blood) cover partial matches, separate file approval and recovery.

[Group-to-group link forwards](src/messages/forwarding/room_link_forward_tests.blood) retain references only while every copy stays in the original group. The source, rendered names, permissions and first attribution are reviewed again at each step. [Mixed results](src/messages/forwarding/group_source_link_store_tests.blood) survive reopen and [twenty additional interruption cases](src/messages/groups/group_send_store_tests.blood).

</details>

<details>
<summary>Receiving events, user changes, support intake, pairing and service replies</summary>

[Asynchronous receiving](docs/independent.md#polling-a-supplied-source) now covers a caller-owned task and an iterator. The [shutdown test](src/engine/worker_shutdown_tests.blood) joins the receiver, expiry worker and a writer before reopening. [Richer user creation](docs/independent.md#create-or-select-a-profile) checks the complete requested profile and keeps address sharing separate.

[User changes](docs/independent.md#recovering-a-user-change) can now be staged before submission and resolved after restart with matching user and roster reads. [Schema 29](docs/local-engine.md#conversion-to-schema-29) preserves a pending intent and any hidden-only remainder. [Interruption checks](src/users/user_change_store_tests.blood) cover staging and resolution. The store never resends a command.

[Private support intake](docs/independent.md#receiving-private-support-messages) now saves text and file invitations in one operation. [Scope and history tests](src/groups/support/support_messages_tests.blood) cover role changes, suspension, replay and a 2,001-row read and deletion. [Recovery checks](src/groups/support/support_messages_store_tests.blood) cover a fresh roster, cancellation and ten interrupted writes.

[Controller pairing review](docs/independent.md#controller-pairing-review) now models denial, timeout, explicit code approval, a reported connection, local revocation and matching stop events. [Six local cases](src/client/remote_pairing_tests.blood) include [shutdown and reopen](src/client/remote_pairing_store_tests.blood). The model grants no remote access.

[Network review](docs/independent.md#network-changes-and-server-lists) now checks a change and its reversal against separate configuration reads. [Server lists](src/commands/user_servers_tests.blood) retain operator order and separate reports by protocol. No host settings changed and no endpoint was contacted.

[Service recovery](docs/independent.md#recovering-service-replies) preserves a reservation, the original profile binding and a fingerprint of the prepared command. A new receiver can record an independently paired acceptance. Only the original receiver can match the sent notice. [Forty interrupted writes](src/client/service_interruption_tests.blood) cover staging, acceptance, sent notices and abandonment. Independent receipt remains on hold.

[System event checks](docs/independent.md#system-events-and-error-details) distinguish the SDK's subscription and controller variants, chat, store and agent diagnostics, and nested protocol errors. A malformed entry rejects the full batch before callbacks.

[Message filter comparisons](docs/independent.md#message-pattern-search) cover search boundaries, inline flags, Unicode classes, rejected expressions and handler precedence. A final line feed now allows a match at a dollar anchor. A terminal `\Z` still requires the exact end. Unicode and assertion differences remain documented.

</details>

<details>
<summary>Live direct messages, chat cards, reactions, profiles and invitations</summary>

[Live direct text](docs/independent.md#live-direct-text) covers single sends, continuations, finalization and ordered or delayed received changes. [Recovery without the original](src/messages/direct/missing_live_tests.blood) preserves the edited flag and first real stamp. [Reopen tests](src/messages/direct/live_text_store_tests.blood) and [eighty interrupted writes](src/messages/direct/live_interruption_tests.blood) cover the stored phase, versions and timers.

[Live direct links](docs/independent.md#live-direct-links) now preserve the original link flag and quote through [preview-only changes and conversions](src/messages/links/live_link_tests.blood). [Delayed and missing updates](src/messages/links/received_live_link_tests.blood) distinguish rendered displays from independently observed previews. [Restart tests](src/messages/links/live_link_store_tests.blood) and [eighty additional interruptions](src/messages/direct/live_interruption_tests.blood) cover both directions.

[Live direct attachment captions](docs/independent.md#live-direct-attachment-captions) cover [sent files, images, video and voice](src/messages/edits/live_caption_tests.blood), [incoming offers and delayed events](src/messages/edits/received_live_caption_tests.blood) and [recreated captions](src/messages/edits/missing_live_caption_tests.blood). [Reopen tests](src/messages/edits/live_caption_store_tests.blood) and [eighty more interruptions](src/messages/direct/live_interruption_tests.blood) cover active and finalized media, deferred deadlines, file jobs and retained versions.

[Received direct chat links](docs/independent.md#received-direct-chat-links) cover contact cards, invitations and groups, including public channels. [Review and replay](src/messages/links/received_chat_link_tests.blood) keep the observed link flag and any unverified owner signature distinct from web previews. [Reopen tests](src/messages/links/received_chat_link_store_tests.blood) and [ten more interruptions](src/messages/links/received_link_store_tests.blood) cover migration, mixed batches and timed expiry.

[Direct share preparation](docs/independent.md#preparing-direct-chat-shares) covers [APIShareMyAddress](docs/sdk-7.1.3/commands.md#apisharemyaddress) and [APIShareChatMsgContent](docs/sdk-7.1.3/commands.md#apisharechatmsgcontent). [Typed and raw requests](src/messages/links/chat_share_tests.blood) check the supplied body against the reviewed address or public group. [Scope changes](src/messages/links/chat_share_scope_tests.blood) and [restart](src/messages/links/chat_share_store_tests.blood) invalidate old handles. The response omits the destination.

[Sending a prepared share](docs/independent.md#sending-a-prepared-share) follows the pinned [single-message path](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L2589-L2611). [Typed and raw sends](src/messages/links/share_send_tests.blood) check the supplied body, destination, shared identity and timer. [Scope checks](src/messages/links/share_send_scope_tests.blood) and [recovery](src/messages/links/share_send_store_tests.blood) cover replaced sources, replay, expiry and interrupted writes. Owner verification and peer delivery remain open.

[Rendered chat link quotes](docs/independent.md#rendered-chat-link-quotes) cover image, video and web link replies to sent and received cards. [Review](src/messages/links/rendered_chat_quote_tests.blood) checks the full source before applying a reply. The [saved quote](src/messages/links/rendered_chat_quote_store_tests.blood) keeps display text and identity after source removal.

[Full chat link quotes](docs/independent.md#full-chat-link-quotes) retain card identity in direct [text](src/messages/links/quoted_chat_tests.blood), [file and voice replies](src/messages/links/quoted_chat_media_tests.blood). [Schema 33 migration and reopen](src/messages/links/quoted_chat_store_tests.blood) preserve older text projections and recovered captions. [Interrupted writes](src/messages/links/quoted_link_store_tests.blood) keep the quote with its transfer.

[Reactions to shared chat cards](src/messages/links/chat_reaction_tests.blood) check the original profile, owner fields, quote, deadline and contact for typed commands, raw commands and supplied peer events. [Recovery](src/messages/links/chat_reaction_store_tests.blood) and [interrupted writes](src/messages/links/direct_link_reaction_store_tests.blood) preserve the saved card and reaction counts.

[Direct chat card deletion](docs/independent.md#deleting-direct-chat-cards) checks the original and any replacement in [typed, raw and incoming results](src/messages/links/chat_delete_tests.blood). [Scope and timing tests](src/messages/links/chat_delete_state_tests.blood) cover broadcast policy, expiry and deletion of replies after a source retirement. [Reopen](src/messages/links/chat_delete_store_tests.blood) and [twenty additional interruptions](src/messages/links/direct_link_delete_store_tests.blood) preserve reactions, quotes, marks and retired identities.

[Direct card details](docs/independent.md#direct-chat-card-details) check the complete current item and its unedited version, including the quote and reviewed counts. [Raw and typed requests](src/messages/links/chat_item_info_tests.blood) and [reopen checks](src/messages/links/chat_item_info_store_tests.blood) keep the card unverified and create no edit stamp. [Status and formatting checks](docs/independent.md#item-status-and-formatting) reject malformed nested data before returning history or dispatching an item event.

[Delayed direct reactions](docs/independent.md#checking-delayed-direct-reactions) use an independent item read to check one peer choice across a local action. [Ordering and scope](src/messages/direct/reaction_check_tests.blood), [rich content](src/messages/direct/reaction_check_rich_tests.blood) and [storage](src/messages/direct/reaction_check_store_tests.blood) cover stale counts, quotes, attachments, restart and ten interrupted writes.

[Reactions on arrival](docs/independent.md#reactions-on-arrival) support messages that reach the subscriber after a peer reaction. [Intake tests](src/messages/direct/arrival_reaction_tests.blood) cover direct text, live updates, cards, links and file offers. [Storage tests](src/messages/direct/arrival_reaction_store_tests.blood) preserve unknown reaction times and check ten interrupted writes.

[Several delayed peer reactions](docs/independent.md#checking-several-delayed-reactions) can now share one current item read. [Batch checks](src/messages/direct/reaction_batch_tests.blood) preserve local choices and reject incomplete or contradictory changes. [Live items](src/messages/direct/live_reaction_tests.blood) must match the reviewed body and phase. [Schema 34](docs/local-engine.md#conversion-to-schema-34) retains the individual times across [restart](src/messages/direct/reaction_batch_store_tests.blood).

[Reactions on earlier text](docs/independent.md#reactions-on-earlier-text) can use an explicit `.SavedText` scope. [Sent and received cases](src/messages/direct/reaction_history_tests.blood) require complete stamped plain-text history. [Restart checks](src/messages/direct/reaction_history_store_tests.blood) keep the latest text, individual times and edit versions intact.

[Earlier previews, captions and live drafts](docs/independent.md#reactions-on-earlier-previews-captions-and-drafts) now have separate review scopes. [Preview checks](src/messages/links/reaction_link_history_tests.blood) distinguish title changes and switches to plain text. [Caption checks](src/messages/edits/reaction_caption_history_tests.blood) preserve the transfer. [Draft checks](src/messages/direct/live_reaction_history_tests.blood) preserve finalization and expiry.

[Reactions on forwarded copies](docs/independent.md#reactions-on-forwarded-copies) require an explicit original chat. [Direct copies](src/messages/forwarding/forward_reaction_tests.blood), [media](src/messages/forwarding/forward_reaction_media_tests.blood) and [group and channel sources](src/messages/forwarding/forward_reaction_source_tests.blood) keep their own attribution. [Restart](src/messages/forwarding/forward_reaction_store_tests.blood) preserves the copy after local removal of the original. A new check still needs the original.

[Missing direct messages](docs/independent.md#recovering-messages-from-peer-reactions) can now be checked against a peer reaction and a separate current item. The caller chooses verification or recovery. [Unedited messages](src/messages/direct/missing_reaction_tests.blood) require one full synthetic version. [Edited messages](src/messages/direct/missing_reaction_edit_tests.blood) retain the supplied history and leave the original unknown. [Reopening](src/messages/direct/missing_reaction_store_tests.blood) preserves the message, peer changes and any unaccepted file offer together.

[Address auto-replies](docs/independent.md#address-auto-replies) now cover all eight known message types. [Bot and address tests](src/profiles/address_reply_tests.blood) check nested previews, owner claims, reports, concurrent refresh and link rotation. [Raw review](src/commands/raw_profile.blood) binds the profile action and both auto-accept steps to the receiver. [Reopen tests](src/profiles/address_reply_store_tests.blood) use a fresh read to reconcile an interrupted update.

[Welcome chat cards](docs/independent.md#welcome-chat-cards) now cover public groups, channels and contact or invitation profiles with badge and domain claims. [Prepared pages](src/connections/welcome_card_tests.blood) and [address settings](src/profiles/address_card_tests.blood) match the registered user and full message. A relay list belongs to a separate group plan. [Restart tests](src/connections/welcome_card_store_tests.blood) preserve the configured card and expire the preparation.

[Contact domain claims](docs/independent.md#contact-domain-claims) stay separate from the welcome. A direct contact must reproduce the claim and proof. A business group omits them. [Member invitations](docs/independent.md#member-invitation-cards) now accept the same cards. [Raw review](src/commands/raw_member_card_tests.blood) compares a separately chosen invitation before reserving it and requires the original receiver through the reply.

[Crossed invitations](docs/independent.md#crossed-member-invitations) now preserve the outgoing contact while a fresh roster and approved inspection confirm a retained or replaced connection. [Older invitations](docs/independent.md#older-member-invitations) can be accepted without a prior direct connection. [Raw inspection and acceptance](src/commands/raw_member_acceptance_tests.blood) follow the same receiver and reservation rules.

[Named group joins](docs/independent.md#joining-by-local-name) now cover both aliases and optional mute. A [separate read](src/groups/invitations/named_join_store_tests.blood) distinguishes the setting in the acceptance reply from the one observed after joining.

</details>
