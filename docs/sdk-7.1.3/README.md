# SimpleX Python SDK 7.1.3 reference

[Project](../../README.md) · [Compatibility evidence](../compatibility.md) · [Original name inventory](../python-sdk-7.1.3.json) · [Implementation plan](../../PLAN.md)

This directory describes the 15 Python modules in `simplex-chat==7.1.3` and their boundary with `core-7.1.3.0`. Source links, signatures, formats and tag lists belong to those pinned versions. The [implementation comparison](#implementation-boundaries) and [command-by-command map](../compatibility.md#capability-map) identify what the Blood library actually does.

For a working example, start with [request and response decoding](../guide.md#request-and-decode-history), [local execution](../guide.md#execute-a-local-history-query), [direct text and replay](../guide.md#prepare-and-apply-direct-text) or [image resizing](../guide.md#resize-an-image). For an example of a native command absent from the generated Python surface, see [account mute and unmute](../guide.md#mute-or-unmute-a-user). For the next implementation task see the [independent plan](../../PLAN.md#remaining-work-independent-of-stage-4). Live relay work remains on hold.

## Find an operation

| Question | Start here |
| --- | --- |
| What can an application call, with which defaults and result types? | [Callable signatures](signatures.md) and [ChatApi behavior](helpers.md) |
| What goes into a command and which responses can it return? | [75 generated commands](commands.md), [format notation and nine type serializers](syntax.md) |
| How does a result differ from a later event or error? | [Response and event fields](messages.md), [event meanings](events.md), [exceptions and envelopes](native.md#errors) |
| What does a nested value contain? | [715 record definitions](records.md) and [195 unions and literal aliases](variants.md) |
| How do profiles, bots, handlers, filters and waits work? | [Client and Bot](client.md), including [eleven utilities](client.md#utilities) |
| Where do stores, migration, files and images enter? | [Native boundary](native.md) |
| What can raw text reach beyond the Python declarations? | [Parser guide](raw.md) and [native command, response and event index](core-index.md) |

For example, trace history from [the helper](helpers.md#chats-and-custom-data) to [APIGetChat](commands.md#apigetchat), [pagination](variants.md#chatpagination), [the local format](syntax.md#worked-history-trace), [the core read](raw.md#history-and-tags), [apiChat](messages.md#response-apichat) and [AChat](records.md#achat). The helper discards navigation. A support read can affect stored attention. These differences matter when choosing which behavior to compare.

## Public exports

The package [root](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/__init__.py) exports 34 names. The groups below account for every entry in its explicit export list. The generated modules live under the separate [types namespace](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/__init__.py).

| Owner | Root exports |
| --- | --- |
| Client identity and execution | `Client`, `Bot`, `Profile`, `BotProfile`, `BotCommand` |
| Messages | `Message`, `TextMessage`, `LinkMessage`, `ImageMessage`, `VideoMessage`, `VoiceMessage`, `FileMessage`, `ReportMessage`, `ChatMessage`, `UnknownMessage` |
| Registration | `MessageHandler`, `CommandHandler`, `EventHandler`, `Middleware`, `ParsedCommand` |
| Controller and storage | `ChatApi`, `Db`, `SqliteDb`, `PostgresDb`, `ConnReqType`, `MigrationConfirmation`, `CryptoArgs` |
| Exceptions | `ChatError`, `ChatAPIError`, `ChatCommandError`, `ContactAlreadyExistsError`, `ChatInitError` |
| Metadata and utilities | `__version__`, `util` |

`client` exports the identity, message and handler names except `Bot` and `BotCommand`. `bot` re-exports them and adds those two. `types` exposes `T` (records and aliases), `CC` (commands), `CR` (responses) and `CEvt` (events). Module-level interfaces such as `core.ImageSize` and `filters.compile_message_filter` are documented even though absent from the root list.

## Coverage and limits

| Source boundary | Indexed surface | Interpretation |
| --- | --- | --- |
| Handwritten SDK | 189 signature rows across eight modules | Includes constructors, accessors, private functions, overloads and implementations. Nested worker and decorator closures are described with their owner. Count unique public operations separately. |
| ChatApi | 56 asynchronous `api_*` helpers and six other public async methods | 50 distinct generated operations have a convenience method or hand-built equivalent. Five helpers compose other helpers and one uses an additional raw operation. [25 generated operations](helpers.md#commands-without-a-convenience-method) have no `api_*` counterpart. |
| CC | 75 input records, 164 fields, 75 serializers and 75 response aliases | The declared response alternatives collectively reference all 73 CR classes. Two declared flags never appear in their serializers. |
| CR and CEvt | 73 response records with 264 fields, 54 event records with 234 fields | Counts include each required `type` discriminator. Each namespace adds a union and tag list. The event decorator has 54 tag-specific overloads and a generic one. |
| T | 715 records with 1,737 fields, 69 record aliases/unions and 126 literal aliases | Includes 714 class declarations and the functional [SegmentRange](records.md#segmentrange) record. Of the literals, 69 are discriminator lists. |
| Pinned native core | 357 command, 158 response and 110 event constructors across conditional branches | Name matches cover 75 CC, 72 CR and 53 CEvt records. Native types can carry different fields. Native counts include internal and platform-specific cases, including a filtered terminal event. |

**Three boundaries matter for parity.** [Member-contact acceptance](raw.md#member-contact-acceptance) bypasses CC and CR. [Errors](native.md#request-and-event-envelopes) may travel outside generated tags. [Connection and reply waits](client.md#connection-and-reply-waits) use weak correlation. Retain evidence of the Python behavior without weakening Vena's profile and target isolation.

## Implementation boundaries

Use the right-hand column before relying on a reference operation. The [audit](../compatibility.md#implementation-audit) separates the working tree, an independent build and loopback probes. No result establishes communication with an official peer.

| Pinned surface | Current Blood path | What remains outside the path |
| --- | --- | --- |
| [History](commands.md#apigetchat) | [Request and decoder](../../src/engine/history.blood), [typed local query](../../src/engine/local_history.blood) and [canonical raw parser](../../src/commands/raw_commands.blood) each cover the five-by-five matrix. [Scoped shortcuts](../independent.md#scoped-history-shortcuts) share the last-page query. | The command formatter accepts combinations the store rejects. The decoder preserves more context than `api_get_chat`. The [complete reader](../independent.md#complete-history-pages) checks required fields across all five scopes. Independent controller comparison is open. |
| [Lifecycle and storage](native.md) | [SDK user operations](../independent.md#sdk-users), [saved profile and address settings](../independent.md#profiles-and-addresses), [receiver ownership](../../src/engine/local_engine.blood), [protected reopen and migration](../../src/engine/local_store.blood) and [disposable recovery cases](../../src/engine/local_store_tests.blood) | Full profile objects, automatic startup of workers and the official database backends |
| [Connections and messages](helpers.md) | [Connection plans](../independent.md#connection-plans), [prepared starts](../independent.md#prepared-connections), [contact reads and decisions](../independent.md#contact-observations-and-decisions), [direct text](../independent.md#direct-text-batches), [ordinary group sends](../independent.md#ordinary-group-sends), [explicit mentions](../independent.md#composing-group-mentions), [incoming group messages](../independent.md#receiving-ordinary-group-messages), [forwarded mentions](../independent.md#forwarding-group-mentions), [group sources](../independent.md#forwarding-from-ordinary-groups), [public group and channel sources](../independent.md#forwarding-from-public-groups-and-channels), [public sends and forwards](../independent.md#posting-to-public-groups-and-channels), [member delivery observations](../independent.md#ordinary-group-item-details), [mixed sends](../independent.md#mixed-message-batches), [direct links](../independent.md#outgoing-direct-links), [ordinary group link previews](../independent.md#outgoing-group-link-previews), [quotes](../independent.md#quoted-direct-replies), [edits](../independent.md#direct-text-edits), [direct link edits](../independent.md#direct-link-edits), [sent](../independent.md#sent-group-link-edits) and [received group link edits](../independent.md#received-group-link-edits), [group link recovery](../independent.md#recovering-group-link-edits), [direct captions](../independent.md#direct-attachment-captions), [version history](../independent.md#retained-edit-history), [local notes](../independent.md#local-notes), [caption and text edits](../independent.md#note-edits-and-versions), [folder removal](../independent.md#note-removal), [forwarding notes](../independent.md#forwarding-notes), [native text forwards](../independent.md#direct-text-forwarding), [direct link forwards](../independent.md#forwarding-direct-links), [copies into ordinary groups](../independent.md#forwarding-direct-links-into-ordinary-groups), [incoming changes](../../src/messages/edits/received_change.blood), [text and attachment deletion](../../src/messages/direct/direct_delete.blood), [reaction commands](../../src/messages/direct/direct_reaction.blood), [incoming reactions](../../src/messages/direct/received_reaction.blood), [timers](../../src/messages/direct/direct_timer.blood), [direct expiry](../independent.md#running-direct-expiry), [incoming text](../../src/messages/direct/incoming_text.blood), [contact timing](../../src/messages/direct/direct_preferences.blood), [partial results](../../src/messages/direct/direct_partial.blood), [live direct text](../independent.md#live-direct-text), [links](../independent.md#live-direct-links) and [captions](../independent.md#live-direct-attachment-captions) | Live group edits and media replacement, automatic event correlation, live submission and peer receipt |
| [Client and bot](client.md) | [All 54 event names](events.md#which-events-vena-can-consume), [synchronous dispatch](../../src/client/client_dispatch.blood), [bounded subscriptions](../../src/client/client_subscriptions.blood), [waits](../../src/client/client_waits.blood), [service matching](../../src/client/client_services.blood), [recovery](../independent.md#recovering-service-replies), [system events](../independent.md#system-events-and-error-details), [local polling](../independent.md#polling-a-supplied-source), [resumable bot setup](../../src/profiles/profile_commands.blood) and [utility projections](../../src/client/client_utilities.blood) | Full nested records, a live event source, publication and live services |
| [Group and support scope](syntax.md#role-and-scope-limits) | [Group lists and custom data](../independent.md#chat-metadata-and-custom-data), [ordinary group creation and profile updates](../independent.md#group-creation-and-profile-updates), [channel profile and access changes](../independent.md#channel-profile-updates), [ordinary and channel owner links](../independent.md#group-links), [saved rosters](../independent.md#reviewed-group-members), [member results](../../src/groups/member_results.blood), [invitations, joining and leaving](../independent.md#group-invitations-and-membership), [member contacts and recovery](../independent.md#member-contacts), [private support permissions and text](../independent.md#private-support), [support lists, reads and deletion](../independent.md#private-support-results), [public creation](../independent.md#public-group-creation), [relay additions and operator allowance](../independent.md#channel-relay-management), [channel views, relay summaries and domain reports](../independent.md#channel-metadata), scoped history and attention | Simultaneous invitations, relay-owned links, business profiles, remote link revocation and independently observed privacy |
| [File signals](events.md#files) | [Reviewed attachment batches](../independent.md#outgoing-attachments), [timed sends and partial outcomes](../independent.md#partial-attachment-results), [attachment forwarding between direct chats, folders and groups](../independent.md#direct-attachment-forwarding), [public destinations](../independent.md#posting-to-public-groups-and-channels), [public post capture](../../src/channels/public_capture.blood), [incoming direct batches](../independent.md#receiving-direct-batches), [forwarded originals](../independent.md#forwarded-media-originals), [consent, progress and durable outcomes](../independent.md#incoming-files) | Byte transfer, file protection and peer confirmation |
| [Image helpers](native.md#files-and-images) | [Convert PNG or JPEG bytes](../guide.md#resize-an-image) and generate profile and message previews. [Tests](../../src/files/image_resize_tests.blood) check limits, orientation, alpha and Display P3. All [120 Linux core comparisons](../blood-adoption.md#comparison-with-the-official-core) matched. | Additional input variants, decoder limits and other core builds |
| [Raw parser](raw.md) | [Limited local execution](../independent.md#local-raw-operations) and [offline configuration and server review](../independent.md#network-changes-and-server-lists) | Most native branches, host changes, live pairing and backend administration |

The [relay work](../relay.md) follows SimpleXMQ separately. The Python SDK tables cannot establish relay authentication or transport compatibility.

## Source identity

Checked on **2026-12-28** on Windows x64. The upstream [release registry](https://github.com/simplex-chat/simplex-chat-libs/blob/c239f3323a1fa4e705c11f2f7c4efb383e154d7a/releases.toml#L1-L24) identifies different revisions for the package and core.

| Component | Pinned identity |
| --- | --- |
| Python package | [b7b05a261860395c234528ecb09d31b99d38ec8d](https://github.com/simplex-chat/simplex-chat/tree/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python) for 7.1.3, Python 3.11 or later, metadata license `AGPL-3.0-only` |
| Native libraries | [9764699e0fca7c6d226331f3043aadf80ba3a945](https://github.com/simplex-chat/simplex-chat/tree/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat) for core-7.1.3.0, selected by the [package pin and platform hashes](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_version.py#L7-L16) |
| PyPI wheel | `simplex_chat-7.1.3-py3-none-any.whl`, SHA-256 `7b98f8ecc1e24fbf1b2d171297ed23031ac46d3b90f435b6e9f2de23fc8e38ed` |
| PyPI source archive | `simplex_chat-7.1.3.tar.gz`, SHA-256 `6b62ed16510260762dba771700a3dee847cf3234aced2a849ce2bb22b803aa30` |

Archive digests are the [PyPI release metadata](https://pypi.org/pypi/simplex-chat/7.1.3/json) values. The archives were not downloaded or rehashed. The similarly named [app tag](https://github.com/simplex-chat/simplex-chat/blob/v7.1.3/packages/simplex-chat-python/src/simplex_chat/_version.py#L7-L8) selects Python 7.1.0b6.post2 and a different core. Use the package commit for every Python line reference here.

### Module audit

Git blob IDs computed without filters from the installed package matched the published source for every Python file. Paths are relative to `simplex_chat`. The table records the full identities so a later comparison can detect changes even if a package label is reused.

| Module | Git blob | Mapped responsibility |
| --- | --- | --- |
| [`__init__.py`](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/__init__.py) | `a60e60c82049a5b9b29f5756dde68cc84b04c836` | [Exports](#public-exports) |
| [`__main__.py`](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/__main__.py) | `d14fa377b04da4dd19e202a48c953b0708c2ba3a` | [Installer](native.md#native-loader-and-installation) |
| [_native.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_native.py) | `73a3eb60bca54c60b4b48daf9e74441b46a4149e` | [Platform and backend selection](native.md#native-loader-and-installation) |
| [_version.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_version.py) | `1ca921507141f07d6a2bb217444bd56cc7fd2ffb` | [Version and archive pins](#source-identity) |
| [api.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/api.py) | `62dec42292bf6b96d707c6d039c980dde431a6c8` | [Controller and 56 helpers](helpers.md) |
| [bot.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/bot.py) | `2bc17f7f5dfd8393ef67d376f1b0f2df05d9b20f` | [Bot settings and profile](client.md#profile-and-address-synchronization) |
| [client.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/client.py) | `476dd70ac3dd0e1958c9ed227bd19bf30bc29910` | [Lifecycle and dispatch](client.md) |
| [core.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py) | `a2ac7242e0a89ddb9f0751de759aa19ec7e07cfa` | [Errors, migration, files and images](native.md) |
| [filters.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/filters.py) | `a119ede25aeb25d9292784369c0e1e804d46dd82` | [Filter semantics](client.md#filters) |
| [util.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/util.py) | `92f2fa52cfe3b3bad8d5fa2de49aac4234c1eee1` | [Utility behavior](client.md#utilities) |
| [`types/__init__.py`](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/__init__.py) | `4d21965dd460da2f9f67a53a41790d3bfff90bef` | [Namespace exports](#public-exports) |
| [types/_commands.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py) | `6c50c1bae656a1601f68390138765ca3f304c644` | [Inputs, local text and response alternatives](commands.md) |
| [types/_events.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py) | `13f6d5cb6e89a7ada54af6bf823f8f6fdc39eec5` | [Events and handler overloads](messages.md#events) |
| [types/_responses.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py) | `f76c6c53427f4f57a6087afac8872c09d5cca484` | [Response payloads](messages.md#responses) |
| [types/_types.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py) | `255be167537a122ae60a72d04ee92c8c4fbcb4de` | [Records](records.md), [alternatives](variants.md) and [type serializers](syntax.md#the-nine-type-formatters) |

## Verification boundary

This is a static snapshot. A temporary Blood reader extracted names, field annotations, signatures, alternatives and source locations. Command notation and behavior summaries were reviewed against the pinned declarations and bodies. The native cross-reference links constructors and parser branches at the recorded revision. The SDK was never imported or executed for this audit. No account, bot profile, database, library installation or live peer was used.

**Source audit on 2026-12-28.** Blood 0.0.25 checked the four inventory lists against installed declarations and the resulting pages, enumerated the 34 root exports and checked signature locations, record headings and aliases. The 625 native rows account for 357 commands, 158 responses and 110 events. The generated singular error tags have no matching native constructor. Keep this source audit separate from the [current implementation tests](../compatibility.md#implementation-audit).

For a later version, retain this directory. Pin both release revisions, compare the installed source blobs, capture a separate inventory and check names, fields, defaults, helper behavior, parser branches and cross-links again. Record runtime comparisons in the [evidence ledger](../compatibility.md#how-to-record-a-result).
