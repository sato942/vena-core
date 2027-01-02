# Python response and event payloads

[SDK map](README.md) · [Commands](commands.md) · [Event handling](client.md) · [Types](records.md)

The [73 response](#responses) and [54 event](#events) headings give the exact `type` strings from `CR.ChatResponse` and `CEvt.ChatEvent` in declaration order. Each row preserves the source, record class and other fields. A question mark marks an optional key. A tag can occur in both unions.

**Choose the consumer by origin.** Vena requires the caller to distinguish a synchronous result from an event. Outer error handling is separate from the generated tags. The following paths read selected fields from supplied envelopes.

The native [`CRBroadcastSent`](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L868) is outside the generated response union. [FeedReview.decode](../../src/commands/raw_feed.blood) checks a supplied `broadcastSent` against the approved text and recipient count. It cannot associate an outcome with any one contact.

| Supplied result | Blood consumer and output |
| --- | --- |
| `activeUser` and `usersList` | [User reads](../../src/users/user_reads.blood) check the active profile, optional fields and complete roster. [Creation](../../src/users/user_creation.blood) and [selection](../../src/users/user_activation.blood) each validate a different expected user. A bare `cmdOk` for [removal](../../src/users/user_removal.blood) needs a second list. |
| `userProfileUpdated` and `userProfileNoChange` | [Profile results](../../src/profiles/profile_results.blood) verify the returned user and distinguish partial contact success from unchanged results. [Bot command reviews](../independent.md#bot-command-shortcuts) compare the returned profile with the approved menu and bot type. [Account changes](../independent.md#user-feature-shortcuts) preserve unrelated settings. [Inherited settings](../independent.md#refreshing-inherited-permissions) require a separate `contactInfo` read for each stale contact. |
| Native `userProfile` and `userProfileImage` | [Display reads](../independent.md#profile-and-image-reads) compare both the nested local profile and the separate public profile. Neither tag has a generated Python response class. |
| `userContactLink`, `userContactLinkCreated`, `userContactLinkUpdated` and `userContactLinkDeleted` | [Address state](../../src/profiles/address_fields.blood) separates creation from a full observation. The public link is checked on deletion. |
| `groupsList`, `contactInfo`, `contactPrefsUpdated` and `cmdOk` | [Chat metadata](../independent.md#chat-metadata-and-custom-data) requires a registered target to save changes. [Contact preference changes](../independent.md#contact-feature-shortcuts) verify both records and preserve peer choices. A separate [contactUpdated event](../independent.md#contact-preference-refresh) requires the saved prior contact and its original receiver. A generic acknowledgment for custom data or [auto-accept](../../src/profiles/profile_accept.blood) requires a confirmation read. |
| `groupCreated` and `groupUpdated` | [Creation](../../src/groups/group_creation.blood) checks the initial owner and group before registering one public target. [Updates](../../src/groups/group_update.blood) require the previous and resulting group, a boolean signature flag and no acting peer. [Group feature changes](../independent.md#group-feature-shortcuts) also compare the effective settings and original name. [Public edits](../../src/channels/channel_profile.blood) also check the access fields and domain report. |
| `newMemberContact` and `newMemberContactSentInv` | [Member contact results](../../src/groups/member_contacts/member_chat_results.blood) compare the current group's actor, peer, contact and connection. The [publication path](../../src/groups/member_contacts/member_chat_commit.blood) invalidates related rosters on creation. A [named creation](../independent.md#member-contact-shortcuts) retains the approved text in memory until invitation. The sent result does not echo the message. [Acceptance](../../src/groups/member_contacts/member_acceptance.blood) uses a separate native tag. |
| `groupLinkCreated`, `groupLink` and `groupLinkDeleted` | [Link results](../../src/groups/links/group_link_results.blood) check the current profile, group, actor, action and prior link. A lost reply requires a new inspection. Only a [matched missing result](../../src/groups/links/group_link_errors.blood) on inspection confirms absence. |
| `groupMembers` | [Roster reads](../../src/groups/roster_reads.blood) match `group.groupInfo` and `group.members` to a reviewed public group and save the complete selected projection together. |
| `sentGroupInvitation` and `sentGroupInvitationViaGroup` | [Invitation results](../../src/groups/invitations/invitation_results.blood) check the reviewed source and returned member. The report requires a fresh member list. |
| `userAcceptedGroupSent` and `leftMemberUser` | [Group transitions](../../src/groups/invitations/group_transition.blood) compare the group, actor and expected status. A supplied host contact on acceptance must match a reviewed direct inviter. |
| `membersRoleUser`, `membersBlockedForAllUser`, `userDeletedMembers` and `memberAccepted` | [Member results](../../src/groups/member_results.blood) compare identities and requested changes. Check the [follow-up list](../independent.md#member-change-results) before reusing the roster. |
| `apiChat` or `chatCmdError` | [HistoryRequest.decode](../../src/engine/history.blood) returns a scoped page or a classified command error. A top-level `error` fails separately. |
| `newChatItems` | [LocalEngine.decode_send](../../src/client/client_events.blood) checks outgoing content for one registered chat, the saved profile and direct contact, and repeated identifiers. [`apply_text`](../../src/messages/direct/text_batch.blood) requires a matching pending text batch for insertion and distinguishes incomplete results, `chatCmdError` and outer errors. [`apply_attachments`](../../src/files/outgoing_file.blood) matches reviewed media to ordered item and file IDs. [`apply_messages`](../../src/messages/message_results.blood) matches mixed batches to one direct chat, [ordinary group](../independent.md#ordinary-group-sends), private support thread or [note folder](../independent.md#local-notes). [Direct](../independent.md#outgoing-direct-links) and [ordinary group links](../independent.md#outgoing-group-link-previews) match the preview on complete and partial results. [Quoted links](../independent.md#quoted-direct-links) retain the preview on text, file and voice replies. Ordinary and [public group results](../independent.md#posting-to-public-groups-and-channels) require the reviewed actor on every item. Public sends also check the sender flag, shared ID and signature report. [Explicit mentions](../independent.md#composing-group-mentions) require the matching labels, member references and formatted positions. [Forward results](../../src/messages/forwarding/forward_results.blood) check the expected attribution or its absence and ordered content, including any approved file, caption or preview. [Partial attachment and mixed results](../../src/files/attachment_partial.blood) require an explicit error list. The [event path](events.md#which-events-vena-can-consume) can contain multiple authorized chats and directions. [Direct intake](../../src/messages/direct/incoming_messages.blood) requires one registered contact. [Link identity](../../src/messages/links/received_link.blood) includes the supplied preview. [Early direct reactions](../independent.md#reactions-on-arrival) retain peer counts without inventing a time. [Group intake](../independent.md#receiving-ordinary-group-messages) accepts one ordinary group on the current receiver. [Sent group text replies](../independent.md#quoted-text-in-ordinary-groups) require an observed source. [Received ones](../independent.md#receiving-quoted-group-text) preserve the supplied snapshot with optional identifiers. [Received group previews](../independent.md#received-group-link-previews) use the original JSON and the sending member’s permissions. |
| `chatItemUpdated` or `chatItemNotChanged` | [`apply_edit`](../../src/messages/edits/text_edit.blood) requires the corresponding pending direct, [ordinary group](../independent.md#ordinary-group-edits) or [note edit](../independent.md#note-edits-and-versions) and a single scoped `AChatItem`. [Direct links](../independent.md#direct-link-edits) and [sent group links](../independent.md#sent-group-link-edits) compare text and preview together. A group mention change alone keeps the original map. [Direct captions](../independent.md#direct-attachment-captions) match the original media. [Recovery of a missing caption](../independent.md#recovering-direct-captions) requires matching current items and a separate version list. [Received direct changes](../../src/messages/edits/received_change.blood) use a separate review. [Received group edits](../../src/messages/edits/received_group_edit.blood) use the original captured at decode. [Incoming group links](../independent.md#received-group-link-edits) compare the text, full preview and current member references. A [missing group original](../independent.md#group-edits-without-a-local-original) requires a separate history read. For [rich links](../independent.md#recovering-group-link-edits), the two current items must agree on the full preview. The unchanged event is native only. |
| `chatItemsDeleted` | [`apply_delete`](../../src/messages/direct/direct_delete.blood) validates text, [link previews](../independent.md#deleting-direct-links), attachment metadata and any replacement in request order. [Received deletion](../independent.md#received-text-changes) accepts one reviewed incoming item with `byUser` and `timed` false. [Folder removal](../independent.md#note-removal) requires `byUser=true`, `timed=false` and no replacement. [Group moderation](../independent.md#group-moderation-results) checks both records per reported item and lists omissions separately. |
| `chatItemReaction` | [`apply_reaction`](../../src/messages/direct/direct_reaction.blood) checks the local actor, exact item, any file and updated counts. [`apply_received_reaction`](../../src/messages/direct/received_reaction.blood) checks the peer actor and preserves local choices. [Delayed events](../independent.md#checking-delayed-direct-reactions) need a separate current item before changing a peer choice. Vena can [check several events together](../independent.md#checking-several-delayed-reactions) and match [earlier text](../independent.md#reactions-on-earlier-text), [previews, captions and drafts](../independent.md#reactions-on-earlier-previews-captions-and-drafts) to a unique known version. A [forwarded copy](../independent.md#reactions-on-forwarded-copies) needs a separate source review. [Recovery of a missing received item](../independent.md#recovering-messages-from-peer-reactions) pairs the event with current details and peer counts. [Ordered group events](../../src/messages/groups/group_reaction.blood) check the reacting member separately from the original author and change a single peer count. For [group web links](../independent.md#reactions-to-ordinary-group-web-links), the response must match the current preview and any saved quote. For [group attachments](../independent.md#reactions-to-ordinary-group-attachments), the response must retain the caption, media and file status. All paths require the [original link preview](../../src/messages/links/direct_link_reaction_tests.blood) on a direct link. |
| `chatItemInfo` | [`decode_item_info`](../../src/messages/edits/direct_versions.blood) validates supplied direct text versions, [link previews and text-only versions](../independent.md#direct-item-versions), [caption history](../independent.md#direct-attachment-captions) and [note history](../independent.md#note-edits-and-versions) against the reviewed row and [known versions](../../src/messages/edits/direct_history.blood). [Sent group results](../independent.md#ordinary-group-item-details) check the original version or the full edit history and can include supplied member statuses. [Rendered group versions](../independent.md#sent-group-link-edits) leave previously observed previews intact. [Received direct checks](../independent.md#checking-delayed-direct-edits) also require a valid clock and the original receiver. [Direct](../independent.md#direct-edits-without-a-local-original) and [ordinary group recovery](../independent.md#group-edits-without-a-local-original) can retain a single observed edit without assigning it revision zero. A [recovered group preview](../../src/messages/links/missing_group_link_history_tests.blood) can have one rendered version at revision one. A [direct](../independent.md#recovering-direct-captions) or [group invitation](../independent.md#recovering-group-captions) also requires an earlier version and the same file in both observations. [Received group checks](../independent.md#checking-delayed-group-edits) compare the current item and version IDs with a separate event. [A delayed preview](../../src/messages/links/received_group_link_check_tests.blood) requires a unique complete match in the gap. [Forward details](../../src/messages/forwarding/forward_info.blood) require an explicit source read and check any [mention binding](../independent.md#forwarding-group-mentions). [Copied direct links](../independent.md#forwarding-direct-links) require a full synthetic version and an empty server list. [Group copies](../../src/messages/forwarding/group_forward_link_info_tests.blood) check the first contact and optional member observations. [Media results](../../src/messages/forwarding/forward_media_info.blood) validate the forwarded version, both current projections and the supplied server count without returning addresses. A [local copy](../independent.md#forwarding-notes) requires an empty server list. |
| `connectionPlan` and `newPreparedChat` | [Link plans](../../src/connections/connection_plan.blood) and [chat preparation](../../src/connections/link_preparation.blood) check the reviewed link and expected target kind. [Prepared contacts](../independent.md#prepared-contact-profiles) also check the returned direct or business profile and [welcome content](../independent.md#prepared-welcome-messages). The immediate row can omit the prepared record’s shared welcome ID. [Public links](../independent.md#prepared-public-links) bind the profile, advertised count and host or channel direction. [Names](../independent.md#reported-name-plans) and [owner reports](../independent.md#link-owner-reports) remain observations. |
| `invitation`, `sentConfirmation`, `sentInvitation`, `contactAlreadyExists` and `sentInvitationToContact` | [Connection observations](../../src/connections/connection_results.blood) distinguish pending connections, preferred links and existing contacts. [Complete reads](../independent.md#prepared-connections) require the pinned fields for each record. |
| `startedConnectionToContact` and `startedConnectionToGroup` | [Prepared starts](../../src/connections/prepared_connection.blood) check the reviewed target and optional owner, ordered relay results and incognito profile. [Complete starts](../independent.md#prepared-connections) check nested members and diagnostics. |
| `contactsList`, `contactInfo`, `acceptingContactRequest` and `contactRequestRejected` | Use [contact reads](../../src/contacts/contact_reads.blood) for observations. Apply [decisions](../../src/contacts/contact_requests.blood) on the original lease. A [named rejection](../independent.md#contact-requests-by-name) also checks the returned request name. [Recovery](../independent.md#recovering-direct-contact-decisions) checks a scoped list or rejection receipt against a saved reservation. |
| `serviceReplyAccepted` | [`reconcile_service`](../../src/client/client_services.blood) binds the supplied connection ID to the outstanding request and checks an exact replay. [Complete result checks](../../src/client/service_identity_tests.blood) include the user and nested diagnostics. A userless `serviceReplySent` must refer to that connection on the same lease. |
| `rcvFileAccepted`, `rcvFileAcceptedSndCancelled`, `rcvFileCancelled` and `sndFileCancelled` | [Journal observations](../../src/files/file_events.blood) distinguish receive and cancellation results from events. [Transient offers](../../src/files/incoming_file.blood) handle the receive direction only. |
| `networkConfig` | [LocalCommands.record_network](../../src/commands/network_settings.blood) checks selected settings and retains a receiver-local snapshot. |

The [raw parser guide](raw.md) also covers `chatTags` and `memberContactAccepted` outside the generated response list. The remaining entries below document the comparison surface.

The [event decorator](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L410) has one positional tag overload per event, plus a string fallback over `ChatEvent`. Each returns a decorator that preserves an asynchronous handler receiving the matching record and returning no value. See [event meanings](events.md) and [dispatch order](client.md#event-dispatch).

## Responses

### Response acceptingContactRequest

[L7](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L7) · `AcceptingContactRequest` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

Declared by [APIAcceptContact](commands.md#apiacceptcontact)

### Response activeUser

[L12](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L12) · `ActiveUser` · `user: User` → [User](records.md#user)

Declared by [ShowActiveUser](commands.md#showactiveuser), [CreateActiveUser](commands.md#createactiveuser), [APISetActiveUser](commands.md#apisetactiveuser)

### Response apiChat

[L16](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L16) · `ApiChat` · `user: User` → [User](records.md#user) · `chat: AChat` → [AChat](records.md#achat) · `navInfo?: NavigationInfo` → [NavigationInfo](records.md#navigationinfo)

Declared by [APIGetChat](commands.md#apigetchat)

### Response chatItemInfo

[L22](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L22) · `ChatItemInfo` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem) · `chatItemInfo: ChatItemInfo` → [ChatItemInfo](records.md#chatiteminfo)

Declared by [APIGetChatItemInfo](commands.md#apigetchatiteminfo)

### Response chatItemNotChanged

[L28](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L28) · `ChatItemNotChanged` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

Declared by [APIUpdateChatItem](commands.md#apiupdatechatitem)

### Response chatItemReaction

[L33](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L33) · `ChatItemReaction` · `user: User` → [User](records.md#user) · `added: bool` · `reaction: ACIReaction` → [ACIReaction](records.md#acireaction)

Declared by [APIChatItemReaction](commands.md#apichatitemreaction)

### Response chatItemUpdated

[L39](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L39) · `ChatItemUpdated` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

Declared by [APIUpdateChatItem](commands.md#apiupdatechatitem)

### Response chatItemsDeleted

[L44](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L44) · `ChatItemsDeleted` · `user: User` → [User](records.md#user) · `chatItemDeletions: list[ChatItemDeletion]` → [ChatItemDeletion](records.md#chatitemdeletion) · `byUser: bool` · `timed: bool`

Declared by [APIDeleteChatItem](commands.md#apideletechatitem), [APIDeleteMemberChatItem](commands.md#apideletememberchatitem)

### Response chatMsgContent

[L51](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L51) · `ChatMsgContent` · `user: User` → [User](records.md#user) · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent)

Declared by [APIShareMyAddress](commands.md#apisharemyaddress), [APIShareChatMsgContent](commands.md#apisharechatmsgcontent)

### Response chatRunning

[L56](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L56) · `ChatRunning` · No additional fields.

Declared by [StartChat](commands.md#startchat)

### Response chatStarted

[L59](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L59) · `ChatStarted` · No additional fields.

Declared by [StartChat](commands.md#startchat)

### Response chatStopped

[L62](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L62) · `ChatStopped` · No additional fields.

Declared by [APIStopChat](commands.md#apistopchat)

### Response cmdOk

The [native constructor](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L869) and Python record name the optional field `user_`. The [controller helpers](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3812-L3813) distinguish a bare success from one carrying a user. Vena requires `user_` on scoped read acknowledgments, chat settings, [personal member settings](../independent.md#personal-member-settings) and single-user [receipt defaults](../independent.md#receipt-defaults). A supplied `user` is invalid here. Other response types such as `groupMembers` still use `user`. Account mute and unmute use a separate [native privacy result](../independent.md#user-notification-settings).

The global receipt command returns a bare success. The other receipt commands identify the acting account, which may differ from the selected user. Verify both defaults with a new [user list](#response-userslist) and any override reset with the affected chat list.

For [chat settings](../independent.md#chat-notification-settings), `cmdOk.user_` identifies the user. Verify the target and settings separately in a subsequent [contact](#response-contactinfo) or [group list](#response-groupslist) response.

The native [account and chat read commands](../independent.md#account-and-chat-read-state) require a matching active user for a successful review. The result carries no chat, item list or change count.

The separate native [deferred receipt command](../independent.md#deferred-file-receipt) returns this tag without a user, file ID or row count. Vena treats it as an unscoped acknowledgment.

[L65](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L65) · `CmdOk` · `user_?: User` → [User](records.md#user)

Declared by [APISetGroupCustomData](commands.md#apisetgroupcustomdata), [APISetContactCustomData](commands.md#apisetcontactcustomdata), [APISetUserAutoAcceptMemberContacts](commands.md#apisetuserautoacceptmembercontacts), [APISetUserAutoAcceptGroupInvitations](commands.md#apisetuserautoacceptgroupinvitations), [APIDeleteUser](commands.md#apideleteuser), [APISetNetworkConfig](commands.md#apisetnetworkconfig)

### Response chatCmdError

[L69](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L69) · `ChatCmdError` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

Declared by 70 generated commands. See [error envelope handling](native.md#request-and-event-envelopes).

### Response connectionPlan

[L73](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L73) · `ConnectionPlan` · `user: User` → [User](records.md#user) · `connLink: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `planSimplexName?: SimplexNameInfo` → [SimplexNameInfo](records.md#simplexnameinfo) · `otherSimplexName?: SimplexNameInfo` → [SimplexNameInfo](records.md#simplexnameinfo) · `connectionPlan: ConnectionPlan` → [ConnectionPlan](variants.md#connectionplan)

Declared by [APIConnectPlan](commands.md#apiconnectplan), [Connect](commands.md#connect)

### Response contactAlreadyExists

[L81](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L81) · `ContactAlreadyExists` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

Declared by [APIConnect](commands.md#apiconnect), [Connect](commands.md#connect), [APIConnectPreparedContact](commands.md#apiconnectpreparedcontact)

### Response contactConnectionDeleted

[L86](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L86) · `ContactConnectionDeleted` · `user: User` → [User](records.md#user) · `connection: PendingContactConnection` → [PendingContactConnection](records.md#pendingcontactconnection)

Declared by [APIDeleteChat](commands.md#apideletechat)

The native pending connection path checks this response against a [complete prior listing](../independent.md#chat-deletion-modes).

The native [clear command](../independent.md#clearing-chat-history) has its own [core response](core-index.md#responses), `CRChatCleared` with `user` and `chatInfo`. This response has no generated Python tag and cannot substitute for `contactDeleted`.

### Response contactDeleted

[L91](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L91) · `ContactDeleted` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

Declared by [APIDeleteChat](commands.md#apideletechat)

[Direct deletion](../independent.md#chat-deletion-modes) checks the original contact for `full`, the disconnected contact for `entity` and the `chatDeleted` flag for `messages`.

### Response contactInfo

[L96](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L96) · `ContactInfo` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `connectionStats_?: ConnectionStats` → [ConnectionStats](records.md#connectionstats) · `customUserProfile?: Profile` → [Profile](records.md#profile)

Declared by [APIContactInfo](commands.md#apicontactinfo)

### Response contactPrefsUpdated

[L103](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L103) · `ContactPrefsUpdated` · `user: User` → [User](records.md#user) · `fromContact: Contact` → [Contact](records.md#contact) · `toContact: Contact` → [Contact](records.md#contact)

Declared by [APISetContactPrefs](commands.md#apisetcontactprefs)

### Response contactRequestRejected

[L109](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L109) · `ContactRequestRejected` · `user: User` → [User](records.md#user) · `contactRequest: UserContactRequest` → [UserContactRequest](records.md#usercontactrequest) · `contact_?: Contact` → [Contact](records.md#contact)

Declared by [APIRejectContact](commands.md#apirejectcontact)

### Response contactsList

[L115](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L115) · `ContactsList` · `user: User` → [User](records.md#user) · `contacts: list[Contact]` → [Contact](records.md#contact)

Declared by [APIListContacts](commands.md#apilistcontacts)

### Response groupDeletedUser

[L120](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L120) · `GroupDeletedUser` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `msgSigned: bool` · `localDeletion: bool`

Declared by [APIDeleteChat](commands.md#apideletechat)

[Group deletion](../independent.md#chat-deletion-modes) verifies the reviewed membership and both flags. `msgSigned` alone cannot establish delivery.

### Response groupLink

[L127](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L127) · `GroupLink` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupLink: GroupLink` → [GroupLink](records.md#grouplink)

Declared by [APIGroupLinkMemberRole](commands.md#apigrouplinkmemberrole), [APIGetGroupLink](commands.md#apigetgrouplink)

### Response groupLinkCreated

[L133](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L133) · `GroupLinkCreated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupLink: GroupLink` → [GroupLink](records.md#grouplink)

Declared by [APICreateGroupLink](commands.md#apicreategrouplink)

### Response groupLinkDeleted

[L139](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L139) · `GroupLinkDeleted` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

Declared by [APIDeleteGroupLink](commands.md#apideletegrouplink)

### Response groupCreated

[L144](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L144) · `GroupCreated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

Declared by [APINewGroup](commands.md#apinewgroup)

### Response publicGroupCreated

[Local creation](../../src/channels/public_group_creation.blood) checks a single creator, public count one, roster version zero and one relay per requested ID in request order. The link is transient.

[L149](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L149) · `PublicGroupCreated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupLink: GroupLink` → [GroupLink](records.md#grouplink) · `groupRelays: list[GroupRelay]` → [GroupRelay](records.md#grouprelay)

Declared by [APINewPublicGroup](commands.md#apinewpublicgroup)

### Response publicGroupCreationFailed

[Relay attempts](../../src/channels/relay_attempts.blood) retain the account ID and optional error category. The envelope supplies no group ID and cannot confirm cleanup.

[L156](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L156) · `PublicGroupCreationFailed` · `user: User` → [User](records.md#user) · `addRelayResults: list[AddRelayResult]` → [AddRelayResult](records.md#addrelayresult)

Declared by [APINewPublicGroup](commands.md#apinewpublicgroup)

### Response groupRelays

[L161](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L161) · `GroupRelays` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupRelays: list[GroupRelay]` → [GroupRelay](records.md#grouprelay)

Declared by [APIGetGroupRelays](commands.md#apigetgrouprelays)

The [Vena projection](../../src/channels/channel_relays.blood) requires distinct relay and member identities. It omits the address and reports only whether a link exists.

### Response groupRelaysAdded

[Owner additions](../../src/channels/relay_addition.blood) match the entire returned set by ID and preserve its order. A fresh member list must establish the new members.

[L167](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L167) · `GroupRelaysAdded` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupLink: GroupLink` → [GroupLink](records.md#grouplink) · `groupRelays: list[GroupRelay]` → [GroupRelay](records.md#grouprelay)

Declared by [APIAddGroupRelays](commands.md#apiaddgrouprelays)

### Response groupRelaysAddFailed

Rows are in request order. Some can lack an error. [Refresh the channel](../independent.md#channel-relay-management) before relying on the resulting membership or retrying.

[L174](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L174) · `GroupRelaysAddFailed` · `user: User` → [User](records.md#user) · `addRelayResults: list[AddRelayResult]` → [AddRelayResult](records.md#addrelayresult)

Declared by [APIAddGroupRelays](commands.md#apiaddgrouprelays)

### Response relayGroupAllowed

[Operator allowance](../../src/channels/relay_allowance.blood) observes the selected group only. Other rows sharing a request link need separate evidence.

[L179](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L179) · `RelayGroupAllowed` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

Declared by [APIAllowRelayGroup](commands.md#apiallowrelaygroup)

### Response groupMembers

[L184](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L184) · `GroupMembers` · `user: User` → [User](records.md#user) · `group: Group` → [Group](records.md#group)

Declared by [APIListMembers](commands.md#apilistmembers)

**Vena** uses this response to verify [personal member settings](../independent.md#personal-member-settings) against the same account, group, actor and selected member. The [acknowledgment](#response-cmdok) alone cannot verify the target.

### Response groupUpdated

[L189](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L189) · `GroupUpdated` · `user: User` → [User](records.md#user) · `fromGroup: GroupInfo` → [GroupInfo](records.md#groupinfo) · `toGroup: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member_?: GroupMember` → [GroupMember](records.md#groupmember) · `msgSigned: bool`

Declared by [APIUpdateGroupProfile](commands.md#apiupdategroupprofile)

### Response groupsList

[L197](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L197) · `GroupsList` · `user: User` → [User](records.md#user) · `groups: list[GroupInfo]` → [GroupInfo](records.md#groupinfo)

Declared by [APIListGroups](commands.md#apilistgroups)

### Response groupDomainVerified

[L202](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L202) · `GroupDomainVerified` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `verificationFailure?: str`

Declared by [APIVerifyGroupDomain](commands.md#apiverifygroupdomain)

The [Vena decoder](../../src/channels/channel_queries.blood) requires `groupInfo.groupDomainVerified` and a nonempty `verificationFailure` only on a mismatch. No saved metadata changes during decoding.

### Response invitation

[L208](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L208) · `Invitation` · `user: User` → [User](records.md#user) · `connLinkInvitation: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `connection: PendingContactConnection` → [PendingContactConnection](records.md#pendingcontactconnection)

Declared by [APIAddContact](commands.md#apiaddcontact)

### Response itemsReadForChat

[L214](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L214) · `ItemsReadForChat` · `user: User` → [User](records.md#user) · `chatInfo: ChatInfo` → [ChatInfo](variants.md#chatinfo)

Declared by [APIChatItemsRead](commands.md#apichatitemsread)

The [group branch](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L1337-L1348) omits the support scope even for a scoped request. Vena rejects this result for [whole-thread changes](../../src/groups/support/support_change.blood). The core-only responses `memberSupportChatRead` and `memberSupportChatDeleted` include [a separate member](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L944-L945).

### Response leftMemberUser

[L219](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L219) · `LeftMemberUser` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

Declared by [APILeaveGroup](commands.md#apileavegroup)

### Response memberAccepted

[L224](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L224) · `MemberAccepted` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember)

Declared by [APIAcceptMember](commands.md#apiacceptmember)

### Response membersBlockedForAllUser

[L230](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L230) · `MembersBlockedForAllUser` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `members: list[GroupMember]` → [GroupMember](records.md#groupmember) · `blocked: bool` · `msgSigned: bool`

Declared by [APIBlockMembersForAll](commands.md#apiblockmembersforall)

### Response membersRoleUser

[L238](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L238) · `MembersRoleUser` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `members: list[GroupMember]` → [GroupMember](records.md#groupmember) · `toRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `msgSigned: bool`

Declared by [APIMembersRole](commands.md#apimembersrole)

### Response networkConfig

[L246](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L246) · `NetworkConfig` · `networkConfig: NetworkConfig` → [NetworkConfig](records.md#networkconfig)

Declared by [APIGetNetworkConfig](commands.md#apigetnetworkconfig)

### Response newChatItems

[L250](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L250) · `NewChatItems` · `user: User` → [User](records.md#user) · `chatItems: list[AChatItem]` → [AChatItem](records.md#achatitem)

Declared by [APISendMessages](commands.md#apisendmessages)

### Response newMemberContact

[L255](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L255) · `NewMemberContact` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember)

Declared by [APICreateMemberContact](commands.md#apicreatemembercontact)

### Response newMemberContactSentInv

[L262](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L262) · `NewMemberContactSentInv` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember)

Declared by [APISendMemberContactInvitation](commands.md#apisendmembercontactinvitation)

### Response newPreparedChat

[L269](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L269) · `NewPreparedChat` · `user: User` → [User](records.md#user) · `chat: AChat` → [AChat](records.md#achat)

Declared by [APIPrepareContact](commands.md#apipreparecontact), [APIPrepareGroup](commands.md#apipreparegroup)

### Response rcvFileAccepted

[L274](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L274) · `RcvFileAccepted` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

Declared by [ReceiveFile](commands.md#receivefile)

### Response rcvFileAcceptedSndCancelled

[L279](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L279) · `RcvFileAcceptedSndCancelled` · `user: User` → [User](records.md#user) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer)

Declared by [ReceiveFile](commands.md#receivefile)

### Response rcvFileCancelled

[L284](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L284) · `RcvFileCancelled` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer)

Declared by [CancelFile](commands.md#cancelfile)

### Response remoteCtrlConnected

[L290](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L290) · `RemoteCtrlConnected` · `remoteCtrl: RemoteCtrlInfo` → [RemoteCtrlInfo](records.md#remotectrlinfo) · `compression: bool`

Declared by [VerifyRemoteCtrlSession](commands.md#verifyremotectrlsession)

### Response remoteCtrlConnecting

[L295](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L295) · `RemoteCtrlConnecting` · `remoteCtrl_?: RemoteCtrlInfo` → [RemoteCtrlInfo](records.md#remotectrlinfo) · `ctrlAppInfo: CtrlAppInfo` → [CtrlAppInfo](records.md#ctrlappinfo) · `appVersion: str`

Declared by [ConnectRemoteCtrl](commands.md#connectremotectrl)

### Response sentConfirmation

[L301](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L301) · `SentConfirmation` · `user: User` → [User](records.md#user) · `connection: PendingContactConnection` → [PendingContactConnection](records.md#pendingcontactconnection) · `customUserProfile?: Profile` → [Profile](records.md#profile)

Declared by [APIConnect](commands.md#apiconnect), [Connect](commands.md#connect)

### Response sentGroupInvitation

[L307](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L307) · `SentGroupInvitation` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `contact: Contact` → [Contact](records.md#contact) · `member: GroupMember` → [GroupMember](records.md#groupmember)

Declared by [APIAddMember](commands.md#apiaddmember)

### Response sentGroupInvitationViaGroup

[L314](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L314) · `SentGroupInvitationViaGroup` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `viaGroupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `viaMember: GroupMember` → [GroupMember](records.md#groupmember)

Declared by [APIAddMemberViaGroup](commands.md#apiaddmemberviagroup)

### Response sentInvitation

[L322](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L322) · `SentInvitation` · `user: User` → [User](records.md#user) · `connection: PendingContactConnection` → [PendingContactConnection](records.md#pendingcontactconnection) · `customUserProfile?: Profile` → [Profile](records.md#profile)

Declared by [APIConnect](commands.md#apiconnect), [Connect](commands.md#connect)

### Response sentInvitationToContact

[L328](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L328) · `SentInvitationToContact` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `customUserProfile?: Profile` → [Profile](records.md#profile)

Declared by [Connect](commands.md#connect), [APIConnectContactViaAddress](commands.md#apiconnectcontactviaaddress)

### Response serviceReplyAccepted

[L334](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L334) · `ServiceReplyAccepted` · `user: User` → [User](records.md#user) · `connectionId: str`

Declared by [APISendServiceResponse](commands.md#apisendserviceresponse)

### Response sndFileCancelled

[L339](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L339) · `SndFileCancelled` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `fileTransferMeta: FileTransferMeta` → [FileTransferMeta](records.md#filetransfermeta) · `sndFileTransfers: list[SndFileTransfer]` → [SndFileTransfer](records.md#sndfiletransfer)

Declared by [CancelFile](commands.md#cancelfile)

### Response startedConnectionToContact

[L346](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L346) · `StartedConnectionToContact` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `customUserProfile?: Profile` → [Profile](records.md#profile)

Declared by [Connect](commands.md#connect), [APIConnectPreparedContact](commands.md#apiconnectpreparedcontact)

### Response startedConnectionToGroup

[L352](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L352) · `StartedConnectionToGroup` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `customUserProfile?: Profile` → [Profile](records.md#profile) · `relayResults: list[RelayConnectionResult]` → [RelayConnectionResult](records.md#relayconnectionresult)

Declared by [Connect](commands.md#connect), [APIConnectPreparedGroup](commands.md#apiconnectpreparedgroup)

### Response userAcceptedGroupSent

[L359](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L359) · `UserAcceptedGroupSent` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `hostContact?: Contact` → [Contact](records.md#contact)

Declared by [APIJoinGroup](commands.md#apijoingroup)

### Response userContactLink

[L365](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L365) · `UserContactLink` · `user: User` → [User](records.md#user) · `contactLink: UserContactLink` → [UserContactLink](records.md#usercontactlink)

Declared by [APIShowMyAddress](commands.md#apishowmyaddress)

### Response userContactLinkCreated

[L370](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L370) · `UserContactLinkCreated` · `user: User` → [User](records.md#user) · `connLinkContact: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink)

Declared by [APICreateMyAddress](commands.md#apicreatemyaddress)

### Response userContactLinkDeleted

[L375](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L375) · `UserContactLinkDeleted` · `user: User` → [User](records.md#user)

Declared by [APIDeleteMyAddress](commands.md#apideletemyaddress)

### Response userContactLinkUpdated

[L379](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L379) · `UserContactLinkUpdated` · `user: User` → [User](records.md#user) · `contactLink: UserContactLink` → [UserContactLink](records.md#usercontactlink)

Declared by [APISetAddressSettings](commands.md#apisetaddresssettings)

### Response userDeletedMembers

[L384](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L384) · `UserDeletedMembers` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `members: list[GroupMember]` → [GroupMember](records.md#groupmember) · `withMessages: bool` · `msgSigned: bool`

Declared by [APIRemoveMembers](commands.md#apiremovemembers)

### Response userProfileUpdated

[L392](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L392) · `UserProfileUpdated` · `user: User` → [User](records.md#user) · `fromProfile: Profile` → [Profile](records.md#profile) · `toProfile: Profile` → [Profile](records.md#profile) · `updateSummary: UserProfileUpdateSummary` → [UserProfileUpdateSummary](records.md#userprofileupdatesummary)

Declared by [APISetProfileAddress](commands.md#apisetprofileaddress), [APISetUserDomain](commands.md#apisetuserdomain), [APIUpdateProfile](commands.md#apiupdateprofile)

### Response userProfileNoChange

[L399](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L399) · `UserProfileNoChange` · `user: User` → [User](records.md#user)

Declared by [APISetProfileAddress](commands.md#apisetprofileaddress), [APISetUserDomain](commands.md#apisetuserdomain), [APIUpdateProfile](commands.md#apiupdateprofile)

### Response userServers

[L403](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L403) · `UserServers` · `user: User` → [User](records.md#user) · `userServers: list[UserOperatorServers]` → [UserOperatorServers](records.md#useroperatorservers)

Declared by [APIGetUserServers](commands.md#apigetuserservers)

### Response usersList

[L408](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L408) · `UsersList` · `users: list[UserInfo]` → [UserInfo](records.md#userinfo)

Declared by [ListUsers](commands.md#listusers)

**Vena** verifies [receipt changes](../independent.md#receipt-defaults) against the complete directory. An active-user echo cannot establish the current database settings.

**Native account notifications.** The [controller response](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L903) is `userPrivacy` with `user` and `updatedUser`. It has no generated Python response entry. For a [self change](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L4481-L4489), both are the updated account. Otherwise the first is the unchanged actor and the second is the selected user. Vena checks both records against the reviewed directory.

### Response apiChats

[L412](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_responses.py#L412) · `ApiChats` · `user: User` → [User](records.md#user) · `chats: list[AChat]` → [AChat](records.md#achat)

Declared by [APIGetChats](commands.md#apigetchats)

[Vena’s decoder](../../src/engine/chat_list.blood) checks the active user and each preview. Contact requests and pending connections cannot register a chat. Pair a separate [store error event](#event-chaterrors) only when its source is known.

## Events

### Event contactConnected

[L8](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L8) · `ContactConnected` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `userCustomProfile?: Profile` → [Profile](records.md#profile)

### Event contactUpdated

[L14](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L14) · `ContactUpdated` · `user: User` → [User](records.md#user) · `fromContact: Contact` → [Contact](records.md#contact) · `toContact: Contact` → [Contact](records.md#contact)

### Event contactDeletedByContact

[L20](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L20) · `ContactDeletedByContact` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

### Event receivedContactRequest

[L25](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L25) · `ReceivedContactRequest` · `user: User` → [User](records.md#user) · `contactRequest: UserContactRequest` → [UserContactRequest](records.md#usercontactrequest) · `chat_?: AChat` → [AChat](records.md#achat)

### Event newMemberContactReceivedInv

[L31](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L31) · `NewMemberContactReceivedInv` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember)

### Event contactSndReady

[L38](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L38) · `ContactSndReady` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

### Event newChatItems

[L43](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L43) · `NewChatItems` · `user: User` → [User](records.md#user) · `chatItems: list[AChatItem]` → [AChatItem](records.md#achatitem)

### Event chatItemReaction

[L48](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L48) · `ChatItemReaction` · `user: User` → [User](records.md#user) · `added: bool` · `reaction: ACIReaction` → [ACIReaction](records.md#acireaction)

### Event chatItemsDeleted

[L54](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L54) · `ChatItemsDeleted` · `user: User` → [User](records.md#user) · `chatItemDeletions: list[ChatItemDeletion]` → [ChatItemDeletion](records.md#chatitemdeletion) · `byUser: bool` · `timed: bool`

### Event chatItemUpdated

[L61](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L61) · `ChatItemUpdated` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

### Event groupChatItemsDeleted

[L66](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L66) · `GroupChatItemsDeleted` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `chatItemIDs: list[int]` (int64) · `byUser: bool` · `member_?: GroupMember` → [GroupMember](records.md#groupmember)

### Event chatItemsStatusesUpdated

[L74](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L74) · `ChatItemsStatusesUpdated` · `user: User` → [User](records.md#user) · `chatItems: list[AChatItem]` → [AChatItem](records.md#achatitem)

### Event receivedGroupInvitation

[L79](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L79) · `ReceivedGroupInvitation` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `contact: Contact` → [Contact](records.md#contact) · `fromMemberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### Event receivedGroupInvitationViaGroup

[L87](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L87) · `ReceivedGroupInvitationViaGroup` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `viaGroupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `viaMember: GroupMember` → [GroupMember](records.md#groupmember) · `fromMemberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### Event userJoinedGroup

[L96](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L96) · `UserJoinedGroup` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `hostMember: GroupMember` → [GroupMember](records.md#groupmember)

### Event groupUpdated

[L102](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L102) · `GroupUpdated` · `user: User` → [User](records.md#user) · `fromGroup: GroupInfo` → [GroupInfo](records.md#groupinfo) · `toGroup: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member_?: GroupMember` → [GroupMember](records.md#groupmember) · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event joinedGroupMember

[L110](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L110) · `JoinedGroupMember` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember)

### Event memberRole

[L116](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L116) · `MemberRole` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `byMember: GroupMember` → [GroupMember](records.md#groupmember) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `fromRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `toRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event deletedMember

[L126](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L126) · `DeletedMember` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `byMember: GroupMember` → [GroupMember](records.md#groupmember) · `deletedMember: GroupMember` → [GroupMember](records.md#groupmember) · `withMessages: bool` · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event leftMember

[L135](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L135) · `LeftMember` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event deletedMemberUser

[L142](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L142) · `DeletedMemberUser` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `withMessages: bool` · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event groupDeleted

[L150](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L150) · `GroupDeleted` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event connectedToGroupMember

[L157](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L157) · `ConnectedToGroupMember` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `memberContact?: Contact` → [Contact](records.md#contact)

### Event memberAcceptedByOther

[L164](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L164) · `MemberAcceptedByOther` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `acceptingMember: GroupMember` → [GroupMember](records.md#groupmember) · `member: GroupMember` → [GroupMember](records.md#groupmember)

### Event memberBlockedForAll

[L171](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L171) · `MemberBlockedForAll` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `byMember: GroupMember` → [GroupMember](records.md#groupmember) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `blocked: bool` · `msgSigned?: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### Event groupMemberUpdated

[L180](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L180) · `GroupMemberUpdated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `fromMember: GroupMember` → [GroupMember](records.md#groupmember) · `toMember: GroupMember` → [GroupMember](records.md#groupmember)

### Event groupLinkDataUpdated

[L187](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L187) · `GroupLinkDataUpdated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupLink: GroupLink` → [GroupLink](records.md#grouplink) · `groupRelays: list[GroupRelay]` → [GroupRelay](records.md#grouprelay) · `relaysChanged: bool`

### Event groupRelayUpdated

[L195](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L195) · `GroupRelayUpdated` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `groupRelay: GroupRelay` → [GroupRelay](records.md#grouprelay)

### Event rcvFileDescrReady

[L202](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L202) · `RcvFileDescrReady` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer) · `rcvFileDescr: RcvFileDescr` → [RcvFileDescr](records.md#rcvfiledescr)

### Event rcvFileComplete

[L209](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L209) · `RcvFileComplete` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

### Event sndFileCompleteXFTP

[L214](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L214) · `SndFileCompleteXFTP` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem) · `fileTransferMeta: FileTransferMeta` → [FileTransferMeta](records.md#filetransfermeta)

### Event rcvFileStart

[L220](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L220) · `RcvFileStart` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

### Event rcvFileSndCancelled

[L225](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L225) · `RcvFileSndCancelled` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer)

### Event rcvFileAccepted

[L231](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L231) · `RcvFileAccepted` · `user: User` → [User](records.md#user) · `chatItem: AChatItem` → [AChatItem](records.md#achatitem)

### Event rcvFileError

[L236](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L236) · `RcvFileError` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `agentError: AgentErrorType` → [AgentErrorType](variants.md#agenterrortype) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer)

### Event rcvFileWarning

[L243](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L243) · `RcvFileWarning` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `agentError: AgentErrorType` → [AgentErrorType](variants.md#agenterrortype) · `rcvFileTransfer: RcvFileTransfer` → [RcvFileTransfer](records.md#rcvfiletransfer)

### Event sndFileError

[L250](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L250) · `SndFileError` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `fileTransferMeta: FileTransferMeta` → [FileTransferMeta](records.md#filetransfermeta) · `errorMessage: str`

### Event sndFileWarning

[L257](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L257) · `SndFileWarning` · `user: User` → [User](records.md#user) · `chatItem_?: AChatItem` → [AChatItem](records.md#achatitem) · `fileTransferMeta: FileTransferMeta` → [FileTransferMeta](records.md#filetransfermeta) · `errorMessage: str`

### Event acceptingContactRequest

[L264](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L264) · `AcceptingContactRequest` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

### Event acceptingBusinessRequest

**Vena** can [review a new business group](../independent.md#incoming-business-requests) on the receiving lease. This event cannot complete an [APIAcceptContact](commands.md#apiacceptcontact) command.

[L269](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L269) · `AcceptingBusinessRequest` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

### Event contactConnecting

[L274](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L274) · `ContactConnecting` · `user: User` → [User](records.md#user) · `contact: Contact` → [Contact](records.md#contact)

### Event businessLinkConnecting

[L279](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L279) · `BusinessLinkConnecting` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `hostMember: GroupMember` → [GroupMember](records.md#groupmember) · `fromContact: Contact` → [Contact](records.md#contact)

[Customer review](../independent.md#customer-side-business-links) binds the originating card here. The later [userJoinedGroup](#event-userjoinedgroup) supplies the group and host without that card.

### Event joinedGroupMemberConnecting

[L286](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L286) · `JoinedGroupMemberConnecting` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `hostMember: GroupMember` → [GroupMember](records.md#groupmember) · `member: GroupMember` → [GroupMember](records.md#groupmember)

### Event groupLinkConnecting

[L293](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L293) · `GroupLinkConnecting` · `user: User` → [User](records.md#user) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `hostMember: GroupMember` → [GroupMember](records.md#groupmember)

### Event hostConnected

[L299](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L299) · `HostConnected` · `protocol: str` · `transportHost: str`

### Event hostDisconnected

[L304](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L304) · `HostDisconnected` · `protocol: str` · `transportHost: str`

### Event subscriptionStatus

[L309](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L309) · `SubscriptionStatus` · `server: str` · `subscriptionStatus: SubscriptionStatus` → [SubscriptionStatus](variants.md#subscriptionstatus) · `connections: list[str]`

### Event serviceRequest

[L315](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L315) · `ServiceRequest` · `user: User` → [User](records.md#user) · `requestId: str` · `signerKey?: str` · `requestData: dict[str, object]`

### Event serviceReplySent

[L322](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L322) · `ServiceReplySent` · `connectionId: str`

### Event remoteCtrlSessionCode

[L326](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L326) · `RemoteCtrlSessionCode` · `remoteCtrl_?: RemoteCtrlInfo` → [RemoteCtrlInfo](records.md#remotectrlinfo) · `sessionCode: str`

### Event remoteCtrlStopped

[L331](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L331) · `RemoteCtrlStopped` · `rcsState: RemoteCtrlSessionState` → [RemoteCtrlSessionState](variants.md#remotectrlsessionstate) · `rcStopReason: RemoteCtrlStopReason` → [RemoteCtrlStopReason](variants.md#remotectrlstopreason)

### Event messageError

[L336](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L336) · `MessageError` · `user: User` → [User](records.md#user) · `severity: str` · `errorMessage: str`

### Event chatError

[L342](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L342) · `ChatError` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

### Event chatErrors

[L346](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L346) · `ChatErrors` · `chatErrors: list[ChatError]` → [ChatError](variants.md#chaterror)

For [chat list results](../independent.md#chat-lists-and-shortcuts), each supplied store error counts against the selected page size. The event alone identifies neither a user nor a request.
