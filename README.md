# Vena Core

**An independent SimpleX Chat client SDK written in [Blood](https://github.com/anomalyco/blood).** Vena Core lets an application prepare commands, apply supplied responses to local history and dispatch events to handlers. The reference is [SimpleX Chat Python SDK 7.1.3 and core 7.1.3.0](#reference-sdk). Neither is a runtime dependency.

> **Offline development preview.** Use synthetic messages and disposable profiles. Live relay integration is on hold. Vena Core cannot yet exchange messages with peers or transfer files. Keep real accounts, databases and keys out of the project.

[Build and test](#build-and-test) · [Examples](#examples) · [Project layout](#project-layout) · [Compatibility](docs/compatibility.md) · [Roadmap](PLAN.md#remaining-work-independent-of-stage-4) · [Contributing](AGENTS.md)

## Build and test

Install [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25), the compiler pinned in [package.blood](package.blood). Use a native toolchain with Clang. With Git and Blood on your path, clone the repository and run the first three tests.

```text
git clone https://github.com/sato942/vena-core.git
cd vena-core
blood version
blood pkg fetch
blood test --engine native src/engine/chat_ref_tests.blood
```

The [three tests](src/engine/chat_ref_tests.blood) show how a contact, group and private support thread can share a number while keeping distinct identities. The initial fetch verifies the [locked Blood regex dependency](package.lock). With that dependency cached, the root suite runs offline.

```text
blood test --engine native
blood check
blood lint
```

On Windows, the tested setup uses Clang 21, MSVC tools and the Windows SDK. Windows support is experimental. If you installed Blood under `.tools`, use `.\.tools\blood-0.0.25\bin\blood.exe` in place of `blood`.

## What runs today

| Operation | What you can verify locally |
| --- | --- |
| [History and storage](docs/local-engine.md) | Query five chat targets with five pagination modes, switch profiles and reopen protected snapshots. |
| [Messages](docs/independent.md#direct-text-batches) | Prepare sends, apply supplied results, detect replay and reconcile partial batches. Inspect [edits](docs/independent.md#direct-text-edits), [reactions](docs/independent.md#direct-reactions), [forwarded links](docs/independent.md#forwarding-direct-links-into-ordinary-groups) and [local notes](#local-notes). |
| [Contacts](docs/independent.md#connection-plans) | Inspect connection plans and supplied contact requests. Registration requires explicit approval and a matching observation. |
| [Groups and channels](#groups-and-channels) | Check membership, mentions, private support scope and public post attribution. |
| [Events](#dispatch-a-supplied-event) | Route supplied events across 54 SDK tags, match waits and buffer subscriber deliveries. The application supplies the event source and clock. |
| [Attachments](#receive-text-and-track-attachments) | Review offers and track consent, progress and recovery. A recorded offer cannot authorize receipt. |
| [Relay inspection](#inspect-a-relay-offer-offline) | Parse supplied SMP handshakes and invitation data. These checks cannot authenticate a live server. |

The [verification record](docs/compatibility.md#implementation-audit) reports **861 passing tests** in native development and release on Windows x64 and Debian x64 under WSL. A separate build without the relay implementation passed 823 tests per configuration. The [opt-in probes](docs/feasibility.md#run-the-probes) run separately.

## Examples

Each Blood block is a self-contained test within the `vena_core` package. To try one, save it in a new `*_tests.blood` file under `src/` and pass its path to `blood test --engine native` from the repository root.

| Start here | What to watch for |
| --- | --- |
| [Address a conversation](#address-a-conversation) | A private support thread has a different command argument from the public group. |
| [Decode a history page](#request-and-decode-history) | The request binds the response to a session and target. |
| [Query local history](#execute-a-local-history-query) | A local query reads registered rows without a controller. |
| [Apply a direct message twice](#prepare-and-apply-direct-text) | The first response returns `Accepted`. The second returns `Replay` and leaves one item in history. |
| [Dispatch an event](#dispatch-a-supplied-event) | A waiter and a subscriber can both observe the same event. |

For more operations, see [profiles](#read-and-switch-profiles), [group administration](#groups-and-channels), [files](#receive-text-and-track-attachments), [snapshot recovery](#reopen-disposable-data) and the [full client guide](docs/independent.md).

## Project layout

The SDK is one Blood package, `vena_core`. Start in [src](src) and look beside each implementation for its `*_tests.blood` files. The [contributor guide](AGENTS.md#source-and-test-map) links individual operations to their source and tests.

| Area | Where to look |
| --- | --- |
| Local state | [Engine, history and storage](src/engine) · [Chat metadata and permissions](src/chats) |
| Identity | [User lifecycle](src/users) · [Profiles and addresses](src/profiles) |
| Relationships | [Connection plans and links](src/connections) · [Contacts and business requests](src/contacts) |
| Client | [Dispatch, events and bot helpers](src/client) · [Raw commands and settings](src/commands) |
| Messages | [Shared batches](src/messages) · [Direct chats](src/messages/direct) · [Group messages](src/messages/groups) · [Notes](src/messages/notes) |
| Message content | [Edits and history](src/messages/edits) · [Rich links](src/messages/links) · [Mentions](src/messages/mentions) · [Forwarding](src/messages/forwarding) · [Attachments and transfers](src/files) |
| Group administration | [Profiles and rosters](src/groups) · [Join links](src/groups/links) · [Invitations](src/groups/invitations) · [Member contacts](src/groups/member_contacts) · [Private support](src/groups/support) |
| Public conversations | [Channels, public posts and channel relay management](src/channels) |
| Transport | [Offline SMP and invitation parsing](src/relay) · [Separate opt-in probes](probes) |
| Documentation | [Implementation guides](docs) · [Pinned SDK reference](docs/sdk-7.1.3) · [Development plan](PLAN.md) · [Handover](handover.md) |

## Address a conversation

The five [chat references](src/engine/chat_ref.blood) distinguish a contact, a public group, a local note folder, group support and one member's support thread. Numeric IDs can overlap. The local command argument alone grants no access.

```blood
namespace vena_core

test "select a group or a private support thread" {
    let group = ChatRef.Group(42)
    let thread = ChatRef.MemberSupport { group_id: 42, member_id: 17 }
    assert group.command_arg() == "#42"
    assert thread.command_arg() == "#42(_support:17)"
}
```

## Request and decode history

[HistoryRequest](src/engine/history.blood) carries the session separately from the controller text. Keep each request paired with its own response. Pass the current session to `decode` so that a stale generation, different owner or other profile is refused. The supplied JSON cannot establish the local session by itself.

```blood
namespace vena_core

test "check a supplied private history page" {
    let session = HistorySession { user_id: 7, generation: 3, owner: .Some(11) }
    let request = HistoryRequest {
        session
        target: .MemberSupport { group_id: 42, member_id: 17 }
        page: .Before { item_id: 81, count: 20 }
        search: .Some("/help now")
    }
    assert request.command()? == "/_get chat #42(_support:17) before=81 count=20 search=/help now"
    let reply = r#"{"result":{"type":"apiChat","user":{"userId":7,"activeUser":true},"chat":{"chatInfo":{"type":"group","groupInfo":{"groupId":42},"groupChatScope":{"type":"memberSupport","groupMember_":{"groupId":42,"groupMemberId":17}}},"chatItems":[],"chatStats":{"unreadCount":0,"unreadMentions":0,"reportsCount":0,"minUnreadItemId":0,"unreadChat":false}}}}"#
    let .Page(page) = request.decode(session, reply)? else { fail HistoryError.UnexpectedResult }
    assert page.target == request.target && page.items.is_empty()
    assert page.nav_info is .None
}
```

The [decoder tests](src/engine/history_tests.blood) exercise empty and populated pages for all 25 pairs. `HistoryResponse.Page` preserves nested private records, statistics and optional navigation. A declared `chatCmdError` returns `CommandError`. An outer error fails with `HistoryError.ApiError`. Decoding alone never changes stored history.

## Execute a local history query

Use `LocalEngine.new()` for an isolated engine or `with_owner` with a distinct ID for each independent engine. Registration is a trusted application decision. Once Vena has observed the public group, a [fresh support review](docs/independent.md#private-support) is also required. This standalone example reads the last item in an authorized thread. It also shows how the page can correct member attention while leaving the message unread.

```blood
namespace vena_core

test "read private support history in memory" {
    let engine = LocalEngine.with_owner(11)
    let session = engine.create_profile(7)?
    let _ = engine.start(session, StartOptions {})?
    let chat = LocalChat { session, target: .MemberSupport { group_id: 42, member_id: 17 } }
    engine.register(chat, .Some(0))?
    let row = LocalItem {
        item_id: 1, created_at: 10, item_ts: 10
        direction: .GroupReceived(17), text: "example", content: .Some(.Text), unread: true
    }
    assert engine.append(chat, row)?
    let page = engine.history(HistoryRequest { session, target: chat.target, page: .Last(1) })?
    assert page.items.len() == 1 && page.items[0].unread
    assert page.attention_changed && page.attention is .Some(1)
    engine.close()?
}
```

The [local query](docs/local-engine.md#history-selection) rejects content filters on support threads and nonempty searches with initial pagination. The formatter can represent both. See the [typed](src/engine/local_history_tests.blood) and [raw](src/commands/raw_commands_tests.blood) query matrices.

## Prepare and apply direct text

This example pairs a [pending request](src/messages/direct/text_batch.blood) with a synthetic controller response. The returned IDs follow request order. The local history query orders direct items by creation time and then ID.

```blood
namespace vena_core

test "apply a supplied direct text response once" {
    let engine = LocalEngine.with_owner(11)
    let session = engine.create_profile(7)?
    let _ = engine.start(session, StartOptions {})?
    let chat = LocalChat { session, target: .Direct(42) }
    engine.register(chat, .None)?
    let request = engine.prepare_text(chat, ["hello"])?
    assert request.command(engine)? == r#"/_send @42 json [{"msgContent": {"type": "text", "text": "hello"}, "mentions": {}}]"#
    let reply = r#"{"result":{"type":"newChatItems","user":{"userId":7,"activeUser":true},"chatItems":[{"chatInfo":{"type":"direct","contact":{"contactId":42}},"chatItem":{"chatDir":{"type":"directSnd"},"meta":{"itemId":9,"createdAt":"2026-01-01T00:00:00.123Z","itemTs":"2026-01-01T00:00:00Z","itemText":"hello","itemStatus":{"type":"sndNew"},"hasLink":false,"editable":true,"itemSharedMsgId":"example"},"content":{"type":"sndMsgContent","msgContent":{"type":"text","text":"hello"}},"mentions":{},"reactions":[]}}]}}"#
    assert engine.apply_text(request, reply)? == .Accepted([9])
    assert engine.apply_text(request, reply)? == .Replay([9])
    assert engine.item(chat, 9)?.text == "hello"
    let quote = engine.prepare_reply(chat, 9, "follow-up")?
    assert quote.command(engine)?.ends_with(r#""quotedItemId": 9}]"#)
    let edit = engine.prepare_edit(chat, 9, "hello again")?
    assert edit.command(engine)? == r#"/_update item @42 9 json {"msgContent": {"type": "text", "text": "hello again"}, "mentions": {}}"#
    engine.close()?
}
```

For durable history, prepare the request in a store transaction. Use `LocalStore.apply_text` for [batches](docs/independent.md#direct-text-batches) and [quoted replies](docs/independent.md#quoted-direct-replies). Use `LocalStore.apply_edit` for [text edits](docs/independent.md#direct-text-edits). In this example only the original message is applied. Applying the edit would invalidate the pending quote. See the [quote tests](src/messages/direct/text_quote_tests.blood) and [edit tests](src/messages/edits/text_edit_tests.blood) for complete examples using supplied responses.

For a [time-aware edit](docs/independent.md#direct-text-edits), call `prepare_edit_at` and `command_at` with signed UTC microseconds. The clockless example above uses the saved eligibility flag. Use [text_versions](src/messages/edits/direct_history.blood) for saved bodies and [record_item_info](src/messages/edits/direct_history_tests.blood) to add matching supplied versions. [Deletion](src/messages/direct/direct_delete_tests.blood), [reaction](src/messages/direct/direct_reaction_tests.blood) and [timer](src/messages/direct/direct_timer_tests.blood) tests show which fields survive and when a retry fails. The [store tests](src/messages/direct/direct_store_tests.blood) exercise migration and replay after reopening.

To [edit a direct link](docs/independent.md#direct-link-edits) or add a preview to direct text, call `prepare_link_edit(chat, id, text, preview, now_us)` with a complete `LinkPreviewInput`. Use `prepare_edit_at` to return to plain text. Format with `command_at` and supply the paired response to `apply_edit`. For an incoming link, use `review_received_link` before `apply_received_edit` or a [delayed edit check](docs/independent.md#checking-delayed-direct-edits). Preview-only changes create versions. The original quote and link filter stay unchanged.

To [forward direct text](docs/independent.md#direct-text-forwarding), review the source contact and destination with `forward_access`. Pass the resulting access record, ordered IDs, optional TTL and current time to `prepare_forward`. Use `plan_command` to check eligibility and `command` for the send. Supply the response to `apply_forward`. The [examples](src/messages/forwarding/direct_forward_tests.blood) demonstrate how a changed source invalidates a pending request.

For [rich links between direct chats](docs/independent.md#forwarding-direct-links), use the same commands. Vena checks the full preview, including the URI and inline image fingerprints. A mixed file plan shows `ForwardDisposition.Link` for an eligible link. The link creates no file job. [Files in the same batch](src/messages/forwarding/forward_link_batch_tests.blood) still require separate approval.

To [forward a direct link into an ordinary group](docs/independent.md#forwarding-direct-links-into-ordinary-groups), refresh the roster first. Use `forward_access` with the group as destination and pass `.None` for the TTL to `prepare_forward`. A web preview needs no file permission. The group’s SimpleX link restriction applies to the visible message and supplied formatting. A literal `@` stays plain text. Use `prepare_forward_info` with the first contact for a known original.

## Dispatch a supplied event

[`ClientDispatch.receive`](src/client/client_receive.blood) checks the receiver and supplied result before invoking a handler. A connection can satisfy the oldest pending wait without proving which request caused it. A subscriber can still read the same event.

```blood
namespace vena_core

test "dispatch a supplied connection observation" {
    let engine = LocalEngine.new()
    let session = engine.create_profile(7)?
    let _ = engine.start(session, StartOptions {})?
    engine.register(LocalChat { session, target: .Direct(42) }, .None)?
    let client = engine.start_dispatch(session)?
    let sub = client.subscribe(engine, .Some("contactConnected"), 1)?
    let ticket = client.wait_for(engine, .Connection, 30)?
    client.accepted(engine, ticket, 10)?
    let text = r#"{"result":{"type":"contactConnected","user":{"userId":7,"activeUser":true},"contact":{"contactId":42}}}"#
    let input = EventInput { source: client.receiver(), envelope: text, now_ms: 11 }
    let delivery = client.receive(mut engine, input) { _, _ => .Continue }?
    assert delivery.report.claimed == 1
    let .Some(copy) = client.next_delivery(engine, sub)? else { fail LocalError.UnknownItem }
    assert copy.targets() == [ChatRef.Direct(42)]
    assert client.finish_report(mut engine)?.discarded_events == 0
    engine.close()?
}
```

See [event routing](docs/sdk-7.1.3/events.md#which-events-vena-can-consume) for the required state for each route. Use `LocalStore.receive_event` for persistent file observations. A paused receiver or full subscriber returns `PendingWork` before delivery. Keep the input until the pause ends or space becomes available.

## Receive text and track attachments

For a [received group forward](docs/independent.md#received-group-attribution), inspect `LocalItem.forwarded`. A `GroupLink` report exposes the display name, optional group kind and whether a member was reported. `GroupName` preserves a name alone. `GroupReference` represents a reported group with no original item ID. Copies keep the report. None of these forms permits an original lookup or joins a group. Use the journal for attributed file offers and approve receipt separately.

Use an active `Receiver` with `decode_event`. Apply a single direct chat's incoming text batch with [`record_direct_text`](src/messages/direct/incoming_text.blood). A timed unread item gets its deadline on `mark_read_at`. Use `next_direct_expiry` to schedule `expire_direct` for one chat. To process the active profile, start a [direct expiry worker](docs/independent.md#running-direct-expiry) with `DirectExpiryWorker.new(session)`. Cancel and join its task before closing the store. A supplied contact can also [select a default TTL](src/messages/direct/direct_preferences.blood). [Received replies](docs/independent.md#received-replies) keep their own quote even when the source is absent. For an [edit or deletion](docs/independent.md#received-text-changes), use `review_received_text` before applying the event.

For [mixed batches](docs/independent.md#mixed-message-batches), call `prepare_messages` with reviewed access, ordered `MessageInput` values, file limits and an optional direct TTL. Call `apply_messages` with the same access and the supplied result. `SentBatch.item_ids` follows request order, even when history sorts the rows differently. `SentBatch.files` pairs each file ID with its item ID. Use `reconcile_messages` for [partial results](src/messages/message_results_tests.blood). A direct batch can quote one source on a text, link or attachment entry. Reviewed ordinary groups and private support threads accept untimed batches without quotes.

For a [direct link](docs/independent.md#outgoing-direct-links), use `.Link(DirectLink { text: "Read this", preview: LinkPreviewInput { uri: "https://example.invalid/story", title: "Story", description: "Summary", content: .Some(.Page) } })` in that vector. Supply the preview yourself. Vena never visits the URI. The [saved preview](src/messages/links/received_link.blood) exposes `matches_uri` and `has_image`. An inline image creates no file job.

When [quoting a link](docs/independent.md#quoted-direct-links), text, file and voice replies keep the preview on `row.quote` or `row.received_quote`. A link, image or video reply keeps only the quoted text. An incoming quote can arrive before the original. Call `resolve_direct_quote` to check whether its identity and content match a local message.

### Captions and edit recovery

For [outgoing attachments](src/files/outgoing_file.blood), review the chat and permissions, call `prepare_attachments` or `prepare_timed_attachments` and pass the matching response to `apply_attachments`. A short result writes nothing. [Reconciliation](src/files/attachment_partial.blood) needs a current receiver, the paired error list and a unique match. A command refusal or an ambiguous result never authorizes a retry.

To [edit a direct attachment caption](docs/independent.md#direct-attachment-captions), call `prepare_direct_caption(chat, id, caption, content, now_us)` with the same media kind, preview and duration. Format with `command_at` and apply the paired result with `apply_edit`. An empty caption clears the text. For a received update use `review_received_caption` and `apply_received_edit` under the active receiver. Inspect prior bodies with `text_versions`. The file job and download decision stay unchanged.

For [unordered direct edits](docs/independent.md#checking-delayed-direct-edits), pass the text or caption review to `prepare_received_edit_check(review, now_us, event)` before applying the event. Read `pending.command_at(engine, now_us)` and supply the item-info reply to `record_received_edit_check(pending, now_us, reply)`. Use the current UTC microsecond clock at each step.

If the original direct text, link or attachment is absent, use [direct edit recovery](docs/independent.md#direct-edits-without-a-local-original). Call `prepare_missing_direct_edit(receiver, chat, now_us, event)`, read `pending.command_at(engine, now_us)` and pass the separate response to `record_missing_direct_edit(pending, now_us, reply)`. A saved ready contact is required. `original_unseen` identifies a history that begins with the earliest supplied body at revision one. For a [recovered link](src/messages/links/missing_link_edit_tests.blood), the event and read must agree on the full current preview. Earlier versions can have the same display text. Check `LocalTextVersion.display_only` before treating a prior body as evidence of its message kind.

A [recreated direct caption](docs/independent.md#recovering-direct-captions) can have media content with no file. Check `row.caption_media`. For an existing file invitation, pass `.Some(limits)` as the last argument to `prepare_missing_direct_edit`. The event and separate read must match and the history must include an earlier version. An `Offered` job still needs explicit approval. An unread timer starts with `mark_read_at`.

### Attachment forwarding and receipt

For [attachment forwarding](docs/independent.md#direct-attachment-forwarding), extend the pair review with `forward_file_access` and prepare a forward. Inspect each item in `decode_forward_plan`. Depending on availability, a forward can include the file, only its caption or image preview, or omit the item. Call `approve_file_forward` with the exact plan before formatting the send. The [examples](src/messages/forwarding/forward_files_tests.blood) cover a mixed batch and a partial result.

For [direct deletion](docs/independent.md#direct-deletion), call `prepare_delete` with text, link and attachment IDs from one chat. Format with `command` and pass the matching result to `apply_delete`. Use `review_received_delete` and `apply_received_delete` for an incoming deletion. A mark retains the latest caption and stops unfinished local jobs. A [marked link](docs/independent.md#deleting-direct-links) keeps its preview, quote, reactions and timer. Removal retires the message and any file ID. Neither operation deletes physical files or confirms a remote cancellation.

For [direct reactions](docs/independent.md#direct-reactions), pass the current permission in `ReactionAccess`. Use `prepare_reaction_at` and `command_at` when the message has a running expiry timer. Apply the paired response with `apply_reaction`. For an incoming change use `review_received_reaction` with the active receiver, then `apply_received_reaction`. An event alone never changes history. For [sent or received links](src/messages/links/direct_link_reaction_tests.blood), both paths require the complete message and its saved preview. Reactions leave the link unopened.

To [look up a forwarded original](docs/independent.md#forwarded-media-originals), supply the copy's chat and item ID, the separately authorized source chat and a UTC clock to `prepare_forward_info`. Pass the matching result to `decode_forward_info`. A direct, group or channel original needs a matching shared identity. For a direct link, `Details` returns the current original and the full version of the copy, even if the original was later edited. For media, this checks the original transfer and the copy, including a caption or preview without a file. A lookup never approves receipt.

For [incoming files](docs/independent.md#incoming-files), use [`record_direct_messages`](src/messages/direct/incoming_messages.blood) to save direct text, [links with previews](docs/independent.md#received-direct-links) and invitations together or `record_file_offer` to record one invitation. Only new offers appear in the batch result. Recording leaves the transfer unapproved. The caller supplies consent and a private destination. For a [timed direct offer](src/files/file_timing.blood), use `receive_into_at` with the current time in UTC microseconds. The first read starts the timer. A nonterminal job blocks expiry. Use `file_jobs` after reopen and a fresh receiver for `observe_file`. The [store tests](src/files/file_store_tests.blood) demonstrate recovery and cleanup.

## Local notes

For [plain text notes](docs/independent.md#local-notes), register a `Local` folder, call `prepare_notes(folder, texts)` and pass its supplied result to `apply_text`. For [mixed notes](src/messages/notes/note_media_tests.blood), use `prepare_messages` with folder access and no TTL. Both prepare `/_create`. A note file stays `LOCAL` and has no transfer to cancel.

To [forward notes](docs/independent.md#forwarding-notes), use `note_forward_access` for a folder source or `forward_access` for a contact. Choose the destination separately. A plain note carries no contact attribution. A direct or ordinary group message saved as a note keeps its original attribution on the next forward. Only a direct destination accepts a timer.

Use [`prepare_edit` or `prepare_note_caption`](docs/independent.md#note-edits-and-versions) to change an editable note while retaining its earlier versions. `apply_edit` checks the supplied result. `text_versions` lists the current and earlier bodies. Only a caption may change on an existing attachment.

**All four deletion modes remove a note in the pinned core**, including `internalMark`. Use [`prepare_delete`](docs/independent.md#note-removal) with `Internal` for a folder. `prepare_note_removal` explicitly permits all four tokens. Applying a matching result removes the note, its versions and its file metadata. Vena leaves file bytes untouched.

## Read and switch profiles

Use [prepare_user_read](src/users/user_reads.blood) to check an active user or a complete list against the registered profile IDs. The [user guide](docs/independent.md#sdk-users) covers first use, creation, selection and removal. The [activation tests](src/users/user_activation_tests.blood) switch profiles, reopen the store and recover queued work under the original profile. A supplied selection never verifies a password.

Use [record_active_user](src/profiles/profile_state.blood) to save a reviewed profile. [Profile operations](docs/independent.md#profiles-and-addresses) reconcile supplied changes, address settings, auto-accept and bot setup. Changes survive reopen. The snapshot omits password material. A prepared command stays in memory.

Use [prepare_metadata](src/chats/metadata_reads.blood) for a registered direct chat or public group. [Chat metadata](docs/independent.md#chat-metadata-and-custom-data) covers contact preferences, group membership and custom data. After a generic success, confirm the target and value with a fresh read before saving custom data.

For a complete [`contactUpdated` event](docs/independent.md#contact-preference-refresh), call `record_contact_update(chat, event)` under the same receiver. Read `saved_contact(chat)` again before preparing the next send. A changed timer default leaves existing message deadlines intact. A reduced notification requires a fresh contact read.

After a local profile update, call [`inherited_contact_reads(session)`](docs/independent.md#refreshing-inherited-permissions) to find stale permissions even when the update summary omits a contact. Use each review's `command(engine)` and supply the corresponding contact result to `record_preference_refresh`. Reopening and repeating the scan finds only unresolved contacts. Explicit overrides stay in place.

## Groups and channels

### Group messages and forwarding

For a new ordinary group, prepare [group creation](src/groups/group_creation.blood) with a [GroupProfile](src/groups/group_profile.blood) and an explicit incognito choice. Apply the matching `groupCreated` response to register its public chat. Only an active owner with a fresh list can [replace the group profile](src/groups/group_update.blood). These operations never create a private support scope.

For [ordinary group sends](docs/independent.md#ordinary-group-sends), record a full member list for the active user. Call `prepare_group_text(chat, texts)` for plain text, `prepare_messages` for mixed content or `prepare_attachments` for files alone. An active author or higher can prepare text and [links with supplied previews](docs/independent.md#outgoing-group-link-previews). Voice and other files have separate role checks. A direct chat, note folder, ordinary group, public group or channel can also [forward into the group](src/messages/forwarding/group_forward_tests.blood). Refresh the roster after reopening. Private support uses its own scope and permissions.

To [mention a member](docs/independent.md#composing-group-mentions), pass `DirectText { text: "Hi @New!", mentions: [GroupMention { label: "New", member_id: 18 }] }` in the batch to `prepare_composed_group_text(chat, messages)`. Use the membership ID for this group. Up to three different members can be mentioned in each message. In mixed ordinary group batches, `AttachmentInput` captions and `DirectLink` text accept the same field. An inline preview creates no file job. `prepare_group_text` keeps every name literal.

To [record an incoming group batch](docs/independent.md#receiving-ordinary-group-messages), refresh the roster, decode a supplied `newChatItems` event on the current receiver and call `record_group_messages(chat, event, limits)` on the engine or store. It saves text, [rich links](docs/independent.md#received-group-link-previews) and file invitations together. File consent is separate.

Use `row.link_preview` to distinguish a reviewed preview from a plain URL in the `.Link` filter. Check `preview.matches_uri(uri)` and `preview.has_image()` to compare a supplied URI or check for an image. The library never opens the URI. A preview alone cannot create a file job.

To [forward from an ordinary group](docs/independent.md#forwarding-from-ordinary-groups), call `group_forward_access(source, destination, revision, allowed, ids, observation)`. Supply a current `apiChat` page or `newChatItems` batch containing the stored public items. Use the resulting access with the text or attachment workflow. A stale roster, private thread or mismatched author fails the review.

To [forward from a public group or channel](docs/independent.md#forwarding-from-public-groups-and-channels), refresh the roster and call `record_public_posts(receiver, chat, ids, observation, limits)` with a current page or batch. Then use `group_forward_access` with a direct chat, note folder or ordinary group as the destination. Vena keeps a named author separate from a post shown under the group's name. A signature status describes the supplied record only. File receipt still needs separate consent.

To [post to a public group or channel](docs/independent.md#posting-to-public-groups-and-channels), choose `PublicSend { sender: .Member }` or, for an owner, `PublicSend { sender: .Group }`. Use `prepare_public_text`, `prepare_public_messages` or `prepare_public_attachments`. For a forward, supply the source and sender to `public_forward_access`. Vena checks the supplied sender and signature status against the request and group settings. It does not sign, verify signatures or send traffic.

[Forwarded mentions](docs/independent.md#forwarding-group-mentions) use the current member names in text and captions. Only a copy in the same group can keep the member references. If a member cannot be resolved, that copy is unavailable. A literal `@name` stays literal.

### Group edits and item details

To [edit your own ordinary group message](docs/independent.md#ordinary-group-edits), call `prepare_group_edit(chat, id, text, mentions, now_us)` or `prepare_group_caption(chat, id, caption, content, mentions, now_us)`. To add or replace a [rich link](docs/independent.md#sent-group-link-edits), use `prepare_group_link_edit(chat, id, text, preview, mentions, now_us)`. To remove the preview, supply nonempty text to `prepare_group_edit`. Supply a current roster and UTC microseconds. Call `command_at(engine, now_us)` with a fresh clock and pair the reply with `apply_edit`. A change to the mention map alone leaves the original message intact. [Text](src/messages/edits/group_edit_tests.blood) and [caption examples](src/messages/edits/group_caption_tests.blood) use synthetic replies.

For [incoming group edits](docs/independent.md#received-group-edits), record the original batch first. Decode each `chatItemUpdated` under the current receiver and call `record_group_edit(chat, id, event)` in order. A [rich link](docs/independent.md#received-group-link-edits) can change without changing its text. The original link filter and read state survive conversion between a link and plain text. A caption change leaves file approval and progress alone. Use `text_versions` for the saved history. A version marked `display_only` gives no evidence of a preview.

If ordinary group text, a [rich link](docs/independent.md#recovering-group-link-edits) or a caption [arrives as an edit without a local original](docs/independent.md#group-edits-without-a-local-original), call `prepare_missing_group_edit(chat, id, event)` under a fresh roster. Use `pending.command(engine)` for the separate read and supply its response to `record_missing_group_edit(pending, reply)`. A current link requires matching full previews in the event and the response, even if the history contains only displayed text. The earliest observed body starts at revision one. The original wording remains unknown.

A [recreated caption](docs/independent.md#recovering-group-captions) with `caption_media` has no file job. To include genuine invitations, pass `.Some(limits)` as the last argument to `prepare_missing_group_edit`. A matching invitation creates an `Offered` job. Receipt requires separate approval.

If events may be out of order or an earlier body returns `PendingWork`, use [`prepare_group_edit_check(chat, id, event)`](docs/independent.md#checking-delayed-group-edits). Read `pending.command(engine)` and supply the separate item-info response to `record_group_edit_check(pending, envelope)`. The result distinguishes a new revision, recovered history, confirmation and a superseded event.

For [sent group item details](docs/independent.md#ordinary-group-item-details), use `prepare_group_item_info(chat, id)`, `pending.command(engine)` and `decode_group_item_info(pending, envelope)`. Use `record_group_item_info` to retain matching version IDs and times for eligible edits. A version returned as text leaves any previously observed preview intact. A known local original requires `prepare_forward_info` with its original chat. The returned member statuses describe the supplied response. They do not confirm delivery.

### Channel profiles and relays

For a channel or relayed public group, [prepare a full profile or access-only replacement](docs/independent.md#channel-profile-updates) against a fresh owner review. The full profile must include the same public ID, kind and link. Omitted access fields are cleared. Use `apply_group_profile` for the supplied result or `mark_group_profile_uncertain` for a lost reply. A reported domain match does not verify the domain locally.

For a registered public group, [prepare_roster](src/groups/roster_reads.blood) builds a reviewed request. Pass the matching `groupMembers` envelope to `record_roster`. Use `saved_roster` to prepare an action and `saved_member` to inspect a member. [Member results](src/groups/member_results.blood) distinguish reported and omitted targets. A `RosterRefresh` event or a successful member-change result requires a new list before another action.

For a new channel, call [prepare_public_group_creation](src/channels/public_group_creation.blood) with the profile, incognito choice and selected relay IDs. A complete supplied result registers only the public chat. A failed batch returns [per-relay observations](src/channels/relay_attempts.blood) without registering a chat. A missing reply requires reconciliation before retrying.

For a [channel or relayed public group](docs/independent.md#channel-metadata), obtain a complete roster in the current session. [public_group_view](src/channels/channel_views.blood) shows the role-filtered list and keeps local and advertised counts separate. [prepare_public_group_query](src/channels/channel_queries.blood) prepares relay and domain requests and checks supplied responses. These reports do not establish domain ownership or relay reachability. [Group link management](docs/independent.md#group-links) covers the channel owner's existing link. A conflict or deletion requires another lookup.

To [add relays](src/channels/relay_addition.blood), supply an owner link inspection and a relay list for the reviewed channel. Refresh both and the roster after a result or a lost reply. Operators can [clear a reported rejection](src/channels/relay_allowance.blood) for a departed relay. That leaves membership inactive.

### Private support and invitations

For [private support](docs/independent.md#private-support), register the exact thread and supply the complete group roster under the active profile. Use [support_summary](src/groups/support/support_review.blood) for observed counters, [support_recipients and prepare_support_history](src/groups/support/support_access.blood) for routing and reads, and [prepare_support_text](src/messages/direct/text_batch.blood) with `apply_text` for supplied send results. Refresh the roster after restart. No command here contacts a peer.

[Private support results](docs/independent.md#private-support-results) cover a moderator's thread list, whole-thread reads and deletion of a named member's thread. Use `prepare_support_list` for a supplied list and `prepare_support_change` with `apply_support_change` for a read or deletion. A changed thread or lost reply requires review. The item-by-item group response omits the private scope and cannot confirm these changes.

To invite a contact or a member of another group, use [prepare_group_invitation](src/groups/invitations/group_invitations.blood). Pass the supplied response to [record_group_invitation](src/groups/invitations/invitation_results.blood) and confirm the member with a fresh list. For [incoming invitations](src/groups/invitations/incoming_invitation.blood), approve the exact public group before registration. Review the host in a fresh member list before [joining](src/groups/invitations/group_transition.blood). A leave result preserves saved history.

## Reopen disposable data

[LocalStore.open](src/engine/local_store.blood) takes a private directory, a stable unique owner ID, a 32-byte secret and an open mode. Use `transaction` for reads and writes, including support reads that can change attention. Release the receive lease before closing. Follow the [recovery guide](docs/local-engine.md#protected-recovery) for failed stops, uncertain commits and migrations.

Vena Core writes **schema 28**. Earlier schema 28 readers may reject [rich links copied into ordinary groups](docs/independent.md#forwarding-direct-links-into-ordinary-groups). Opening schemas 1–27 requires explicit `.Migrate`. The [migration guide](docs/local-engine.md#conversion-to-schema-28) describes group previews, recovered captions, display-only history, version previews and earlier shared-ID retirement checks. Existing history gains no inferred previews. A migrated chat with older retirements lacks that evidence and cannot recover a missing direct edit. Keep disposable test directories separate across builds. The compiler's cryptography and TLS remain unaudited. Keep real accounts, messages and keys out of this project.

## Inspect a relay offer offline

[`SmpServer.effective`](src/relay/smp_settings.blood) chooses an endpoint without DNS. [`inspect_smp_hello`](src/relay/smp_handshake.blood) compares supplied handshake fields and exposes unverified server information. [`inspect_invitation`](src/relay/invitation_uri.blood) parses full invitation data and preserves queue order. Treat all outputs as sensitive. The [live prerequisites](docs/relay.md#live-prerequisites) remain unresolved.

## Reference SDK

The target is `simplex-chat==7.1.3` and `core-7.1.3.0`. The [source map](docs/sdk-7.1.3/README.md) covers 15 Python modules. Its [inventory](docs/python-sdk-7.1.3.json) lists 75 commands, 73 response tags, 54 event tags and 56 asynchronous convenience methods. Check the [capability map](docs/compatibility.md#capability-map) for the corresponding Blood paths and gaps.

## What comes next

The [next independent task](PLAN.md#remaining-work-independent-of-stage-4) is forwarding rich links from ordinary groups into direct chats. Live delivery stays on hold. UI, bot policy, servers and hosting administration are outside this library.
