# Generated commands

[SDK map](README.md) · [Format notation](syntax.md) · [Helper behavior](helpers.md) · [Responses](messages.md#responses)

The 75 entries follow CC source order. Each gives the declared inputs, local text template and full response union. The source link opens the input declaration, followed by its serializer and response alias. Network labels come from the generator. A question mark on a key means optional. Brackets, braces and conditions in templates are [notation](syntax.md), never literal delimiters to send.

| Jump to the first command in a family | Scope |
| --- | --- |
| [Addresses](#apicreatemyaddress) | Create, remove, expose, name and configure an address |
| [Messages](#apisendmessages) · [Files](#receivefile) | Send, edit, delete, react, share and transfer |
| [Groups](#apiaddmember) · [Group links](#apicreategrouplink) | Invitations, moderation, member contacts, profiles, public groups, relays and links |
| [Connections](#apiaddcontact) | Planning, preparation, connection and request handling |
| [Chats](#apilistcontacts) · [History](#apigetchat) | Contacts, lists, paging, read state, deletion and custom data |
| [User profiles](#showactiveuser) · [Services](#apisendserviceresponse) | Active user, profile updates, preferences and service responses |
| [Controller](#startchat) · [Remote control](#connectremotectrl) | Start, stop, network settings, servers and pairing |

## APICreateMyAddress

[L14](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L14) · Network usage interactive · `userId: int` (int64) · `pqRatchet?: bool`

`/_address {userId}[ pq_ratchet={switch:pqRatchet}]`

Returns [userContactLinkCreated](messages.md#response-usercontactlinkcreated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_user_address`](helpers.md#addresses)

## APIDeleteMyAddress

[L27](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L27) · Network usage background · `userId: int` (int64)

`/_delete_address {userId}`

Returns [userContactLinkDeleted](messages.md#response-usercontactlinkdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_user_address`](helpers.md#addresses)

## APIShowMyAddress

[L39](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L39) · Network usage no · `userId: int` (int64)

`/_show_address {userId}`

Returns [userContactLink](messages.md#response-usercontactlink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_user_address`](helpers.md#addresses)

## APISetProfileAddress

[L51](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L51) · Network usage interactive · `userId: int` (int64) · `enable: bool`

`/_profile_address {userId} {switch:enable}`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_profile_address`](helpers.md#addresses)

## APISetUserDomain

[L64](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L64) · Network usage interactive · `userId: int` (int64) · `simplexDomain?: str`

`/_set domain {userId}[ {simplexDomain}]`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APISetAddressSettings

[L77](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L77) · Network usage interactive · `userId: int` (int64) · `pqRatchet?: bool` · `settings: AddressSettings` → [AddressSettings](records.md#addresssettings)

`/_address_settings {userId}[ pq_ratchet={switch:pqRatchet}] {json:settings}`

Returns [userContactLinkUpdated](messages.md#response-usercontactlinkupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_address_settings`](helpers.md#addresses)

## APISendMessages

[L94](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L94) · Network usage background · `sendRef: ChatRef` → [ChatRef](records.md#chatref) · `liveMessage: bool` · `ttl?: int` (int) · `signMessages: bool` · `composedMessages: list[ComposedMessage]` (non-empty) → [ComposedMessage](records.md#composedmessage)

`/_send {ref:sendRef}[ live=on?liveMessage][ ttl={ttl}][ sign=on?signMessages] json {json:composedMessages}`

Returns [newChatItems](messages.md#response-newchatitems), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_send_messages`](helpers.md#messages-and-files)

## APIUpdateChatItem

[L110](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L110) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64) · `liveMessage: bool` · `updatedMessage: UpdatedMessage` → [UpdatedMessage](records.md#updatedmessage)

`/_update item {ref:chatRef} {chatItemId}[ live=on?liveMessage] json {json:updatedMessage}`

Returns [chatItemUpdated](messages.md#response-chatitemupdated), [chatItemNotChanged](messages.md#response-chatitemnotchanged), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_chat_item`](helpers.md#messages-and-files)

## APIDeleteChatItem

[L125](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L125) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemIds: list[int]` (int64, non-empty) · `deleteMode: CIDeleteMode` → [CIDeleteMode](variants.md#cideletemode)

`/_delete item {ref:chatRef} {csv:chatItemIds} {deleteMode}`

Returns [chatItemsDeleted](messages.md#response-chatitemsdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_chat_items`](helpers.md#messages-and-files)

## APIDeleteMemberChatItem

[L139](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L139) · Network usage background · `groupId: int` (int64) · `chatItemIds: list[int]` (int64, non-empty)

`/_delete member item #{groupId} {csv:chatItemIds}`

Returns [chatItemsDeleted](messages.md#response-chatitemsdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_member_chat_item`](helpers.md#messages-and-files)

## APIChatItemReaction

[L152](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L152) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64) · `add: bool` · `reaction: MsgReaction` → [MsgReaction](variants.md#msgreaction)

`/_reaction {ref:chatRef} {chatItemId} {switch:add} {json:reaction}`

Returns [chatItemReaction](messages.md#response-chatitemreaction), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_chat_item_reaction`](helpers.md#messages-and-files)

## APIShareMyAddress

[L167](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L167) · Network usage no · `toSendRef: ChatRef` → [ChatRef](records.md#chatref)

`/_share address {ref:toSendRef}`

Returns [chatMsgContent](messages.md#response-chatmsgcontent)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIShareChatMsgContent

[L179](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L179) · Network usage no · `shareChatRef: ChatRef` → [ChatRef](records.md#chatref) · `toSendRef: ChatRef` → [ChatRef](records.md#chatref)

`/_share chat content {ref:shareChatRef} {ref:toSendRef}`

Returns [chatMsgContent](messages.md#response-chatmsgcontent)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ReceiveFile

[L195](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L195) · Network usage no · `fileId: int` (int64) · `userApprovedRelays: bool` · `storeEncrypted?: bool` · `fileInline?: bool` · `filePath?: str`

`/freceive {fileId}[ approved_relays=on?userApprovedRelays][ encrypt={switch:storeEncrypted}][ inline={switch:fileInline}][ {filePath}]`

Returns [rcvFileAccepted](messages.md#response-rcvfileaccepted), [rcvFileAcceptedSndCancelled](messages.md#response-rcvfileacceptedsndcancelled), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_receive_file`](helpers.md#messages-and-files)

## CancelFile

[L211](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L211) · Network usage background · `fileId: int` (int64)

`/fcancel {fileId}`

Returns [sndFileCancelled](messages.md#response-sndfilecancelled), [rcvFileCancelled](messages.md#response-rcvfilecancelled), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_cancel_file`](helpers.md#messages-and-files)

## APIAddMember

[L226](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L226) · Network usage interactive · `groupId: int` (int64) · `contactId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_add #{groupId} {contactId} {memberRole}`

Returns [sentGroupInvitation](messages.md#response-sentgroupinvitation), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_add_member`](helpers.md#groups-and-links)

## APIAddMemberViaGroup

[L240](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L240) · Network usage interactive · `groupId: int` (int64) · `viaGroupId: int` (int64) · `groupMemberId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_add #{groupId} #{viaGroupId} {groupMemberId} {memberRole}`

Returns [sentGroupInvitationViaGroup](messages.md#response-sentgroupinvitationviagroup), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_add_member_via_group`](helpers.md#groups-and-links)

## APIJoinGroup

[L255](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L255) · Network usage interactive · `groupId: int` (int64)

`/_join #{groupId}`

Returns [userAcceptedGroupSent](messages.md#response-useracceptedgroupsent), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_join_group`](helpers.md#groups-and-links)

## APIAcceptMember

[L267](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L267) · Network usage background · `groupId: int` (int64) · `groupMemberId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_accept member #{groupId} {groupMemberId} {memberRole}`

Returns [memberAccepted](messages.md#response-memberaccepted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_accept_member`](helpers.md#groups-and-links)

## APIMembersRole

[L281](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L281) · Network usage background · `groupId: int` (int64) · `groupMemberIds: list[int]` (int64, non-empty) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_member role #{groupId} {csv:groupMemberIds} {memberRole}`

Returns [membersRoleUser](messages.md#response-membersroleuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_members_role`](helpers.md#groups-and-links)

## APIBlockMembersForAll

[L295](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L295) · Network usage background · `groupId: int` (int64) · `groupMemberIds: list[int]` (int64, non-empty) · `blocked: bool`

`/_block #{groupId} {csv:groupMemberIds} blocked={switch:blocked}`

Returns [membersBlockedForAllUser](messages.md#response-membersblockedforalluser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_block_members_for_all`](helpers.md#groups-and-links)

## APIRemoveMembers

[L309](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L309) · Network usage background · `groupId: int` (int64) · `groupMemberIds: list[int]` (int64, non-empty) · `withMessages: bool`

`/_remove #{groupId} {csv:groupMemberIds}[ messages=on?withMessages]`

Returns [userDeletedMembers](messages.md#response-userdeletedmembers), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_remove_members`](helpers.md#groups-and-links)

## APILeaveGroup

[L323](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L323) · Network usage background · `groupId: int` (int64)

`/_leave #{groupId}`

Returns [leftMemberUser](messages.md#response-leftmemberuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_leave_group`](helpers.md#groups-and-links)

## APIListMembers

[L335](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L335) · Network usage no · `groupId: int` (int64)

`/_members #{groupId}`

Returns [groupMembers](messages.md#response-groupmembers), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_members`](helpers.md#groups-and-links)

## APICreateMemberContact

[L347](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L347) · Network usage interactive · `groupId: int` (int64) · `groupMemberId: int` (int64)

`/_create member contact #{groupId} {groupMemberId}`

Returns [newMemberContact](messages.md#response-newmembercontact), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_member_contact`](helpers.md#users-and-member-contacts)

## APISendMemberContactInvitation

[L360](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L360) · Network usage background · `contactId: int` (int64) · `msgContent_?: MsgContent` → [MsgContent](variants.md#msgcontent)

`/_invite member contact @{contactId}[ json {json:msgContent_}]`

Returns [newMemberContactSentInv](messages.md#response-newmembercontactsentinv), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_send_member_contact_invitation`](helpers.md#users-and-member-contacts)

## APINewGroup

[L373](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L373) · Network usage no · `userId: int` (int64) · `incognito: bool` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_group {userId}[ incognito=on?incognito] {json:groupProfile}`

Returns [groupCreated](messages.md#response-groupcreated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_new_group`](helpers.md#groups-and-links)

## APINewPublicGroup

[L387](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L387) · Network usage interactive · `userId: int` (int64) · `incognito: bool` · `relayIds: list[int]` (int64, non-empty) · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_public group {userId}[ incognito=on?incognito] {csv:relayIds} {json:groupProfile}`

Returns [publicGroupCreated](messages.md#response-publicgroupcreated), [publicGroupCreationFailed](messages.md#response-publicgroupcreationfailed), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIGetGroupRelays

[L402](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L402) · Network usage no · `groupId: int` (int64)

`/_get relays #{groupId}`

Returns [groupRelays](messages.md#response-grouprelays), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIAddGroupRelays

[L414](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L414) · Network usage interactive · `groupId: int` (int64) · `relayIds: list[int]` (int64, non-empty)

`/_add relays #{groupId} {csv:relayIds}`

Returns [groupRelaysAdded](messages.md#response-grouprelaysadded), [groupRelaysAddFailed](messages.md#response-grouprelaysaddfailed), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIAllowRelayGroup

[L427](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L427) · Network usage background · `groupId: int` (int64)

`/_relay allow #{groupId}`

Returns [relayGroupAllowed](messages.md#response-relaygroupallowed), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIUpdateGroupProfile

[L439](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L439) · Network usage background · `groupId: int` (int64) · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_group_profile #{groupId} {json:groupProfile}`

Returns [groupUpdated](messages.md#response-groupupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_group_profile`](helpers.md#groups-and-links)

## APIVerifyGroupDomain

[L452](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L452) · Network usage interactive · `groupId: int` (int64)

`/_verify domain #{groupId}`

Returns [groupDomainVerified](messages.md#response-groupdomainverified)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APICreateGroupLink

[L467](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L467) · Network usage interactive · `groupId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_create link #{groupId} {memberRole}`

Returns [groupLinkCreated](messages.md#response-grouplinkcreated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_group_link`](helpers.md#groups-and-links)

## APIGroupLinkMemberRole

[L480](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L480) · Network usage no · `groupId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_set link role #{groupId} {memberRole}`

Returns [groupLink](messages.md#response-grouplink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_group_link_member_role`](helpers.md#groups-and-links)

## APIDeleteGroupLink

[L493](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L493) · Network usage background · `groupId: int` (int64)

`/_delete link #{groupId}`

Returns [groupLinkDeleted](messages.md#response-grouplinkdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_group_link`](helpers.md#groups-and-links)

## APIGetGroupLink

[L505](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L505) · Network usage no · `groupId: int` (int64)

`/_get link #{groupId}`

Returns [groupLink](messages.md#response-grouplink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_group_link`](helpers.md#groups-and-links)

## APIAddContact

[L520](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L520) · Network usage interactive · `userId: int` (int64) · `incognito: bool`

`/_connect {userId}[ incognito=on?incognito]`

Returns [invitation](messages.md#response-invitation), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_link`](helpers.md#connections)

## APIConnectPlan

[L533](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L533) · Network usage interactive · `userId: int` (int64) · `connectTarget?: str` · `resolveMode: PlanResolveMode` → [PlanResolveMode](variants.md#planresolvemode) · `linkOwnerSig?: LinkOwnerSig` → [LinkOwnerSig](records.md#linkownersig)

`/_connect plan {userId} {connectTarget}{resolve:resolveMode}[ sig={json:linkOwnerSig}]`

Returns [connectionPlan](messages.md#response-connectionplan), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_connect_plan`](helpers.md#connections)

## APIConnect

[L548](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L548) · Network usage interactive · `userId: int` (int64) · `incognito: bool` · `preparedLink_?: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink)

`/_connect {userId}[ incognito=on?incognito][ {link:preparedLink_}]`

Returns [sentConfirmation](messages.md#response-sentconfirmation), [contactAlreadyExists](messages.md#response-contactalreadyexists), [sentInvitation](messages.md#response-sentinvitation), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_connect`](helpers.md#connections)

## Connect

[L562](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L562) · Network usage interactive · `incognito: bool` · `connTarget_?: str`

`/connect[ {connTarget_}]`

Returns [sentConfirmation](messages.md#response-sentconfirmation), [contactAlreadyExists](messages.md#response-contactalreadyexists), [sentInvitation](messages.md#response-sentinvitation), [connectionPlan](messages.md#response-connectionplan), [sentInvitationToContact](messages.md#response-sentinvitationtocontact), [startedConnectionToContact](messages.md#response-startedconnectiontocontact), [startedConnectionToGroup](messages.md#response-startedconnectiontogroup), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_connect_active_user`](helpers.md#connections)

## APIPrepareContact

[L584](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L584) · Network usage no · `userId: int` (int64) · `connLink: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `verifiedDomain?: str` · `contactSLinkData: ContactShortLinkData` → [ContactShortLinkData](records.md#contactshortlinkdata)

`/_prepare contact {userId} {link:connLink}[ domain={verifiedDomain}] {json:contactSLinkData}`

Returns [newPreparedChat](messages.md#response-newpreparedchat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIPrepareGroup

[L599](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L599) · Network usage no · `userId: int` (int64) · `connLinkContact: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `direct: bool` · `verifiedDomain?: str` · `groupSLinkData: GroupShortLinkData` → [GroupShortLinkData](records.md#groupshortlinkdata)

`/_prepare group {userId} {link:connLinkContact}[ direct=off?!direct][ domain={verifiedDomain}] {json:groupSLinkData}`

Returns [newPreparedChat](messages.md#response-newpreparedchat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIConnectPreparedContact

[L615](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L615) · Network usage interactive · `contactId: int` (int64) · `incognito: bool` · `msgContent_?: MsgContent` → [MsgContent](variants.md#msgcontent)

`/_connect contact @{contactId}[ incognito=on?incognito][ json {json:msgContent_}]`

Returns [startedConnectionToContact](messages.md#response-startedconnectiontocontact), [contactAlreadyExists](messages.md#response-contactalreadyexists), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIConnectPreparedGroup

[L629](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L629) · Network usage interactive · `groupId: int` (int64) · `incognito: bool` · `ownerContact?: GroupOwnerContact` → [GroupOwnerContact](records.md#groupownercontact) · `msgContent_?: MsgContent` → [MsgContent](variants.md#msgcontent)

`/_connect group #{groupId}[ incognito=on?incognito][ {owner:ownerContact}][ json {json:msgContent_}]`

Returns [startedConnectionToGroup](messages.md#response-startedconnectiontogroup), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIConnectContactViaAddress

[L644](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L644) · Network usage interactive · `userId: int` (int64) · `incognito: bool` · `contactId: int` (int64)

`/_connect contact {userId}[ incognito=on?incognito] {contactId}`

Returns [sentInvitationToContact](messages.md#response-sentinvitationtocontact), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIAcceptContact

[L658](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L658) · Network usage interactive · `contactReqId: int` (int64)

`/_accept {contactReqId}`

Returns [acceptingContactRequest](messages.md#response-acceptingcontactrequest), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_accept_contact_request`](helpers.md#connections)

## APIRejectContact

[L670](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L670) · Network usage no · `contactReqId: int` (int64) · `notify: bool`

`/_reject {contactReqId}`

Returns [contactRequestRejected](messages.md#response-contactrequestrejected), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_reject_contact_request`](helpers.md#connections)

## APIListContacts

[L686](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L686) · Network usage no · `userId: int` (int64)

`/_contacts {userId}`

Returns [contactsList](messages.md#response-contactslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_contacts`](helpers.md#chats-and-custom-data)

## APIListGroups

[L698](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L698) · Network usage no · `userId: int` (int64) · `contactId_?: int` (int64) · `search?: str`

`/_groups {userId}[ @{contactId_}][ {search}]`

Returns [groupsList](messages.md#response-groupslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_groups`](helpers.md#chats-and-custom-data)

## APIGetChats

[L712](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L712) · Network usage no · `userId: int` (int64) · `pendingConnections: bool` · `pagination?: PaginationByTime` → [PaginationByTime](variants.md#paginationbytime) · `query: ChatListQuery` → [ChatListQuery](variants.md#chatlistquery)

`/_get chats {userId}[ pcc=on?pendingConnections][ {time:pagination}] {json:query}`

Returns [apiChats](messages.md#response-apichats), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_chats`](helpers.md#chats-and-custom-data)

## APIGetChat

[L727](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L727) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `contentTag?: MsgContentTag` → [MsgContentTag](variants.md#msgcontenttag) · `chatPagination: ChatPagination` → [ChatPagination](variants.md#chatpagination) · `search?: str`

`/_get chat {ref:chatRef}[ content={contentTag}] {page:chatPagination}[ search={search}]`

Returns [apiChat](messages.md#response-apichat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_chat`](helpers.md#chats-and-custom-data)

## APIChatItemsRead

[L742](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L742) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemIds: list[int]` (int64, non-empty)

`/_read chat items {ref:chatRef} {csv:chatItemIds}`

Returns [itemsReadForChat](messages.md#response-itemsreadforchat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIContactInfo

[L755](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L755) · Network usage no · `contactId: int` (int64)

`/_info @{contactId}`

Returns [contactInfo](messages.md#response-contactinfo), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIGetChatItemInfo

[L767](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L767) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64)

`/_get item info {ref:chatRef} {chatItemId}`

Returns [chatItemInfo](messages.md#response-chatiteminfo), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIDeleteChat

[L780](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L780) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatDeleteMode: ChatDeleteMode` → [ChatDeleteMode](variants.md#chatdeletemode)

`/_delete {ref:chatRef} {delete:chatDeleteMode}`

Returns [contactDeleted](messages.md#response-contactdeleted), [contactConnectionDeleted](messages.md#response-contactconnectiondeleted), [groupDeletedUser](messages.md#response-groupdeleteduser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_chat`](helpers.md#chats-and-custom-data)

## APISetGroupCustomData

[L793](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L793) · Network usage no · `groupId: int` (int64) · `customData?: dict[str, object]`

`/_set custom #{groupId}[ {json:customData}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_group_custom_data`](helpers.md#chats-and-custom-data)

## APISetContactCustomData

[L806](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L806) · Network usage no · `contactId: int` (int64) · `customData?: dict[str, object]`

`/_set custom @{contactId}[ {json:customData}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_contact_custom_data`](helpers.md#chats-and-custom-data)

## APISetUserAutoAcceptMemberContacts

[L819](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L819) · Network usage no · `userId: int` (int64) · `onOff: bool`

`/_set accept member contacts {userId} {switch:onOff}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_auto_accept_member_contacts`](helpers.md#chats-and-custom-data)

## APISetUserAutoAcceptGroupInvitations

[L832](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L832) · Network usage no · `userId: int` (int64) · `onOff: bool`

`/_set accept group invitations {userId} {switch:onOff}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ShowActiveUser

[L848](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L848) · Network usage no · No fields

`/user`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_active_user`](helpers.md#users-and-member-contacts)

## CreateActiveUser

[L860](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L860) · Network usage no · `newUser: NewUser` → [NewUser](records.md#newuser)

`/_create user {json:newUser}`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_active_user`](helpers.md#users-and-member-contacts)

## ListUsers

[L872](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L872) · Network usage no · No fields

`/users`

Returns [usersList](messages.md#response-userslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_users`](helpers.md#users-and-member-contacts)

## APISetActiveUser

[L884](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L884) · Network usage no · `userId: int` (int64) · `viewPwd?: str`

`/_user {userId}[ {json:viewPwd}]`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_active_user`](helpers.md#users-and-member-contacts)

## APIDeleteUser

[L897](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L897) · Network usage background · `userId: int` (int64) · `delSMPQueues: bool` · `viewPwd?: str`

`/_delete user {userId} del_smp={switch:delSMPQueues}[ {json:viewPwd}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_user`](helpers.md#users-and-member-contacts)

## APIUpdateProfile

[L911](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L911) · Network usage background · `userId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

`/_profile {userId} {json:profile}`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_profile`](helpers.md#users-and-member-contacts)

## APISetContactPrefs

[L924](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L924) · Network usage background · `contactId: int` (int64) · `preferences: Preferences` → [Preferences](records.md#preferences)

`/_set prefs @{contactId} {json:preferences}`

Returns [contactPrefsUpdated](messages.md#response-contactprefsupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_contact_prefs`](helpers.md#users-and-member-contacts)

## APISendServiceResponse

[L940](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L940) · Network usage background · `userId: int` (int64) · `requestId: str` · `responseData: dict[str, object]`

`/_service_response {userId} {requestId} {json:responseData}`

Returns [serviceReplyAccepted](messages.md#response-servicereplyaccepted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## StartChat

[L957](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L957) · Network usage no · `mainApp: bool` · `enableSndFiles: bool` · `serviceRequests: bool`

`/_start main={switch:mainApp}[ snd_files=off?!enableSndFiles][ service_requests=on?serviceRequests]`

Returns [chatStarted](messages.md#response-chatstarted), [chatRunning](messages.md#response-chatrunning)

ChatApi · [`start_chat`](helpers.md#controller-lifecycle)

## APIStopChat

[L971](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L971) · Network usage no · No fields

`/_stop`

Returns [chatStopped](messages.md#response-chatstopped)

ChatApi · [`stop_chat`](helpers.md#controller-lifecycle)

## APIGetNetworkConfig

[L983](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L983) · Network usage no · No fields

`/network`

Returns [networkConfig](messages.md#response-networkconfig), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APISetNetworkConfig

[L995](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L995) · Network usage background · `networkConfig: NetworkConfig` → [NetworkConfig](records.md#networkconfig)

`/_network {json:networkConfig}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIGetUserServers

[L1007](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1007) · Network usage no · `userId: int` (int64)

`/_servers {userId}`

Returns [userServers](messages.md#response-userservers), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ConnectRemoteCtrl

[L1022](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1022) · Network usage interactive · `remoteInvitation: str`

`/crc {remoteInvitation}`

Returns [remoteCtrlConnecting](messages.md#response-remotectrlconnecting), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## VerifyRemoteCtrlSession

[L1034](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1034) · Network usage no · `sessionCode: str`

`/verify remote ctrl {sessionCode}`

Returns [remoteCtrlConnected](messages.md#response-remotectrlconnected), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)
