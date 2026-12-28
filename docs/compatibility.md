# Compatibility and evidence

[Plan](../PLAN.md) · [Reference inventory](python-sdk-7.1.3.json) · [Public API](../README.md)

## Verified behavior

At `23f180e`, the [Blood implementation](../chat_ref.blood) and [three native tests](../chat_ref_tests.blood) covered six distinct examples. The pinned SDK's `simplex_chat.types.T.ChatRef_cmd_string` returned the same strings in a separate offline comparison. No user profile, engine or network was needed.

| Fictional local target | Observed command argument |
| --- | --- |
| Direct contact 42 | `@42` |
| Group 42 | `#42` |
| Local folder 42 | `*42` |
| Support in group 42 | `#42(_support)` |
| Support for member 17 in group 42 | `#42(_support:17)` |
| Direct contact at the maximum signed 64-bit ID | `@9223372036854775807` |

This establishes formatting only. No complete command, response decoder, peer exchange, durable store, restart or performance comparison has been demonstrated.

## Reference contract

The versioned inventory comes from the installed [official Python SDK](https://github.com/simplex-chat/simplex-chat/tree/stable/packages/simplex-chat-python), distribution `simplex-chat==7.1.3`. Its `_version.py` selects `core-7.1.3.0`. The upstream links on this page are navigation aids and can move. Use the pinned package and record the artifact digest, source revision and target platform when reproducing a result.

| Inventory key | Count | How to identify the surface in the pinned package |
| --- | ---: | --- |
| `commands` | 75 | Generated command classes in `types/_commands.py` |
| `response_tags` | 73 | `ChatResponse_Tag` in `types/_responses.py` |
| `event_tags` | 54 | `ChatEvent_Tag` in `types/_events.py` |
| `chat_api_async_helpers` | 56 | Async `ChatApi.api_*` methods in `api.py` |

Count each list separately. For example, `newChatItems` can be a response or an event. A successful send response cannot establish which callbacks ran or what a peer received. Track the payload and context of each occurrence.

## Capability map

Each pinned command appears once below. The stage numbers refer to the [build order](../PLAN.md#build-order). A row groups planned work and may span several demonstrations. All complete commands remain open.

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
- **Raw commands.** The reference accepts command strings through `send_chat_cmd`. Inventory the accepted grammar of the pinned core independently of generated classes. Start with unlisted operations such as `/_get tags` and `/_temp_folder`. Confirm syntax and effects in an isolated reference run before claiming support. Share the typed executor and authorization checks.
- **Client and bot behavior.** Cover initialization, start, stop, close, cancellation, event iteration, message filters, handler ordering, middleware, replies, timeouts and exceptions. Check the return values and side effects of each of the 56 helpers. Add lifecycle methods without the `api_` prefix separately.
- **Files and storage.** Include image resizing, file read and write, encrypted storage, send and receive cancellation, recovery and migration decisions. Track SQLite and PostgreSQL separately. The upstream [package guide](https://github.com/simplex-chat/simplex-chat/tree/stable/packages/simplex-chat-python) lists the PostgreSQL reference build for Linux x86-64. Verify actual releases before extending platform claims.
- **Known declaration questions.** The 7.1.3 serializer for `Connect` omits its declared `incognito` field. The `APIRejectContact` serializer omits `notify`. Record intended behavior, emitted text and observed peer effect separately. Do not assume either option took effect or advertise privacy based on a field name.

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

The pinned Blood toolchain labels its cryptography and TLS implementations unaudited. Production use remains blocked pending adequate review of compatible Blood providers and the integrated engine. A durable, protected Blood-only store and transport have yet to be demonstrated. See [feasibility checks](../PLAN.md#feasibility-checks) before choosing dependencies.

## Protocol references

Use the [upstream architecture](https://github.com/simplex-chat/simplex-chat/blob/master/docs/contributing/PROJECT.md) to locate command handling, storage and the controller. Cross-check behavior against the relevant specification and the pinned source. Record the exact revision used for each scenario.

| Layer | Source |
| --- | --- |
| Client and message relay | [SimpleX Messaging Protocol](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/simplex-messaging.md) |
| Persistent two-way communication | [Agent protocol](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/agent-protocol.md) |
| Conversations and application messages | [Chat protocol](https://github.com/simplex-chat/simplex-chat/blob/master/docs/protocol/simplex-chat.md) |
| File transfers | [XFTP](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/xftp.md) |
