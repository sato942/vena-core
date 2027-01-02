# Vena Core SDK guide

[Build and test](../README.md#build-and-test) · [Examples](#examples) · [Project layout](#project-layout) · [Progress](../PROGRESS.md) · [Reference SDK](#reference-sdk)

Use this guide with the offline `vena_core` package and disposable profiles. The caller supplies controller responses, events and time. Applying a response can change local history. Only an independent recipient can confirm delivery.

## Setup notes

Follow the [build commands](../README.md#build-and-test) with the version in [package.blood](../package.blood). The first `blood pkg fetch` verifies the [locked Blood image and regex packages](../package.lock). Once cached, the root tests run offline. When upgrading to 0.0.30, run `blood load .` in each package to rebuild the local compiler stores. The current SDK writes [schema 54](local-engine.md#conversion-to-schema-54).

On Windows, the tested setup uses Clang 21, MSVC tools and the Windows SDK. Windows support is experimental. If you installed Blood under `.tools`, use `.\.tools\blood-0.0.30\bin\blood.exe` in place of `blood`. On Debian x64 under WSL we used Clang 19 and `./.tools/blood-0.0.30-linux-x86_64/blood`. For `blood guide` and `blood rewrite`, use the same build in a private Linux directory such as `~/.blood/toolchains/v0.0.30/blood`. Blood rejected the guide directory on the group-writable Windows mount. The Linux-native copy passed the guide and package checks.

[Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) requires Clang 16 or newer on x64. Non-Windows arm64 targets require Clang 18 or newer, or Apple Clang 17 or newer. Only Windows and Debian x64 were exercised. For a trusted checkout that still pins an older compiler, follow the [migration order](feasibility.md#blood-capabilities-and-provider-gaps) before running the normal build.

For a first example, run `blood test --engine native src/engine/chat_ref_tests.blood`. The [three tests](../src/engine/chat_ref_tests.blood) show why a contact, group and private support thread with the same number have distinct identities.

## What runs today

| Operation | What you can verify locally |
| --- | --- |
| [History and storage](local-engine.md) | Query five chat targets with five pagination modes, [search by chat name](independent.md#scoped-history-shortcuts), switch profiles and reopen protected snapshots. |
| Settings | [Mute or unmute a user](#mute-or-unmute-a-user), verify [receipt defaults](#change-receipt-defaults), change [per-chat settings](#change-chat-settings) and check [personal member filters](#change-member-message-settings) using supplied responses. |
| [Messages](independent.md#direct-text-batches) | Prepare sends, apply supplied results, detect replay and reconcile partial batches. Inspect [edits](independent.md#direct-text-edits), [reactions](independent.md#direct-reactions), [forwarded links](independent.md#forwarding-direct-links-into-ordinary-groups) and [local notes](#local-notes). |
| [Contacts](independent.md#connection-plans) | Inspect connection plans and supplied contact requests. Registration requires explicit approval and a matching observation. |
| [Groups and channels](#groups-and-channels) | Check membership, mentions, private support scope and public post attribution. |
| [Events](#dispatch-a-supplied-event) | Route supplied events across 54 SDK tags, match waits and buffer subscriber deliveries. Use [a receive loop or iterator](independent.md#polling-a-supplied-source) with an application source and clock. |
| [Image resizing](#resize-an-image) | Convert in-memory PNG or JPEG bytes, create a profile or message preview, or request an explicit output format. |
| [Attachments](#receive-text-and-track-attachments) | Review offers and track consent, progress and recovery. A recorded offer cannot authorize receipt. |
| [Relay inspection](#inspect-a-relay-offer-offline) | Parse supplied SMP handshakes and invitation data. These checks cannot authenticate a live server. |

On Blood 0.0.30, all **2,241 SDK tests** passed in development and release on Windows x64 and Debian x64 under WSL. The [implementation audit](compatibility.md#implementation-audit) records the separate 2,203-test build without relay state, six guide examples and five [storage, scheduling and loopback probes](feasibility.md#run-the-probes). Follow the [upgrade procedure](../AGENTS.md#start-every-development-cycle-with-blood) before development.

## Examples

Each Blood block is a self-contained test within the `vena_core` package. To try one, save it in a new `*_tests.blood` file under `src/` and pass its path to `blood test --engine native` from the repository root.

| Start here | What to watch for |
| --- | --- |
| [Address a conversation](#address-a-conversation) | A private support thread has a different command argument from the public group. |
| [Decode a history page](#request-and-decode-history) | The request binds the response to a session and target. |
| [Query local history](#execute-a-local-history-query) | A local query reads registered rows without a controller. |
| [Apply a direct message twice](#prepare-and-apply-direct-text) | The first response returns `Accepted`. The second returns `Replay` and leaves one item in history. |
| [Dispatch an event](#dispatch-a-supplied-event) | A waiter and a subscriber can both observe the same event. |
| [Resize an image](#resize-an-image) | Size limits apply to the final encoded bytes or complete preview URI. |

For more operations, see [profiles](#read-and-switch-profiles), [group administration](#groups-and-channels), [files](#receive-text-and-track-attachments), [snapshot recovery](#reopen-disposable-data) and the [full client guide](independent.md).

## Project layout

The SDK is one Blood package, `vena_core`. Start in [src](../src) and look beside each implementation for its `*_tests.blood` files. The [source and test map](../SOURCE_MAP.md) links each operation to its implementation, tests and rules. Follow the [contributor instructions](../AGENTS.md#source-and-test-map) before making changes.

| Area | Where to look |
| --- | --- |
| Local state | [Engine, history and storage](../src/engine) · [Chat metadata and permissions](../src/chats) |
| Identity | [User lifecycle](../src/users) · [Profiles and addresses](../src/profiles) |
| Relationships | [Connection plans and links](../src/connections) · [Contacts and business requests](../src/contacts) |
| Client | [Dispatch, events and bot helpers](../src/client) · [Raw commands and settings](../src/commands) |
| Messages | [Shared batches](../src/messages) · [Direct chats](../src/messages/direct) · [Group messages](../src/messages/groups) · [Notes](../src/messages/notes) |
| Message content | [Edits and history](../src/messages/edits) · [Rich links](../src/messages/links) · [Mentions](../src/messages/mentions) · [Forwarding](../src/messages/forwarding) · [Attachments, image resizing and transfers](../src/files) |
| Group administration | [Profiles and rosters](../src/groups) · [Join links](../src/groups/links) · [Invitations](../src/groups/invitations) · [Member contacts](../src/groups/member_contacts) · [Member messages](independent.md#member-contact-shortcuts) · [Private support](../src/groups/support) |
| Public conversations | [Channels, public posts and channel relay management](../src/channels) |
| Transport | [Offline SMP and invitation parsing](../src/relay) · [Separate opt-in probes](../probes) |
| Documentation | [Implementation guides](../docs) · [Pinned SDK reference](sdk-7.1.3) · [Development plan](../PLAN.md) · [Handover](../handover.md) |

## Address a conversation

The five [chat references](../src/engine/chat_ref.blood) distinguish a contact, a public group, a local note folder, group support and one member's support thread. Numeric IDs can overlap. The local command argument alone grants no access.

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

[HistoryRequest](../src/engine/history.blood) carries the session separately from the controller text. Keep each request paired with its own response. Pass the current session to `decode` so that a stale generation, different owner or other profile is refused. The supplied JSON cannot establish the local session by itself. [Status and formatting checks](independent.md#item-status-and-formatting) reject malformed item statuses, formatted segments or Markdown ranges before returning a page or event.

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

The [decoder tests](../src/engine/history_tests.blood) exercise empty and populated pages for all 25 pairs. `HistoryResponse.Page` preserves nested private records, statistics and optional navigation. A `chatCmdError` without a user or with a matching, valid user returns `CommandError`. An outer error fails with `HistoryError.ApiError`. Decoding alone never changes stored history.

Use `request.decode_complete(session, reply)` for a complete SDK page. The example above uses a partial observation and therefore calls `decode`. For reviewed private threads use `pending.decode_complete(engine, reply)` so the current member and access review are checked as well. Both forms share the [nested value checks](independent.md#history-and-event-records). The [complete reader](independent.md#complete-history-pages) additionally requires every mandatory field on a successful page.

## Execute a local history query

Use `LocalEngine.new()` for an isolated engine or `with_owner` with a distinct ID for each independent engine. Registration is a trusted application decision. Once Vena has observed the public group, a [fresh support review](independent.md#private-support) is also required. This standalone example reads the last item in an authorized thread. It also shows how the page can correct member attention while leaving the message unread.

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

The [local query](local-engine.md#history-selection) rejects content filters on support threads and nonempty searches with initial pagination. The formatter can represent both. See the [typed](../src/engine/local_history_tests.blood) and [raw](../src/commands/raw_commands_tests.blood) query matrices.

For [cross-chat history](independent.md#cross-chat-history), create a `CrossHistoryRequest` and call `engine.prepare_cross_history(receiver, request, approved)` with every approved chat. The returned review can read a local page or decode a paired response. Each row retains its own chat. Use `review_cross_history` for unnamed tail and search commands and `review_cross_last_item_id` for an indexed ID. Private threads require a current group review.

For [one item by ID](independent.md#item-lookup-by-id), use `engine.prepare_show_item(receiver, chat, id)` or `commands.review_show_item(engine, chat, id, text)` for an exact `/show <id>` command. Select the stored direct or ordinary group item independently. Use `read(engine)` for the saved row or `decode(engine, envelope)` for the paired observation. Neither marks the item read. Notes and private support require a scoped history request.

To list [chat content types](independent.md#chat-content-types), call `prepare_content_types` with the active receiver and selected chat. Use `read` for the stored types or `compare` for a supplied list. For raw text, `review_content_types` checks the command against the same independently chosen chat. A reply carries no chat ID.

For a [chat list](independent.md#chat-lists-and-shortcuts), create `ChatListRequest { session, count: 20 }` and pass it to `commands.review_chat_list(engine, request, "/cs")`. Use `review.read(mut engine)` to list registered chats or `review.command(engine)` and `review.decode(engine, envelope)` for a supplied numeric result. Supply the controller maximum separately for `/chats all`. Private support threads are excluded. Pass one `ChatListSettings` per registered public chat for controller timestamps or filters.

For a registered contact whose local name is `local`, create a `HistoryRequest` with the contact’s numeric target and `.Last(10)`. Pass that request and `/tail @local` or `/t @local` to [`commands.review_named_history(engine, request, text)`](independent.md#scoped-history-shortcuts). Use `review.read(mut engine)` for a local page and `review.decode(engine, envelope)` for a supplied response to `review.command(engine)`. For `/? @local 10 2027`, set the search to `2027` and keep the explicit count. `commands.review_named_last_item_id(engine, chat, 0, text)` checks `/last_item_id @local`. Use `review.read(engine)` for the latest available ID.

To inspect item 8 whose text starts with `be`, use [`commands.review_named_item_info(engine, chat, 8, "be", "/item info @local be")`](independent.md#item-details-by-message-prefix). Format the numeric request with `pending.command(engine)` and pass a supplied result to `engine.decode_item_info(pending, envelope)`. For a received group message, pass its member ID to `review_named_group_item_info`. Use `review_named_forward_info` when the original chat is known.

## Prepare and apply direct text

This example pairs a [pending request](../src/messages/direct/text_batch.blood) with a synthetic controller response. The returned IDs follow request order. The local history query orders direct items by creation time and then ID.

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

For durable history, prepare the request in a store transaction. Use `LocalStore.apply_text` for [batches](independent.md#direct-text-batches) and [quoted replies](independent.md#quoted-direct-replies). Use `LocalStore.apply_edit` for [text edits](independent.md#direct-text-edits). In this example only the original message is applied. Applying the edit would invalidate the pending quote. See the [quote tests](../src/messages/direct/text_quote_tests.blood) and [edit tests](../src/messages/edits/text_edit_tests.blood) for complete examples using supplied responses.

For [named text sends](independent.md#named-text-sends), call `commands.review_named_text(engine, chat, message, live, text, post, roster_envelope)` with a current receiver, a separately selected `LocalChat` and an approved `DirectText`. For example, compare `@local hello` with the selected contact and `DirectText { text: "hello" }`. Set `live` for `/live @local hello`. The two optional arguments supply a public sender decision and a `groupMembers` result for member names. Issue the returned batch’s `command(engine)` and use `apply_text` for the supplied result. See the [comparison tests](../src/commands/raw_named_text_tests.blood).

For [file and image shortcuts](independent.md#file-and-image-shortcuts), call `commands.review_named_attachment(engine, access, file, limits, text)` with a separately approved input. `/file @local folder/demo.bin` requires a file with an empty caption. `/img #Room photo.jpg` requires an image and its preview. Use `pending.command(engine, access)` and `apply_attachments` as for a typed send. Keep the input for recovery if you stage the command.

For [forwarding by file ID](independent.md#forwarding-by-file-id), `/ff #Room 101` selects transfer 101. Review the pair and one original location with `forward_file_access`. Call `engine.prepare_file_resend(access, file, now_us)` or `commands.review_file_resend(engine, access, file, text, now_us)`. Use `pending.command(engine, access, now_us)` and `apply_file_resend(access, pending, now_us, response)`. The old caption stays with the original.

To [review a direct reply](independent.md#message-shortcuts), select the contact and original row first. For a received message with ID 7 beginning with `source`, use `commands.review_named_reply(engine, chat, 7, .DirectReceived, "Yes", ">@local (sour) Yes")`. A sent original uses `.DirectSent` and `>>`. Format the returned batch with `command(engine)` and apply a supplied result with `apply_text`. A competing prefix or removed original requires a new review.

The same [shortcut guide](independent.md#message-shortcuts) covers `review_named_group_reply`, `review_named_forward`, `review_named_edit`, `review_named_broadcast_delete`, `review_named_moderation`, `review_named_reaction` and `review_named_share`. The caller supplies the intended IDs, action and permissions. Only the reviewed numeric command can leave the SDK.

For [live direct links](independent.md#live-direct-links), send one `DirectLink` with `prepare_live_link(access, message, limits, ttl)` and `apply_messages`. Use `prepare_live_link_edit` to continue with a preview and `prepare_link_edit` to finish with one. Both accept the complete preview before the clock. To switch to plain text, use the corresponding live text method. Receive previews with `record_direct_messages` and review the current item kind before each update. Use `prepare_missing_live_link` for an active link without a local original.

For [unfamiliar content](independent.md#direct-preview-extensions), set `LinkPreviewInput.extension_json` to the original content object and leave `content` empty. Raw commands also need the separate object. A stored fingerprint can identify an observation but cannot reconstruct the command.

For [live direct attachment captions](independent.md#live-direct-attachment-captions), prepare one `AttachmentInput` with `prepare_live_attachment(access, input, limits, ttl)` and pass its result to `apply_messages`. Use `prepare_live_caption` to continue and `prepare_direct_caption` to finish. Supply the same media and a current clock for each edit. For a received offer use `record_direct_messages`, then `review_received_caption`. Recreating a missing item with `prepare_missing_live_caption` and a matching item-info result never creates a transfer.

To [compose live direct text](independent.md#live-direct-text), pass one `DirectText` to `prepare_live_text` and apply the supplied response with `apply_text`. Use `prepare_live_edit` to continue and `prepare_edit_at` to finish. Both use `command_at` and `apply_edit`. Read `is_live()` and `item_edited()` separately. For a received update without a saved original, pair `prepare_missing_live_text` with an independent item-info response and `record_missing_direct_edit`.

For a [time-aware edit](independent.md#direct-text-edits), call `prepare_edit_at` and `command_at` with signed UTC microseconds. The clockless example above uses the saved eligibility flag. Use [text_versions](../src/messages/edits/direct_history.blood) for saved bodies and [record_item_info](../src/messages/edits/direct_history_tests.blood) to add matching supplied versions. [Deletion](../src/messages/direct/direct_delete_tests.blood), [reaction](../src/messages/direct/direct_reaction_tests.blood) and [timer](../src/messages/direct/direct_timer_tests.blood) tests show which fields survive and when a retry fails. The [store tests](../src/messages/direct/direct_store_tests.blood) exercise migration and replay after reopening.

To [edit a direct link](independent.md#direct-link-edits) or add a preview to direct text, call `prepare_link_edit(chat, id, text, preview, now_us)` with a complete `LinkPreviewInput`. Use `prepare_edit_at` to return to plain text. Format with `command_at` and supply the paired response to `apply_edit`. For an incoming link, use `review_received_link` before `apply_received_edit` or a [delayed edit check](independent.md#checking-delayed-direct-edits). Preview-only changes create versions. The original quote and link filter stay unchanged.

To [forward direct text](independent.md#direct-text-forwarding), review the source contact and destination with `forward_access`. Pass the resulting access record, ordered IDs, optional TTL and current time to `prepare_forward`. Use `plan_command` to check eligibility and `command` for the send. Supply the response to `apply_forward`. The [examples](../src/messages/forwarding/direct_forward_tests.blood) demonstrate how a changed source invalidates a pending request.

For [rich links between direct chats](independent.md#forwarding-direct-links), use the same commands. Vena checks the full preview, including the URI and inline image fingerprints. A mixed file plan shows `ForwardDisposition.Link` for an eligible link. The link creates no file job. [Files in the same batch](../src/messages/forwarding/forward_link_batch_tests.blood) still require separate approval.

Use `prepare_forward` with a saved [chat card](independent.md#forwarding-direct-chat-cards) in a direct chat and choose a direct destination. Mixed file plans show `ForwardDisposition.Card` with no file ID. A copy loses its quote and live phase. Only a sent message copied within the same chat keeps its unverified owner claim.

For an [incoming forwarded card](independent.md#incoming-forwarded-cards), inspect `forwarded` separately from `chat_link`. A remote group report permits a single-item read with `prepare_item_info`. A locally attributed copy needs `prepare_forward_info` with the original chat.

To [forward a direct link into an ordinary group](independent.md#forwarding-direct-links-into-ordinary-groups), refresh the roster first. Use `forward_access` with the group as destination and pass `.None` for the destination default or `.Some(seconds)` for an enabled [timed forward](independent.md#timed-group-forwards) to `prepare_forward`. A web preview needs no file permission. The group’s SimpleX link restriction applies to the visible message and supplied formatting. A literal `@` stays plain text. Use `prepare_forward_info` with the first contact for a known original.

To [forward a link from an ordinary group to a direct chat or ordinary group](independent.md#forwarding-rich-links-from-ordinary-groups), use `group_forward_access` with the selected item IDs and a matching group page or batch. Call `prepare_forward` with an optional TTL for a direct or timing-enabled ordinary group destination. Refresh both rosters for a group destination. The copy shows current member names. Only a same-group copy retains live references. A later lookup needs the first known source, even after another forward.

## Dispatch a supplied event

[`ClientDispatch.receive`](../src/client/client_receive.blood) checks the receiver and supplied result before invoking a handler. A connection can satisfy the oldest pending wait without proving which request caused it. A subscriber can still read the same event. This example uses a reduced contact record. Pass `true` as the second argument to `start_dispatch` to [require full users, chats, items, transfers and embedded error records](independent.md#complete-event-records).

For a decoded item, use `sender_name()` for display and `reply_chat()` for a session-bound reply. For original ChatInfo JSON, [chat_info_ref](independent.md#client-utilities) returns an optional target without a session. It refuses unsupported group scopes. `ci_content_text` and `ci_bot_command` read ChatItem JSON independently of its preview.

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

See [event routing](sdk-7.1.3/events.md#which-events-vena-can-consume) for the required state for each route. Use `LocalStore.receive_event` for persistent file observations. A paused receiver or full subscriber returns `PendingWork` before delivery. Keep the input until the pause ends or space becomes available.

For [message patterns](independent.md#message-pattern-search), use `text_pattern` for search and `text` for equality. A final line feed can follow a dollar anchor. Use terminal `\Z` for a strict end.

For [service replies](independent.md#recovering-service-replies), call `LocalStore.stage_service_reply` before submitting and retain the exact command for reconciliation. A later receiver can inspect the saved status and record a paired acceptance. Only the original receiver can match a sent notice. Check [system event details](independent.md#system-events-and-error-details) for malformed error batches and controller state validation. Use `request.data_json()` for exact request numbers. The optional final `complete` flag on service result methods requires full user and error records independently of the event setting.

For [asynchronous polling](independent.md#polling-a-supplied-source), use `client.serve` in a caller-owned task or acquire a cursor with `client.events(engine)` and call `cursor.next`. The source receives the lease, a maximum wait in microseconds and a cancellation token. The iterator yields after dispatch. Use `store.serve_events` or `cursor.next_store` for persistence. Use `client.serve_shared` with a store mutex when other workers also write. [Cancel and join workers](../src/engine/worker_shutdown_tests.blood) before closing the store.

### Compatibility notes for existing callers

**Upgrading from the 0.0.29 SDK** requires the [compiler and dependency update](feasibility.md#blood-capabilities-and-provider-gaps). The compiler upgrade itself kept schema 44. The later [schema 54 change](local-engine.md#conversion-to-schema-54) requires explicit migration of older disposable stores. If your code predates the [0.0.29 changes](https://github.com/sato942/vena-core/commit/df6628b), check the filter option, variant names and sealed types below.

`MessageFilter.max_pattern_ops` optionally tightens the default bounded compiler budget. Set it only with `text_pattern`. Registration fails with `InvalidRequest` when the pattern exceeds it. Omitting the limit keeps the existing behavior. See [registration tests](../src/client/client_pattern_search_tests.blood).

| Previous Blood variant | Current variant | Meaning |
| --- | --- | --- |
| `GroupNotifications.None` | `GroupNotifications.Muted` | [Join with notifications muted](independent.md#joining-by-local-name). Stored JSON keeps `"None"` and the controller value remains `"none"`. |
| `MemberMessage.None` | `MemberMessage.NoMessage` | [Invite a member](independent.md#member-contacts) without including message content. |
| `HistoryErrorKind.Other` | `HistoryErrorKind.UnrecognizedTag` | The [history decoder](../src/engine/history.blood) found an unfamiliar error discriminator. |

Obtain `Receiver`, `ClientEvent` and `PendingTextBatch` through SDK operations. These types are sealed. External callers cannot construct, update or destructure them directly. See the [consumer checks](compatibility.md#implementation-audit).

## Resize an image

The [resize helpers](../src/files/image_resize.blood) accept PNG or JPEG bytes in memory. They do not read files or start transfers. Automatic format selects JPEG for opaque pixels and PNG for transparency. JPEG orientation is applied before fitting. [Eleven tests](../src/files/image_resize_tests.blood) cover output limits, orientation, malformed inputs, Display P3 and results from the [official core comparison](blood-adoption.md#comparison-with-the-official-core).

| Call | Result |
| --- | --- |
| `resize_image(input, .Image)` | `.Bytes` up to 261,120 bytes |
| `resize_image(input, .ProfilePreview)` | `.Uri` up to 12,500 bytes |
| `resize_image(input, .MessagePreview)` | `.Uri` up to 14,000 bytes |
| `chat_resize_image(input, limit, .Jpeg)` or `.Png` | Raw bytes in the requested format. Forced JPEG discards transparency. |
| `chat_resize_image_uri(input, limit)` | An automatic-format data URI, including prefix and Base64 padding in the limit |

```blood
namespace vena_core

test "resize supplied PNG bytes into a message preview" {
    let pixel = image.Image { w: 1, h: 1, pixels: [10, 20, 30, 128] }
    let input = image.png_encode(pixel)?
    let .Uri(preview) = resize_image(input, .MessagePreview)? else { fail ResizeError.ResizeFailed }
    assert preview.starts_with("data:image/png;base64,") && preview.len() <= 14000
    let jpeg = chat_resize_image(input, 4096, .Jpeg)?
    assert jpeg.len() <= 4096 && jpeg[0] == 255 && jpeg[1] == 216
}
```

`ResizeError.InvalidLength` means an input length or limit is outside the signed 32-bit range. `ResizeFailed` covers decode and codec failures, resource limits or no fitting output. For a 1×1 translucent PNG with RGBA (1, 2, 3, 128), the [pinned core](blood-adoption.md#comparison-with-the-official-core) and Vena both require 73 bytes or 122 characters for a complete URI. The minimum varies with the input.

Use `.ProfilePreview` for profile fields and `.MessagePreview` for [outgoing attachments](independent.md#outgoing-attachments). These presets bound the URI itself. The surrounding record and any stricter caller limits are checked separately. For `/image` and `/img`, the original must fit 522,240 bytes. The caller supplies the preview separately.

## Receive text and track attachments

For a [received group forward](independent.md#received-group-attribution), inspect `LocalItem.forwarded`. A `GroupLink` report exposes the display name, optional group kind and whether a member was reported. `GroupName` preserves a name alone. `GroupReference` represents a reported group with no original item ID. Copies keep the report. None of these forms permits an original lookup or joins a group. Use the journal for attributed file offers and approve receipt separately.

Use [`decode_send`](independent.md#supplied-envelopes) for an ordered, read-only result from one registered chat. It checks the saved profile and direct contact. An empty list is valid. Only the pending operation can identify incomplete work or replay. `HistoryError.CommandError` identifies a command refusal and `HistoryError.ApiError` identifies an outer API error.

Use an active `Receiver` with `decode_event`. Apply a single direct chat's incoming text batch with [`record_direct_text`](../src/messages/direct/incoming_text.blood). A new message can already carry [peer reactions](independent.md#reactions-on-arrival). Read them from the row and keep the event time unknown until a separate reaction change supplies it. A timed unread item gets its deadline on `mark_read_at` or a single-chat read. An [account read](#mark-an-account-or-chat-read) leaves the timer unstarted. Use `next_direct_expiry` to schedule `expire_direct` for one chat. To process the active profile, start a [direct expiry worker](independent.md#running-direct-expiry) with `DirectExpiryWorker.new(session)`. Cancel and join its task before closing the store. A supplied contact can also [select a default TTL](../src/messages/direct/direct_preferences.blood). [Received replies](independent.md#received-replies) keep their own quote even when the source is absent. For an [edit or deletion](independent.md#received-text-changes), use `review_received_text` before applying the event.

For [mixed batches](independent.md#mixed-message-batches), call `prepare_messages` with reviewed access, ordered `MessageInput` values, file limits and an optional direct or ordinary group TTL. Call `apply_messages` with the same access and the supplied result. `SentBatch.item_ids` follows request order, even when history sorts the rows differently. `SentBatch.files` pairs each file ID with its item ID. Use `reconcile_messages` for [partial results](../src/messages/message_results_tests.blood). A direct batch can quote one source on a text, link, card or attachment entry. For [mixed sends with cards](independent.md#mixed-direct-batches-with-cards), provide a `PreparedChatShare` per card. Pass `.Some(now_us)` to preparation, command review and application if the batch includes a quote. Ordinary groups and private support threads exclude quotes. Private support also excludes timers.

For [recovery after a lost reply](independent.md#recovering-attachment-submissions), call `store.stage_attachments` or `store.stage_file_messages` before submitting a batch containing files. Keep the review and send the returned command once. After reopening, get `store.pending_attachment_submission(chat)` and use `pending.for_recovery(review)` with the original inputs to apply a matching result.

For a [direct link](independent.md#outgoing-direct-links), use `.Link(DirectLink { text: "Read this", preview: LinkPreviewInput { uri: "https://example.invalid/story", title: "Story", description: "Summary", content: .Some(.Page) } })` in that vector. Supply the preview yourself. Vena never visits the URI. The [saved preview](../src/messages/links/received_link.blood) exposes `matches_uri` and `has_image`. An inline image creates no file job.

When [quoting a link](independent.md#quoted-direct-links), text, file and voice replies keep the preview on `row.quote` or `row.received_quote`. A link, image or video reply keeps only the quoted text. An incoming quote can arrive before the original. Call `resolve_direct_quote` to check whether its identity and content match a local message.

### Captions and edit recovery

For [outgoing attachments](../src/files/outgoing_file.blood), review the chat and permissions, call `prepare_attachments` or `prepare_timed_attachments` and pass the matching response to `apply_attachments`. A short result writes nothing. [Reconciliation](../src/files/attachment_partial.blood) needs a current receiver, the paired error list and a unique match. A command refusal or an ambiguous result never authorizes a retry.

To [edit a direct chat card](independent.md#direct-chat-card-edits), call `prepare_share_edit(chat, id, share, now_us)` with a prepared share for that destination. For text or a web preview use `prepare_edit_at` or `prepare_link_edit`. For an [active draft](independent.md#live-direct-card-edits), use `prepare_live_share_edit` to continue or `prepare_share_edit` to finish. Call `command_at`, then `apply_edit_at(edit, now_us, envelope)` on the engine or store. Ordinary replacements still accept `apply_edit`. A received card change needs `review_received_card_edit(receiver, chat, id, limits, now_us)` and `apply_received_edit`. Use a [paired read](independent.md#checking-delayed-direct-edits) if order is uncertain. Only `text_versions` retains the observed card behind an edited display.

To [edit a direct attachment caption](independent.md#direct-attachment-captions), call `prepare_direct_caption(chat, id, caption, content, now_us)` with the same media kind, preview and duration. Format with `command_at` and apply the paired result with `apply_edit`. An empty caption clears the text. For a received update use `review_received_caption` and `apply_received_edit` under the active receiver. Inspect prior bodies with `text_versions`. The file job and download decision stay unchanged.

For [unordered direct edits](independent.md#checking-delayed-direct-edits), pass the text or caption review to `prepare_received_edit_check(review, now_us, event)` before applying the event. Read `pending.command_at(engine, now_us)` and supply the item-info reply to `record_received_edit_check(pending, now_us, reply)`. Use the current UTC microsecond clock at each step.

For active items without an original, use `prepare_missing_live_text`, `prepare_missing_live_link` or [`prepare_missing_live_card(receiver, chat, now_us, event, limits)`](independent.md#recovering-live-chat-cards). For ordinary direct text, links or attachments without an original, use [direct edit recovery](independent.md#direct-edits-without-a-local-original). Call `prepare_missing_direct_edit(receiver, chat, now_us, event)`, read `pending.command_at(engine, now_us)` and pass the separate response to `record_missing_direct_edit(pending, now_us, reply)`. A saved ready contact is required. `original_unseen` identifies a history that begins with the earliest supplied body at revision one. For a [recovered link](../src/messages/links/missing_link_edit_tests.blood), the event and read must agree on the full current preview. Earlier versions can have the same display text. Check `LocalTextVersion.display_only` before treating a prior body as evidence of its message kind.

For a [missing non-live edited card](independent.md#recovering-direct-card-edits), call `prepare_missing_direct_edit(receiver, chat, now_us, event, .Some(limits))`. A separate item read must confirm the entire current card. A peer reaction can also start the review with `.Some(limits), .Edited`. Use `.VerifyOnly` to inspect the result before choosing `.Recover`.

A [recreated direct caption](independent.md#recovering-direct-captions) can have media content with no file. Check `row.caption_media`. For an existing file invitation, pass `.Some(limits)` as the last argument to `prepare_missing_direct_edit`. The event and separate read must match and the history must include an earlier version. An `Offered` job still needs explicit approval. Use `mark_read_at` or a timed single-chat read to start an unread timer.

### Attachment forwarding and receipt

For [attachment forwarding](independent.md#direct-attachment-forwarding), extend the pair review with `forward_file_access` and prepare a forward. Inspect each item in `decode_forward_plan`. Depending on availability, a forward can include the file, only its caption or image preview, or omit the item. Call `approve_file_forward` with the exact plan before formatting the send. The [examples](../src/messages/forwarding/forward_files_tests.blood) cover a mixed batch and a partial result. To reuse only the file in a new send, follow [the transfer ID procedure](independent.md#forwarding-by-file-id).

For [direct deletion](independent.md#direct-deletion), call `prepare_delete` with text, web link, [chat card](independent.md#deleting-direct-chat-cards) and attachment IDs from one chat. Format with `command` and pass the matching result to `apply_delete`. Use `review_received_delete` and `apply_received_delete` for an incoming deletion. A mark retains the latest caption and stops unfinished local jobs. A [marked link](independent.md#deleting-direct-links) keeps its preview, quote, reactions and timer. Marking or removing a chat card leaves existing quotes readable and stops lookup of the original. Removal retires the message and any file ID. Neither operation deletes physical files or confirms a remote cancellation.

For [sent group text](independent.md#deleting-sent-group-text), use `prepare_delete(group, ids, .Broadcast, now_us)` with a current member review. Call `command(engine, now_us)` before the 30-hour limit and any earlier expiry. `apply_delete` checks the supplied result against the group’s full deletion setting. A sender mark retains text and versions. Removal retires the original. Both preserve existing quotes. Use [moderation](independent.md#group-moderation) for a moderator acting on a member’s post.

For [direct reactions](independent.md#direct-reactions), pass the current permission in `ReactionAccess`. Use `prepare_reaction_at` and `command_at` when the message has a running expiry timer. Apply the paired response with `apply_reaction`. For an incoming change use `review_received_reaction` with the active receiver, then `apply_received_reaction`. An event alone never changes history. For [sent or received links](../src/messages/links/direct_link_reaction_tests.blood), both paths require the complete message and its saved preview. Reactions leave the link unopened.

For [ordinary group text](independent.md#reactions-to-ordinary-group-text), [web links](independent.md#reactions-to-ordinary-group-web-links) and [attachments](independent.md#reactions-to-ordinary-group-attachments), use the same `ReactionAccess`, `prepare_reaction`, `command` and `apply_reaction` methods with a reviewed group. The timer variants also apply. For a web link, a named shortcut matches the visible text. Use the item ID when the text is empty. For an ordered member event, call `review_received_group_reaction(receiver, chat, item_id, member_id, now_us)` with the member who reacted. Pass the review, current time and envelope to `apply_received_group_reaction`. The original author can be someone else. A returned total alone cannot identify any other member. For a file, review again if the caption or file transfer changes. A reaction gives no permission to receive the file.

To [check who reacted](independent.md#group-reaction-member-lists), call `prepare_group_reaction_members(chat, item_id, reaction, now_us)` on the engine. Use `command(engine, now_us)` on the review, then `decode_group_reaction_members(review, now_us, envelope)` on the engine with its paired response. Success returns member IDs and reaction times in supplied order. The list is read-only. After a link edit or restart, refresh the roster and review the current item before reading again.

For a [delayed peer reaction](independent.md#checking-delayed-direct-reactions), pass the review, current UTC microseconds and supplied event to `prepare_received_reaction_check`. Request the current item with `command_at`, then call `record_received_reaction_check` on the engine or store with the request, clock and separate result. Only `Updated` changes one choice. `Confirmed` and `NotCurrent` both preserve the row.

For [several events](independent.md#checking-several-delayed-reactions), call `prepare_received_reaction_batch(change, now_us, envelopes)` with up to 16 events totaling at most 1 MiB, then use the same current read and record operation. Every changed peer choice needs its own event. A single revision with multiple changes records individual times in `reaction_batch` and leaves `last_reaction_at` empty. The current [live draft](independent.md#reactions-while-composing) must keep its body and phase throughout the check.

If a delayed reaction describes [earlier plain text](independent.md#reactions-on-earlier-text), first record a complete matching version list with `record_item_info`. Pass `.SavedText` as the last argument to `prepare_received_reaction_batch`, even for a single event. Supply a fresh item-info result to check the reaction. The default `.Current` scope still requires the reviewed body.

For [earlier previews, captions and drafts](independent.md#reactions-on-earlier-previews-captions-and-drafts), use `.SavedLink`, `.SavedCaption` or `.SavedLive` in the same position. Choose `.SavedLive` for a live preview, caption or [chat card](independent.md#reactions-on-earlier-chat-cards), including after finalization. Each event must identify one known version. A repeated body or a gap with only rendered text leaves the reaction unresolved. Use [`.SavedCard`](independent.md#reactions-on-earlier-chat-cards) for a fully observed non-live stamped history containing a card, including changes to or from a web preview or plain text.

For [a forwarded copy](independent.md#reactions-on-forwarded-copies), review the direct destination item and use `prepare_forward_reaction_batch(change, source, now_us, envelopes)`. Supply the original chat explicitly. The item-info response must include the current original and the full version of the copy. Only the copy’s reactions can change.

If [the received message is missing locally](independent.md#recovering-messages-from-peer-reactions), call `engine.prepare_missing_direct_reaction(receiver, chat, now_us, event)` or `prepare_missing_direct_reaction_batch` with several events. Supply limits for rich content and select `.Edited` for a stamped history. Obtain a separate response to `pending.command_at(engine, now_us)`. Use `record_missing_direct_reaction(pending, now_us, reply, .VerifyOnly)` to inspect the item, then `.Recover` to save it. A matching replay cannot restart a timer or authorize a transfer.

For [direct card details](independent.md#direct-chat-card-details), use `engine.prepare_item_info(chat, id)` or `commands.prepare_item_info(engine, chat, text)`, then `pending.command(engine)` and `engine.decode_item_info(pending, envelope)`. Inspect `chat_link` on the returned version or on `engine.text_versions(chat, id)`. The fallback has no stored edit stamp. Owner claims remain unverified.

To [look up a forwarded original](independent.md#forwarded-media-originals), supply the copy's chat and item ID, the separately authorized source chat and a UTC clock to `prepare_forward_info`. Pass the matching result to `decode_forward_info`. A direct, group or channel original needs a matching shared identity. For a direct link or [chat card](independent.md#originals-of-forwarded-cards), `Details` returns the current original and the full version of the copy, even if the original was later edited. For media, this checks the original transfer and the copy, including a caption or preview without a file. A lookup never approves receipt.

To [prepare a share](independent.md#preparing-direct-chat-shares), pass the current receiver, `ChatShareSource.MyAddress` or `.PublicGroup(room)`, the destination and preview limits to `prepare_chat_share`. Pair `request.command(engine)` with a supplied response using `decode_chat_share`. A successful result exposes `link(engine)` and private `content(engine, destination)`. The controller response omits the destination and the SDK keeps the result in memory. Preparation sends nothing.

For [group destinations](independent.md#preparing-cards-for-groups), review the roster first. Use the exact group or support thread. A relayed public group or channel requires an additional final argument to `prepare_chat_share` or `review_share_command`. Pass `.Some(.Member)` for yourself or `.Some(.Group)` for the owner posting as the group. Only direct chats support the following send methods.

For a [direct share send](independent.md#sending-a-prepared-share), call `engine.prepare_share_send(destination, share)`. Use `pending.command(engine)` and pair the supplied response with `apply_share_send(pending, envelope)` on the engine or store. Raw callers pass the same reviewed share to `LocalCommands.review_share_send(engine, destination, share, text)`. By default the single message inherits the contact timer. `Accepted` and `Replay` report a local item ID. The saved text contains the short link. To start a [live share](independent.md#initial-live-chat-cards), use `prepare_live_share_send` or `review_live_share_send` and the same result handler. A live send defers its expiry until finalization.

To [reply with a card](independent.md#direct-card-replies), use `prepare_share_reply(chat, share, quoted_item_id, now_us, live)`, then `command_at(engine, now_us)` and `apply_share_send_at(pending, now_us, envelope)`. The raw equivalent is `review_share_reply(engine, chat, share, quoted_item_id, now_us, text, live)`. The live flag defaults to false. Use a fresh UTC clock in microseconds each time.

The typed and raw share send, live send and reply methods accept a final `override_seconds` argument. Pass `.Some(7)` for a [seven-second timer](independent.md#direct-card-timers) or omit it to keep the contact policy. Both sides must allow an override.

For [shared chat links](independent.md#received-direct-chat-links), call `review_direct_chat_link(chat, event, index, limits)` with a zero-based item index. Record the batch with `record_direct_messages`. Read `row.chat_link` for the kind, display names and optional unverified owner. Compare a supplied token with `matches_link`. The display text can contain the link. Receiving one never opens a connection or joins a group.

Set `quoted_item_id` on a direct image, video or web link to [quote a stored chat card](independent.md#rendered-chat-link-quotes). The reply keeps the display text, which may include a private link. Use `resolve_direct_quote` to find a matching local row. For a text reply use `prepare_reply`, or set `quoted_item_id` for a file or voice reply. These paths check the [full card](independent.md#full-chat-link-quotes) and keep its identity in `quote.chat_link` or `received_quote.chat_link`. A [reaction](independent.md#direct-reactions) to the original card requires a unique shared ID and an unchanged profile.

For [incoming files](independent.md#incoming-files), use [`record_direct_messages`](../src/messages/direct/incoming_messages.blood) to save direct text, [links with previews](independent.md#received-direct-links), shared chat links and invitations together or `record_file_offer` to record one invitation. Only new offers appear in the batch result. Recording leaves the transfer unapproved. The caller supplies consent and a private destination. For a [timed direct offer](../src/files/file_timing.blood), use `receive_into_at` with the current time in UTC microseconds. An item or single-chat read starts the timer on an unread offer. An [account read](#mark-an-account-or-chat-read) leaves it unstarted, even after a later item or chat read. A nonterminal job blocks expiry. Use `file_jobs` after reopen and a fresh receiver for `observe_file`. The [store tests](../src/files/file_store_tests.blood) demonstrate recovery and cleanup.

To [check an outstanding XFTP request](independent.md#checking-xftp-file-status), prepare `engine.prepare_file_status(receiver, chat, item_id)` and read `pending.command(engine)`. Use `store.transaction` for these steps when working with a store. Pass the separately obtained reply to `apply_file_status(pending, envelope)`. An invitation or unattributed incoming cancellation leaves the request unresolved. A reported completion gives no evidence of local bytes or peer delivery.

For a [standalone upload](independent.md#standalone-xftp-upload-redirects), call `prepare_standalone_upload(receiver, path, bytes, limits)`. Use `command(engine)` for the reviewed text, `created(engine, reply)` for the separate result and `observe(engine, receiver, envelope)` for each native report. Keep the path and recipient links private. This review lasts for one receiver.

For an [inline SMP offer](independent.md#inline-smp-offers), use `receive_into` with an approved destination and either `.None` or `.Some(true)` for the inline option. Keep the same destination through the acceptance and completion reports. The controller can still decline the request.

For an [already accepted SMP voice item](independent.md#already-accepted-inline-voice), call `event.inline_voice(engine, index, limits)` and follow the returned review with `observe`. The review expires with the receiver. It issues no file command.

For [outgoing cancellation](independent.md#recipients-in-an-outgoing-cancellation), call `observe_send_cancellation(receiver, chat, item_id, envelope)` with the paired reply. The first application returns the reported recipients in order. A repeat returns `.None`. The journal saves the overall phase only.

An [individual inline start](independent.md#individual-inline-starts) arrives as `sndFileStart` with a `Transfer` effect and `changed: false`. Pass the receiver, chat, item ID and original envelope to `review_inline_start` for the specific recipient.

For [cancellation recovery](independent.md#receive-cancellation-recovery), leave `.Unresolved` pending. Pass a matching `rcvFileCancelled` as `.CancelResult` or the actual sender event as `.Event` to `observe_file`. A fresh receiver can apply a delayed observation after reopening.

For [raw receipt and cancellation](independent.md#raw-file-receipt-and-cancellation), use `commands.receive_into` or `commands.cancel_file` with a separately chosen chat and item. The store equivalents are `receive_into_raw` and `cancel_file_raw`. A short command returns the canonical long form after recording intent.

For [deferred receipt](independent.md#deferred-file-receipt), call `engine.defer_file(receiver, chat, item_id, choice)` or `store.defer_file`. Supply `DeferredFileChoice` with an explicit `approved_relays` value and optional `store_encrypted`. Pass a clock for timed offers. The raw equivalents are `commands.defer_file` and `store.defer_file_raw`. Read the canonical text with `review.command(engine)`. A successful `review.decode` can report only an unscoped acknowledgment. To compare a separately supplied receive record, use `engine.deferred_file_candidate`. None of these calls downloads or encrypts bytes.

To [publish received bytes](independent.md#publishing-received-bytes) in an application-controlled private directory, call `prepare_file_publication(receiver, chat, item_id, destination, expected_sha256)` after completion. Pass the review and verified bytes to `publish_file` on the engine or store. Supply `now_us` to both for timed items. Existing entries are preserved. A completion event alone never writes a file.

## Local notes

For [plain text notes](independent.md#local-notes), register a `Local` folder, call `prepare_notes(folder, texts)` and pass its supplied result to `apply_text`. For [mixed notes](../src/messages/notes/note_media_tests.blood), use `prepare_messages` with folder access and no TTL. Both prepare `/_create`. A note file stays `LOCAL` and has no transfer to cancel.

To [forward notes](independent.md#forwarding-notes), use `note_forward_access` for a folder source or `forward_access` for a contact. Choose the destination separately. A plain note carries no contact attribution. A direct or ordinary group message saved as a note keeps its original attribution on the next forward. Only a direct destination accepts a timer.

Use [`prepare_edit` or `prepare_note_caption`](independent.md#note-edits-and-versions) to change an editable note while retaining its earlier versions. `apply_edit` checks the supplied result. `text_versions` lists the current and earlier bodies. Only a caption may change on an existing attachment.

**All four deletion modes remove a note in the pinned core**, including `internalMark`. Use [`prepare_delete`](independent.md#note-removal) with `Internal` for a folder. `prepare_note_removal` explicitly permits all four tokens. Applying a matching result removes the note, its versions and its file metadata. Vena leaves file bytes untouched.

## Mark an account or chat read

Use `engine.apply_read_action(receiver, .User)` to mark new messages read across the active account and clear its manual unread flags. The operation checks access to every registered chat first. It preserves existing deadlines and leaves unstarted timers without a deadline. Once the account read marks a timed message viewed, a later item or chat read cannot start its timer. Use `store.apply_read_action` to save all changes together.

For one chat, pass `.Chat(chat)` and supply the current UTC time in microseconds when a new timed message needs a deadline. This keeps the manual flag. To change only that flag, use `.Unread { chat, enabled: true }` or set `enabled` to `false`. The flag overrides the chat list setting even when explicitly cleared. It cannot mark individual messages unread.

The [raw commands](independent.md#account-and-chat-read-state) return `.Marked(changes)` with counts of changed items and manual flags. Include this variant when matching local results. Selected item reads still return `.Read`. To check a supplied reply separately, use `prepare_read_action` or `review_read_action` and pair the review with the response before calling `decode`. A matching `cmdOk.user_` confirms the account only and makes no local changes.

## Mute or unmute a user

Use this [account setting](independent.md#user-notification-settings) to review notifications for a visible profile. It leaves per-chat filters, receipt preferences and member blocks intact. The caller supplies all controller responses.

1. Start with the active receiver, its saved profile and a fresh, complete `/users` result. Choose `UserNotifications { user_id: 7, enabled: false }` to mute user 7. Set `enabled` to `true` to unmute.
2. Call `engine.prepare_user_notifications(receiver, change, users)?`. For raw input, use `commands.review_user_notifications(engine, change, text, users)?` with the same independent choice. The short forms `/mute user` and `/unmute user` always refer to the active account.
3. Inspect `review.command(engine)?`. It returns `/_mute user 7` or `/_unmute user 7`. A different visible user needs the numeric form. Both operations reject a hidden target.
4. Supply the matching `userPrivacy` reply to `engine.confirm_user_notifications(review, reply)?` or `store.confirm_user_notifications(review, reply)?`. On `.Success(user)`, inspect `user.show_notifications` on the returned selected account. Handle `.CommandError`, `.ApiError` and validation failures before proceeding.

An existing snapshot retains the new choice across restart. A user who has never had a saved active profile appears in the result only. After an uncertain write, reopen the store, refresh the active profile and read the directory again. No device notification is sent or suppressed by these calls.

## Change receipt defaults

To disable contact receipts for user 7 while preserving individual chat choices, start with a running session, its receiver and a saved active profile. Supply a complete `/users` result from the [registered directory](#read-and-switch-profiles).

1. Choose `ReceiptDefaults { scope: .Contacts(7), enabled: false }`. Use `.SmallGroups(7)` for the small-group default. The separate `.AllVisible` operation changes both defaults on every non-hidden profile.
2. Call `engine.prepare_receipt_defaults(receiver, change, before)?`. For text input, call `commands.review_receipt_defaults(engine, change, text, before)?` with the same independent choice. Inspect `review.command(engine)?`. The numeric command for this example is `/_set receipts contacts 7 off`.
3. Call `review.verification_commands(engine, receipt)?`. On success, supply a fresh `/users` result. A single-user acknowledgment carries the acting account in `user_`. The global acknowledgment has no user. Neither can stand in for the directory.
4. Call `store.confirm_receipt_defaults(review, receipt, after)?` or the same method on the engine. A successful `.Listed(directory)` provides the updated visible records. Handle command errors, API errors and rejected evidence before retrying.

**Resetting chat overrides** requires `overrides: .ClearAcrossStore`. The [native write](independent.md#receipt-defaults) clears the entire contacts or groups table’s receipt overrides. Vena permits this only with one registered profile. Supply the additional complete chat list as `.Some(list)` in the fourth argument to confirmation. Refresh affected group rosters afterward. An omitted or explicit `off` reset flag keeps overrides. These calls only review text and supplied observations.

## Change member message settings

To hide new messages from member 17 in a registered group, first save a current `groupMembers` result with `record_roster`. Inspect `engine.member_show_messages(group, 17)?`. A result of `.None` means the choice is unknown. Obtain a full list before continuing.

1. Call `engine.prepare_member_settings(receiver, group, 17, false)?`. For [named input](independent.md#personal-member-settings), use `commands.review_named_member_settings(engine, group, 17, false, "/block #Room @peer", roster_envelope)?`. Moderators and higher roles cannot use the name shortcuts.
2. Inspect `review.command(engine)?`. To review numeric text instead, use `commands.review_member_settings(engine, group, 17, false, text)?`. Compare the member ID and choice with the original intent.
3. Call `review.verification_command(engine, receipt)?`. With `cmdOk.user_` matching the acting account, the method returns the member list command, for example `/_members #42`. Supply its complete result for the same account and group.
4. Call `store.confirm_member_settings(review, receipt, observation)?`, or use the same method on the engine for memory only. Handle `.Applied`, `.Unchanged` and errors. After an uncertain save, reopen and refresh before preparing another change.

Use `true` to allow messages again. Administrator restrictions still apply. The [offline intake rules](independent.md#personal-member-settings) preserve history and leave supplied callback data visible. These methods neither send the commands nor change device notifications.

## Change chat settings

To mute a chat while keeping its favorite and receipt settings, start with a registered contact or group, the active receiver and a current [metadata record](independent.md#chat-metadata-and-custom-data). When the complete settings are unknown, including after [migration](local-engine.md#conversion-to-schema-54) from schema 52 or earlier, obtain a fresh record first.

1. Prepare `engine.prepare_chat_settings(receiver, chat, .Notifications(.Muted))?`. For a named shortcut, use `commands.review_chat_settings(engine, chat, .Notifications(.Muted), "/mute @local")?` with the same independently selected chat.
2. Inspect `review.settings(engine)?` and `review.command(engine)?`. Each [shortcut](independent.md#chat-notification-settings) produces a complete numeric command. Use `.Notifications(.All)` or `.Notifications(.Mentions)` to unmute. Use `.Receipts(.Some(false))` to disable receipts or `.Receipts(.None)` to inherit. Use `.Favorite(true)` to save a favorite.
3. Call `review.verification_command(engine, receipt)?` with the supplied acknowledgment. `cmdOk.user_` must identify the acting account. To verify the chat and its new settings, supply a fresh `contactInfo` for a contact or `groupsList` for a group.
4. Call `store.confirm_chat_settings(review, receipt, observation)?` for a protected store or the same method on the engine for memory only. Handle `.Applied`, `.Unchanged` and errors. Refresh the roster after a group change. After an uncertain result, read back the settings before retrying.

Saved favorites take precedence over the per-read chat list flag. Continue supplying the chat clock and fallback flags for list filters. These calls prepare text and verify supplied responses offline. They do not send commands or control device notifications.

## Delete a chat

**Choose the effect before preparing a command.** For a direct chat, `.Messages` clears its history and sets `chatDeleted`. Use [clear](#clear-chat-history) to leave that flag alone. `.Entity(false)` disconnects the contact while keeping the messages. `.Full(false)` removes the registration and its history. The Boolean requests a notification when true. Omitting the mode selects `.Full(true)`.

**A group deletion always removes the entire group.** Supply all registered private threads as `private_threads`. For a nondefault mode, the controller ignores the requested restriction. Vena refuses it unless you also set `approve_ignored_mode` to true. To keep the group, use [clear](#clear-chat-history).

1. Call `engine.prepare_chat_delete(receiver, chat, mode)` or `commands.review_chat_delete(engine, chat, text, mode)` with your own target and choice. The optional thread list and approval follow the mode. A note folder or private thread cannot be the target.
2. Inspect `review.changes(engine)` for the actual scope, including removed items, local file jobs, private threads and linked groups requiring refresh. `review.command(engine)` rechecks the selection and formats the numeric command. The SDK does not send it.
3. Pair the exact request with its complete reply. Use `review.decode(engine, envelope)` for inspection. Call `store.apply_chat_delete(review, envelope)` or the engine equivalent to apply it once. After a late message, changed link or lost receiver, read the current state again. A reply carries no unique request ID.
4. After full deletion, [schema 52](local-engine.md#conversion-to-schema-52) prevents reuse of the retired target and its local file IDs for that user. Caller files remain untouched. Refresh affected group rosters before acting on member links.

The [native pending connection form](independent.md#chat-deletion-modes) needs a chat list requested with `pending_connections`. Call `read.prepare_connection_delete(engine, id, listing)` with a separately chosen ID and complete list response. Check the command and pair `contactConnectionDeleted` with `apply_connection_delete`. This route always removes the connection and has the same ignored-mode safeguard as groups.

## Clear chat history

To review a clear, select the chat independently of the command. Use `engine.prepare_chat_clear(receiver, chat)` for a typed request or `commands.review_chat_clear(engine, chat, text)` for [numeric and named forms](independent.md#clearing-chat-history). The general executor refuses clear commands.

A group clear can also remove private support history. Pass every registered private thread for that group as the final argument. The default empty list is valid only when there are none. An inaccessible thread, outstanding queue, unresolved attachment submission or active transfer blocks the whole clear.

Inspect `review.changes(engine)` before using `review.command(engine)`. The counts cover local items, file jobs and private threads. Pair the request with a complete `chatCleared` reply. Use `review.decode(engine, envelope)` to inspect the result without writing. To apply it once, call `store.apply_chat_clear(review, envelope)` or the engine equivalent. A late message or a replaced receiver makes the previous review unusable.

After clearing a group, refresh the member list before opening a private thread. A clear leaves the chat registered, preserves its manual unread flag and leaves external files untouched. If a save was uncertain, reopen and inspect the current history before making a new decision.

## Read and switch profiles

Use [prepare_user_read](../src/users/user_reads.blood) to check an active user or a complete list against the registered profile IDs. The [user guide](independent.md#sdk-users) covers first use, creation, selection and removal. The [activation tests](../src/users/user_activation_tests.blood) switch profiles, reopen the store and recover queued work under the original profile. A supplied selection never verifies a password. The readers reject extra envelope fields and malformed optional user data before a refresh.

[Raw user commands](independent.md#raw-user-commands) use `read.decode_active_command(engine, text, envelope)` or `read.decode_list_command(engine, text, envelope)`. Use the returned directory for `review_user_creation`, `review_activation` or `review_user_removal`. Compare the canonical request before staging. Keep passwords and command text out of logs.

For [creation](independent.md#create-or-select-a-profile), pass the reviewed directory and an optional `NewUserProfile` to `prepare_user_creation` while stopped. Besides the two names, you can supply descriptions, a supported image, preferences and a `ChatPeerType`. A named request checks the complete profile on return. [Sharing a contact address](independent.md#preparing-direct-chat-shares) requires its own review.

For a client or bot, [ProfileSync.for_creation](../src/client/client_profile.blood) builds the initial profile before address setup. After startup, call `next_client_setup` with `ClientProfile` or `next_bot_setup` with `BotOptions`. Both choose at most one operation. For an explicit sync, pass a current `UserRead`, its active-user response and `ProfileSync.Client` or `ProfileSync.Bot` to `prepare_profile_sync`. Follow the [profile comparison and close rules](independent.md#client-startup-and-profile-sync) before applying a result.

For [recovery across restart](independent.md#recovering-a-user-change), stage a creation, selection or approved removal with the store before submitting it. The local session stops. Use `pending_user_change` and fresh `/user` and `/users` responses to resolve the intent. A hidden-only roster leaves the selection empty. The store never resubmits a command.

Use [record_active_user](../src/profiles/profile_state.blood) to save a reviewed profile. [Profile operations](independent.md#profiles-and-addresses) reconcile supplied changes, address settings, auto-accept and bot setup. Changes survive reopen. The snapshot omits password material. A prepared command stays in memory.

For [profile and image reads](independent.md#profile-and-image-reads), use `engine.prepare_profile_read(receiver, .Profile)` or `commands.review_profile_read(engine, session, .Image, "/show profile image")`. Call `read.read(engine)` for the saved view or `read.decode(engine, envelope, true)` for a supplied complete response. `display.image` is optional. Both operations leave the saved profile unchanged.

Use `commands.review_implicit_profile(engine, session, action, text)` to match [profile and address aliases](independent.md#implicit-profile-commands). Supply the full intended action, even for a short command. Review the numeric command the method returns through `pending.command(engine)`. Keep the receiver through confirmation.

For [bot command shortcuts](independent.md#bot-command-shortcuts), select `.Update(profile)` with `peerType` set to `bot`. Match `/set bot commands Go:/go` to a command labelled `Go` with keyword `go` and no parameters. For `/delete bot commands`, supply an empty command list. Keep all other settings.

For [user feature shortcuts](independent.md#user-feature-shortcuts), keep every unrelated field. `/set disappear no` sets `preferences.timedMessages` to `{"allow":"no"}` without a duration. After confirmation, call `engine.inherited_contact_reads(session)` even if the response listed no changed contacts. Already scheduled messages keep their deadlines.

For [address auto-replies](independent.md#address-auto-replies), put one structured message in `BotOptions.welcome_content` and call `next_bot_setup` after each supplied result. Raw `prepare_address_settings(engine, session, pq_ratchet, text)` takes the JSON from a canonical command. `review_profile_command(engine, session, action, text)` checks the whole command against a separately selected action. Keep the receiver active until the result and any confirmation have been applied. The address snapshot retains the complete reply. Older readers that lack support for these reply types can reject the snapshot even at schema 34.

Use [`engine.decode_complete_connection(session, intent, envelope)`](independent.md#prepared-connections) for full invitation, confirmation, address and existing-contact records. `decode_connection` also accepts reduced observations. Both check any supplied pending connection, the active profile and available link echoes. A response cannot register a chat.

For [contact and group lists](independent.md#raw-contact-and-group-lists), use `commands.review_contacts(engine, session, text)` or `commands.review_groups(engine, session, contact_id, search, text)`. Inspect `read.command(engine)` before pairing a reply with `read.decode(engine, envelope)`. The contact list also accepts `complete: true`. The group list cannot establish common membership.

For [feed broadcasts](independent.md#feed-broadcasts), supply a complete `contactsList` envelope and an independently approved `Vec<LocalChat>` of direct chats. Use `engine.prepare_feed(receiver, body, approved, contacts)` or `commands.review_feed(engine, session, body, approved, contacts, text)`. Call `review.command(engine, current_contacts)` with a current list. Pair the supplied response with `review.decode(engine, envelope)`. A successful `FeedReport` contains `text`, `successes`, `failures` and the original `timestamp`. Partial failures identify no specific contact. Avoid automatic retries.

Use [contact detail and metadata commands](independent.md#raw-metadata-commands) for a registered chat. `commands.review_contact_info(engine, chat, text)` returns a read. `review_contact_preferences`, `review_custom_data` and `review_custom_merge` take the approved values separately. Pair the initial custom data acknowledgement with a matching contact or group observation before trusting the result.

Use `PreparedOptions.message` for plain text or `message_content` for a complete JSON message when calling `engine.prepare_connection(chat, options)`. Supply `preview_extension` only for an unfamiliar link preview. A group known to use relays cannot take a first message here. `commands.review_prepared_connection(engine, chat, options, text)` checks the exact command and requires the same receiver for the result.

For an invitation, unprepared target, full link or contact address, pass a separate `ConnectionIntent` to `commands.review_connection(engine, session, intent, text)`. Use the returned review for `command(engine)` and `decode(engine, envelope)`. For [link planning and preparation](independent.md#raw-connection-commands), compare the command with the typed plan before decoding a result.

Call `engine.decode_complete_connection_start(pending, envelope)` for the full [prepared start](independent.md#prepared-connections), including each relay member and its optional diagnostic. `decode_connection_start` accepts reduced fields. Rebuild the request after a profile, target, roster or owner change. Start results leave local history unchanged.

Use `engine.decode_complete_contacts(session, envelope)` for a supplied contact list and `engine.decode_complete_contact_info(chat, envelope)` for a registered direct chat. The [complete reads](independent.md#contact-observations-and-decisions) check the user and contact records. Detail reads also check the associated connection statistics and incognito profile. `decode_contacts` and `decode_contact_info` accept reduced records. With a saved profile, supply its user identity in either mode.

For [direct decisions](independent.md#contact-observations-and-decisions), pass `true` as the last argument on each supplied read. This option applies to `review_contact_request`, `apply_contact_decision`, `register_accepted_contact`, `reconcile_contact_decision` and `register_reconciled_contact`. The default permits reduced records. `review.rejection_supported` reports an optional flag. The SDK command still omits a notification argument.

For a request whose `review.local_name` is `Peer_1`, use `commands.review_contact_decision(mut engine, review, .Accept, "/ac @Peer_1")` to check the [named shortcut](independent.md#contact-requests-by-name). For durable rejection use `store.review_contact_decision(commands, review, .Reject, "/rc @Peer_1")`. Choose one action per request. Read `pending.command(engine)` on the same receiver to get the numeric SDK text. Supply the result separately. A missing local name still permits review by request ID.

For [complete profile results](independent.md#complete-profile-results), pass `true` as the final argument to `apply_profile` or `decode_chat_share`. For auto-accept, also pass it to `pending.confirmation_command` and `confirm_auto_accept`. The default allows partial observations. A confirmed change requires the fresh user list in either mode.

For a [user domain change](independent.md#user-domain-changes), call `engine.prepare_profile(session, .UserDomain(.Some("shop.invalid")))`. Use `.UserDomain(.None)` to clear only the name. `snapshot.reported_domain()` reads the reported name without resolving it. Use the same action with `commands.review_profile_command` for an exact raw review.

For [prepared welcome previews](independent.md#prepared-welcome-messages), pass the complete unfamiliar `content` object as `preview_extension` to `engine.prepare_link_chat(request, response, direct_group, preview_extension)`. Omit it for known content. `pending.welcome_preview(engine)` returns the reviewed display fields and fingerprints. The caller must prepare again after reopening.

For a [complete preparation](independent.md#complete-prepared-chats), use `engine.prepare_link_chat(request, response, direct_group, preview_extension, true)`. Pass `.None` for an unused option. Both `decode_prepared_chat` and `decode_prepared_chat_details` then require the complete user, chat and any welcome row. Preparation cannot register a chat.

For [address auto-replies](independent.md#address-auto-replies), use the optional `preview_extension` argument on `prepare_profile`, `review_profile_command` or `prepare_address_settings` for an unfamiliar web preview. Use `BotOptions.preview_extension` with `welcome_content` during bot setup. Compare `pending.reply_preview(engine)` with `engine.address_reply_preview(session)` after a read or restart. `BotAction.UpdateAddressPreview` carries JSON text so a caller can preserve the original numbers.

Use [`pending.reply_card(engine, limits)`](independent.md#welcome-chat-cards) before applying an address settings result. Compare it with `engine.address_reply_card(session, limits)` after a read, update or reopen. For a prepared contact, invitation or business chat, call `pending.welcome_card(engine, limits)` while the reviewed plan is current. A card exposes the shared chat’s names, kind and fingerprints. Its link grants no access.

Inspect [`ObservedPlan.link_domain`](independent.md#contact-domain-claims) for an advertised contact domain. `decode_prepared_chat_details` returns the same link observation alongside the prepared page. `has_proof()` only reports the presence of proof fields. The domain, owner and badge remain unverified.

Use [prepare_metadata](../src/chats/metadata_reads.blood) for a registered direct chat or group. [Chat metadata](independent.md#chat-metadata-and-custom-data) covers contact preferences, group membership, [chat settings](#change-chat-settings) and custom data. After a generic success, confirm the target and value with a fresh read before saving custom data or settings.

For a [contact feature shortcut](independent.md#contact-feature-shortcuts), pass the complete intended overrides and the exact text to `commands.review_contact_preferences(engine, chat, preferences, text)`. With only a 30-second timer saved, `/set disappear @local no` requires `{"timedMessages":{"allow":"no","ttl":30}}`. The bare `/set disappear @local` requires `{}` in that example. Preserve any other settings. Check `pending.command(engine)` for the numeric target and pass the paired reply to `apply_metadata_change`. Existing message deadlines stay in place.

For a complete [`contactUpdated` event](independent.md#contact-preference-refresh), call `record_contact_update(chat, event)` under the same receiver. Read `saved_contact(chat)` again before preparing the next send. A changed timer default leaves existing message deadlines intact. A reduced notification requires a fresh contact read.

After a local profile update, call [`inherited_contact_reads(session)`](independent.md#refreshing-inherited-permissions) to find stale permissions even when the update summary omits a contact. Use each review's `command(engine)` and supply the corresponding contact result to `record_preference_refresh`. Reopening and repeating the scan finds only unresolved contacts. Explicit overrides stay in place.

## Groups and channels

For [creation across restart](independent.md#recovering-group-creation), stage the reviewed ordinary or public group on the store and keep the exact returned command. On reopening, call `pending_group_creation(session)` before submitting more work. Reconcile only a paired result. A matching name cannot settle an uncertain creation.

For [business groups](independent.md#business-group-profiles), inspect `metadata.business_group`. An `Unresolved` legacy group needs a fresh roster with an explicit expected kind. Use `prepare_roster(chat, .Some(.Customer))` when the business sees its customer, `.Some(.Business)` when the customer sees the business or `.Some(.Ordinary)` for an ordinary group.

For an [owner edit of a business group](independent.md#business-owner-updates), pass `BusinessProfileUpdate.parse(json)` to `engine.prepare_business_group_profile(chat, update)`. Review `pending.command(engine)`. To compare expected notifications, call `pending.business_notice(engine, member_id, roster_envelope)` before applying the paired result with `apply_group_profile`. Use `mark_group_profile_uncertain` if the result is lost.

For a [profile size check](independent.md#profile-event-sizes), construct `ProfileVersionRange {}` for 9–22 or supply `minimum` and `maximum`. Call `group_info_bytes(json)` or `user_info_bytes(json)` with the complete outgoing fields. Compare the returned byte count with `PROFILE_INFO_LIMIT`. Preparing a command always checks the default range.

For a [member-contact invitation](independent.md#member-invitation-cards), choose the group, member, direct chat and message separately. Use `commands.review_member_invitation(mut engine, group, member_id, contact, message, text)` to check a raw command against those choices before reserving the send. Keep the receiver active through application. After an uncertain send, inspect the contact before taking further action. The saved reservation omits the message.

For a [crossed invitation](independent.md#crossed-member-invitations), read `review.connection_change()`, refresh the roster and call `engine.inspect_member_invitation(review, approved)`. After restart obtain a new review through `engine.pending_member_invitation(receiver, group, member_id)`. A retained connection needs no acceptance. A prepared replacement or an [older invitation without a connection](independent.md#older-member-invitations) requires a separate decision. The [raw operations](independent.md#local-raw-operations) check the same inspection and acceptance commands against the chosen contact.

[Later invitations](independent.md#later-member-invitations) use the same explicit review. Do not retry an acceptance after a failure event or a lost reply. Inspect the saved contact and confirm its connection and invitation before proceeding.

### Group messages and forwarding

For a new ordinary group, prepare [group creation](../src/groups/group_creation.blood) with a [GroupProfile](../src/groups/group_profile.blood) and an explicit incognito choice. Apply the matching `groupCreated` response to register its public chat. Only an active owner with a fresh list can [replace the group profile](../src/groups/group_update.blood). These operations never create a private support scope.

To [compare a named command](independent.md#named-group-profile-commands), build `GroupProfile.for_named_creation(name, channel, short_description)` and prepare the ordinary or public creation. Pass the pending request and input text to `commands.review_named_group_creation` or `commands.review_named_public_group_creation` with the engine. For a rename or welcome change, pass the complete typed update to `commands.review_named_group_profile(engine, pending, text)`.

For [group feature shortcuts](independent.md#group-feature-shortcuts), prepare the full owner update first. For example, `/set voice #Room on moderator` sets the minimum voice role. Start from `profile.effective_preferences()`, keep all 14 keys and replace only `voice` with `{"enable":"on","role":"moderator"}`. Omitting the role clears the previous threshold. Preserve the original sparse preferences for layout and admission edits. Pass the reviewed numeric request and its paired result to `apply_group_profile`, then refresh members after a change.

For [member contact shortcuts](independent.md#member-contact-shortcuts), pass `@#Room @local hello` to `review_member_message` with a current roster, chosen member ID and approved body. Supply the exact direct chat for an existing contact and use `apply_text`. Supply `.None` for a new contact. Apply creation, refresh members and inspect the direct contact before passing `next_invitation` to `review_created_member_invitation`. Keep the original receiver throughout. Use `review_member_acceptance` with `/accept_member_contact @local` for a separately approved incoming invitation.

For [ordinary group sends](independent.md#ordinary-group-sends), record a full member list for the active user. Call `prepare_group_text(chat, texts)` for plain text with group timing disabled, `prepare_messages` for mixed content or `prepare_attachments` for files alone. An active author or higher can prepare text and [links with supplied previews](independent.md#outgoing-group-link-previews). Voice and other files have separate role checks. A direct chat, note folder, ordinary group, public group or channel can also [forward into the group](../src/messages/forwarding/group_forward_tests.blood).

To [reply to group text](independent.md#quoted-text-in-ordinary-groups), select a stored sent or received item and supply an `apiChat` or `newChatItems` observation. For item 7, use `engine.prepare_group_reply(chat, [DirectText { text: "Yes", quoted_item_id: .Some(7) }], source)`. Format with `pending.command(engine)` and apply the matching result with `apply_text`. The group default lifetime applies unless you supply a positive override. A text batch may include one quote.

With a current receiver, `review_group_reply` compares the canonical numeric command. For `>#Room (th) Yes`, pass the same message and observed source to `review_named_group_reply`. For `> #Room @Peer (th) Yes`, also supply the selected member ID and the full member list. Only use the returned numeric command. See the [shortcut comparisons](../src/commands/raw_named_group_reply_tests.blood).

For [live group text](independent.md#sending-live-group-text), start with `prepare_live_group_text`, continue with `prepare_live_group_edit` and finish with `prepare_group_edit`. For [live previews](independent.md#sending-live-group-previews), use `prepare_live_link` with group access. Record [incoming live previews](independent.md#receiving-live-group-previews) one at a time with `record_group_messages`. For [incoming updates](independent.md#receiving-live-group-text) without an original, pair a separate item read with the [active text](independent.md#recovering-live-group-text) or [active preview](independent.md#recovering-live-group-previews). Refresh the roster after reopening.

For [live group captions](independent.md#sending-live-group-captions), call `prepare_live_attachment` with one approved file and no quote. Use `prepare_live_group_caption` while composing and `prepare_group_caption` to finish. Supply the original media, current mentions and a trusted clock on every edit.

For [received live captions](independent.md#receiving-live-group-captions), call `record_group_messages` with one offer or `record_file_offer` at index zero. The offer stays pending until you make a separate receipt decision. Use `record_group_edit` for an ordered change and `prepare_group_edit_check` for a delayed one. If the original is missing, use [`prepare_missing_live_group_caption`](independent.md#recovering-live-group-captions) followed by a separate item read. The recovered caption has no transfer.

Private support uses its own scope and permissions. [Restricted links](independent.md#restricted-group-links) are checked against the sending role, message text, supplied formatting and hyperlink destinations. [Web links in public posts and forwards](independent.md#web-links-in-forwards-and-public-posts) may require the original formatted segments in addition to the link flag. [Received edits](independent.md#web-links-in-received-edits) preserve the original link flag. Supply the formatting for each replacement and newly observed version.

For [timed ordinary group sends](independent.md#timed-ordinary-group-sends), use `prepare_messages` for mixed content. For [text and mentions](independent.md#timed-group-text) use `prepare_timed_group_text(chat, messages, ttl)` with `DirectText` inputs and an optional override. This helper requires an effective lifetime. The group preference supplies the default. A positive override requires enabled timing. For files alone, use `prepare_attachments` or `prepare_timed_attachments`. Schedule `expire_group(chat, now_us)` from `next_group_expiry(chat)`. Resolve any unfinished transfer before retrying an expiry blocked by `PendingWork`.

For [timed forwards](independent.md#timed-group-forwards), supply any override to `prepare_forward` or as the optional last argument to raw `prepare_forward_plan` before approving files. Only the final command includes `ttl=`. The source and destination keep independent deadlines.

For [timed group intake](independent.md#received-group-timers), supply a fresh roster before decoding. Use `record_group_messages` or `record_file_offer`, then `mark_read_at` with a clock for unread messages. `receive_into_at` checks the deadline and the current membership. Schedule `next_group_expiry` and call `expire_group` when due.

To [mention a member](independent.md#composing-group-mentions), pass `DirectText { text: "Hi @New!", mentions: [GroupMention { label: "New", member_id: 18 }] }` in the batch to `prepare_composed_group_text(chat, messages)`. Use the membership ID for this group. Up to three different members can be mentioned in each message. In mixed ordinary group batches, `AttachmentInput` captions and `DirectLink` text accept the same field. An inline preview creates no file job. `prepare_group_text` keeps every name literal.

To [record an incoming group batch](independent.md#receiving-ordinary-group-messages), refresh the roster, decode a supplied `newChatItems` event on the current receiver and call `record_group_messages(chat, event, limits)` on the engine or store. It saves text, [rich links](independent.md#received-group-link-previews) and file invitations together. File consent is separate.

When [receiving quoted text](independent.md#receiving-quoted-group-text), read `row.received_quote` separately from `row.direction`. The quote can identify another member or omit its author and local item ID. Preserve those omissions. The SDK never inserts an original from a quote. An edit keeps the snapshot. An item read on the unread reply starts only the reply’s timer.

Use `row.link_preview` to distinguish a reviewed preview from a plain URL in the `.Link` filter. Check `preview.matches_uri(uri)` and `preview.has_image()` to compare a supplied URI or check for an image. The library never opens the URI. A preview alone cannot create a file job.

To [forward from an ordinary group](independent.md#forwarding-from-ordinary-groups), call `group_forward_access(source, destination, revision, allowed, ids, observation)`. Supply a current `apiChat` page or `newChatItems` batch containing the stored public items. Use the resulting access with the text or attachment workflow. A stale roster, private thread or mismatched author fails the review.

For [public and channel previews](independent.md#recording-public-link-previews), call `record_public_posts` with the original page or event and explicit limits. `row.link_preview` contains the display fields and can compare a supplied URI. The SDK never opens the URI. To [send a preview](independent.md#sending-public-link-previews), pass `MessageInput.Link` and an explicit `PublicSend` to `prepare_public_messages`. Use [`group_forward_access`](independent.md#forwarding-public-link-previews) to copy a selected post into a direct chat or ordinary group. For a [public destination](independent.md#forwarding-previews-into-public-chats), call `public_forward_access` with a separately selected sender.

To [forward from a public group or channel](independent.md#forwarding-from-public-groups-and-channels), refresh the roster and call `record_public_posts(receiver, chat, ids, observation, limits)` with a current page or batch. Then use `group_forward_access` with a direct chat, note folder or ordinary group as the destination. Vena keeps a named author separate from a post shown under the group's name. A signature status describes the supplied record only. File receipt still needs separate consent.

To [post to a public group or channel](independent.md#posting-to-public-groups-and-channels), choose `PublicSend { sender: .Member }` or, for an owner, `PublicSend { sender: .Group }`. Use `prepare_public_text`, `prepare_public_messages` or `prepare_public_attachments`. For a forward, supply the source and sender to `public_forward_access`. Vena checks the supplied sender and signature status against the request and group settings. It does not sign, verify signatures or send traffic.

To start a single [live public text](independent.md#sending-live-public-text), call `prepare_live_public_text(chat, post, message)` with one `DirectText`. Use `prepare_live_group_edit` for updates and `prepare_group_edit` to finish. Check the current roster after reopening.

Use `prepare_live_public_media(access, post, input, limits)` for [one public preview or attachment](independent.md#sending-live-public-media). Choose `MessageInput.Link` or `MessageInput.Attachment` and apply the supplied response with `apply_messages`. The raw `prepare_public_messages` method requires the same sender and independent file approval.

[Public intake and file offers](independent.md#connection-links-in-public-posts-and-file-offers) check the sender’s connection link permissions. Preserve the original formatting when supplying an event or page. A channel-authored file requires a current public roster.

For a [live incoming public post](independent.md#receiving-live-public-posts), record the original with `record_public_posts` or `record_file_offer`. Decode a fresh update after a local read or a change to the file job. Apply it with `record_group_edit`.

If the [public original is missing](independent.md#public-edits-without-an-original), prepare a missing group edit for the observed phase and content type. Pair it with a separate current item result using `record_missing_group_edit`. A recovered caption carries no invitation.

[Forwarded mentions](independent.md#forwarding-group-mentions) use the current member names in text and captions. Only a copy in the same group can keep the member references. If a member cannot be resolved, that copy is unavailable. A literal `@name` stays literal.

### Group edits and item details

To [edit your own ordinary group message](independent.md#ordinary-group-edits), call `prepare_group_edit(chat, id, text, mentions, now_us)` or `prepare_group_caption(chat, id, caption, content, mentions, now_us)`. To add or replace a [rich link](independent.md#sent-group-link-edits), use `prepare_group_link_edit(chat, id, text, preview, mentions, now_us)`. To remove the preview, supply nonempty text to `prepare_group_edit`. Supply a current roster and UTC microseconds. Call `command_at(engine, now_us)` with a fresh clock and pair the reply with `apply_edit`. A change to the mention map alone leaves the original message intact. [Text](../src/messages/edits/group_edit_tests.blood) and [caption examples](../src/messages/edits/group_caption_tests.blood) use synthetic replies.

For a [sent public caption](independent.md#editing-sent-public-captions), use `prepare_group_caption` with the media from the reviewed send. The post fixes the sender and signing choice. A changed transfer requires a fresh review. Use `prepare_group_edit` or `prepare_group_link_edit` for [sent public text and previews](independent.md#editing-sent-public-text-and-previews). Check the current preview separately from the original link flag.

For a [received public caption](independent.md#received-public-caption-edits), decode the event on the active receiver and call `record_group_edit` with the original chat and item ID. Use `prepare_group_edit_check` and `record_group_edit_check` when a caption repeats an earlier version. File approval remains separate.

For [received public text and previews](independent.md#received-public-text-and-preview-edits), apply the same event and paired-read checks to a captured original. Use `text_versions` to inspect earlier previews. A `display_only` entry cannot establish a complete earlier body.

For [incoming group edits](independent.md#received-group-edits), record the original batch first. Decode each `chatItemUpdated` under the current receiver and call `record_group_edit(chat, id, event)` in order. A [rich link](independent.md#received-group-link-edits) can change without changing its text. The original link filter and read state survive conversion between a link and plain text. A caption change leaves file approval and progress alone. Use `text_versions` for the saved history. A version marked `display_only` gives no evidence of a preview.

If ordinary group text, a [rich link](independent.md#recovering-group-link-edits) or a caption [arrives as an edit without a local original](independent.md#group-edits-without-a-local-original), call `prepare_missing_group_edit(chat, id, event)` under a fresh roster. Use `pending.command(engine)` for the separate read and supply its response to `record_missing_group_edit(pending, reply)`. A current link requires matching full previews in the event and the response, even if the history contains only displayed text. The earliest observed body starts at revision one. The original wording remains unknown.

A [recreated caption](independent.md#recovering-group-captions) with `caption_media` has no file job. To include genuine invitations, pass `.Some(limits)` as the last argument to `prepare_missing_group_edit`. A matching invitation creates an `Offered` job. Receipt requires separate approval.

If events may be out of order or an earlier body returns `PendingWork`, use [`prepare_group_edit_check(chat, id, event)`](independent.md#checking-delayed-group-edits). Read `pending.command(engine)` and supply the separate item-info response to `record_group_edit_check(pending, envelope)`. The result distinguishes a new revision, recovered history, confirmation and a superseded event.

For [sent group item details](independent.md#ordinary-group-item-details), use `prepare_group_item_info(chat, id)`, `pending.command(engine)` and `decode_group_item_info(pending, envelope)`. Use `record_group_item_info` to retain matching version IDs and times for eligible edits. A version returned as text leaves any previously observed preview intact. A known local original requires `prepare_forward_info` with its original chat. The returned member statuses describe the supplied response. They do not confirm delivery. For a received message from member 17, select that author with `prepare_group_item_info(chat, id, .Some(17))`. The result must omit member delivery statuses. [The shortcut](independent.md#item-details-by-message-prefix) requires the same author and a unique prefix.

### Channel profiles and relays

For a channel or relayed public group, [prepare a full profile or access-only replacement](independent.md#channel-profile-updates) against a fresh owner review. The full profile must include the same public ID, kind and link. Omitted access fields are cleared. Use `apply_group_profile` for the supplied result or `mark_group_profile_uncertain` for a lost reply. A reported domain match does not verify the domain locally.

For a registered public group, [prepare_roster](../src/groups/roster_reads.blood) builds a reviewed request. Pass the matching `groupMembers` envelope to `record_roster`. Use `saved_roster` to prepare an action and `saved_member` to inspect a member. [Member results](../src/groups/member_results.blood) distinguish reported and omitted targets. A `RosterRefresh` event or a successful member-change result requires a new list before another action.

For [moderation](independent.md#group-moderation), call `roster.prepare(engine, .Moderate, ids)` and then `action.command(engine, current_roster)`. Use the public group chat and local item IDs. Each item must also carry a shared message ID. A raw command prepared through `prepare_group_action` depends on its receiver through result review.

For [one group](independent.md#group-information-commands), choose `.Info`, `.Profile` or `.Description` and call `engine.prepare_group_info(chat, view)` or `commands.review_group_info(engine, chat, view, text)`. Use `pending.decode(engine, envelope)` to check the complete group and return its saved metadata.

To inspect a listed member or your own membership, call `engine.prepare_group_member_info(chat, member_id)`, then `engine.decode_group_member_info(pending, envelope)`. Check [`withheld`](independent.md#group-member-details) before interpreting an absent connection. For a named lookup, use `commands.review_named_member_info(engine, chat, member_id, text, rosterEnvelope)` with a matching member list.

Use `engine.decode_moderation(action, envelope)` with a saved roster for a [supplied result](independent.md#group-moderation-results). On success, inspect `reported`, `omitted`, `effect` and `deleted_at`. With no reported items, both optional fields are absent. Decoding leaves local history and transfers unchanged.

To save the successful subset, use [`store.apply_moderation(action, envelope)`](independent.md#saving-group-moderation). Inspect `engine.saved_moderation(chat, id)` after reopening. Omitted items keep their previous state.

For a new channel, call [prepare_public_group_creation](../src/channels/public_group_creation.blood) with the profile, incognito choice and selected relay IDs. A complete supplied result registers only the public chat. A failed batch returns [per-relay observations](../src/channels/relay_attempts.blood) without registering a chat. A missing reply requires reconciliation before retrying.

For a [channel or relayed public group](independent.md#channel-metadata), obtain a complete roster in the current session. [public_group_view](../src/channels/channel_views.blood) shows the role-filtered list and keeps local and advertised counts separate. [prepare_public_group_query](../src/channels/channel_queries.blood) prepares relay and domain requests and checks supplied responses. These reports do not establish domain ownership or relay reachability. [Group link management](independent.md#group-links) covers the owner’s advertised link and an active relay’s separate account link. The relay can inspect, update the short link or request deletion. Only the owner can change the channel link’s subscriber role. A conflict or deletion requires another lookup.

To [add relays](../src/channels/relay_addition.blood), supply an owner link inspection and a relay list for the reviewed channel. Refresh both and the roster after a result or a lost reply. Operators can [clear a reported rejection](../src/channels/relay_allowance.blood) for a departed relay. The operator stays out of the group. Review each [other rejected request](independent.md#channel-relay-management) under the same user again, including after a lost response.

### Private support and invitations

For [private support](independent.md#private-support), register the exact thread and supply the complete group roster under the active profile. Use [support_summary](../src/groups/support/support_review.blood) for observed counters, [support_recipients and prepare_support_history](../src/groups/support/support_access.blood) for routing and reads, and [prepare_support_text](../src/messages/direct/text_batch.blood) with `apply_text` for supplied send results. Use [record_support_messages](independent.md#receiving-private-support-messages) for a supplied batch of private text and file offers. Pass the precise thread and attachment limits. Refresh the roster after restart. No command here contacts a peer.

To [list a group or leave by name](independent.md#named-rosters-and-leaving), select the registered group first. Call `commands.review_members(engine, group, text)` for the visible saved roster or `commands.review_named_leave(engine, group, text)` for a pending request. Apply a supplied leave result through `record_group_transition`. The [prefix table](independent.md#group-and-member-name-prefixes) shows which commands allow names without `#` or `@`.

To [review a named member action](independent.md#named-member-actions), call `commands.review_named_member_action(engine, group, operation, ids, text, rosterEnvelope)`. Choose the IDs and operation independently. Inspect `action.command(engine, engine.saved_roster(group)?)` for the numeric request.

For a [named invitation](independent.md#named-group-invitations), choose the contact, group and role before calling `commands.review_named_invitation(engine, group, source, role, text)`. Stage the returned plan with `stage_group_invitation` and pair its numeric command with the supplied response.

[Private support results](independent.md#private-support-results) cover a moderator's thread list, whole-thread reads and deletion of a named member's thread. Use `prepare_support_list` for a supplied list and `prepare_support_change` with `apply_support_change` for a read or deletion. A changed thread or lost reply requires review. The item-by-item group response omits the private scope and cannot confirm these changes. If you prepared a raw request, keep the original receiver through result handling or prepare a new request.

For a contact or member of another group, use [`prepare_group_invitation`](../src/groups/invitations/group_invitations.blood) or the [raw preview](../src/commands/raw_groups.blood). Before submission, call `store.stage_group_invitation(pending)`. Pair the original command and response with `store.reconcile_group_invitation` and confirm the returned member against a fresh list. For a missing reply, [inspect the saved reservation](independent.md#recovering-outgoing-group-invitations) before making another decision. The SDK performs no network send.

For [raw group requests](independent.md#receiver-changes-during-group-requests), keep the original receiver active until the result or uncertainty is recorded. After a restart, use the saved submission review for an already staged group creation.

For [incoming invitations](../src/groups/invitations/incoming_invitation.blood), approve the exact public group before registration. Review the host in a fresh member list before [joining](../src/groups/invitations/group_transition.blood). A leave result preserves saved history.

Use [`prepare_named_join(chat, .None)`](independent.md#joining-by-local-name) to request mute or `.All` to keep the existing setting. `LocalCommands.review_named_join` checks either `/join` or `/j` against that choice. After applying the result, record a fresh roster before reading `join_notifications(chat)`.

## Review network settings and server lists

Start with a `LocalCommands` instance for the active receiver. Call `record_network` with a supplied configuration and `prepare_network_change` with the desired configuration JSON. Review the command locally. Pass the acknowledgement and a separate configuration read to [apply_network_change](independent.md#network-changes-and-server-lists). Only a confirmed change returns a rollback request. That request requires its own confirmation and read.

For [server lists](../src/commands/user_servers.blood), bind the active user before calling `prepare_user_servers`. Use the request's `decode` method with the matching response. Keep addresses and settings private. These operations leave the host unchanged.

## Review a controller pairing

Use [begin_remote_pairing](../src/client/remote_pairing.blood) with a synthetic invitation, a receiver, a monotonic start time and a timeout in milliseconds. Keep the returned attempt for [response and event checks](independent.md#controller-pairing-review). Use `decide_remote` to approve an exact code, deny the attempt or revoke a reported connection. Use `remote_status` with the current time to check for expiry. Treat the command strings and event envelopes as private. No command is submitted and no device is authorized.

## Reopen disposable data

[LocalStore.open](../src/engine/local_store.blood) takes a private directory, a stable unique owner ID, a 32-byte secret and an open mode. Use `transaction` for reads and writes, including support reads that can change attention. Release the receive lease before closing. Follow the [recovery guide](local-engine.md#protected-recovery) for failed stops, uncertain commits and migrations.

Vena Core writes **[schema 54](local-engine.md#conversion-to-schema-54)**. Use `.Create` for a new directory and `.Existing` for a current store. If opening returns `.MigrationRequired`, close other users of the directory, keep a backup and open a copy with `.Migrate` using the same owner ID and key. This upgrades schemas 1–53 directly. Reopen with `.Existing` and refresh the roster before editing [group features](independent.md#group-feature-shortcuts) or changing [group attachment reactions](independent.md#reactions-to-ordinary-group-attachments). A reader reporting `.NewerSchema` needs a newer SDK or its own pre-upgrade copy.

**After migration**, check the settings you need before making changes. Schema 54 saves [personal member filters](#change-member-message-settings) on the roster. Older stores need a fresh member list to supply these choices. The reader preserves complete chat settings from schema 53. For older stores, it retains any observed group notification filter. Read the [complete settings](#change-chat-settings) before changing them. [Receipt defaults](#change-receipt-defaults) use existing user fields. A reset also requires the complete list for the affected chat type.

<details>
<summary>Earlier store formats and recovery limits</summary>

 Schema 52 adds a list of retired targets and their file IDs. Earlier stores start with an empty list. Schema 51 saves manual read flags and the identities of timed items read without starting a timer. Older chats begin without overrides. Schema 50 adds the last explicit choice for deferred receipt. Existing offers start undecided. Schema 49 supports a minimum deletion role in complete native preferences.

Schema 48 introduced group attachment reactions. Schema 47 gave [group web link reactions](independent.md#reactions-to-ordinary-group-web-links) a separate format version. Schema 46 introduced [group reaction history](independent.md#reactions-to-ordinary-group-text). Schema 45 added [sender deletions](independent.md#deleting-sent-group-text). Schema 44 added [received group timers](independent.md#received-group-timers). Schema 43 added [attachment recovery](independent.md#recovering-attachment-submissions). Schema 42 introduced [replaced connections](independent.md#later-member-invitations). Schema 41 introduced [saved group moderation](independent.md#saving-group-moderation). Schema 40 introduced [business group profiles](independent.md#business-group-profiles). Schema 39 introduced [group creation recovery](independent.md#recovering-group-creation). Schema 38 added connection profile checks for [direct contact decisions](independent.md#recovering-direct-contact-decisions). `review.connection_profile()` distinguishes no connection, an unknown legacy profile, an ordinary connection and an incognito profile ID.

Schema 37 introduced locally composed [preview extensions](independent.md#direct-preview-extensions). It also supports [direct card edits](independent.md#direct-chat-card-edits) and [outgoing group invitation recovery](independent.md#recovering-outgoing-group-invitations) and retains support for [batched reactions](independent.md#checking-several-delayed-reactions), [quoted](independent.md#full-chat-link-quotes), [sent](independent.md#sending-a-prepared-share) and [received chat links](independent.md#received-direct-chat-links), [live direct text](independent.md#live-direct-text), [links](independent.md#live-direct-links) and [attachment captions](independent.md#live-direct-attachment-captions), keeps [service replies](independent.md#recovering-service-replies) and retains [user change recovery](local-engine.md#conversion-to-schema-29). Earlier schema 36 readers can reject forwarded chat cards. Earlier schema 34 readers can reject a store containing a [reaction batch on a forwarded copy](independent.md#reactions-on-forwarded-copies). Earlier schema 28 readers may reject rich links copied [into](independent.md#forwarding-direct-links-into-ordinary-groups) or [out of](independent.md#forwarding-rich-links-from-ordinary-groups) ordinary groups. The [migration guide](local-engine.md#conversion-to-schema-28) describes group previews, recovered captions, display-only history, version previews and earlier shared-ID retirement checks. Existing history gains no inferred previews. A migrated chat with older retirements lacks that evidence and cannot recover a missing direct edit.

</details>

Keep disposable test directories separate across builds. The compiler's cryptography and TLS remain unaudited. Keep real accounts, messages and keys out of this project.

## Inspect a relay offer offline

[`SmpServer.effective`](../src/relay/smp_settings.blood) chooses an endpoint without DNS. [`inspect_smp_hello`](../src/relay/smp_handshake.blood) compares supplied handshake fields and exposes unverified server information. [`inspect_invitation`](../src/relay/invitation_uri.blood) parses full invitation data and preserves queue order. Treat all outputs as sensitive. The [live prerequisites](relay.md#live-prerequisites) remain unresolved.

## Reference SDK

The target is `simplex-chat==7.1.3` and `core-7.1.3.0`. The [source map](sdk-7.1.3/README.md) covers 15 Python modules. Its [inventory](python-sdk-7.1.3.json) lists 75 commands, 73 response tags, 54 event tags and 56 asynchronous convenience methods. Check the [capability map](compatibility.md#capability-map) for the corresponding Blood paths and gaps.
