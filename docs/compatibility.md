# Compatibility and evidence

[Plan](../PLAN.md) · [Reference inventory](python-sdk-7.1.3.json) · [Public API](../README.md)

## Verified behavior

See [independent stage results](independent.md) for the client paths that can run while live relay work is on hold. The Stage 4 results, where available, cover synthetic inputs only.

At `23f180e`, the [Blood implementation](../chat_ref.blood) and [three native tests](../chat_ref_tests.blood) covered six distinct examples. The pinned SDK's `simplex_chat.types.T.ChatRef_cmd_string` returned the same strings in a separate offline comparison. No user profile, engine or network was needed.

| Fictional local target | Observed command argument |
| --- | --- |
| Direct contact 42 | `@42` |
| Group 42 | `#42` |
| Local folder 42 | `*42` |
| Support in group 42 | `#42(_support)` |
| Support for member 17 in group 42 | `#42(_support:17)` |
| Direct contact at the maximum signed 64-bit ID | `@9223372036854775807` |

This comparison establishes target formatting only.

### Offline history

**Stage 1 · 2026-12-28 · Windows x64 · Blood 0.0.25 (`02fef4fd`).** The [history implementation](../history.blood) and [13 history tests](../history_tests.blood) ran locally with the three existing target tests. All 16 passed on the native engine in development and release modes. The two [README examples](../README.md#request-and-decode-history) also passed in a separate native run.

**Audit correction.** A received item could carry a sent status or content tag. The pinned [item](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Messages.hs#L258-L262), [status](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Messages.hs#L958-L967) and [content](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Messages/CIContent.hs#L142-L175) share a direction. The decoder now rejects conflicting or unknown status and content tags across the entire page. Eight regression cases place the invalid item after a valid one.

| Reference and case | Observed in Blood |
| --- | --- |
| [`APIGetChat`](sdk-7.1.3/commands.md#apigetchat) and the [five page forms](sdk-7.1.3/variants.md#chatpagination) | All 25 combinations matched independently specified local text. Each pair decoded both an empty page without navigation and a populated page with navigation. |
| [Filter and search placement](sdk-7.1.3/syntax.md#worked-history-trace) | All eight content tags appeared before paging. Search followed paging. Omitted and empty search differed. Leading spaces, Unicode and command-like text survived. |
| [`apiChat`](sdk-7.1.3/messages.md#response-apichat), [items](sdk-7.1.3/records.md#chatitem), [statistics](sdk-7.1.3/records.md#chatstats) and [navigation](sdk-7.1.3/records.md#navigationinfo) | Preserved item order, all seven direction variants, zero navigation counters and integer IDs through `9223372036854775807`. Rejected integer overflow, invalid types, partial navigation and a malformed second item. |
| [Chat identity](sdk-7.1.3/records.md#chatinfo_group) and [support member](sdk-7.1.3/records.md#groupchatscopeinfo_membersupport) | Rejected all 20 off-diagonal target pairs sharing ID 42. Also refused another member or group, ambiguous scope, another user, an inactive user, a foreign note folder, a remote host and a stale session. |
| [Envelopes and errors](sdk-7.1.3/native.md#request-and-event-envelopes) | Outer errors failed with `ApiError`. A synthetic `chatCmdError` returned `CommandError`. `chatError` and `apiChats` were unexpected results. Neither singular error tag was observed from a running core. |

**Input policy.** IDs use signed 64-bit storage and must be nonnegative for this decimal command. Counts range from zero through 1,000. Search is limited to 4,096 UTF-8 bytes. Embedded NUL and trailing whitespace fail explicitly. These are Vena limits for offline comparisons. The pinned [parser](sdk-7.1.3/raw.md#input-boundaries) can lose part of those inputs.

**Decoding policy.** Accept one local JSON envelope of at most 1 MiB, 32 levels of nesting and 2,048 items. The item ceiling is independent of requested count. Reject duplicate keys, lone surrogate escapes, conflicting result and error fields, and unexpected fields on the chat identity or support wrapper. Python gives a dictionary result precedence when both fields occur. Vena rejects that ambiguity.

Require an active `user.userId` matching the supplied session, an exact target, a list of items, all five statistics and both navigation counters when present. Items project the direction, ID, timestamp, display text and status. The user, chat info and item objects remain available as decoded JSON, including nested content. Only the fields used by the history path receive schema checks. Timestamps and every nested SDK variant have yet to be independently validated. Error families omit raw details.

**Limits of the evidence.** These are declaration-derived commands and synthetic responses. The decoder depends on the caller for the current session generation and request association. No SDK or core was launched for Stage 1. See the separate local execution results below.

### Local execution

**Stage 3 · 2026-12-28 · Blood 0.0.25.** All 29 root tests passed on Windows x64 in native development and release modes, and in native development mode on Debian x64 under WSL. Windows check and lint passed. The [local engine record](local-engine.md) links the pinned query branches and describes deliberate scope restrictions.

- The [query tests](../local_history_tests.blood) executed all 25 combinations on synthetic profiles. They checked ordering, navigation, filtering, marker changes, deletion and [member attention](sdk-7.1.3/raw.md#history-and-tags). The [controller tests](../local_engine_tests.blood) checked reused IDs, stale requests, partial previews, separate errors, startup defaults and a single receiver.
- The [store tests](../local_store_tests.blood) reopened protected disposable files and verified migration, item order, attention, read state, pending work, exclusive ownership, shutdown retry and callback rollback. They refused wrong keys, wrong store IDs, altered ciphertext and truncated files. All 176 simulated crash outcomes recovered complete batches. Successful batches always survived the simulated crash.
- The audit separated final descriptor failures from clean shutdown, preserved lease cleanup during an uncertain commit, required reconciliation after ambiguous publication and blocked local deletion while work is pending.

Only trusted local provisioning and synthetic rows were exercised. Full native responses, role authorization, physical power loss, peer delivery, background workers, SQLite, PostgreSQL and performance remain open. The experimental store uses unaudited cryptography.

## Reference contract

The [SDK source map](sdk-7.1.3/README.md) covers `simplex-chat==7.1.3` and `core-7.1.3.0`. On 2026-12-28 all 15 installed Python files matched the [published source revision](sdk-7.1.3/README.md#module-audit) by Git blob ID. [Package and core identities](sdk-7.1.3/README.md#source-identity) include the registry revisions and published archive digests. The source audit was static.

| Inventory key | Count | How to identify the surface in the pinned package |
| --- | ---: | --- |
| `commands` | 75 | Generated command classes in `types/_commands.py` |
| `response_tags` | 73 | `ChatResponse_Tag` in `types/_responses.py` |
| `event_tags` | 54 | `ChatEvent_Tag` in `types/_events.py` |
| `chat_api_async_helpers` | 56 | Async `ChatApi.api_*` methods in `api.py` |

Count each list separately. For example, `newChatItems` can be a response or an event. A successful send response cannot establish which callbacks ran or what a peer received. Track the payload and context of each occurrence.

## Capability map

Each generated command appears once below. See the [command catalogue](sdk-7.1.3/commands.md) for field definitions, local text and response alternatives, and the [helper map](sdk-7.1.3/helpers.md) for actual calls. Stage numbers refer to the [build order](../PLAN.md#build-order). See [local history and lifecycle](#local-execution) and [independent stage results](independent.md) for actual coverage. No full command has been verified against a running peer.

| Family | Stages | Reference commands | Key comparison |
| --- | --- | --- | --- |
| Sessions and profiles | 3, 6 | `ShowActiveUser` `CreateActiveUser` `ListUsers` `APISetActiveUser` `APIDeleteUser` `APIUpdateProfile` `StartChat` `APIStopChat` | Check reopens, active user changes, protected profiles, failed unlocks and profile isolation. |
| History and read state | 1, 3, 5 | `APIGetChats` `APIGetChat` `APIChatItemsRead` `APIGetChatItemInfo` `APIDeleteChat` | Check all pagination variants, search, scope, unread counts, deletion and restart. |
| Network settings | 4, 9 | `APIGetNetworkConfig` `APISetNetworkConfig` `APIGetUserServers` | Check effective servers, failed changes, reconnect and persistence. |
| Contacts and invitations | 5, 6 | `APIAddContact` `APIConnectPlan` `APIConnect` `Connect` `APIPrepareContact` `APIPrepareGroup` `APIConnectPreparedContact` `APIConnectPreparedGroup` `APIConnectContactViaAddress` `APIAcceptContact` `APIRejectContact` `APIListContacts` `APIContactInfo` | Exercise direct and prepared links, repeated links, existing contacts and refusal. |
| Messages | 5, 6 | `APISendMessages` `APIUpdateChatItem` `APIDeleteChatItem` `APIChatItemReaction` `APIShareMyAddress` `APIShareChatMsgContent` | Compare actual item content, edits, reactions, replies, batch order and timers on both peers. |
| Addresses | 6 | `APICreateMyAddress` `APIDeleteMyAddress` `APIShowMyAddress` `APISetProfileAddress` `APISetUserDomain` `APISetAddressSettings` | Check creation, policy changes, domain results, exposure and deletion. |
| Preferences and metadata | 6, 7 | `APISetGroupCustomData` `APISetContactCustomData` `APISetUserAutoAcceptMemberContacts` `APISetUserAutoAcceptGroupInvitations` `APISetContactPrefs` | Check defaults, overrides, custom data merge and preservation of unrelated fields. |
| Services | 6 | `APISendServiceResponse` | Distinguish local acceptance, the outbound event and an actual reply at the requester. |
| Groups and roles | 7 | `APIDeleteMemberChatItem` `APIAddMember` `APIAddMemberViaGroup` `APIJoinGroup` `APIAcceptMember` `APIMembersRole` `APIBlockMembersForAll` `APIRemoveMembers` `APILeaveGroup` `APIListMembers` `APICreateMemberContact` `APISendMemberContactInvitation` `APINewGroup` `APIUpdateGroupProfile` `APIListGroups` | Exercise approval races, role loss, removal, membership and contact privacy. |
| Group invitations | 7 | `APICreateGroupLink` `APIGroupLinkMemberRole` `APIDeleteGroupLink` `APIGetGroupLink` | Verify link role, joining and invalidation from a separate account. |
| Public groups and relays | 7 | `APINewPublicGroup` `APIGetGroupRelays` `APIAddGroupRelays` `APIAllowRelayGroup` `APIVerifyGroupDomain` | Include partial relay failures and verified, unverified and rejected domain claims. |
| File transfers | 8 | `ReceiveFile` `CancelFile` | Compare file completion and exact bytes. Test cancellation before and after acceptance. |
| Remote control | 9 | `ConnectRemoteCtrl` `VerifyRemoteCtrlSession` | Verify each side of pairing, refused verification, revocation, timeout and clean shutdown. |

## Beyond the command list

- **Input and output shapes.** Follow nested variants, optional values, defaults and error families. Preserve signed 64-bit IDs. Compare typed data semantically, including the difference between omitted and empty values. Compare exact bytes where the protocol requires them.
- **Raw commands.** The [grammar guide](sdk-7.1.3/raw.md) and [native index](sdk-7.1.3/core-index.md) cover the pinned parser, including `/_get tags`, `/_temp_folder` and the [member-contact helper](sdk-7.1.3/raw.md#member-contact-acceptance) missing from the generated command list. Confirm effects in isolated reference runs before claiming support. Share the typed executor and authorization checks.
- **Client and bot behavior.** Exercise the [client flow](sdk-7.1.3/client.md), [helper return paths](sdk-7.1.3/helpers.md) and [controller lifecycle](sdk-7.1.3/helpers.md#controller-lifecycle) separately. Check cancellation, callback order, timeouts, exceptions and side effects against isolated reference observations.
- **Files and storage.** Include image resizing, file read and write, encrypted storage, send and receive cancellation, recovery and migration decisions. Track SQLite and PostgreSQL separately. The [pinned loader](sdk-7.1.3/native.md#native-loader-and-installation) selects the PostgreSQL reference build only for Linux x86-64 under normal resolution. Verify actual releases before extending platform claims.
- **Known differences.** See [serializer omissions and defaults](sdk-7.1.3/syntax.md#differences-to-retain), [generated and native error differences](sdk-7.1.3/native.md#request-and-event-envelopes) and [waiter correlation](sdk-7.1.3/client.md#connection-and-reply-waits). Record declared behavior, emitted text and observed effects separately. Do not advertise privacy based on a field name.

## How to record a result

Give each scenario a durable name and revision. Keep the summary here or link to a focused record when the evidence grows. Use only synthetic values and participant aliases. Do not commit raw captures.

| Field | Record |
| --- | --- |
| Reference | Package and core versions, client and relay builds, platform, backend and negotiated protocol versions as applicable |
| Candidate | Vena Core commit, Blood version, build mode and test name |
| Conditions | Initial state, roles, synthetic input, direction, injected failure and repeat count |
| Expected | Declaration, observed official behavior and any disagreement between them |
| Observed | Local return or error, related events, independent peer effect and state after restart, each recorded separately |
| Limits | What was untested, inconclusive, unsupported or different, and the next observation needed |

Map generated IDs to consistent participant aliases and compare causal order. Ignore only documented sources of variance such as absolute clock readings. Preserve differences in scope, ordering guarantees, elapsed timeouts, duplication and permissions. A failure in the official control needs investigation before attributing it to Vena Core.

## Open dependencies

The [Stage 2 report](feasibility.md) records Windows and Linux loopback, cancellation, authenticated file replacement and simulated crash checks. These isolated probes do not establish integrated recovery or peer interoperability. The [provider map](feasibility.md#provider-decisions) identifies open requirements for relay authentication, message and file protection and both database backends. The pinned Blood toolchain labels cryptography and TLS unaudited. Production use remains blocked pending adequate review of compatible providers and the integrated engine.

## Protocol references

Use the [upstream architecture](https://github.com/simplex-chat/simplex-chat/blob/master/docs/contributing/PROJECT.md) to locate command handling, storage and the controller. Cross-check behavior against the relevant specification and the pinned source. Record the exact revision used for each scenario.

| Layer | Source |
| --- | --- |
| Client and message relay | [SimpleX Messaging Protocol](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/simplex-messaging.md) |
| Persistent two-way communication | [Agent protocol](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/agent-protocol.md) |
| Conversations and application messages | [Chat protocol](https://github.com/simplex-chat/simplex-chat/blob/master/docs/protocol/simplex-chat.md) |
| File transfers | [XFTP](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/xftp.md) |
