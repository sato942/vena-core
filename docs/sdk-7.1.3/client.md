# Python Client and Bot compared with Vena

[SDK map](README.md) · [Client signatures](signatures.md#client) · [Bot signatures](signatures.md#bot) · [ChatApi](helpers.md) · [Event catalogue](events.md)

The behavior below follows the published [client](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/client.py), [bot](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/bot.py), [filter compiler](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/filters.py) and [utilities](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/util.py). All ordering is source-derived. A handler can run only while a receive loop is making progress.

## What Vena runs locally

| Responsibility | Current behavior |
| --- | --- |
| Startup | [LocalEngine](../../src/engine/local_engine.blood) creates numeric profiles, activates one and starts with explicit options. [SDK user operations](../independent.md#sdk-users) require a reviewed roster for local changes. The caller owns the store and the event source. Vena can [poll a supplied source](../independent.md#polling-a-supplied-source) in a caller-owned task. Process signals and logging remain application responsibilities. |
| Profile synchronization | [`bot_action`](../../src/client/bot_profile.blood) returns `CreateAddress`, `UpdateAddress`, `UpdateProfile` or `Ready` from supplied address and profile data. It requires a new read after creation and can fail when the address is still missing. [`next_bot_setup`](../../src/profiles/profile_commands.blood) uses recorded state, including a created address awaiting a read. Confirmed changes persist locally. Nothing is published. |
| Dispatch | [`receive`](../../src/client/client_receive.blood) routes [54 SDK tags](events.md#which-events-vena-can-consume) and five core tags under a single lease. [`decode_event`](../../src/client/client_events.blood) reads 41 ordinary tags. Separate `dispatch` accepts 25 tags, including reduced invitation notices. Full [group invitations](../../src/groups/invitations/incoming_invitation.blood) use `receive` for review. The other 16 require roster invalidation through the receive path. Only `newChatItems` enters the message and command chain. |
| Filters and middleware | [Exact and expression filters](../../src/client/client_pattern_tests.blood) run before the optional predicate. [Search cases and limits](../independent.md#message-pattern-search) cover Unicode, flags and final newlines. [Command and message tests](../../src/client/message_pattern_tests.blood) compare strict and line endings, Unicode whitespace and fallback. [Content and data replacements](../../src/client/client_middleware.blood) stay local to the chain. An event handler sees the complete observation. |
| Subscriptions | [Shared bounded delivery](../../src/client/client_subscriptions.blood) publishes after callbacks. On pressure the manual caller retains its input. The poller can hold one unprocessed input on the same lease. [Shutdown](../../src/client/client_shutdown.blood) returns outstanding work and unread counts. |
| Waits | [`ClientDispatch`](../../src/client/client_waits.blood) uses the engine's only lease. The caller supplies monotonic times. A candidate reports the ticket, eligible count and acceptance state. There is no automatic link or message correlation. |
| Helpers | [Utilities](../../src/client/client_utilities.blood) retain the original chat for replies and reject local notes as reply targets. The [service tracker](../../src/client/client_services.blood) matches supplied requests, acceptances and sent events separately. [Stored service reviews](../independent.md#recovering-service-replies) support late acceptance across restart. |

The [current guide](../independent.md#client-and-bot-behavior) gives limits, failure handling and test links. The remaining sections describe Python behavior for comparison.

## Public objects

| Object | Construction and meaning |
| --- | --- |
| `Profile` and `BotProfile` | The same mutable slotted object. Requires `display_name`. Defaults `full_name` to empty and `short_descr` and `image` to None. Separate from [T.Profile](records.md#profile). |
| `BotCommand` | Mutable slotted keyword and label, with optional `params` defaulting to None. The advertised command menu does not register a handler. |
| `ParsedCommand` | Frozen slotted keyword and argument string. Keyword excludes the leading slash. |
| `Message` | Frozen slotted wrapper around `chat_item` (an [AChatItem](records.md#achatitem)), typed `content` and the owning `client`. The nested dictionaries remain mutable. `chat_info` reads the item's chat info. `text` returns the optional text from a dictionary, otherwise None. |
| `MessageHandler`, `CommandHandler`, `EventHandler` | Awaitable callbacks returning no value. Receive a message, a message plus parsed command, or the complete event respectively. |
| `Middleware` | Awaitable call with continuation, message and a per-dispatch data dictionary. The default forwards both arguments. |

The nine message aliases narrow the generic content parameter. `TextMessage`, `LinkMessage`, `ImageMessage`, `VideoMessage`, `VoiceMessage`, `FileMessage`, `ReportMessage`, `ChatMessage` and `UnknownMessage` map in order to `text`, `link`, `image`, `video`, `voice`, `file`, `report`, `chat` and `unknown` in [MsgContent](variants.md#msgcontent). The last variant preserves the original tag, text and JSON. The [history filter](variants.md#msgcontenttag) excludes `unknown`.

`Message.reply` sends a quoted text reply through `api_send_text_reply`. `reply_content` sends one composed message with empty mentions to the same chat info **without a quote**. Each uses the first returned item and its nested message content to construct a new wrapper. Empty lists or missing fields can raise indexing or key errors. Neither method waits for remote delivery.

## Lifecycle

1. `Client` requires keyword-only profile and database. Upward migrations, default queue size and profile updates are the defaults. Contact and network logging default off. The API handle starts absent. Access before initialization raises `RuntimeError`. The profile can be replaced or mutated.
2. Blocking `run` configures INFO logging only if the root logger has no handlers. It creates an event loop, installs signal handlers before initialization, enters the async context, serves and exits. Callers managing their own context must start a receive loop separately.
3. On entry, `ChatApi.init` loads and opens the store. The client fetches the active user, creating one with the converted profile only when absent. It then starts chat, runs the post-start hook and registers default handlers once. It does not pick a profile by display name.
4. If setup fails after initialization, the client attempts to close, logs ordinary close failures, clears its reference and rethrows the setup error. This best-effort rollback cannot establish that a failed close freed the store.
5. `stop` sets a sticky event, visible as `stop_requested` even during startup. It does not close the database or explicitly settle pending application waits. The stop flag is never reset. Polling checks it between iterations. A callback or an in-flight poll can delay exit.
6. Context exit calls stop, detaches the API and awaits [close](helpers.md#controller-lifecycle). If that fails while the handle remains initialized, it restores the API for retry and propagates the failure.

[Vena’s lifecycle comparison](../independent.md#client-startup-and-profile-sync) uses explicit active-user observations and a caller-owned cancellation token. The [profile tests](../../src/client/client_profile_tests.blood) distinguish setup from explicit sync. The [store tests](../../src/client/client_lifecycle_tests.blood) release the sole receiver and retry a busy close.

`install_signal_handlers` is guarded against repeated calls and absent SIGINT. On supporting loops the first interrupt requests stop, a second forces process exit with status 130 and SIGTERM requests stop. The unsupported-loop fallback installs only a SIGINT handler. These are process-level behaviors of the reference.

## Profile and address synchronization

The base wire conversion always sets display and full name. It adds a supplied short description and prefix-checked image. At startup, `update_profile` guards synchronization, including for Bot. A separate explicit `sync_profile` re-reads the active user, raises `RuntimeError` if absent and bypasses that startup flag.

Synchronization adds the cached contact link if present. It compares display name, full name (missing means empty), short description, image, preferences, peer type and contact link. When any differ, it submits the constructed profile. Its Boolean reports whether the comparison found a difference, even if the update helper reports no change. Local aliases and profile IDs are outside the comparison. This sends a replacement request.

[Bot initialization](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/bot.py#L85-L205) extends Client. Contact logging, address creation, address updates and auto-accept default on. Business address, files and network logging default off. Welcome, commands and chat layout default absent.

| Step | Bot behavior |
| --- | --- |
| Resolve address | Always read the active user's address first. If missing and creation enabled, create then read again. A second miss raises `RuntimeError`. Otherwise warn when absent. Cache the preferred address string if present. |
| Compare settings | With an address and updates enabled, build a fresh [AddressSettings](records.md#addresssettings) using the business flag. Auto-accept adds `acceptIncognito` false. Disabled auto-accept omits the whole section. Include supplied layout and welcome. Text welcome becomes text content. Structured welcome passes through. Send only if the dictionaries differ. [Vena’s address checks](../independent.md#address-auto-replies) cover eight known types, including [public chat cards](../independent.md#welcome-chat-cards), and keep auto-accept opt-in. |
| Build profile | Add peer type `bot` and preferences disabling calls and voice. File permission is `yes` only with `allow_files`. For each configured command add a command entry in order. Omit absent parameters but retain an explicit empty string. The source describes immediate send for absent parameters and input prefill for present ones. The constructor has no nested-menu builder. |
| Sync profile | Address synchronization precedes the conditional profile update. The cached link can also be included in later explicit syncs. A profile created before address setup is built before the link is known. |

## Event dispatch

`serve_forever` and `events` share one serving guard. A second active consumer raises `RuntimeError`. Both poll with a 500,000 microsecond wait, skip timeouts and clear the guard on exit. The iterator dispatches **before** yielding, including events whose messages were consumed by a waiter. Pausing iteration pauses polling.

1. For `contactConnected` with a pending connect, pop the oldest waiter. If still live, resolve it with the contact. The event remains eligible for user handlers.
2. Await **all** exact-tag `on_event` handlers in registration order. Ordinary handler exceptions are logged individually. The property returns the registration decorator. Its typed overloads narrow each of the [54 event tags](messages.md#events), with a general string fallback. Every string registration matches only its literal key.
3. Only `newChatItems` enters message dispatch. Iterate its list in order. Only `rcvMsgContent` becomes a Message. Outgoing items, system changes and other events can still reach event handlers.
4. A direct incoming message first tries a reply waiter. A claimed message skips command and message handlers. Event handlers have already run.
5. Parse a possible slash command. Try `on_command` handlers first in registration order using case-sensitive keyword membership and the predicate. With no match, try `on_message` handlers in registration order, including for unknown commands. The first match wins, even if middleware suppresses it or the callback fails.
6. Without middleware, await the selected callback directly. Otherwise `use` registrations wrap it in reverse construction order so the first registered middleware enters first. Each chain starts with fresh data. A middleware can pass a modified message or skip continuation. The command callback receives the original parsed command. Event callbacks bypass middleware.

A failed predicate or malformed item can escape to the per-event dispatch catch and skip later items in that batch. Exceptions in a selected handler or middleware are caught at invocation. Cancellation propagates. Long-running callbacks block subsequent dispatch. Waiting inside a callback for a later event from the same loop can stall until timeout.

[Vena’s four-path comparison](../independent.md#callback-order) checks the observable order in the [pinned dispatcher](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/client.py#L674-L819). The candidate visit marks selection. Resumption of a waiting Python task depends on scheduling. Vena validates the whole supplied batch before any callback.

### Receive failures and diagnostics

The serving loop catches `ChatAPIError` during receive. It logs `errorAgent` with agent subtype `CRITICAL` at error level, including the restart suggestion. Other API errors log at debug level. Both continue without a delay. Other ordinary receive failures log and sleep 0.5 seconds. The iterator propagates receive errors. Both paths log ordinary dispatch failures, then continue or yield as appropriate.

Default error handlers cover `messageError` severity, `chatError` type and `chatErrors` count. Contact logging adds connection and peer-deletion display names. Network logging adds connected and disconnected hosts and subscription counts/status. Startup can log profile names and the bot's address. Vena must keep personal identifiers, addresses, data and raw errors out of diagnostics.

## Connection and reply waits

| Rule | `connect_to` | `send_and_wait` |
| --- | --- | --- |
| Preconditions | Positive timeout, active receive loop and active user. Default 120 seconds. | Positive timeout and active receive loop. Default 30 seconds. |
| Before waiting | Check the plan. A known contact-address or invitation plan returns the contact immediately. A plan `ChatCommandError` falls through. Other errors propagate. Register before calling `api_connect_active_user`. An already-existing contact exception still waits. | Enqueue before sending text to a direct contact. No quote or request identifier is inserted for matching. |
| Matching | A single FIFO across all links. Only the head is popped per connection event, even if already done. Another link or an inbound connection can satisfy the wrong caller. | FIFO by numeric contact ID. Skip completed waiters. Any incoming direct message from that ID can win, including late and unsolicited messages. Group messages never qualify. |
| Completion | Returns the contact. Removes an outstanding slot in cleanup. | Returns a Message. Removes its slot and the same empty queue, including on failure or cancellation. |

In Python, a nonpositive timeout raises `ValueError` before the operation. Missing prerequisites raise `RuntimeError`. The timeout covers the wait after submission and excludes setup and submission latency. A timeout or cancellation cannot retract a send. Vena binds tickets to a lease, starts the deadline at `accepted` and returns a candidate even when just one waiter is eligible.

## Filters

[compile_message_filter](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/filters.py#L10) is shared by command and message registration. Recognized, non-None options combine with short-circuit AND in this fixed order. Unrecognized options are ignored. With no recognized predicate the filter accepts every message.

| Option | Match |
| --- | --- |
| `content_type` | The content tag belongs to the supplied string or collection of alternatives. |
| `text` | Exact equality, or a compiled expression searched anywhere in text. Missing or falsey text becomes empty for the expression. No tuple expansion for exact text. |
| `chat_type` | The chat-info tag matches a string or any listed alternative. |
| `group_id` | Requires a group and a matching group ID, scalar or collection. Does not distinguish group support scope. |
| `contact_id` | Requires a direct conversation and matching contact ID, scalar or collection. Combining this with `group_id` cannot match. |
| `when` | Final synchronous predicate on the message. |

In [Vena filters](../independent.md#message-pattern-search), use `text` for equality or `text_pattern` for search. `max_pattern_ops` is a Blood-specific compilation limit for `text_pattern`. It leaves the pinned option list above unchanged.

## Utilities

All eleven [utility signatures](signatures.md#util) are synchronous. [Vena's comparison](../independent.md#client-utilities) uses [synthetic records](../../src/client/utility_results_tests.blood). The Blood functions accept original JSON for chat info, direction and item extraction. They reject duplicate keys and inconsistent private scopes.

| Name | Source behavior |
| --- | --- |
| `chat_info_ref` | Direct uses contact ID. Group uses group ID and forwards `memberSupport`, extracting `groupMemberId` from `groupMember_` when present. Other scope kinds are dropped. Local notes, requests, pending connections and unrecognized chat types return None. Vena must reject an unrepresentable private scope. |
| `chat_info_name` | Direct and group use prefixed display names. Support appends a support marker and optional member name. Notes use a fixed label. Requests show the requester. Pending connections include any nonempty local alias. Unknown types are bracketed. |
| `sender_name` | Starts with the chat name and appends the member display name for `groupRcv` only. Display labels are unsuitable for identity. |
| `contact_address_str` | Nonempty short link, otherwise full link. |
| `from_local_profile` | Copies non-None display name, full name, short description, image, contact link, preferences and peer type only. Drops local-only fields and any other metadata. |
| `ci_content_text` | Returns optional nested text for sent or received message content. Other item kinds yield None. |
| `ci_bot_command` | Trims text, requires a leading slash immediately followed by a non-whitespace keyword and returns keyword plus trimmed remainder, including embedded newlines. No match yields None. |
| `merged_custom_data` | Shallow copy, set one key or remove it for None. An empty result becomes None. |
| `check_profile_image` | Accepts only the exact `data:image/png;base64,` and `data:image/jpg;base64,` prefixes and returns the input unchanged. Otherwise raises `ValueError`. The prefix check does not decode pixels. |
| `conn_status` | Returns the nested active connection status tag or None. A contact may exist without an active connection. |
| `reaction_text` | Extracts the emoji for emoji reactions, otherwise a tag or empty string. |
