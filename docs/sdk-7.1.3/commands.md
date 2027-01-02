# Python 7.1.3 command templates

[SDK map](README.md) · [Format notation](syntax.md) · [Helper behavior](helpers.md) · [Responses](messages.md#responses)

The 75 entries below follow the pinned `CC` module in source order. Each entry preserves the input, local text template, response union and helper association. The generator supplies the network label. A question mark marks an optional key. Read brackets, braces and conditions as [template notation](syntax.md).

**To find the Vena implementation**, consult the [75-command comparison](../compatibility.md#capability-map). The current library has a small set of separate entry points.

| Goal | Entry point and limit |
| --- | --- |
| Read history | [`HistoryRequest.command` and `decode`](../../src/engine/history.blood) work on supplied values. [`LocalEngine.history`](../../src/engine/local_history.blood) executes an authorized query. |
| Prepare controller text | [Connections](../../src/connections/connections.blood), [group actions](../../src/groups/group_roles.blood), [service replies](../../src/client/client_services.blood) and [file decisions](../../src/files/file_actions.blood) cover selected forms. Formatting has no remote effect. |
| Apply settings | [Profile and address commands](../../src/profiles/profile_commands.blood) and [chat metadata changes](../../src/chats/metadata_changes.blood) consume supplied results. Native [chat notifications, receipts and favorites](../independent.md#chat-notification-settings) have a separate review outside the 75 generated inputs. A generic acknowledgment needs a follow-up read. |
| Review a connection | [Plans](../independent.md#connection-plans) require an exact link. [Preparation](../independent.md#prepared-connections) covers basic profiles, direct text and public groups. [Decision handles](../independent.md#contact-observations-and-decisions) expire with their lease. [Reconciliation](../independent.md#recovering-direct-contact-decisions) requires a new receiver. |
| Prepare and apply direct text | [Batches](../../src/messages/direct/text_batch.blood) can include a [quote](../../src/messages/direct/text_quote.blood). [Edits](../../src/messages/edits/text_edit.blood) apply a supplied result to one reviewed row. [`decode_send`](../../src/client/client_events.blood) checks one target without writing. |
| Run raw text | The [local allowlist](../independent.md#local-raw-operations) is exhaustive. A template below does not make a command executable in Vena. |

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

**Vena** requires a confirmed missing address. [Creation](../../src/profiles/profile_results.blood) saves the link pending a fresh read.

## APIDeleteMyAddress

[L27](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L27) · Network usage background · `userId: int` (int64)

`/_delete_address {userId}`

Returns [userContactLinkDeleted](messages.md#response-usercontactlinkdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_user_address`](helpers.md#addresses)

**Vena** checks the [returned user](../../src/profiles/profile_results.blood) without a public address before saving deletion.

## APIShowMyAddress

[L39](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L39) · Network usage no · `userId: int` (int64)

`/_show_address {userId}`

Returns [userContactLink](messages.md#response-usercontactlink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_user_address`](helpers.md#addresses)

**Vena** accepts a [full address record](../../src/profiles/address_fields.blood) or the specific outer missing-link error. A missing result immediately after creation cannot clear the saved link.

## APISetProfileAddress

[L51](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L51) · Network usage interactive · `userId: int` (int64) · `enable: bool`

`/_profile_address {userId} {switch:enable}`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_profile_address`](helpers.md#addresses)

**Vena** [prefers the short link](../../src/profiles/profile_commands.blood) when enabling. An unchanged toggle yields a zero summary.

## APISetUserDomain

Vena [checks supplied domain changes](../independent.md#user-domain-changes) through the profile API. It never resolves a name or verifies ownership.

[L64](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L64) · Network usage interactive · `userId: int` (int64) · `simplexDomain?: str`

`/_set domain {userId}[ {simplexDomain}]`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APISetAddressSettings

[L77](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L77) · Network usage interactive · `userId: int` (int64) · `pqRatchet?: bool` · `settings: AddressSettings` → [AddressSettings](records.md#addresssettings)

`/_address_settings {userId}[ pq_ratchet={switch:pqRatchet}] {json:settings}`

Returns [userContactLinkUpdated](messages.md#response-usercontactlinkupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_address_settings`](helpers.md#addresses)

**Vena** checks [business, incognito, chat layout and supported reply fields](../../src/profiles/address_fields.blood) against the supplied address. [Structured replies](../independent.md#address-auto-replies) cover eight message types including [public group and channel cards](../independent.md#welcome-chat-cards). [Raw preparation](../../src/commands/raw_profile.blood) binds the receiver, account and optional switch. Unfamiliar preview content requires an independent review. Repeated settings preserve the original number tokens.

## APISendMessages

**Vena** checks a [single prepared share](../independent.md#sending-a-prepared-share) against its supplied send result. [Mixed direct batches](../independent.md#mixed-direct-batches-with-cards) can include separately reviewed cards and one quote. A [live share](../independent.md#initial-live-chat-cards) uses one reviewed body and defers the send deadline. [Card replies](../independent.md#direct-card-replies) require a reviewed quote source and a clock. An optional [per-message TTL](../independent.md#direct-card-timers) requires enabled contact timing. Image, video and web link replies can [quote a shared card as text](../independent.md#rendered-chat-link-quotes). Text, file and voice replies retain [the full card](../independent.md#full-chat-link-quotes). Vena prepares [direct text batches](../independent.md#direct-text-batches) with [one optional text, link, chat card or media quote](../independent.md#quoted-direct-replies) and an optional [positive TTL](../independent.md#timed-direct-messages). [Live text](../independent.md#live-direct-text), [link](../independent.md#live-direct-links) and [attachment sends](../independent.md#live-direct-attachment-captions) accept one direct item with a deferred sent deadline. `apply_text` saves only complete matching [results](messages.md#response-newchatitems). [Partial reconciliation](../independent.md#partial-direct-results) requires explicit error pairing and a unique match. [Private support text](../independent.md#private-support) requires a reviewed roster and checks the full scope on each result. A [separate attachment path](../independent.md#outgoing-attachments) handles batches of files, images, video and voice with an exact direct, group or support target. [Forwarding by file ID](../independent.md#forwarding-by-file-id) reuses a reviewed original for a new send without attribution. [File and image shortcuts](../independent.md#file-and-image-shortcuts) produce a single direct or ordinary group attachment with an empty caption. Direct attachments support one quoted reply and explicit or inherited timers. [Mixed batches](../independent.md#mixed-message-batches) combine text and media in direct chats, [ordinary groups](../independent.md#ordinary-group-sends) and reviewed support threads. [Direct](../independent.md#outgoing-direct-links) and [ordinary group links](../independent.md#outgoing-group-link-previews) accept supplied previews with optional page, image or video content. [Direct extensions](../independent.md#direct-preview-extensions) require the complete content object. Ordinary group text, links and media require a fresh member list and separate checks for voice, other files and restricted links. [Raw preparation](../../src/commands/raw_messages.blood) requires separate approval of every file. [Partial attachment results](../independent.md#partial-attachment-results) need a paired error list. [Composed mentions](../independent.md#composing-group-mentions) bind up to three selected members per ordinary or public group item. [Public groups and channels](../independent.md#posting-to-public-groups-and-channels) require a sender choice. Vena supports the signing request flag and checks supplied status. Signature generation and verification, live group sends, and network submission remain open. [Note creation](../independent.md#local-notes) shares the batch checks and uses the separate native `APICreateChatItems` command.

[L94](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L94) · Network usage background · `sendRef: ChatRef` → [ChatRef](records.md#chatref) · `liveMessage: bool` · `ttl?: int` (int) · `signMessages: bool` · `composedMessages: list[ComposedMessage]` (non-empty) → [ComposedMessage](records.md#composedmessage)

`/_send {ref:sendRef}[ live=on?liveMessage][ ttl={ttl}][ sign=on?signMessages] json {json:composedMessages}`

Returns [newChatItems](messages.md#response-newchatitems), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_send_messages`](helpers.md#messages-and-files)

## APIUpdateChatItem

**Vena** supports [live direct text](../independent.md#live-direct-text), [live preview changes](../independent.md#live-direct-links), [live captions](../independent.md#live-direct-attachment-captions) and [non-live edits of eligible outgoing direct text](../independent.md#direct-text-edits), including a reply with its original quote. [Direct chat card edits](../independent.md#direct-chat-card-edits) require a prepared share for an outgoing replacement card and an explicit review for a received one. [Live replacements](../independent.md#live-direct-card-edits) use `live=on` to continue and omit it to finish. The outgoing share result requires `apply_edit_at`. [Recovery without an original](../independent.md#recovering-direct-card-edits) pairs the supplied update with an independent item read. [Active cards](../independent.md#recovering-live-chat-cards) require explicit limits and matching live and edited flags. [Direct link edits](../independent.md#direct-link-edits) can change the preview alone or switch between text and a link while preserving the original quote. [Sent direct captions](../independent.md#direct-attachment-captions) require a current clock and the same transfer, kind, preview and duration. A supplied result must match the requested operation and reviewed row. [Previous bodies](../independent.md#retained-edit-history) survive reopen. [Editable notes](../independent.md#note-edits-and-versions) allow text or caption changes without a direct age window. The original media must match. [Ordinary group edits](../independent.md#ordinary-group-edits) cover original sent text, [links](../independent.md#sent-group-link-edits) and captions with a reviewed actor, shared ID and exact mentions. A live continuation or finalization requires `chatItemUpdated` even for unchanged text. Private support and public post changes, live group edits and network submission remain open.

[L110](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L110) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64) · `liveMessage: bool` · `updatedMessage: UpdatedMessage` → [UpdatedMessage](records.md#updatedmessage)

`/_update item {ref:chatRef} {chatItemId}[ live=on?liveMessage] json {json:updatedMessage}`

Returns [chatItemUpdated](messages.md#response-chatitemupdated), [chatItemNotChanged](messages.md#response-chatitemnotchanged), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_chat_item`](helpers.md#messages-and-files)

## APIDeleteChatItem

**Vena** prepares [direct text, link and attachment deletion](../independent.md#direct-deletion). Supplied results can remove or mark rows and identify missing IDs. A [marked link](../independent.md#deleting-direct-links) retains its preview and saved reactions. [Shared chat cards](../independent.md#deleting-direct-chat-cards) require matching profiles and owner fields on both copies. A mark stops unfinished local jobs and keeps the latest caption. Removal retires the item and any file ID. The history mode fails for a direct chat. [Folder removal](../independent.md#note-removal) is permanent under every SDK token. Use `prepare_note_removal` to explicitly select a mode other than `internal`. [Group sender deletion](../independent.md#deleting-sent-group-text) accepts a broadcast on a reviewed ordinary group send.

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

**Vena** prepares [direct reactions](../independent.md#direct-reactions) on text, web links, [shared chat cards](../../src/messages/links/chat_reaction_tests.blood) and attachments with caller-supplied permission. It validates the returned actor, message, quote, any card, link preview or file metadata, emoji and counts. An [incoming reaction](../../src/messages/direct/received_reaction.blood) uses a separate receiver review. [A delayed event](../independent.md#checking-delayed-direct-reactions) can be checked against an independent current item. [Reactions on earlier cards](../independent.md#reactions-on-earlier-chat-cards) require a unique full match in stamped history. Vena checks an earlier live card using `.SavedLive`, including the phase and timer for that revision. [Ordinary group text](../independent.md#reactions-to-ordinary-group-text), [web links](../independent.md#reactions-to-ordinary-group-web-links) and [attachments](../independent.md#reactions-to-ordinary-group-attachments) require the group setting, membership and the original author. A link must retain its saved preview, visible text and any quote. An attachment must match the caption, media and transfer. A local reaction may refresh group totals.

[L152](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L152) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64) · `add: bool` · `reaction: MsgReaction` → [MsgReaction](variants.md#msgreaction)

`/_reaction {ref:chatRef} {chatItemId} {switch:add} {json:reaction}`

Returns [chatItemReaction](messages.md#response-chatitemreaction), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_chat_item_reaction`](helpers.md#messages-and-files)

## APIShareMyAddress

[L167](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L167) · Network usage no · `toSendRef: ChatRef` → [ChatRef](records.md#chatref)

`/_share address {ref:toSendRef}`

Vena checks the current address, short link and [destination scope](../independent.md#preparing-cards-for-groups). The supplied response omits the destination.

Returns [chatMsgContent](messages.md#response-chatmsgcontent)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIShareChatMsgContent

[L179](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L179) · Network usage no · `shareChatRef: ChatRef` → [ChatRef](records.md#chatref) · `toSendRef: ChatRef` → [ChatRef](records.md#chatref)

`/_share chat content {ref:shareChatRef} {ref:toSendRef}`

Vena checks the public source separately from the [group or support destination](../independent.md#preparing-cards-for-groups). The native command prepares content only.

Returns [chatMsgContent](messages.md#response-chatmsgcontent)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ReceiveFile

**Vena** checks [relay consent and the local destination](../../src/files/file_actions.blood) for a journaled offer. [Timed direct offers](../../src/files/file_timing.blood) require a supplied clock. The [transient formatter](../../src/files/incoming_file.blood) exposes encryption and inline switches for untimed offers without a journal entry. Neither starts a transfer.

[L195](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L195) · Network usage no · `fileId: int` (int64) · `userApprovedRelays: bool` · `storeEncrypted?: bool` · `fileInline?: bool` · `filePath?: str`

`/freceive {fileId}[ approved_relays=on?userApprovedRelays][ encrypt={switch:storeEncrypted}][ inline={switch:fileInline}][ {filePath}]`

Returns [rcvFileAccepted](messages.md#response-rcvfileaccepted), [rcvFileAcceptedSndCancelled](messages.md#response-rcvfileacceptedsndcancelled), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_receive_file`](helpers.md#messages-and-files)

## CancelFile

**Vena** marks [cancellation pending](../../src/files/file_actions.blood) before exposing command text. It checks the matching [sent or received result](../../src/files/file_events.blood) separately. A failed command or lost reply still requires reconciliation.

[L211](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L211) · Network usage background · `fileId: int` (int64)

`/fcancel {fileId}`

Returns [sndFileCancelled](messages.md#response-sndfilecancelled), [rcvFileCancelled](messages.md#response-rcvfilecancelled), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_cancel_file`](helpers.md#messages-and-files)

## APIAddMember

[L226](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L226) · Network usage interactive · `groupId: int` (int64) · `contactId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_add #{groupId} {contactId} {memberRole}`

Returns [sentGroupInvitation](messages.md#response-sentgroupinvitation), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_add_member`](helpers.md#groups-and-links)

**Vena** checks the [contact and target](../../src/groups/invitations/group_invitations.blood), including a supplied shared group when required. A [matched result](../../src/groups/invitations/invitation_results.blood) saves the association and requires a new member list.

## APIAddMemberViaGroup

[L240](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L240) · Network usage interactive · `groupId: int` (int64) · `viaGroupId: int` (int64) · `groupMemberId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_add #{groupId} #{viaGroupId} {groupMemberId} {memberRole}`

Returns [sentGroupInvitationViaGroup](messages.md#response-sentgroupinvitationviagroup), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_add_member_via_group`](helpers.md#groups-and-links)

**Vena** checks both [reviewed groups](../independent.md#group-invitations-and-membership) and the source member's connection. The returned member has a separate identity in the target.

## APIJoinGroup

[L255](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L255) · Network usage interactive · `groupId: int` (int64)

`/_join #{groupId}`

Returns [userAcceptedGroupSent](messages.md#response-useracceptedgroupsent), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_join_group`](helpers.md#groups-and-links)

**Vena** requires a [registered invitation](../../src/groups/invitations/incoming_invitation.blood) and a fresh host observation. A [matching acceptance](../../src/groups/invitations/group_transition.blood) preserves the reviewed notification setting. The [native named aliases](../independent.md#joining-by-local-name) can request mute separately. The actor still needs active membership for group actions.

## APIAcceptMember

[L267](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L267) · Network usage background · `groupId: int` (int64) · `groupMemberId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_accept member #{groupId} {groupMemberId} {memberRole}`

Returns [memberAccepted](messages.md#response-memberaccepted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_accept_member`](helpers.md#groups-and-links)

**Vena** checks [roster authority](../../src/groups/group_roles.blood) and [distinguishes pending review](../../src/groups/member_results.blood) from admission. The same response handler covers role changes, blocking and removals below.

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

**Vena** checks [pending group and support work](../../src/groups/invitations/group_transition.blood) before accepting a departure. Public history remains available. Leaving revokes [private support access](../independent.md#private-support). [Channel relay departure](../independent.md#channel-relay-management) also requires the supplied rejected status.

## APIListMembers

[L335](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L335) · Network usage no · `groupId: int` (int64)

`/_members #{groupId}`

Returns [groupMembers](messages.md#response-groupmembers), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_members`](helpers.md#groups-and-links)

**Vena** [reviews a supplied list](../../src/groups/roster_reads.blood) against an existing public group. The local [raw executor](../../src/commands/raw_commands.blood) reads only the saved review. A complete list under a bound user can also populate [session-only support summaries](../../src/groups/support/support_review.blood). Vena uses a fresh list to confirm [personal member settings](../independent.md#personal-member-settings). The setting command belongs to the native parser.

## APICreateMemberContact

[L347](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L347) · Network usage interactive · `groupId: int` (int64) · `groupMemberId: int` (int64)

`/_create member contact #{groupId} {groupMemberId}`

Returns [newMemberContact](messages.md#response-newmembercontact), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_member_contact`](helpers.md#users-and-member-contacts)

**Vena** reserves this numeric command for a [member message](../independent.md#member-contact-shortcuts) only when the chosen peer has no direct contact. An existing contact uses `APISendMessages`.

**Vena** [reserves creation](../../src/groups/member_contacts/member_chat.blood) against the bound user, group and member. The [response](../../src/groups/member_contacts/member_chat_results.blood) contains the previous member record. Check the assignment against a fresh roster and direct inspection before sending.

## APISendMemberContactInvitation

[L360](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L360) · Network usage background · `contactId: int` (int64) · `msgContent_?: MsgContent` → [MsgContent](variants.md#msgcontent)

`/_invite member contact @{contactId}[ json {json:msgContent_}]`

Returns [newMemberContactSentInv](messages.md#response-newmembercontactsentinv), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_send_member_contact_invitation`](helpers.md#users-and-member-contacts)

**Vena** checks the [new contact](../independent.md#member-contact-shortcuts) against a fresh roster and an independent inspection before continuing the named message.

**Vena** [formats no message or structured content](../../src/groups/member_contacts/member_message.blood) and also accepts the helper's plain text form. [Separate raw review](../independent.md#member-invitation-cards) checks the chosen message before reservation. A sent result checks both chats and the member. It contains no message echo. The [core handler](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3433-L3447) sends before recording the flag, so a false flag cannot clear an unresolved attempt. A [crossed invitation](../independent.md#crossed-member-invitations) invalidates the outstanding reply and requires a separate inspection.

## APINewGroup

[L373](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L373) · Network usage no · `userId: int` (int64) · `incognito: bool` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_group {userId}[ incognito=on?incognito] {json:groupProfile}`

Returns [groupCreated](messages.md#response-groupcreated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_new_group`](helpers.md#groups-and-links)

**Vena** [checks the supplied creation result](../../src/groups/group_creation.blood) against the active user, creator profile and ordinary group settings. The [core](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L4363-L4372) creates a different member profile when incognito is enabled. Public group metadata needs a separate operation.

## APINewPublicGroup

[L387](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L387) · Network usage interactive · `userId: int` (int64) · `incognito: bool` · `relayIds: list[int]` (int64, non-empty) · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_public group {userId}[ incognito=on?incognito] {csv:relayIds} {json:groupProfile}`

Returns [publicGroupCreated](messages.md#response-publicgroupcreated), [publicGroupCreationFailed](messages.md#response-publicgroupcreationfailed), [chatCmdError](messages.md#response-chatcmderror)

**Vena** checks [the creator, link and ordered relay rows](../../src/channels/public_group_creation.blood). A failure report cannot register a chat. A separate member list is required before channel actions.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIGetGroupRelays

[L402](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L402) · Network usage no · `groupId: int` (int64)

`/_get relays #{groupId}`

Returns [groupRelays](messages.md#response-grouprelays), [chatCmdError](messages.md#response-chatcmderror)

**Vena** checks [relay summaries](../../src/channels/channel_relays.blood) against the current roster. Only the owner sees selected settings.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIAddGroupRelays

[L414](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L414) · Network usage interactive · `groupId: int` (int64) · `relayIds: list[int]` (int64, non-empty)

`/_add relays #{groupId} {csv:relayIds}`

Returns [groupRelaysAdded](messages.md#response-grouprelaysadded), [groupRelaysAddFailed](messages.md#response-grouprelaysaddfailed), [chatCmdError](messages.md#response-chatcmderror)

**Vena** compares [the complete result](../../src/channels/relay_addition.blood) with the reviewed owner link, prior relay list and requested IDs. After an error or a reported missing reply, refresh before attempting another addition.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIAllowRelayGroup

[L427](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L427) · Network usage background · `groupId: int` (int64)

`/_relay allow #{groupId}`

Returns [relayGroupAllowed](messages.md#response-relaygroupallowed), [chatCmdError](messages.md#response-chatcmderror)

**Vena** requires a [rejected relay that has left](../../src/channels/relay_allowance.blood). A reported inactive status does not restore membership.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIUpdateGroupProfile

[L439](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L439) · Network usage background · `groupId: int` (int64) · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

`/_group_profile #{groupId} {json:groupProfile}`

Returns [groupUpdated](messages.md#response-groupupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_group_profile`](helpers.md#groups-and-links)

**Vena** requires an active owner and [compares the requested profile](../../src/groups/group_update.blood) with `toGroup.groupProfile`, effective preferences and the reviewed original. The event of the same name uses a different signature field. [Public replacements](../independent.md#channel-profile-updates) require the same public identity and link. The separate access command is core-only. [Group shortcuts](../independent.md#group-feature-shortcuts) submit this update after comparing the unique local name, owner and intended profile. Switches expand all 14 preferences. Layout and admission preserve existing omissions.

## APIVerifyGroupDomain

[L452](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L452) · Network usage interactive · `groupId: int` (int64)

`/_verify domain #{groupId}`

Returns [groupDomainVerified](messages.md#response-groupdomainverified)

**Vena** prepares the [domain request](../../src/channels/channel_queries.blood) and compares a supplied report to the reviewed group, link and claim. It performs no domain verification.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APICreateGroupLink

[L467](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L467) · Network usage interactive · `groupId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_create link #{groupId} {memberRole}`

Returns [groupLinkCreated](messages.md#response-grouplinkcreated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_group_link`](helpers.md#groups-and-links)

**Vena** checks the [active administrator or owner](../../src/groups/links/group_links.blood) of an ordinary group, initial role, group and returned invitation. The [raw form](raw.md) can omit the role and defaults to member.

## APIGroupLinkMemberRole

[L480](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L480) · Network usage no · `groupId: int` (int64) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

`/_set link role #{groupId} {memberRole}`

Returns [groupLink](messages.md#response-grouplink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_group_link_member_role`](helpers.md#groups-and-links)

**Vena** requires a current link and admin or owner authority in an ordinary group. Only a reviewed owner can manage the advertised channel link. The [result](../../src/groups/links/group_link_results.blood) must preserve the link identity, database number, short string and flags.

## APIDeleteGroupLink

[L493](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L493) · Network usage background · `groupId: int` (int64)

`/_delete link #{groupId}`

Returns [groupLinkDeleted](messages.md#response-grouplinkdeleted), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_group_link`](helpers.md#groups-and-links)

**Vena** records [pending confirmation](../independent.md#group-links) because the response omits the link identifier. Inspect again to observe absence or a surviving link. Report [a lost reply](../../src/groups/links/group_link_errors.blood) before any retry.

## APIGetGroupLink

[L505](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L505) · Network usage no · `groupId: int` (int64)

`/_get link #{groupId}`

Returns [groupLink](messages.md#response-grouplink), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_group_link`](helpers.md#groups-and-links)

**Vena** checks [the link record](records.md#grouplink), including replacement after deletion. A matching [store error](../../src/groups/links/group_link_errors.blood) can establish absence on this request. Other errors preserve uncertainty. On a [conflict](../independent.md#group-links), refresh the affected observations and inspect again.

## APIAddContact

[L520](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L520) · Network usage interactive · `userId: int` (int64) · `incognito: bool`

`/_connect {userId}[ incognito=on?incognito]`

Returns [invitation](messages.md#response-invitation), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_link`](helpers.md#connections)

## APIConnectPlan

**Vena** covers three resolve modes and [all nested plan states](../../src/connections/connection_plan_tests.blood). [Name plans](../independent.md#reported-name-plans) have a separate read-only result. Either request accepts a [supplied owner signature](../independent.md#link-owner-reports). Preparation requires an unsigned literal match. No independent resolution or signature verification runs here.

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

**Vena** checks [short-link contact and group data](../../src/connections/link_preparation.blood) against an explicitly supplied successful plan. [Contact profiles](../independent.md#prepared-contact-profiles) have distinct invitation, address and business-group result checks for [eight welcome types](../independent.md#prepared-welcome-messages) and [reported badges](../independent.md#contact-badge-observations). Ordinary group links support [rich profiles](../../src/groups/group_profile.blood). [Contact domain claims](../independent.md#contact-domain-claims) and [welcome cards](../independent.md#welcome-chat-cards) are checked separately. A welcome web preview with unfamiliar content requires the separately supplied original object. [Complete preparation](../independent.md#complete-prepared-chats) also checks initial user preferences and timer selection. Vena omits the verified domain option. Badge and domain verification remain open.

[L584](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L584) · Network usage no · `userId: int` (int64) · `connLink: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `verifiedDomain?: str` · `contactSLinkData: ContactShortLinkData` → [ContactShortLinkData](records.md#contactshortlinkdata)

`/_prepare contact {userId} {link:connLink}[ domain={verifiedDomain}] {json:contactSLinkData}`

Returns [newPreparedChat](messages.md#response-newpreparedchat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIPrepareGroup

**Vena** checks [ordinary group profiles](../../src/groups/group_profile.blood) and [public link data](../independent.md#prepared-public-links). It compares the direct setting, public identity, relay mode, optional public count and welcome direction. Advertised relay tokens stay outside the command. [Complete results](../independent.md#complete-prepared-chats) require the planned user and nested membership records. Verified domains remain unavailable.

[L599](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L599) · Network usage no · `userId: int` (int64) · `connLinkContact: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `direct: bool` · `verifiedDomain?: str` · `groupSLinkData: GroupShortLinkData` → [GroupShortLinkData](records.md#groupshortlinkdata)

`/_prepare group {userId} {link:connLinkContact}[ direct=off?!direct][ domain={verifiedDomain}] {json:groupSLinkData}`

Returns [newPreparedChat](messages.md#response-newpreparedchat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIConnectPreparedContact

Vena checks [structured first messages](../independent.md#prepared-connections) and exact raw commands before observing a start. A message event arrives separately.

[L615](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L615) · Network usage interactive · `contactId: int` (int64) · `incognito: bool` · `msgContent_?: MsgContent` → [MsgContent](variants.md#msgcontent)

`/_connect contact @{contactId}[ incognito=on?incognito][ json {json:msgContent_}]`

Returns [startedConnectionToContact](messages.md#response-startedconnectiontocontact), [contactAlreadyExists](messages.md#response-contactalreadyexists), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIConnectPreparedGroup

Vena rejects a [first message](../../src/connections/connection_message_tests.blood) for a group already known to use relays. The pinned core ignores that field on the relay route.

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

**Vena** binds [acceptance and rejection](../../src/contacts/contact_requests.blood) to a reviewed direct request. [Review by name](../independent.md#contact-requests-by-name) also resolves to the selected numeric ID. New contacts must retain the reviewed profile name and any known local name. A separate matching connected event is required for explicit registration. [Business acceptance](../independent.md#incoming-business-requests) arrives through a different event with no request ID. [Complete reads](../../src/contacts/complete_decision_tests.blood) check request previews, supplied contacts and the incognito profile on the connected event. A [prior incognito connection](../../src/contacts/decision_profile_tests.blood) retains its profile ID across recovery.

[L658](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L658) · Network usage interactive · `contactReqId: int` (int64)

`/_accept {contactReqId}`

Returns [acceptingContactRequest](messages.md#response-acceptingcontactrequest), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_accept_contact_request`](helpers.md#connections)

## APIRejectContact

**Vena** checks the rejection receipt against the [saved reservation](../../src/contacts/contact_decision_state.blood). A [named rejection](../independent.md#contact-requests-by-name) also checks the local name on the original lease. The generated command omits `notify`. A missing contact in a later list cannot confirm rejection.

[L670](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L670) · Network usage no · `contactReqId: int` (int64) · `notify: bool`

`/_reject {contactReqId}`

Returns [contactRequestRejected](messages.md#response-contactrequestrejected), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_reject_contact_request`](helpers.md#connections)

## APIListContacts

Vena offers [projected and complete contact lists](../independent.md#contact-observations-and-decisions). Neither grants chat access.

**Vena** reads [contact lists and registered contact details](../../src/contacts/contact_reads.blood) without changing chat authorization. A [separately paired list](../../src/contacts/contact_recovery.blood) can record a ready contact for an outstanding acceptance.

[L686](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L686) · Network usage no · `userId: int` (int64)

`/_contacts {userId}`

Returns [contactsList](messages.md#response-contactslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_contacts`](helpers.md#chats-and-custom-data)

## APIListGroups

[L698](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L698) · Network usage no · `userId: int` (int64) · `contactId_?: int` (int64) · `search?: str`

`/_groups {userId}[ @{contactId_}][ {search}]`

Returns [groupsList](messages.md#response-groupslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_groups`](helpers.md#chats-and-custom-data)

**Vena** projects [group lists](../../src/chats/metadata_reads.blood) without granting access. Saving the user's membership requires an explicit registered group.

## APIGetChats

**Vena** prepares the [last-page request](../../src/commands/raw_chat_list.blood) for the active user with explicit count, optional pending connections and a filter or search query. [Local reads](../independent.md#chat-lists-and-shortcuts) use registered chats only. [Supplied results](../../src/engine/chat_list.blood) also support request and connection previews. A paired `chatErrors` event must contain store errors within the approved page size.

[L712](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L712) · Network usage no · `userId: int` (int64) · `pendingConnections: bool` · `pagination?: PaginationByTime` → [PaginationByTime](variants.md#paginationbytime) · `query: ChatListQuery` → [ChatListQuery](variants.md#chatlistquery)

`/_get chats {userId}[ pcc=on?pendingConnections][ {time:pagination}] {json:query}`

Returns [apiChats](messages.md#response-apichats), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_chats`](helpers.md#chats-and-custom-data)

## APIGetChat

**Vena** covers all 25 target and pagination pairs in the [formatter and decoder](../../src/engine/history_tests.blood), [engine](../../src/engine/local_history_tests.blood) and [raw path](../../src/commands/raw_commands_tests.blood). [Named history shortcuts](../independent.md#scoped-history-shortcuts) also prepare a last-page request for tail, search and indexed ID reads. Check the [execution restrictions](../local-engine.md#history-selection) before combining scope, search and content. [Complete pages](../../src/engine/history_complete_tests.blood) require the declared fields. Partial observations remain supported. [Reviewed support reads](../../src/groups/support/support_access.blood) also bind user, actor, group settings and the selected member. The [nested checks](../independent.md#history-and-event-records) include [groups and members](../../src/engine/history_group.blood), [contacts](../../src/engine/history_contact.blood), [users and note folders](../../src/engine/history_owner.blood), [message bodies](../../src/engine/item_message.blood), [notices](../../src/engine/item_notice.blood), [files](../../src/engine/item_file.blood) and [page identity](../../src/engine/item_structure_tests.blood).

[L727](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L727) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `contentTag?: MsgContentTag` → [MsgContentTag](variants.md#msgcontenttag) · `chatPagination: ChatPagination` → [ChatPagination](variants.md#chatpagination) · `search?: str`

`/_get chat {ref:chatRef}[ content={contentTag}] {page:chatPagination}[ search={search}]`

Returns [apiChat](messages.md#response-apichat), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_chat`](helpers.md#chats-and-custom-data)

## APIChatItemsRead

[L742](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L742) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemIds: list[int]` (int64, non-empty)

`/_read chat items {ref:chatRef} {csv:chatItemIds}`

Returns [itemsReadForChat](messages.md#response-itemsreadforchat), [chatCmdError](messages.md#response-chatcmderror)

**Vena** checks the exact local scope before changing selected [read markers](../../src/engine/local_history.blood). The [group result](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L1337-L1348) lacks a support scope. A [whole-thread support read](../independent.md#private-support-results) uses a separate core command and checks the returned member. The separate [account and chat operations](../independent.md#account-and-chat-read-state) are native commands outside this generated template.

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIContactInfo

Vena checks [associated statistics and custom profiles](../../src/contacts/complete_contact_reads_tests.blood) in complete detail reads. A fresh read can observe a changed contact.

[L755](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L755) · Network usage no · `contactId: int` (int64)

`/_info @{contactId}`

Returns [contactInfo](messages.md#response-contactinfo), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

**Vena** can [refresh inherited permissions](../independent.md#refreshing-inherited-permissions) for a registered contact using a supplied result bound to the reviewed contact and active profile. A [contact default](../independent.md#refreshing-inherited-permissions) must agree with its source. Incognito defaults require the saved private connection.

## APIGetChatItemInfo

**Vena** checks [shared chat cards](../independent.md#direct-chat-card-details) and uses a separate current item for [delayed reactions](../independent.md#checking-delayed-direct-reactions), including [several choices](../independent.md#checking-several-delayed-reactions), [live items](../independent.md#reactions-while-composing), [earlier text](../independent.md#reactions-on-earlier-text), [previews, captions and drafts](../independent.md#reactions-on-earlier-previews-captions-and-drafts) and [forwarded copies](../independent.md#reactions-on-forwarded-copies). For [missing received messages](../independent.md#recovering-messages-from-peer-reactions) the caller chooses verification or recovery after requesting current details. It reads [supplied versions for direct text](../independent.md#direct-item-versions), [link versions](../independent.md#direct-link-edits), [direct attachment captions](../independent.md#direct-attachment-captions) and [note bodies and captions](../independent.md#note-edits-and-versions). [Explicit recording](../../src/messages/edits/direct_history.blood) checks observed bodies before filling missing history. Text-only versions retain known previews. A [missing direct link](../../src/messages/links/missing_link_edit_tests.blood) requires two matching observations of the full current message. [Reading a forwarded original](../../src/messages/forwarding/forward_info.blood) needs both chats and a matching identity. An [incoming forward with only a report](../independent.md#incoming-forwarded-cards) permits no original lookup. A [direct link copy](../independent.md#forwarding-direct-links) or [forwarded chat card](../independent.md#originals-of-forwarded-cards) keeps its full version after the source changes. [Copies in ordinary groups](../independent.md#forwarding-direct-links-into-ordinary-groups) also carry any supplied member statuses. [Group mentions](../independent.md#forwarding-group-mentions) must match the original binding, including after a display name change. A direct, [public group or channel](../independent.md#forwarding-from-public-groups-and-channels) or [ordinary group original](../independent.md#forwarding-from-ordinary-groups) can have a [copy in a local folder](../independent.md#forwarding-notes). [Forwarded media](../independent.md#forwarded-media-originals) also require an original transfer ID in the saved fingerprint. The result includes both rows and the copy’s server count. A [sent group read](../independent.md#ordinary-group-item-details) checks one synthetic version for an unedited item or the full history of a reviewed edit and decodes optional per-member observations. Received group reads require an independently selected author and omit member delivery statuses. [Named item details](../independent.md#item-details-by-message-prefix) resolve a unique literal prefix before formatting the numeric request. [Direct edit checks](../independent.md#checking-delayed-direct-edits) bind a separate event to the stored row, contact and clock. [Missing direct edits](../independent.md#direct-edits-without-a-local-original) require matching contact and item observations before insertion. [Received group checks](../independent.md#checking-delayed-group-edits) pair a supplied update with the latest item and ordered versions. [Received group links](../independent.md#received-group-link-edits) retain known previews and distinguish unseen text projections. [Missing group originals](../independent.md#group-edits-without-a-local-original) require two matching observations of the same member, item, current mentions and any media. [Group link recovery](../independent.md#recovering-group-link-edits) checks the full current preview separately from the rendered versions. Recovery of [direct](../independent.md#recovering-direct-captions) and [group captions](../independent.md#recovering-group-captions) requires an explicit file limit when the item includes an invitation. [Raw preparation](../../src/commands/raw_forward.blood) requires a current receiver. The raw local query returns only the stored row.

[L767](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L767) · Network usage no · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatItemId: int` (int64)

`/_get item info {ref:chatRef} {chatItemId}`

Returns [chatItemInfo](messages.md#response-chatiteminfo), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIDeleteChat

[L780](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L780) · Network usage background · `chatRef: ChatRef` → [ChatRef](records.md#chatref) · `chatDeleteMode: ChatDeleteMode` → [ChatDeleteMode](variants.md#chatdeletemode)

`/_delete {ref:chatRef} {delete:chatDeleteMode}`

Returns [contactDeleted](messages.md#response-contactdeleted), [contactConnectionDeleted](messages.md#response-contactconnectiondeleted), [groupDeletedUser](messages.md#response-groupdeleteduser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_chat`](helpers.md#chats-and-custom-data)

**Vena** checks [all three direct modes, groups and native pending connections](../independent.md#chat-deletion-modes) against independently selected targets. A group or pending connection always undergoes full removal. See [the SDK guide](../guide.md#delete-a-chat).

**Vena** handles native [chat clearing](../independent.md#clearing-chat-history) separately. `/_clear chat` has its own `chatCleared` response. It does not set `chatDeleted`, remove a contact or delete a group.

## APISetGroupCustomData

[L793](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L793) · Network usage no · `groupId: int` (int64) · `customData?: dict[str, object]`

`/_set custom #{groupId}[ {json:customData}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_group_custom_data`](helpers.md#chats-and-custom-data)

**Vena** requires a public group, a current membership observation and a [matching read after success](../../src/chats/metadata_changes.blood).

## APISetContactCustomData

[L806](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L806) · Network usage no · `contactId: int` (int64) · `customData?: dict[str, object]`

`/_set custom @{contactId}[ {json:customData}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_contact_custom_data`](helpers.md#chats-and-custom-data)

**Vena** checks the [reviewed contact](../../src/chats/metadata_changes.blood) again after acknowledgment. Clearing differs from saving `{}`.

## APISetUserAutoAcceptMemberContacts

[L819](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L819) · Network usage no · `userId: int` (int64) · `onOff: bool`

`/_set accept member contacts {userId} {switch:onOff}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_auto_accept_member_contacts`](helpers.md#chats-and-custom-data)

**Vena** checks the active user and [confirms the requested switch](../../src/profiles/profile_accept.blood) in a fresh roster. [Complete confirmation](../independent.md#complete-profile-results) also checks inactive rows.

## APISetUserAutoAcceptGroupInvitations

**Vena** uses the same [confirmation read](../../src/profiles/profile_accept.blood) for this switch. The generated command has no dedicated Python helper.

[L832](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L832) · Network usage no · `userId: int` (int64) · `onOff: bool`

`/_set accept group invitations {userId} {switch:onOff}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ShowActiveUser

[L848](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L848) · Network usage no · No fields

`/user`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_get_active_user`](helpers.md#users-and-member-contacts)

**Vena** checks the [active result](../independent.md#read-users) against local selection. Only the exact outer no-active-user error represents absence on first use. [Profile display](../independent.md#profile-and-image-reads) uses different native tags.

## CreateActiveUser

[L860](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L860) · Network usage no · `newUser: NewUser` → [NewUser](records.md#newuser)

`/_create user {json:newUser}`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_create_active_user`](helpers.md#users-and-member-contacts)

**Vena** prepares the [helper defaults](../../src/users/user_creation.blood) with an optional [profile](../independent.md#create-or-select-a-profile) including descriptions, image, preferences and peer type. A matching success adds an active ID while stopped. Native provisioning remains open.

## ListUsers

[L872](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L872) · Network usage no · No fields

`/users`

Returns [usersList](messages.md#response-userslist), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_list_users`](helpers.md#users-and-member-contacts)

**Vena** checks the [complete provisioned roster](../../src/users/user_reads.blood) and limits inactive hidden entries to their local user ID. Each entry must contain exactly `user` and `unreadCount`. Supplied optional fields are validated before returning the list. A fresh directory also verifies the native [receipt defaults](../independent.md#receipt-defaults) commands. The five setters have no generated Python command. The native [account mute and unmute](../independent.md#user-notification-settings) review also uses this list to identify the acting and selected users.

## APISetActiveUser

[L884](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L884) · Network usage no · `userId: int` (int64) · `viewPwd?: str`

`/_user {userId}[ {json:viewPwd}]`

Returns [activeUser](messages.md#response-activeuser), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_active_user`](helpers.md#users-and-member-contacts)

**Vena** requires the [reviewed target and next active order](../../src/users/user_activation.blood) in a supplied success. A receiver blocks switching. The formatter accepts a view password. Vena cannot verify it.

## APIDeleteUser

[L897](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L897) · Network usage background · `userId: int` (int64) · `delSMPQueues: bool` · `viewPwd?: str`

`/_delete user {userId} del_smp={switch:delSMPQueues}[ {json:viewPwd}]`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_delete_user`](helpers.md#users-and-member-contacts)

**Vena** prepares [approved removals](../independent.md#remove-a-local-profile) and verifies the surviving roster before local changes. The queue flag is formatted only. An [optional staged change](../independent.md#recovering-a-user-change) can reconcile a creation, selection or removal after restart. When every surviving profile is hidden, no active user is selected.

## APIUpdateProfile

[L911](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L911) · Network usage background · `userId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

`/_profile {userId} {json:profile}`

Returns [userProfileUpdated](messages.md#response-userprofileupdated), [userProfileNoChange](messages.md#response-userprofilenochange), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_update_profile`](helpers.md#users-and-member-contacts)

**Vena** [records the changed profile](../../src/profiles/profile_results.blood) even on partial contact delivery. An unchanged profile returns no summary. [Finding stale contacts](../../src/chats/preference_refresh.blood) uses the saved permission sources independently of the summary. [Complete results](../independent.md#complete-profile-results) require the full user and changed contacts. The [display shortcuts](../independent.md#profile-and-image-reads) cannot apply a profile change. The native [bot menu shortcuts](../independent.md#bot-command-shortcuts) prepare this explicit update after checking the selected menu and bot type. [User feature shortcuts](../independent.md#user-feature-shortcuts) also use this operation. The timer shortcut clears any account duration.

## APISetContactPrefs

[L924](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L924) · Network usage background · `contactId: int` (int64) · `preferences: Preferences` → [Preferences](records.md#preferences)

`/_set prefs @{contactId} {json:preferences}`

Returns [contactPrefsUpdated](messages.md#response-contactprefsupdated), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [`api_set_contact_prefs`](helpers.md#users-and-member-contacts)

**Vena** checks [the old contact and new preferences](../../src/chats/metadata_changes.blood) before updating the local projection. [Contact feature shortcuts](../independent.md#contact-feature-shortcuts) use the same numeric request. A local change preserves peer preferences and existing deadlines.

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

**Vena** [reviews the setter and rollback](../independent.md#network-changes-and-server-lists) against separate supplied reads. No host change is made.

[L995](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L995) · Network usage background · `networkConfig: NetworkConfig` → [NetworkConfig](records.md#networkconfig)

`/_network {json:networkConfig}`

Returns [cmdOk](messages.md#response-cmdok), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## APIGetUserServers

**Vena** [checks the ordered server list](../../src/commands/user_servers.blood) against the requesting receiver and bound profile. It does not contact any server.

[L1007](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1007) · Network usage no · `userId: int` (int64)

`/_servers {userId}`

Returns [userServers](messages.md#response-userservers), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## ConnectRemoteCtrl

**Vena** formats this command and the verification command for [offline review](../independent.md#controller-pairing-review) under one receive lease. The caller supplies all results and decides whether to approve the code.

[L1022](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1022) · Network usage interactive · `remoteInvitation: str`

`/crc {remoteInvitation}`

Returns [remoteCtrlConnecting](messages.md#response-remotectrlconnecting), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)

## VerifyRemoteCtrlSession

[L1034](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L1034) · Network usage no · `sessionCode: str`

`/verify remote ctrl {sessionCode}`

Returns [remoteCtrlConnected](messages.md#response-remotectrlconnected), [chatCmdError](messages.md#response-chatcmderror)

ChatApi · [No dedicated wrapper](helpers.md#commands-without-a-convenience-method)
