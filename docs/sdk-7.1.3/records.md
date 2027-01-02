# Python record fields and Blood projections

[SDK map](README.md) · [Unions and literals](variants.md) · [Commands](commands.md) · [Responses and events](messages.md)

The 715 headings below index the pinned `T` records. A question mark means the key can be absent. All other keys are required by the declaration. Parentheses retain annotations such as integer width, timestamps and nonempty lists. Follow the arrows to nested definitions. Each source link opens the record's first line.

**How Vena uses these records.** Fields outside a projection can remain opaque private JSON. A successful decode does not validate every nested Python record. Treat supplied profile and message content as sensitive.

| Reference records | Current projection |
| --- | --- |
| [User](#user), [ChatInfo_group](#chatinfo_group) and [member support](#groupchatscopeinfo_membersupport) | [History decoding](../../src/engine/history.blood) checks the active user and exact target, including group and member ownership. Local store owner and generation come from the caller's session. [Support results](../independent.md#private-support-results) match the returned group and member with the current roster and [observed counters](#groupsupportchat). |
| [AChat](#achat), [ChatItem](#chatitem) and [NavigationInfo](#navigationinfo) | `HistoryPage` keeps user and chat information, ordered item projections, statistics and optional navigation. `HistoryItem.record` retains the item. Timestamp strings and nested payloads receive partial validation. |
| [User](#user), [UserInfo](#userinfo) and [LocalProfile](#localprofile) | [User records](../../src/users/user_reads.blood) check four numeric IDs, names, signed active order and selected settings. An inactive hidden profile exposes only its local ID. [Profile snapshots](../../src/profiles/profile_state.blood) persist selected fields from an active observation and omit password material. |
| [NewUser](#newuser) and [Profile](#profile) | [Creation](../../src/users/user_creation.blood) uses the helper flags and an optional profile with names, descriptions, image, preferences and peer type. [Profile updates](../../src/profiles/profile_fields.blood) cover descriptions, supported image prefixes, a public link, preference overrides and peer type. [Address records](../../src/profiles/address_fields.blood) retain settings separately. |
| [ChatBotCommand_command](#chatbotcommand_command) and [ChatBotCommand_menu](#chatbotcommand_menu) | [Menu checks](../../src/profiles/profile_fields.blood) bound labels, keywords, parameters and nested lists. The [native shortcuts](../independent.md#bot-command-shortcuts) additionally require a nonempty label and keyword for each command. |
| [SimplePreference](#simplepreference) and [TimedMessagesPreference](#timedmessagespreference) | [User feature shortcuts](../independent.md#user-feature-shortcuts) check the explicit `allow` choice. The timer shortcut clears `ttl`. The [contact choice](../independent.md#refreshing-inherited-permissions) has its own source and duration. |
| [ContactShortLinkData](#contactshortlinkdata), [SimplexDomainClaim](#simplexdomainclaim) and [SimplexDomainProof](#simplexdomainproof) | [Contact plan checks](../independent.md#contact-domain-claims) keep the link claim separate from any embedded message. A prepared direct profile repeats the claim. A new business group omits it. |
| [MsgContent_chat](#msgcontent_chat) and [MsgChatLink_group](#msgchatlink_group) | [Welcome cards](../independent.md#welcome-chat-cards) bind the public group or channel profile and its link. The relay list belongs to [GroupShortLinkInfo](#groupshortlinkinfo). |
| [AChatItem](#achatitem) | [ClientItem](../../src/client/client_events.blood) carries the scoped chat, item, chat info, message type and message text. The message body can differ from the preview. |
| [ComposedMessage](#composedmessage), [MsgContent_text](#msgcontent_text) and [CIMeta](#cimeta) | [Direct text batches](../../src/messages/direct/text_batch.blood) match body and preview to the request. [Mixed batches](../../src/messages/message_batch.blood) accept one direct quote on a text, [link](../independent.md#outgoing-direct-links) or file entry. [CIQuote](#ciquote) can carry [a link preview](../independent.md#quoted-direct-links) on a direct text, file or voice reply. [Ordinary sends](../../src/messages/groups/group_send.blood) require `showGroupAsSender` to be false and no `forwardedByMember` or `msgVerified`. [Public posts](../../src/channels/public_post.blood) match the sender flag to the direction and keep separate relay and signature observations. [Public sends](../independent.md#posting-to-public-groups-and-channels) bind the sender flag to the request and check the shared ID and expected `msgVerified` report. [Composed mentions](../independent.md#composing-group-mentions) use group member IDs as signed 64-bit integers under visible labels. The stored projection uses the returned ID, creation and item timestamps, link flag, optional shared ID and edit eligibility. [Notes](../independent.md#local-notes) share a batch creation time and have no shared message ID. |
| [CIQuote](#ciquote) | [TextQuote](../../src/messages/direct/text_quote.blood) stores the original local ID, direct direction, item timestamp, optional shared ID and source text. [Received quotes](../../src/messages/direct/direct_quotes.blood) allow missing identity. Text, file and voice replies can retain a [chat card](../independent.md#full-chat-link-quotes). Media includes a type and optional duration and preview fingerprint. [Image and video replies](../../src/messages/message_quote_tests.blood) reduce the quoted source to text. Formatted text and Markdown blocks are outside the projection. |
| [CIForwardedFrom_contact](#ciforwardedfrom_contact), [group](#ciforwardedfrom_group), [groupLink](#ciforwardedfrom_grouplink) and [unknown](#ciforwardedfrom_unknown) | [Direct attribution](../../src/messages/forwarding/direct_attribution.blood) records a reviewed contact, [ordinary group](../independent.md#forwarding-from-ordinary-groups), [public group or channel](../independent.md#forwarding-from-public-groups-and-channels) or an earlier origin on send. [Received group reports](../independent.md#received-group-attribution) distinguish a link with `sharedMsgId`, a withheld name and a group number with `sharedMsgId_` but no item ID. A copy keeps the report without gaining lookup authority. A [plain note](../independent.md#forwarding-notes) supplies no contact. |
| [CIMention](#cimention), [CIMentionMember](#cimentionmember) and [Format_mention](#format_mention) | [Send results](../../src/messages/mentions/send_mentions.blood), [incoming groups](../independent.md#receiving-ordinary-group-messages) and [forwards](../independent.md#forwarding-group-mentions) check the member token, optional reference and formatted label against the reviewed roster. [Saved fingerprints](../../src/messages/mentions/group_mentions.blood) bind labels to members. Copies retain references only within the same group. |
| [UpdatedMessage](#updatedmessage) | [PendingTextEdit](../../src/messages/edits/text_edit.blood) retains the reviewed row. Replacements have empty mentions and text, a [direct caption](../independent.md#direct-attachment-captions) or a [note caption with matching media](../independent.md#note-edits-and-versions). The local revision counter belongs to Vena. |
| [ChatItemDeletion](#chatitemdeletion), [CIReactionCount](#cireactioncount) and [CITimed](#citimed) | [Deletion](../../src/messages/direct/direct_delete.blood) checks the original and optional replacement against the saved body, any [shared card](../independent.md#deleting-direct-chat-cards) and any file job. [Reactions](../../src/messages/direct/direct_reaction.blood) and [timers](../../src/messages/direct/direct_timer.blood) are retained on direct rows. [Expiry](../independent.md#running-direct-expiry) can run in a caller-owned task. Incoming reactions preserve the local choices, timer and read state. When several peer choices change, Vena retains the individual [event times](#cireaction) in the [local reaction batch](../independent.md#checking-several-delayed-reactions). [Peer counts on arrival](../independent.md#reactions-on-arrival) carry no reaction time. [Recovery with a separate item read](../independent.md#recovering-messages-from-peer-reactions) retains the times supplied by the peer events. For ordinary group [text](../independent.md#reactions-to-ordinary-group-text), [web links](../independent.md#reactions-to-ordinary-group-web-links) and [attachments](../independent.md#reactions-to-ordinary-group-attachments), the total includes the local choice. Only separately observed member events identify individual peer changes. [Note removal](../independent.md#note-removal) forbids a replacement. |
| [ChatItemInfo](#chatiteminfo) and [ChatItemVersion](#chatitemversion) | [Direct item info](../../src/messages/edits/direct_versions.blood) returns supplied versions in decreasing ID order and compares known bodies. A [shared card](../independent.md#direct-chat-card-details) requires one full synthetic version and matching optional formatting. The [pinned writer](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L2626-L2634) stores rendered text even for links and captions. [Explicit recording](../../src/messages/edits/direct_history.blood) keeps supplied stamps and any locally observed previews. [Display-only bodies](../independent.md#direct-item-versions) cannot establish which preview was present. The [original item](../../src/messages/forwarding/forward_info.blood) requires a second scope, including for [delayed reactions on a copy](../independent.md#reactions-on-forwarded-copies). [Direct link copies](../independent.md#forwarding-direct-links) retain the full preview in the unedited version. [Copies in ordinary groups](../independent.md#forwarding-direct-links-into-ordinary-groups) can also include checked member observations. [Media copies](../../src/messages/forwarding/forward_media_info.blood) require one version for the copy and a matching transfer for the original. During a forward lookup only the copy can contribute to the XFTP server count. A local copy contributes zero servers. [Sent group items](../independent.md#ordinary-group-item-details) support [version checks for original sends](../independent.md#ordinary-group-edits) and optional [member observations](#memberdeliverystatus) checked against the visible portion of the reviewed roster. [Delayed direct edits](../../src/messages/edits/received_edit_check.blood) check both current projections and retain the full ordered sequence. [Received group items](../../src/messages/edits/group_edit_check.blood) require complete ordered versions without member delivery statuses or forwarded originals. [Direct caption versions](../independent.md#direct-attachment-captions) and [note versions](../../src/messages/notes/note_caption_tests.blood) check each supplied media identity, preview and duration against the current row and journal. |
| [Contact](#contact) and [UserContactRequest](#usercontactrequest) | [Contact records](../../src/contacts/contact_reads.blood) retain selected identity, [local alias](#localprofile), status and [timing fields](../../src/messages/direct/direct_preferences.blood). [Saved observations](../../src/chats/chat_metadata.blood) include contact preferences and custom data. [Contact shortcuts](../independent.md#contact-feature-shortcuts) change one `userPreferences` entry and verify the corresponding `mergedPreferences` fields. [Contact updates](../independent.md#contact-preference-refresh) check both contact projections and the original revision. [Decision reviews](../../src/contacts/contact_requests.blood) bind request identity and invitation to a receiver. |
| [GroupProfile](#groupprofile), [GroupPreferences](#grouppreferences) and [FullGroupPreferences](#fullgrouppreferences) | Vena's [ordinary group profile](../../src/groups/group_profile.blood) preserves submitted fields in command order. [Saved profiles](../local-engine.md#conversion-to-schema-17) require agreement with the effective settings. [Relayed profiles](../../src/channels/channel_profile.blood) include the reviewed public identity and link. [Business edits](../independent.md#business-group-profiles) preserve the pair. The generated `fullDelete` type has no role field. [Native feature changes](../independent.md#group-feature-shortcuts) can include a [minimum deletion role](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Types/Preferences.hs#L727-L729) in the expanded settings. |
| [PublicGroupProfile](#publicgroupprofile), [PublicGroupAccess](#publicgroupaccess) and [GroupRelay](#grouprelay) | [Public metadata](../../src/channels/channel_metadata.blood) keeps the base profile, counts and selected claims. [Scoped views](../independent.md#channel-metadata) limit member details and relay settings. |
| [AddRelayResult](#addrelayresult) and [UserChatRelay](#userchatrelay) | [Attempt reports](../../src/channels/relay_attempts.blood) match each selected relay in request order and expose only the account ID and optional error category. |
| [GroupLink](#grouplink), [duplicateGroupLink](#storeerror_duplicategrouplink) and [groupLinkNotFound](#storeerror_grouplinknotfound) | [Link responses](../../src/groups/links/group_link_results.blood) carry both identifiers, role, flags and connection strings. [Stored reviews](../../src/groups/links/group_link_state.blood) keep digests of private invitation material. [Error handling](../../src/groups/links/group_link_errors.blood) checks the supplied group. |
| [GroupMember](#groupmember) | [MemberRecord](../../src/groups/group_members.blood) retains selected fields from the registered public group's list. [Group metadata](../../src/chats/chat_metadata.blood) keeps the actor separately. [GroupParticipant](../../src/groups/group_roles.blood) projects roles and membership for local checks. [Invitation checks](../../src/groups/invitations/invitation_policy.blood) also use the contact profile, inviter, host ID and connection version range when supplied. Registration remains explicit. |
| [GroupDirectInvitation](#groupdirectinvitation) and [Contact](#contact) | [Incoming checks](../../src/groups/member_contacts/member_chat_results.blood) match the group, member, member connection, direct contact and started flag. [Persistent state](../../src/groups/member_contacts/member_chat_state.blood) stores an invitation digest. An [older contact](../independent.md#older-member-invitations) can lack an active connection. A [crossed invitation](../independent.md#crossed-member-invitations) can report a new one. The optional [outgoing invitation card](../independent.md#member-invitation-cards) stays transient. |
| [CIFile](#cifile), [FileTransferMeta](#filetransfermeta), [RcvFileDescr](#rcvfiledescr) and [RcvFileTransfer](#rcvfiletransfer) | The [file journal](../../src/files/file_journal.blood) tracks a scoped send or offer. [Observations](../../src/files/file_events.blood) validate selected transfer fields and compare attached items. A file path supplied in a response is never opened. |

The [stored LocalItem](../../src/engine/local_history.blood) uses signed microseconds and explicit flags for local queries. Callers can supply it through `append`, derive outgoing rows through `apply_text`, `apply_attachments`, `apply_messages` or `apply_forward`, ingest `record_direct_text`, `record_direct_messages`, `record_group_messages` or `record_file_offer` and update eligible rows through `apply_edit`. A forwarded or quoted attachment requires a matching job. A preview-only image retains its digest. Full upstream `ChatItem` records stay outside the snapshot.

### ACIReaction

[L6](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L6) · `chatInfo: ChatInfo` → [ChatInfo](variants.md#chatinfo) · `chatReaction: CIReaction` → [CIReaction](records.md#cireaction)

### AChat

[L10](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L10) · `chatInfo: ChatInfo` → [ChatInfo](variants.md#chatinfo) · `chatItems: list[ChatItem]` → [ChatItem](records.md#chatitem) · `chatStats: ChatStats` → [ChatStats](records.md#chatstats)

### AChatItem

[L15](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L15) · `chatInfo: ChatInfo` → [ChatInfo](variants.md#chatinfo) · `chatItem: ChatItem` → [ChatItem](records.md#chatitem)

### AddRelayResult

[L19](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L19) · `relay: UserChatRelay` → [UserChatRelay](records.md#userchatrelay) · `relayError?: ChatError` → [ChatError](variants.md#chaterror)

### AddressSettings

[L23](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L23) · `businessAddress: bool` · `autoAccept?: AutoAccept` → [AutoAccept](records.md#autoaccept) · `chatLayout?: ChatLayout` → [ChatLayout](variants.md#chatlayout) · `autoReply?: MsgContent` → [MsgContent](variants.md#msgcontent)

### AgentCryptoError_DECRYPT_AES

[L29](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L29) · `type: Literal["DECRYPT_AES"]`

### AgentCryptoError_DECRYPT_CB

[L32](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L32) · `type: Literal["DECRYPT_CB"]`

### AgentCryptoError_RATCHET_HEADER

[L35](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L35) · `type: Literal["RATCHET_HEADER"]`

### AgentCryptoError_RATCHET_SYNC

[L38](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L38) · `type: Literal["RATCHET_SYNC"]`

### AgentErrorType_CMD

[L50](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L50) · `type: Literal["CMD"]` · `cmdErr: CommandErrorType` → [CommandErrorType](variants.md#commanderrortype) · `errContext: str`

### AgentErrorType_CONN

[L55](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L55) · `type: Literal["CONN"]` · `connErr: ConnectionErrorType` → [ConnectionErrorType](variants.md#connectionerrortype) · `errContext: str`

### AgentErrorType_NO_USER

[L60](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L60) · `type: Literal["NO_USER"]`

### AgentErrorType_SMP

[L63](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L63) · `type: Literal["SMP"]` · `serverAddress: str` · `smpErr: ErrorType` → [ErrorType](variants.md#errortype)

### AgentErrorType_NTF

[L68](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L68) · `type: Literal["NTF"]` · `serverAddress: str` · `ntfErr: ErrorType` → [ErrorType](variants.md#errortype)

### AgentErrorType_XFTP

[L73](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L73) · `type: Literal["XFTP"]` · `serverAddress: str` · `xftpErr: XFTPErrorType` → [XFTPErrorType](variants.md#xftperrortype)

### AgentErrorType_FILE

[L78](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L78) · `type: Literal["FILE"]` · `fileErr: FileErrorType` → [FileErrorType](variants.md#fileerrortype)

### AgentErrorType_NO_NAME_SERVERS

[L82](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L82) · `type: Literal["NO_NAME_SERVERS"]`

### AgentErrorType_PROXY

[L85](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L85) · `type: Literal["PROXY"]` · `proxyServer: str` · `relayServer: str` · `proxyErr: ProxyClientError` → [ProxyClientError](variants.md#proxyclienterror)

### AgentErrorType_RCP

[L91](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L91) · `type: Literal["RCP"]` · `rcpErr: RCErrorType` → [RCErrorType](variants.md#rcerrortype)

### AgentErrorType_BROKER

[L95](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L95) · `type: Literal["BROKER"]` · `brokerAddress: str` · `brokerErr: BrokerErrorType` → [BrokerErrorType](variants.md#brokererrortype)

### AgentErrorType_AGENT

[L100](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L100) · `type: Literal["AGENT"]` · `agentErr: SMPAgentError` → [SMPAgentError](variants.md#smpagenterror)

### AgentErrorType_NOTICE

[L104](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L104) · `type: Literal["NOTICE"]` · `server: str` · `preset: bool` · `expiresAt?: str` (ISO-8601 timestamp)

### AgentErrorType_INTERNAL

[L110](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L110) · `type: Literal["INTERNAL"]` · `internalErr: str`

### AgentErrorType_CRITICAL

[L114](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L114) · `type: Literal["CRITICAL"]` · `offerRestart: bool` · `criticalErr: str`

### AgentErrorType_INACTIVE

[L119](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L119) · `type: Literal["INACTIVE"]`

### AgentServiceError_rejected

[L143](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L143) · `type: Literal["rejected"]` · `rejectReason: str`

### AgentServiceError_timeout

[L147](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L147) · `type: Literal["timeout"]`

### AgentServiceError_noPendingRequest

[L150](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L150) · `type: Literal["noPendingRequest"]`

### AgentServiceError_notDRAddress

[L153](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L153) · `type: Literal["notDRAddress"]`

### AgentServiceError_badSignature

[L156](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L156) · `type: Literal["badSignature"]`

### AppVersionRange

[L171](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L171) · `minVersion: str` · `maxVersion: str`

### AutoAccept

[L175](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L175) · `acceptIncognito: bool`

### BadgeInfo

[L178](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L178) · `badgeType: BadgeType` → [BadgeType](variants.md#badgetype) · `badgeExpiry: str` (ISO-8601 timestamp) · `badgeExtra: str`

### BadgeProof

[L183](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L183) · `badgeKeyIdx: int` (int) · `presHeader: str` · `proof: str` · `badgeInfo: BadgeInfo` → [BadgeInfo](records.md#badgeinfo)

### BadgeRedeemError_invalidCode

[L189](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L189) · `type: Literal["invalidCode"]`

### BadgeRedeemError_invalidReceipt

[L192](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L192) · `type: Literal["invalidReceipt"]`

### BadgeRedeemError_serviceNotConfigured

[L195](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L195) · `type: Literal["serviceNotConfigured"]`

### BadgeRedeemError_badgeActive

[L198](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L198) · `type: Literal["badgeActive"]`

### BadgeRedeemError_storePurchaseOpen

[L201](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L201) · `type: Literal["storePurchaseOpen"]`

### BadgeRedeemError_serviceError

[L204](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L204) · `type: Literal["serviceError"]` · `serviceError: BadgeServiceErrorCode` → [BadgeServiceErrorCode](variants.md#badgeserviceerrorcode)

### BadgeRedeemError_invalidResponse

[L208](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L208) · `type: Literal["invalidResponse"]` · `message: str`

### BadgeRedeemError_unknownKeyIndex

[L212](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L212) · `type: Literal["unknownKeyIndex"]`

### BadgeRedeemError_credentialNotVerified

[L215](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L215) · `type: Literal["credentialNotVerified"]`

### BlockToken_lineBreak

[L238](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L238) · `type: Literal["lineBreak"]`

### BlockToken_softBreak

[L241](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L241) · `type: Literal["softBreak"]`

### BlockToken_hardBreak

[L244](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L244) · `type: Literal["hardBreak"]`

### BlockToken_paragraphBreak

[L247](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L247) · `type: Literal["paragraphBreak"]` · `lineBreaks: int` (int)

### BlockToken_indent

[L251](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L251) · `type: Literal["indent"]`

### BlockToken_headingMark

[L254](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L254) · `type: Literal["headingMark"]` · `level: int` (int)

### BlockToken_headingClose

[L258](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L258) · `type: Literal["headingClose"]`

### BlockToken_headingUnderline

[L261](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L261) · `type: Literal["headingUnderline"]` · `level: int` (int)

### BlockToken_listMark

[L265](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L265) · `type: Literal["listMark"]` · `number?: str`

### BlockToken_quoteMark

[L269](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L269) · `type: Literal["quoteMark"]`

### BlockToken_fenceMark

[L272](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L272) · `type: Literal["fenceMark"]` · `language?: str`

### BlockToken_rowMark

[L276](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L276) · `type: Literal["rowMark"]`

### BlockToken_cellMark

[L279](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L279) · `type: Literal["cellMark"]`

### BlockToken_delimiterRow

[L282](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L282) · `type: Literal["delimiterRow"]` · `columns: list[TableAlign]` → [TableAlign](variants.md#tablealign)

### BlockToken_ruleMark

[L286](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L286) · `type: Literal["ruleMark"]`

### BlockingInfo

[L309](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L309) · `reason: BlockingReason` → [BlockingReason](variants.md#blockingreason) · `notice?: ClientNotice` → [ClientNotice](records.md#clientnotice)

### BrokerErrorType_RESPONSE

[L315](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L315) · `type: Literal["RESPONSE"]` · `respErr: str`

### BrokerErrorType_UNEXPECTED

[L319](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L319) · `type: Literal["UNEXPECTED"]` · `respErr: str`

### BrokerErrorType_NETWORK

[L323](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L323) · `type: Literal["NETWORK"]` · `networkError: NetworkError` → [NetworkError](variants.md#networkerror)

### BrokerErrorType_HOST

[L327](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L327) · `type: Literal["HOST"]`

### BrokerErrorType_NO_SERVICE

[L330](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L330) · `type: Literal["NO_SERVICE"]`

### BrokerErrorType_TRANSPORT

[L333](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L333) · `type: Literal["TRANSPORT"]` · `transportErr: TransportError` → [TransportError](variants.md#transporterror)

### BrokerErrorType_TIMEOUT

[L337](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L337) · `type: Literal["TIMEOUT"]`

### BusinessChatInfo

[L352](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L352) · `chatType: BusinessChatType` → [BusinessChatType](variants.md#businesschattype) · `businessId: str` · `customerId: str` · `businessDomain?: SimplexDomainClaim` → [SimplexDomainClaim](records.md#simplexdomainclaim)

### CIContent_sndMsgContent

[L362](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L362) · `type: Literal["sndMsgContent"]` · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent)

### CIContent_rcvMsgContent

[L366](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L366) · `type: Literal["rcvMsgContent"]` · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent)

### CIContent_sndDeleted

[L370](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L370) · `type: Literal["sndDeleted"]` · `deleteMode: CIDeleteMode` → [CIDeleteMode](variants.md#cideletemode)

### CIContent_rcvDeleted

[L374](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L374) · `type: Literal["rcvDeleted"]` · `deleteMode: CIDeleteMode` → [CIDeleteMode](variants.md#cideletemode)

### CIContent_sndCall

[L378](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L378) · `type: Literal["sndCall"]` · `status: CICallStatus` → [CICallStatus](variants.md#cicallstatus) · `duration: int` (int)

### CIContent_rcvCall

[L383](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L383) · `type: Literal["rcvCall"]` · `status: CICallStatus` → [CICallStatus](variants.md#cicallstatus) · `duration: int` (int)

### CIContent_rcvIntegrityError

[L388](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L388) · `type: Literal["rcvIntegrityError"]` · `msgError: MsgErrorType` → [MsgErrorType](variants.md#msgerrortype)

### CIContent_rcvDecryptionError

[L392](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L392) · `type: Literal["rcvDecryptionError"]` · `msgDecryptError: MsgDecryptError` → [MsgDecryptError](variants.md#msgdecrypterror) · `msgCount: int` (word32)

### CIContent_rcvMsgError

[L397](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L397) · `type: Literal["rcvMsgError"]` · `rcvMsgError: RcvMsgError` → [RcvMsgError](variants.md#rcvmsgerror)

### CIContent_rcvGroupInvitation

[L401](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L401) · `type: Literal["rcvGroupInvitation"]` · `groupInvitation: CIGroupInvitation` → [CIGroupInvitation](records.md#cigroupinvitation) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### CIContent_sndGroupInvitation

[L406](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L406) · `type: Literal["sndGroupInvitation"]` · `groupInvitation: CIGroupInvitation` → [CIGroupInvitation](records.md#cigroupinvitation) · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### CIContent_rcvDirectEvent

[L411](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L411) · `type: Literal["rcvDirectEvent"]` · `rcvDirectEvent: RcvDirectEvent` → [RcvDirectEvent](variants.md#rcvdirectevent)

### CIContent_rcvGroupEvent

[L415](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L415) · `type: Literal["rcvGroupEvent"]` · `rcvGroupEvent: RcvGroupEvent` → [RcvGroupEvent](variants.md#rcvgroupevent)

### CIContent_sndGroupEvent

[L419](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L419) · `type: Literal["sndGroupEvent"]` · `sndGroupEvent: SndGroupEvent` → [SndGroupEvent](variants.md#sndgroupevent)

### CIContent_rcvConnEvent

[L423](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L423) · `type: Literal["rcvConnEvent"]` · `rcvConnEvent: RcvConnEvent` → [RcvConnEvent](variants.md#rcvconnevent)

### CIContent_sndConnEvent

[L427](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L427) · `type: Literal["sndConnEvent"]` · `sndConnEvent: SndConnEvent` → [SndConnEvent](variants.md#sndconnevent)

### CIContent_rcvChatFeature

[L431](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L431) · `type: Literal["rcvChatFeature"]` · `feature: ChatFeature` → [ChatFeature](variants.md#chatfeature) · `enabled: PrefEnabled` → [PrefEnabled](records.md#prefenabled) · `param?: int` (int)

### CIContent_sndChatFeature

[L437](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L437) · `type: Literal["sndChatFeature"]` · `feature: ChatFeature` → [ChatFeature](variants.md#chatfeature) · `enabled: PrefEnabled` → [PrefEnabled](records.md#prefenabled) · `param?: int` (int)

### CIContent_rcvChatPreference

[L443](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L443) · `type: Literal["rcvChatPreference"]` · `feature: ChatFeature` → [ChatFeature](variants.md#chatfeature) · `allowed: FeatureAllowed` → [FeatureAllowed](variants.md#featureallowed) · `param?: int` (int)

### CIContent_sndChatPreference

[L449](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L449) · `type: Literal["sndChatPreference"]` · `feature: ChatFeature` → [ChatFeature](variants.md#chatfeature) · `allowed: FeatureAllowed` → [FeatureAllowed](variants.md#featureallowed) · `param?: int` (int)

### CIContent_rcvGroupFeature

[L455](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L455) · `type: Literal["rcvGroupFeature"]` · `groupFeature: GroupFeature` → [GroupFeature](variants.md#groupfeature) · `preference: GroupPreference` → [GroupPreference](records.md#grouppreference) · `param?: int` (int) · `memberRole_?: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### CIContent_sndGroupFeature

[L462](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L462) · `type: Literal["sndGroupFeature"]` · `groupFeature: GroupFeature` → [GroupFeature](variants.md#groupfeature) · `preference: GroupPreference` → [GroupPreference](records.md#grouppreference) · `param?: int` (int) · `memberRole_?: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### CIContent_rcvChatFeatureRejected

[L469](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L469) · `type: Literal["rcvChatFeatureRejected"]` · `feature: ChatFeature` → [ChatFeature](variants.md#chatfeature)

### CIContent_rcvGroupFeatureRejected

[L473](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L473) · `type: Literal["rcvGroupFeatureRejected"]` · `groupFeature: GroupFeature` → [GroupFeature](variants.md#groupfeature)

### CIContent_sndModerated

[L477](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L477) · `type: Literal["sndModerated"]`

### CIContent_rcvModerated

[L480](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L480) · `type: Literal["rcvModerated"]`

### CIContent_rcvBlocked

[L483](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L483) · `type: Literal["rcvBlocked"]`

### CIContent_sndDirectE2EEInfo

[L486](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L486) · `type: Literal["sndDirectE2EEInfo"]` · `e2eeInfo: E2EInfo` → [E2EInfo](records.md#e2einfo)

### CIContent_rcvDirectE2EEInfo

[L490](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L490) · `type: Literal["rcvDirectE2EEInfo"]` · `e2eeInfo: E2EInfo` → [E2EInfo](records.md#e2einfo)

### CIContent_sndGroupE2EEInfo

[L494](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L494) · `type: Literal["sndGroupE2EEInfo"]` · `e2eeInfo: E2EInfo` → [E2EInfo](records.md#e2einfo)

### CIContent_rcvGroupE2EEInfo

[L498](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L498) · `type: Literal["rcvGroupE2EEInfo"]` · `e2eeInfo: E2EInfo` → [E2EInfo](records.md#e2einfo)

### CIContent_chatBanner

[L502](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L502) · `type: Literal["chatBanner"]`

### CIDeleted_deleted

[L544](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L544) · `type: Literal["deleted"]` · `deletedTs?: str` (ISO-8601 timestamp) · `chatType: ChatType` → [ChatType](variants.md#chattype)

### CIDeleted_blocked

[L549](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L549) · `type: Literal["blocked"]` · `deletedTs?: str` (ISO-8601 timestamp)

### CIDeleted_blockedByAdmin

[L553](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L553) · `type: Literal["blockedByAdmin"]` · `deletedTs?: str` (ISO-8601 timestamp)

### CIDeleted_moderated

[L557](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L557) · `type: Literal["moderated"]` · `deletedTs?: str` (ISO-8601 timestamp) · `byGroupMember: GroupMember` → [GroupMember](records.md#groupmember)

### CIDirection_directSnd

[L566](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L566) · `type: Literal["directSnd"]`

### CIDirection_directRcv

[L569](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L569) · `type: Literal["directRcv"]`

### CIDirection_groupSnd

[L572](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L572) · `type: Literal["groupSnd"]`

### CIDirection_groupRcv

[L575](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L575) · `type: Literal["groupRcv"]` · `groupMember: GroupMember` → [GroupMember](records.md#groupmember)

### CIDirection_channelRcv

[L579](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L579) · `type: Literal["channelRcv"]`

### CIDirection_localSnd

[L582](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L582) · `type: Literal["localSnd"]`

### CIDirection_localRcv

[L585](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L585) · `type: Literal["localRcv"]`

### CIFile

[L600](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L600) · `fileId: int` (int64) · `fileName: str` · `fileSize: int` (int64) · `fileSource?: CryptoFile` → [CryptoFile](records.md#cryptofile) · `fileStatus: CIFileStatus` → [CIFileStatus](variants.md#cifilestatus) · `fileProtocol: FileProtocol` → [FileProtocol](variants.md#fileprotocol) · `fileExpires?: str` (ISO-8601 timestamp) · `fileProhibited?: FileProhibited` → [FileProhibited](records.md#fileprohibited)

### CIFileStatus_sndStored

[L610](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L610) · `type: Literal["sndStored"]`

### CIFileStatus_sndTransfer

[L613](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L613) · `type: Literal["sndTransfer"]` · `sndProgress: int` (int64) · `sndTotal: int` (int64)

### CIFileStatus_sndCancelled

[L618](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L618) · `type: Literal["sndCancelled"]`

### CIFileStatus_sndComplete

[L621](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L621) · `type: Literal["sndComplete"]`

### CIFileStatus_sndError

[L624](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L624) · `type: Literal["sndError"]` · `sndFileError: FileError` → [FileError](variants.md#fileerror)

### CIFileStatus_sndWarning

[L628](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L628) · `type: Literal["sndWarning"]` · `sndFileError: FileError` → [FileError](variants.md#fileerror)

### CIFileStatus_rcvInvitation

[L632](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L632) · `type: Literal["rcvInvitation"]`

### CIFileStatus_rcvAccepted

[L635](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L635) · `type: Literal["rcvAccepted"]`

### CIFileStatus_rcvTransfer

[L638](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L638) · `type: Literal["rcvTransfer"]` · `rcvProgress: int` (int64) · `rcvTotal: int` (int64)

### CIFileStatus_rcvAborted

[L643](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L643) · `type: Literal["rcvAborted"]`

### CIFileStatus_rcvComplete

[L646](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L646) · `type: Literal["rcvComplete"]`

### CIFileStatus_rcvCancelled

[L649](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L649) · `type: Literal["rcvCancelled"]`

### CIFileStatus_rcvError

[L652](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L652) · `type: Literal["rcvError"]` · `rcvFileError: FileError` → [FileError](variants.md#fileerror)

### CIFileStatus_rcvWarning

[L656](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L656) · `type: Literal["rcvWarning"]` · `rcvFileError: FileError` → [FileError](variants.md#fileerror)

### CIFileStatus_invalid

[L660](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L660) · `type: Literal["invalid"]` · `text: str`

### CIForwardedFrom_unknown

[L684](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L684) · `type: Literal["unknown"]`

### CIForwardedFrom_contact

[L687](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L687) · `type: Literal["contact"]` · `chatName: str` · `msgDir: MsgDirection` → [MsgDirection](variants.md#msgdirection) · `contactId?: int` (int64) · `chatItemId?: int` (int64)

### CIForwardedFrom_group

[L694](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L694) · `type: Literal["group"]` · `chatName: str` · `msgDir: MsgDirection` → [MsgDirection](variants.md#msgdirection) · `groupId?: int` (int64) · `chatItemId?: int` (int64) · `memberId?: str` · `sharedMsgId_?: str` · `groupType?: GroupType` → [GroupType](variants.md#grouptype)

### CIForwardedFrom_groupLink

[L704](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L704) · `type: Literal["groupLink"]` · `chatName: str` · `msgDir: MsgDirection` → [MsgDirection](variants.md#msgdirection) · `groupLink: str` · `publicGroupId: str` · `memberId?: str` · `sharedMsgId: str` · `groupType?: GroupType` → [GroupType](variants.md#grouptype)

### CIGroupInvitation

[L723](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L723) · `groupId: int` (int64) · `groupMemberId: int` (int64) · `localDisplayName: str` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile) · `status: CIGroupInvitationStatus` → [CIGroupInvitationStatus](variants.md#cigroupinvitationstatus)

### CIMention

[L732](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L732) · `memberId: str` · `memberRef?: CIMentionMember` → [CIMentionMember](records.md#cimentionmember)

### CIMentionMember

[L736](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L736) · `groupMemberId: int` (int64) · `displayName: str` · `localAlias?: str` · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### CIMeta

[L742](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L742) · `itemId: int` (int64) · `itemTs: str` (ISO-8601 timestamp) · `itemText: str` · `itemStatus: CIStatus` → [CIStatus](variants.md#cistatus) · `sentViaProxy?: bool` · `itemSharedMsgId?: str` · `itemForwarded?: CIForwardedFrom` → [CIForwardedFrom](variants.md#ciforwardedfrom) · `itemDeleted?: CIDeleted` → [CIDeleted](variants.md#cideleted) · `itemEdited: bool` · `itemTimed?: CITimed` → [CITimed](records.md#citimed) · `itemLive?: bool` · `userMention: bool` · `hasLink: bool` · `deletable: bool` · `editable: bool` · `forwardedByMember?: int` (int64) · `showGroupAsSender: bool` · `msgVerified?: MsgVerified` → [MsgVerified](variants.md#msgverified) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp)

### CIQuote

[L764](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L764) · `chatDir?: CIDirection` → [CIDirection](variants.md#cidirection) · `itemId?: int` (int64) · `sharedMsgId?: str` · `sentAt: str` (ISO-8601 timestamp) · `content: MsgContent` → [MsgContent](variants.md#msgcontent) · `formattedText?: list[FormattedText]` → [FormattedText](records.md#formattedtext) · `markdownBlocks?: list[MarkdownBlock]` (non-empty) → [MarkdownBlock](variants.md#markdownblock)

### CIReaction

[L773](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L773) · `chatDir: CIDirection` → [CIDirection](variants.md#cidirection) · `chatItem: ChatItem` → [ChatItem](records.md#chatitem) · `sentAt: str` (ISO-8601 timestamp) · `reaction: MsgReaction` → [MsgReaction](variants.md#msgreaction)

### CIReactionCount

[L779](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L779) · `reaction: MsgReaction` → [MsgReaction](variants.md#msgreaction) · `userReacted: bool` · `totalReacted: int` (int)

### CIStatus_sndNew

[L784](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L784) · `type: Literal["sndNew"]`

### CIStatus_sndSent

[L787](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L787) · `type: Literal["sndSent"]` · `sndProgress: SndCIStatusProgress` → [SndCIStatusProgress](variants.md#sndcistatusprogress)

### CIStatus_sndRcvd

[L791](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L791) · `type: Literal["sndRcvd"]` · `msgRcptStatus: MsgReceiptStatus` → [MsgReceiptStatus](variants.md#msgreceiptstatus) · `sndProgress: SndCIStatusProgress` → [SndCIStatusProgress](variants.md#sndcistatusprogress)

### CIStatus_sndErrorAuth

[L796](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L796) · `type: Literal["sndErrorAuth"]`

### CIStatus_sndError

[L799](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L799) · `type: Literal["sndError"]` · `agentError: SndError` → [SndError](variants.md#snderror)

### CIStatus_sndWarning

[L803](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L803) · `type: Literal["sndWarning"]` · `agentError: SndError` → [SndError](variants.md#snderror)

### CIStatus_rcvNew

[L807](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L807) · `type: Literal["rcvNew"]`

### CIStatus_rcvRead

[L810](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L810) · `type: Literal["rcvRead"]`

### CIStatus_invalid

[L813](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L813) · `type: Literal["invalid"]` · `text: str`

### CITimed

[L831](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L831) · `ttl: int` (int) · `deleteAt?: str` (ISO-8601 timestamp)

### ChatBotCommand_command

[L835](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L835) · `type: Literal["command"]` · `keyword: str` · `label: str` · `params?: str`

### ChatBotCommand_menu

[L841](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L841) · `type: Literal["menu"]` · `label: str` · `commands: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### ChatDeleteMode_full

[L850](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L850) · `type: Literal["full"]` · `notify: bool`

### ChatDeleteMode_entity

[L854](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L854) · `type: Literal["entity"]` · `notify: bool`

### ChatDeleteMode_messages

[L858](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L858) · `type: Literal["messages"]`

### ChatError_error

[L869](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L869) · `type: Literal["error"]` · `errorType: ChatErrorType` → [ChatErrorType](variants.md#chaterrortype)

### ChatError_errorAgent

[L873](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L873) · `type: Literal["errorAgent"]` · `agentError: AgentErrorType` → [AgentErrorType](variants.md#agenterrortype) · `agentConnId: str` · `connectionEntity_?: ConnectionEntity` → [ConnectionEntity](variants.md#connectionentity)

### ChatError_errorStore

[L879](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L879) · `type: Literal["errorStore"]` · `storeError: StoreError` → [StoreError](variants.md#storeerror)

### ChatErrorType_noActiveUser

[L887](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L887) · `type: Literal["noActiveUser"]`

### ChatErrorType_noConnectionUser

[L890](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L890) · `type: Literal["noConnectionUser"]` · `agentConnId: str`

### ChatErrorType_noSndFileUser

[L894](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L894) · `type: Literal["noSndFileUser"]` · `agentSndFileId: str`

### ChatErrorType_noRcvFileUser

[L898](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L898) · `type: Literal["noRcvFileUser"]` · `agentRcvFileId: str`

### ChatErrorType_userUnknown

[L902](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L902) · `type: Literal["userUnknown"]`

### ChatErrorType_userExists

[L905](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L905) · `type: Literal["userExists"]` · `contactName: str`

### ChatErrorType_chatRelayExists

[L909](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L909) · `type: Literal["chatRelayExists"]`

### ChatErrorType_differentActiveUser

[L912](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L912) · `type: Literal["differentActiveUser"]` · `commandUserId: int` (int64) · `activeUserId: int` (int64)

### ChatErrorType_cantDeleteActiveUser

[L917](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L917) · `type: Literal["cantDeleteActiveUser"]` · `userId: int` (int64)

### ChatErrorType_cantDeleteLastUser

[L921](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L921) · `type: Literal["cantDeleteLastUser"]` · `userId: int` (int64)

### ChatErrorType_cantHideLastUser

[L925](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L925) · `type: Literal["cantHideLastUser"]` · `userId: int` (int64)

### ChatErrorType_hiddenUserAlwaysMuted

[L929](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L929) · `type: Literal["hiddenUserAlwaysMuted"]` · `userId: int` (int64)

### ChatErrorType_emptyUserPassword

[L933](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L933) · `type: Literal["emptyUserPassword"]` · `userId: int` (int64)

### ChatErrorType_userAlreadyHidden

[L937](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L937) · `type: Literal["userAlreadyHidden"]` · `userId: int` (int64)

### ChatErrorType_userNotHidden

[L941](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L941) · `type: Literal["userNotHidden"]` · `userId: int` (int64)

### ChatErrorType_invalidDisplayName

[L945](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L945) · `type: Literal["invalidDisplayName"]` · `displayName: str` · `validName: str`

### ChatErrorType_chatNotStarted

[L950](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L950) · `type: Literal["chatNotStarted"]`

### ChatErrorType_chatNotStopped

[L953](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L953) · `type: Literal["chatNotStopped"]`

### ChatErrorType_chatStoreChanged

[L956](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L956) · `type: Literal["chatStoreChanged"]`

### ChatErrorType_invalidConnReq

[L959](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L959) · `type: Literal["invalidConnReq"]`

### ChatErrorType_simplexDomainNotReady

[L962](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L962) · `type: Literal["simplexDomainNotReady"]` · `simplexDomain: SimplexDomain` → [SimplexDomain](records.md#simplexdomain) · `simplexDomainError: SimplexDomainError` → [SimplexDomainError](variants.md#simplexdomainerror)

### ChatErrorType_notResolvedLocally

[L967](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L967) · `type: Literal["notResolvedLocally"]`

### ChatErrorType_unsupportedConnReq

[L970](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L970) · `type: Literal["unsupportedConnReq"]`

### ChatErrorType_connReqMessageProhibited

[L973](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L973) · `type: Literal["connReqMessageProhibited"]`

### ChatErrorType_contactNotReady

[L976](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L976) · `type: Literal["contactNotReady"]` · `contact: Contact` → [Contact](records.md#contact)

### ChatErrorType_contactNotActive

[L980](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L980) · `type: Literal["contactNotActive"]` · `contact: Contact` → [Contact](records.md#contact)

### ChatErrorType_contactDisabled

[L984](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L984) · `type: Literal["contactDisabled"]` · `contact: Contact` → [Contact](records.md#contact)

### ChatErrorType_connectionDisabled

[L988](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L988) · `type: Literal["connectionDisabled"]` · `connection: Connection` → [Connection](records.md#connection)

### ChatErrorType_groupUserRole

[L992](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L992) · `type: Literal["groupUserRole"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `requiredRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### ChatErrorType_groupMemberInitialRole

[L997](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L997) · `type: Literal["groupMemberInitialRole"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `initialRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### ChatErrorType_contactIncognitoCantInvite

[L1002](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1002) · `type: Literal["contactIncognitoCantInvite"]`

### ChatErrorType_groupIncognitoCantInvite

[L1005](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1005) · `type: Literal["groupIncognitoCantInvite"]`

### ChatErrorType_groupContactRole

[L1008](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1008) · `type: Literal["groupContactRole"]` · `contactName: str`

### ChatErrorType_groupDuplicateMember

[L1012](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1012) · `type: Literal["groupDuplicateMember"]` · `contactName: str`

### ChatErrorType_groupDuplicateMemberId

[L1016](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1016) · `type: Literal["groupDuplicateMemberId"]`

### ChatErrorType_groupNotJoined

[L1019](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1019) · `type: Literal["groupNotJoined"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

### ChatErrorType_groupMemberNotActive

[L1023](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1023) · `type: Literal["groupMemberNotActive"]`

### ChatErrorType_cantBlockMemberForSelf

[L1026](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1026) · `type: Literal["cantBlockMemberForSelf"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `member: GroupMember` → [GroupMember](records.md#groupmember) · `setShowMessages: bool`

### ChatErrorType_groupMemberUserRemoved

[L1032](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1032) · `type: Literal["groupMemberUserRemoved"]`

### ChatErrorType_groupMemberNotFound

[L1035](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1035) · `type: Literal["groupMemberNotFound"]`

### ChatErrorType_groupCantResendInvitation

[L1038](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1038) · `type: Literal["groupCantResendInvitation"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `contactName: str`

### ChatErrorType_groupInternal

[L1043](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1043) · `type: Literal["groupInternal"]` · `message: str`

### ChatErrorType_fileNotFound

[L1047](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1047) · `type: Literal["fileNotFound"]` · `message: str`

### ChatErrorType_fileSize

[L1051](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1051) · `type: Literal["fileSize"]` · `filePath: str`

### ChatErrorType_fileAlreadyReceiving

[L1055](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1055) · `type: Literal["fileAlreadyReceiving"]` · `message: str`

### ChatErrorType_fileCancelled

[L1059](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1059) · `type: Literal["fileCancelled"]` · `message: str`

### ChatErrorType_fileCancel

[L1063](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1063) · `type: Literal["fileCancel"]` · `fileId: int` (int64) · `message: str`

### ChatErrorType_fileAlreadyExists

[L1068](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1068) · `type: Literal["fileAlreadyExists"]` · `filePath: str`

### ChatErrorType_fileWrite

[L1072](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1072) · `type: Literal["fileWrite"]` · `filePath: str` · `message: str`

### ChatErrorType_fileSend

[L1077](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1077) · `type: Literal["fileSend"]` · `fileId: int` (int64) · `agentError: AgentErrorType` → [AgentErrorType](variants.md#agenterrortype)

### ChatErrorType_fileRcvChunk

[L1082](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1082) · `type: Literal["fileRcvChunk"]` · `message: str`

### ChatErrorType_fileInternal

[L1086](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1086) · `type: Literal["fileInternal"]` · `message: str`

### ChatErrorType_fileImageType

[L1090](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1090) · `type: Literal["fileImageType"]` · `filePath: str`

### ChatErrorType_fileImageSize

[L1094](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1094) · `type: Literal["fileImageSize"]` · `filePath: str`

### ChatErrorType_fileNotReceived

[L1098](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1098) · `type: Literal["fileNotReceived"]` · `fileId: int` (int64)

### ChatErrorType_fileNotApproved

[L1102](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1102) · `type: Literal["fileNotApproved"]` · `fileId: int` (int64) · `unknownServers: list[str]`

### ChatErrorType_fallbackToSMPProhibited

[L1107](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1107) · `type: Literal["fallbackToSMPProhibited"]` · `fileId: int` (int64)

### ChatErrorType_inlineFileProhibited

[L1111](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1111) · `type: Literal["inlineFileProhibited"]` · `fileId: int` (int64)

### ChatErrorType_invalidForward

[L1115](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1115) · `type: Literal["invalidForward"]`

### ChatErrorType_invalidChatItemUpdate

[L1118](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1118) · `type: Literal["invalidChatItemUpdate"]`

### ChatErrorType_invalidChatItemDelete

[L1121](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1121) · `type: Literal["invalidChatItemDelete"]`

### ChatErrorType_hasCurrentCall

[L1124](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1124) · `type: Literal["hasCurrentCall"]`

### ChatErrorType_noCurrentCall

[L1127](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1127) · `type: Literal["noCurrentCall"]`

### ChatErrorType_callContact

[L1130](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1130) · `type: Literal["callContact"]` · `contactId: int` (int64)

### ChatErrorType_directMessagesProhibited

[L1134](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1134) · `type: Literal["directMessagesProhibited"]` · `direction: MsgDirection` → [MsgDirection](variants.md#msgdirection) · `contact: Contact` → [Contact](records.md#contact)

### ChatErrorType_agentVersion

[L1139](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1139) · `type: Literal["agentVersion"]`

### ChatErrorType_agentNoSubResult

[L1142](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1142) · `type: Literal["agentNoSubResult"]` · `agentConnId: str`

### ChatErrorType_commandError

[L1146](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1146) · `type: Literal["commandError"]` · `message: str`

### ChatErrorType_badgeRedeemError

[L1150](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1150) · `type: Literal["badgeRedeemError"]` · `badgeRedeemError: BadgeRedeemError` → [BadgeRedeemError](variants.md#badgeredeemerror)

### ChatErrorType_agentCommandError

[L1154](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1154) · `type: Literal["agentCommandError"]` · `message: str`

### ChatErrorType_invalidFileDescription

[L1158](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1158) · `type: Literal["invalidFileDescription"]` · `message: str`

### ChatErrorType_connectionIncognitoChangeProhibited

[L1162](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1162) · `type: Literal["connectionIncognitoChangeProhibited"]`

### ChatErrorType_connectionUserChangeProhibited

[L1165](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1165) · `type: Literal["connectionUserChangeProhibited"]`

### ChatErrorType_peerChatVRangeIncompatible

[L1168](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1168) · `type: Literal["peerChatVRangeIncompatible"]`

### ChatErrorType_relayTestError

[L1171](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1171) · `type: Literal["relayTestError"]` · `message: str`

### ChatErrorType_internalError

[L1175](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1175) · `type: Literal["internalError"]` · `message: str`

### ChatErrorType_exception

[L1179](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1179) · `type: Literal["exception"]` · `message: str`

### ChatInfo_direct

[L1267](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1267) · `type: Literal["direct"]` · `contact: Contact` → [Contact](records.md#contact)

### ChatInfo_group

[L1271](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1271) · `type: Literal["group"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupChatScope?: GroupChatScopeInfo` → [GroupChatScopeInfo](variants.md#groupchatscopeinfo)

### ChatInfo_local

[L1276](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1276) · `type: Literal["local"]` · `noteFolder: NoteFolder` → [NoteFolder](records.md#notefolder)

### ChatInfo_contactRequest

[L1280](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1280) · `type: Literal["contactRequest"]` · `contactRequest: UserContactRequest` → [UserContactRequest](records.md#usercontactrequest)

### ChatInfo_contactConnection

[L1284](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1284) · `type: Literal["contactConnection"]` · `contactConnection: PendingContactConnection` → [PendingContactConnection](records.md#pendingcontactconnection)

### ChatItem

[L1298](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1298) · `chatDir: CIDirection` → [CIDirection](variants.md#cidirection) · `meta: CIMeta` → [CIMeta](records.md#cimeta) · `content: CIContent` → [CIContent](variants.md#cicontent) · `mentions: dict[str, CIMention]` → [CIMention](records.md#cimention) · `formattedText?: list[FormattedText]` → [FormattedText](records.md#formattedtext) · `markdownBlocks?: list[MarkdownBlock]` (non-empty) → [MarkdownBlock](variants.md#markdownblock) · `quotedItem?: CIQuote` → [CIQuote](records.md#ciquote) · `reactions: list[CIReactionCount]` → [CIReactionCount](records.md#cireactioncount) · `file?: CIFile` → [CIFile](records.md#cifile)

### ChatItemDeletion

[L1311](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1311) · `deletedChatItem: AChatItem` → [AChatItem](records.md#achatitem) · `toChatItem?: AChatItem` → [AChatItem](records.md#achatitem)

### ChatItemInfo

[L1315](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1315) · `itemVersions: list[ChatItemVersion]` → [ChatItemVersion](records.md#chatitemversion) · `memberDeliveryStatuses?: list[MemberDeliveryStatus]` (non-empty) → [MemberDeliveryStatus](records.md#memberdeliverystatus) · `forwardedFromChatItem?: AChatItem` → [AChatItem](records.md#achatitem) · `fileXftpServers: list[str]`

### ChatItemVersion

[L1321](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1321) · `chatItemVersionId: int` (int64) · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent) · `formattedText?: list[FormattedText]` → [FormattedText](records.md#formattedtext) · `markdownBlocks?: list[MarkdownBlock]` (non-empty) → [MarkdownBlock](variants.md#markdownblock) · `itemVersionTs: str` (ISO-8601 timestamp) · `createdAt: str` (ISO-8601 timestamp)

### ChatListQuery_filters

[L1331](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1331) · `type: Literal["filters"]` · `favorite: bool` · `unread: bool`

### ChatListQuery_search

[L1336](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1336) · `type: Literal["search"]` · `search: str`

### ChatPagination_last

[L1344](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1344) · `type: Literal["last"]` · `count: int` (int)

### ChatPagination_after

[L1348](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1348) · `type: Literal["after"]` · `chatItemId: int` (int64) · `count: int` (int)

### ChatPagination_before

[L1353](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1353) · `type: Literal["before"]` · `chatItemId: int` (int64) · `count: int` (int)

### ChatPagination_around

[L1358](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1358) · `type: Literal["around"]` · `chatItemId: int` (int64) · `count: int` (int)

### ChatPagination_initial

[L1363](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1363) · `type: Literal["initial"]` · `count: int` (int)

### ChatRef

[L1385](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1385) · `chatType: ChatType` → [ChatType](variants.md#chattype) · `chatId: int` (int64) · `chatScope?: GroupChatScope` → [GroupChatScope](variants.md#groupchatscope)

### ChatSettings

[L1394](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1394) · `enableNtfs: MsgFilter` → [MsgFilter](variants.md#msgfilter) · `sendRcpts?: bool` · `favorite: bool`

[Vena’s settings review](../independent.md#chat-notification-settings) requires both mandatory fields. An omitted `sendRcpts` inherits the account choice. A partial observation leaves the complete settings unknown.

### ChatStats

[L1399](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1399) · `unreadCount: int` (int) · `unreadMentions: int` (int) · `reportsCount: int` (int) · `minUnreadItemId: int` (int64) · `unreadChat: bool`

### ChatWallpaper

[L1412](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1412) · `preset?: str` · `imageFile?: str` · `background?: str` · `tint?: str` · `scaleType?: ChatWallpaperScale` → [ChatWallpaperScale](variants.md#chatwallpaperscale) · `scale?: float` (double)

### ClientNotice

[L1422](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1422) · `ttl?: int` (int64)

### CommandError_UNKNOWN

[L1427](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1427) · `type: Literal["UNKNOWN"]`

### CommandError_SYNTAX

[L1430](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1430) · `type: Literal["SYNTAX"]`

### CommandError_PROHIBITED

[L1433](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1433) · `type: Literal["PROHIBITED"]`

### CommandError_NO_AUTH

[L1436](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1436) · `type: Literal["NO_AUTH"]`

### CommandError_HAS_AUTH

[L1439](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1439) · `type: Literal["HAS_AUTH"]`

### CommandError_NO_ENTITY

[L1442](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1442) · `type: Literal["NO_ENTITY"]`

### CommandErrorType_PROHIBITED

[L1456](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1456) · `type: Literal["PROHIBITED"]`

### CommandErrorType_SYNTAX

[L1459](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1459) · `type: Literal["SYNTAX"]`

### CommandErrorType_NO_CONN

[L1462](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1462) · `type: Literal["NO_CONN"]`

### CommandErrorType_SIZE

[L1465](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1465) · `type: Literal["SIZE"]`

### CommandErrorType_LARGE

[L1468](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1468) · `type: Literal["LARGE"]`

### CommentsGroupPreference

[L1481](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1481) · `enable: GroupFeatureEnabled` → [GroupFeatureEnabled](variants.md#groupfeatureenabled) · `duration?: int` (int)

### ComposedMessage

[L1485](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1485) · `fileSource?: CryptoFile` → [CryptoFile](records.md#cryptofile) · `quotedItemId?: int` (int64) · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent) · `mentions: dict[str, int]` (str )

### ConditionsAcceptance_accepted

[L1491](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1491) · `type: Literal["accepted"]` · `acceptedAt?: str` (ISO-8601 timestamp) · `autoAccepted: bool`

### ConditionsAcceptance_required

[L1496](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1496) · `type: Literal["required"]` · `deadline?: str` (ISO-8601 timestamp)

### ConnStatus_new

[L1504](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1504) · `type: Literal["new"]`

### ConnStatus_prepared

[L1507](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1507) · `type: Literal["prepared"]`

### ConnStatus_joined

[L1510](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1510) · `type: Literal["joined"]`

### ConnStatus_requested

[L1513](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1513) · `type: Literal["requested"]`

### ConnStatus_accepted

[L1516](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1516) · `type: Literal["accepted"]`

### ConnStatus_sndReady

[L1519](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1519) · `type: Literal["sndReady"]`

### ConnStatus_ready

[L1522](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1522) · `type: Literal["ready"]`

### ConnStatus_deleted

[L1525](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1525) · `type: Literal["deleted"]`

### ConnStatus_failed

[L1528](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1528) · `type: Literal["failed"]` · `connError: str`

### Connection

[L1548](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1548) · `connId: int` (int64) · `agentConnId: str` · `connChatVersion: int` (int) · `peerChatVRange: VersionRange` → [VersionRange](records.md#versionrange) · `connLevel: int` (int) · `viaContact?: int` (int64) · `viaUserContactLink?: int` (int64) · `viaGroupLink: bool` · `groupLinkId?: str` · `xContactId?: str` · `customUserProfileId?: int` (int64) · `connType: ConnType` → [ConnType](variants.md#conntype) · `connStatus: ConnStatus` → [ConnStatus](variants.md#connstatus) · `contactConnInitiated: bool` · `localAlias: str` · `entityId?: int` (int64) · `connectionCode?: SecurityCode` → [SecurityCode](records.md#securitycode) · `pqSupport: bool` · `pqEncryption: bool` · `pqSndEnabled?: bool` · `pqRcvEnabled?: bool` · `authErrCounter: int` (int) · `quotaErrCounter: int` (int) · `createdAt: str` (ISO-8601 timestamp)

### ConnectionEntity_rcvDirectMsgConnection

[L1574](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1574) · `type: Literal["rcvDirectMsgConnection"]` · `entityConnection: Connection` → [Connection](records.md#connection) · `contact?: Contact` → [Contact](records.md#contact)

### ConnectionEntity_rcvGroupMsgConnection

[L1579](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1579) · `type: Literal["rcvGroupMsgConnection"]` · `entityConnection: Connection` → [Connection](records.md#connection) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupMember: GroupMember` → [GroupMember](records.md#groupmember)

### ConnectionEntity_userContactConnection

[L1585](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1585) · `type: Literal["userContactConnection"]` · `entityConnection: Connection` → [Connection](records.md#connection) · `userContact: UserContact` → [UserContact](records.md#usercontact)

### ConnectionErrorType_NOT_FOUND

[L1598](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1598) · `type: Literal["NOT_FOUND"]`

### ConnectionErrorType_DUPLICATE

[L1601](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1601) · `type: Literal["DUPLICATE"]`

### ConnectionErrorType_SIMPLEX

[L1604](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1604) · `type: Literal["SIMPLEX"]`

### ConnectionErrorType_NOT_ACCEPTED

[L1607](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1607) · `type: Literal["NOT_ACCEPTED"]`

### ConnectionErrorType_NOT_AVAILABLE

[L1610](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1610) · `type: Literal["NOT_AVAILABLE"]`

### ConnectionPlan_invitationLink

[L1625](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1625) · `type: Literal["invitationLink"]` · `invitationLinkPlan: InvitationLinkPlan` → [InvitationLinkPlan](variants.md#invitationlinkplan)

### ConnectionPlan_contactAddress

[L1629](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1629) · `type: Literal["contactAddress"]` · `contactAddressPlan: ContactAddressPlan` → [ContactAddressPlan](variants.md#contactaddressplan)

### ConnectionPlan_groupLink

[L1633](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1633) · `type: Literal["groupLink"]` · `groupLinkPlan: GroupLinkPlan` → [GroupLinkPlan](variants.md#grouplinkplan)

### ConnectionPlan_error

[L1637](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1637) · `type: Literal["error"]` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

### ConnectionStats

[L1650](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1650) · `connAgentVersion: int` (int) · `rcvQueuesInfo: list[RcvQueueInfo]` → [RcvQueueInfo](records.md#rcvqueueinfo) · `sndQueuesInfo: list[SndQueueInfo]` → [SndQueueInfo](records.md#sndqueueinfo) · `ratchetSyncState: RatchetSyncState` → [RatchetSyncState](variants.md#ratchetsyncstate) · `ratchetSyncSupported: bool` · `subStatus?: SubscriptionStatus` → [SubscriptionStatus](variants.md#subscriptionstatus)

### Contact

[L1658](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1658) · `contactId: int` (int64) · `localDisplayName: str` · `profile: LocalProfile` → [LocalProfile](records.md#localprofile) · `activeConn?: Connection` → [Connection](records.md#connection) · `contactUsed: bool` · `contactStatus: ContactStatus` → [ContactStatus](variants.md#contactstatus) · `chatSettings: ChatSettings` → [ChatSettings](records.md#chatsettings) · `userPreferences: Preferences` → [Preferences](records.md#preferences) · `mergedPreferences: ContactUserPreferences` → [ContactUserPreferences](records.md#contactuserpreferences) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp) · `chatTs?: str` (ISO-8601 timestamp) · `preparedContact?: PreparedContact` → [PreparedContact](records.md#preparedcontact) · `contactRequestId?: int` (int64) · `contactRequest?: UserContactRequestRef` → [UserContactRequestRef](records.md#usercontactrequestref) · `contactGroupMemberId?: int` (int64) · `contactGrpInvSent: bool` · `groupDirectInv?: GroupDirectInvitation` → [GroupDirectInvitation](records.md#groupdirectinvitation) · `chatTags: list[int]` (int64) · `chatItemTTL?: int` (int64) · `uiThemes?: UIThemeEntityOverrides` → [UIThemeEntityOverrides](records.md#uithemeentityoverrides) · `chatLayout?: ChatLayout` → [ChatLayout](variants.md#chatlayout) · `chatDeleted: bool` · `customData?: dict[str, object]`

### ContactAddressPlan_ok

[L1684](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1684) · `type: Literal["ok"]` · `contactSLinkData_?: ContactShortLinkData` → [ContactShortLinkData](records.md#contactshortlinkdata) · `ownerVerification?: OwnerVerification` → [OwnerVerification](variants.md#ownerverification)

### ContactAddressPlan_ownLink

[L1689](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1689) · `type: Literal["ownLink"]`

### ContactAddressPlan_connectingConfirmReconnect

[L1692](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1692) · `type: Literal["connectingConfirmReconnect"]`

### ContactAddressPlan_connectingProhibit

[L1695](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1695) · `type: Literal["connectingProhibit"]` · `contact: Contact` → [Contact](records.md#contact)

### ContactAddressPlan_known

[L1699](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1699) · `type: Literal["known"]` · `contact: Contact` → [Contact](records.md#contact)

### ContactAddressPlan_contactViaAddress

[L1703](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1703) · `type: Literal["contactViaAddress"]` · `contact: Contact` → [Contact](records.md#contact)

### ContactShortLinkData

[L1718](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1718) · `profile: Profile` → [Profile](records.md#profile) · `message?: MsgContent` → [MsgContent](variants.md#msgcontent) · `business: bool` · `chatLayout?: ChatLayout` → [ChatLayout](variants.md#chatlayout) · `localBadge?: LocalBadge` → [LocalBadge](records.md#localbadge)

### ContactUserPref_contact

[L1727](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1727) · `type: Literal["contact"]` · `preference: SimplePreference` → [SimplePreference](records.md#simplepreference)

### ContactUserPref_user

[L1731](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1731) · `type: Literal["user"]` · `preference: SimplePreference` → [SimplePreference](records.md#simplepreference)

### ContactUserPreference

[L1739](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1739) · `enabled: PrefEnabled` → [PrefEnabled](records.md#prefenabled) · `userPreference: ContactUserPref` → [ContactUserPref](variants.md#contactuserpref) · `contactPreference: SimplePreference` → [SimplePreference](records.md#simplepreference)

### ContactUserPreferences

[L1744](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1744) · `timedMessages: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `fullDelete: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `reactions: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `voice: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `files: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `calls: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `sessions: ContactUserPreference` → [ContactUserPreference](records.md#contactuserpreference) · `commands?: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### CreatedConnLink

[L1754](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1754) · `connFullLink: str` · `connShortLink?: str`

### CryptoFile

[L1762](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1762) · `filePath: str` · `cryptoArgs?: CryptoFileArgs` → [CryptoFileArgs](records.md#cryptofileargs)

### CryptoFileArgs

[L1766](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1766) · `fileKey: str` · `fileNonce: str`

### CtrlAppInfo

[L1772](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1772) · `appVersionRange: AppVersionRange` → [AppVersionRange](records.md#appversionrange) · `deviceName: str` · `compression: bool`

### DroppedMsg

[L1777](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1777) · `brokerTs: str` (ISO-8601 timestamp) · `attempts: int` (int)

### E2EInfo

[L1781](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1781) · `public?: bool` · `pqEnabled?: bool`

### ErrorType_BLOCK

[L1785](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1785) · `type: Literal["BLOCK"]`

### ErrorType_SESSION

[L1788](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1788) · `type: Literal["SESSION"]`

### ErrorType_CMD

[L1791](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1791) · `type: Literal["CMD"]` · `cmdErr: CommandError` → [CommandError](variants.md#commanderror)

### ErrorType_PROXY

[L1795](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1795) · `type: Literal["PROXY"]` · `proxyErr: ProxyError` → [ProxyError](variants.md#proxyerror)

### ErrorType_AUTH

[L1799](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1799) · `type: Literal["AUTH"]`

### ErrorType_BLOCKED

[L1802](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1802) · `type: Literal["BLOCKED"]` · `blockInfo: BlockingInfo` → [BlockingInfo](records.md#blockinginfo)

### ErrorType_SERVICE

[L1806](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1806) · `type: Literal["SERVICE"]`

### ErrorType_CRYPTO

[L1809](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1809) · `type: Literal["CRYPTO"]`

### ErrorType_QUOTA

[L1812](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1812) · `type: Literal["QUOTA"]`

### ErrorType_STORE

[L1815](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1815) · `type: Literal["STORE"]` · `storeErr: str`

### ErrorType_NO_MSG

[L1819](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1819) · `type: Literal["NO_MSG"]`

### ErrorType_LARGE_MSG

[L1822](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1822) · `type: Literal["LARGE_MSG"]`

### ErrorType_EXPIRED

[L1825](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1825) · `type: Literal["EXPIRED"]`

### ErrorType_INTERNAL

[L1828](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1828) · `type: Literal["INTERNAL"]`

### ErrorType_NAME

[L1831](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1831) · `type: Literal["NAME"]` · `nameErr: NameErrorType` → [NameErrorType](variants.md#nameerrortype)

### ErrorType_DUPLICATE_

[L1835](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1835) · `type: Literal["DUPLICATE_"]`

### FileDescr

[L1861](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1861) · `fileDescrText: str` · `fileDescrPartNo: int` (int) · `fileDescrComplete: bool`

### FileError_auth

[L1866](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1866) · `type: Literal["auth"]`

### FileError_blocked

[L1869](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1869) · `type: Literal["blocked"]` · `server: str` · `blockInfo: BlockingInfo` → [BlockingInfo](records.md#blockinginfo)

### FileError_noFile

[L1874](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1874) · `type: Literal["noFile"]`

### FileError_relay

[L1877](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1877) · `type: Literal["relay"]` · `srvError: SrvError` → [SrvError](variants.md#srverror)

### FileError_other

[L1881](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1881) · `type: Literal["other"]` · `fileError: str`

### FileErrorType_NOT_APPROVED

[L1895](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1895) · `type: Literal["NOT_APPROVED"]`

### FileErrorType_SIZE

[L1898](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1898) · `type: Literal["SIZE"]`

### FileErrorType_REDIRECT

[L1901](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1901) · `type: Literal["REDIRECT"]` · `redirectError: str`

### FileErrorType_FILE_IO

[L1905](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1905) · `type: Literal["FILE_IO"]` · `fileIOError: str`

### FileErrorType_NO_FILE

[L1909](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1909) · `type: Literal["NO_FILE"]`

### FileInvitation

[L1922](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1922) · `fileName: str` · `fileSize: int` (int64) · `fileDigest?: str` · `fileConnReq?: str` · `fileInline?: InlineFileMode` → [InlineFileMode](variants.md#inlinefilemode) · `fileDescr?: FileDescr` → [FileDescr](records.md#filedescr) · `fileBadge?: BadgeProof` → [BadgeProof](records.md#badgeproof)

### FileProhibited

[L1931](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1931) · `maxSize: int` (int64) · `badgeStatus?: BadgeStatus` → [BadgeStatus](variants.md#badgestatus)

### FileTransferMeta

[L1939](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1939) · `fileId: int` (int64) · `xftpSndFile?: XFTPSndFile` → [XFTPSndFile](records.md#xftpsndfile) · `xftpRedirectFor?: int` (int64) · `fileName: str` · `filePath: str` · `fileSize: int` (int64) · `fileInline?: InlineFileMode` → [InlineFileMode](variants.md#inlinefilemode) · `chunkSize: int` (int64) · `cancelled: bool`

### Format_bold

[L1954](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1954) · `type: Literal["bold"]` · `singleStar: bool`

### Format_italic

[L1958](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1958) · `type: Literal["italic"]`

### Format_strikeThrough

[L1961](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1961) · `type: Literal["strikeThrough"]`

### Format_snippet

[L1964](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1964) · `type: Literal["snippet"]`

### Format_secret

[L1967](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1967) · `type: Literal["secret"]`

### Format_small

[L1970](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1970) · `type: Literal["small"]`

### Format_colored

[L1973](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1973) · `type: Literal["colored"]` · `color: Color` → [Color](variants.md#color)

### Format_uri

[L1977](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1977) · `type: Literal["uri"]`

### Format_hyperLink

[L1980](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1980) · `type: Literal["hyperLink"]` · `showText?: str` · `linkUri: str`

### Format_simplexLink

[L1985](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1985) · `type: Literal["simplexLink"]` · `showText?: str` · `linkType: SimplexLinkType` → [SimplexLinkType](variants.md#simplexlinktype) · `simplexUri: str` · `smpHosts: list[str]` (non-empty)

### Format_simplexName

[L1992](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1992) · `type: Literal["simplexName"]` · `nameInfo: SimplexNameInfo` → [SimplexNameInfo](records.md#simplexnameinfo)

### Format_command

[L1996](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1996) · `type: Literal["command"]` · `commandStr: str`

### Format_mention

[L2000](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2000) · `type: Literal["mention"]` · `memberName: str`

### Format_email

[L2004](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2004) · `type: Literal["email"]`

### Format_phone

[L2007](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2007) · `type: Literal["phone"]`

### Format_escape

[L2010](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2010) · `type: Literal["escape"]`

### Format_markup

[L2013](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2013) · `type: Literal["markup"]` · `token: BlockToken` → [BlockToken](variants.md#blocktoken)

### FormattedText

[L2039](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2039) · `format?: Format` → [Format](variants.md#format) · `text: str`

### FullGroupPreferences

[L2043](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2043) · `timedMessages: TimedMessagesGroupPreference` → [TimedMessagesGroupPreference](records.md#timedmessagesgrouppreference) · `directMessages: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `fullDelete: GroupPreference` → [GroupPreference](records.md#grouppreference) · `reactions: GroupPreference` → [GroupPreference](records.md#grouppreference) · `voice: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `files: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `simplexLinks: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `reports: GroupPreference` → [GroupPreference](records.md#grouppreference) · `history: GroupPreference` → [GroupPreference](records.md#grouppreference) · `support: SupportGroupPreference` → [SupportGroupPreference](records.md#supportgrouppreference) · `sessions: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `comments: CommentsGroupPreference` → [CommentsGroupPreference](records.md#commentsgrouppreference) · `signMessages: GroupPreference` → [GroupPreference](records.md#grouppreference) · `commands: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### FullPreferences

[L2059](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2059) · `timedMessages: TimedMessagesPreference` → [TimedMessagesPreference](records.md#timedmessagespreference) · `fullDelete: SimplePreference` → [SimplePreference](records.md#simplepreference) · `reactions: SimplePreference` → [SimplePreference](records.md#simplepreference) · `voice: SimplePreference` → [SimplePreference](records.md#simplepreference) · `files: SimplePreference` → [SimplePreference](records.md#simplepreference) · `calls: SimplePreference` → [SimplePreference](records.md#simplepreference) · `sessions: SimplePreference` → [SimplePreference](records.md#simplepreference) · `commands: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### Group

[L2069](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2069) · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `members: list[GroupMember]` → [GroupMember](records.md#groupmember)

### GroupChatScope_memberSupport

[L2073](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2073) · `type: Literal["memberSupport"]` · `groupMemberId_?: int` (int64)

### GroupChatScopeInfo_memberSupport

[L2085](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2085) · `type: Literal["memberSupport"]` · `groupMember_?: GroupMember` → [GroupMember](records.md#groupmember)

### GroupDirectInvitation

[L2093](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2093) · `groupDirectInvLink: str` · `fromGroupId_?: int` (int64) · `fromGroupMemberId_?: int` (int64) · `fromGroupMemberConnId_?: int` (int64) · `groupDirectInvStartedConnection: bool`

### GroupInfo

[L2104](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2104) · `groupId: int` (int64) · `useRelays: bool` · `relayOwnStatus?: RelayStatus` → [RelayStatus](variants.md#relaystatus) · `localDisplayName: str` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile) · `localAlias: str` · `businessChat?: BusinessChatInfo` → [BusinessChatInfo](records.md#businesschatinfo) · `fullGroupPreferences: FullGroupPreferences` → [FullGroupPreferences](records.md#fullgrouppreferences) · `membership: GroupMember` → [GroupMember](records.md#groupmember) · `chatSettings: ChatSettings` → [ChatSettings](records.md#chatsettings) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp) · `chatTs?: str` (ISO-8601 timestamp) · `userMemberProfileSentAt?: str` (ISO-8601 timestamp) · `preparedGroup?: PreparedGroup` → [PreparedGroup](records.md#preparedgroup) · `chatTags: list[int]` (int64) · `chatItemTTL?: int` (int64) · `uiThemes?: UIThemeEntityOverrides` → [UIThemeEntityOverrides](records.md#uithemeentityoverrides) · `customData?: dict[str, object]` · `groupSummary: GroupSummary` → [GroupSummary](records.md#groupsummary) · `rosterVersion?: int` (int64) · `membersRequireAttention: int` (int) · `viaGroupLinkUri?: str` · `groupDomainVerified?: bool`

### GroupLink

[L2130](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2130) · `userContactLinkId: int` (int64) · `connLinkContact: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `shortLinkDataSet: bool` · `shortLinkLargeDataSet: bool` · `groupLinkId: str` · `acceptMemberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### GroupLinkOwner

[L2138](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2138) · `memberId: str` · `memberKey: str`

### GroupLinkPlan_ok

[L2142](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2142) · `type: Literal["ok"]` · `groupSLinkInfo_?: GroupShortLinkInfo` → [GroupShortLinkInfo](records.md#groupshortlinkinfo) · `groupSLinkData_?: GroupShortLinkData` → [GroupShortLinkData](records.md#groupshortlinkdata) · `ownerVerification?: OwnerVerification` → [OwnerVerification](variants.md#ownerverification)

### GroupLinkPlan_ownLink

[L2148](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2148) · `type: Literal["ownLink"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

### GroupLinkPlan_connectingConfirmReconnect

[L2152](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2152) · `type: Literal["connectingConfirmReconnect"]`

### GroupLinkPlan_connectingProhibit

[L2155](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2155) · `type: Literal["connectingProhibit"]` · `groupInfo_?: GroupInfo` → [GroupInfo](records.md#groupinfo)

### GroupLinkPlan_known

[L2159](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2159) · `type: Literal["known"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo) · `groupUpdated: bool` · `ownerVerification?: OwnerVerification` → [OwnerVerification](variants.md#ownerverification) · `linkOwners: list[GroupLinkOwner]` → [GroupLinkOwner](records.md#grouplinkowner)

### GroupLinkPlan_noRelays

[L2166](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2166) · `type: Literal["noRelays"]` · `groupSLinkData_?: GroupShortLinkData` → [GroupShortLinkData](records.md#groupshortlinkdata)

### GroupLinkPlan_updateRequired

[L2170](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2170) · `type: Literal["updateRequired"]` · `groupSLinkData_?: GroupShortLinkData` → [GroupShortLinkData](records.md#groupshortlinkdata)

### GroupMember

[L2186](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2186) · `groupMemberId: int` (int64) · `groupId: int` (int64) · `indexInGroup: int` (int64) · `memberId: str` · `memberRole: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole) · `memberCategory: GroupMemberCategory` → [GroupMemberCategory](variants.md#groupmembercategory) · `memberStatus: GroupMemberStatus` → [GroupMemberStatus](variants.md#groupmemberstatus) · `memberSettings: GroupMemberSettings` → [GroupMemberSettings](records.md#groupmembersettings) · `blockedByAdmin: bool` · `invitedBy: InvitedBy` → [InvitedBy](variants.md#invitedby) · `invitedByGroupMemberId?: int` (int64) · `localDisplayName: str` · `memberProfile: LocalProfile` → [LocalProfile](records.md#localprofile) · `memberContactId?: int` (int64) · `memberContactProfileId: int` (int64) · `activeConn?: Connection` → [Connection](records.md#connection) · `memberChatVRange: VersionRange` → [VersionRange](records.md#versionrange) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp) · `supportChat?: GroupSupportChat` → [GroupSupportChat](records.md#groupsupportchat) · `memberPubKey?: str` · `relayLink?: str` · `memberVerifiedCode?: SecurityCode` → [SecurityCode](records.md#securitycode)

### GroupMemberAdmission

[L2211](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2211) · `review?: MemberCriteria` → [MemberCriteria](variants.md#membercriteria)

### GroupMemberRef

[L2216](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2216) · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### GroupMemberSettings

[L2222](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2222) · `showMessages: bool`

**Vena** saves an observed [personal choice](../independent.md#personal-member-settings) independently of `blockedByAdmin`. A missing setting in an older store remains unknown.

### GroupOwnerContact

[L2227](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2227) · `contactId: int` (int64) · `memberId: str`

### GroupPreference

[L2235](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2235) · `enable: GroupFeatureEnabled` → [GroupFeatureEnabled](variants.md#groupfeatureenabled)

### GroupPreferences

[L2238](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2238) · `timedMessages?: TimedMessagesGroupPreference` → [TimedMessagesGroupPreference](records.md#timedmessagesgrouppreference) · `directMessages?: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `fullDelete?: GroupPreference` → [GroupPreference](records.md#grouppreference) · `reactions?: GroupPreference` → [GroupPreference](records.md#grouppreference) · `voice?: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `files?: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `simplexLinks?: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `reports?: GroupPreference` → [GroupPreference](records.md#grouppreference) · `history?: GroupPreference` → [GroupPreference](records.md#grouppreference) · `support?: SupportGroupPreference` → [SupportGroupPreference](records.md#supportgrouppreference) · `sessions?: RoleGroupPreference` → [RoleGroupPreference](records.md#rolegrouppreference) · `comments?: CommentsGroupPreference` → [CommentsGroupPreference](records.md#commentsgrouppreference) · `signMessages?: GroupPreference` → [GroupPreference](records.md#grouppreference) · `commands?: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### GroupProfile

[L2254](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2254) · `displayName: str` · `fullName: str` · `shortDescr?: str` · `description?: str` · `image?: str` · `publicGroup?: PublicGroupProfile` → [PublicGroupProfile](records.md#publicgroupprofile) · `groupPreferences?: GroupPreferences` → [GroupPreferences](records.md#grouppreferences) · `memberAdmission?: GroupMemberAdmission` → [GroupMemberAdmission](records.md#groupmemberadmission) · `chatLayout?: ChatLayout` → [ChatLayout](variants.md#chatlayout)

### GroupRelay

[L2265](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2265) · `groupRelayId: int` (int64) · `groupMemberId: int` (int64) · `userChatRelay: UserChatRelay` → [UserChatRelay](records.md#userchatrelay) · `relayStatus: RelayStatus` → [RelayStatus](variants.md#relaystatus) · `relayLink?: str` · `relayCap: RelayCapabilities` → [RelayCapabilities](records.md#relaycapabilities)

### GroupShortLinkData

[L2273](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2273) · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile) · `publicGroupData?: PublicGroupData` → [PublicGroupData](records.md#publicgroupdata)

### GroupShortLinkInfo

[L2277](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2277) · `direct: bool` · `groupRelays: list[str]` · `publicGroupId?: str`

### GroupSndStatus_new

[L2282](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2282) · `type: Literal["new"]`

### GroupSndStatus_forwarded

[L2285](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2285) · `type: Literal["forwarded"]`

### GroupSndStatus_inactive

[L2288](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2288) · `type: Literal["inactive"]`

### GroupSndStatus_sent

[L2291](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2291) · `type: Literal["sent"]`

### GroupSndStatus_rcvd

[L2294](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2294) · `type: Literal["rcvd"]` · `msgRcptStatus: MsgReceiptStatus` → [MsgReceiptStatus](variants.md#msgreceiptstatus)

### GroupSndStatus_error

[L2298](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2298) · `type: Literal["error"]` · `agentError: SndError` → [SndError](variants.md#snderror)

### GroupSndStatus_warning

[L2302](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2302) · `type: Literal["warning"]` · `agentError: SndError` → [SndError](variants.md#snderror)

### GroupSndStatus_invalid

[L2306](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2306) · `type: Literal["invalid"]` · `text: str`

### GroupSummary

[L2323](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2323) · `currentMembers: int` (int64) · `publicMemberCount?: int` (int64)

### GroupSupportChat

[L2327](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2327) · `chatTs: str` (ISO-8601 timestamp) · `unread: int` (int64) · `memberAttention: int` (int64) · `mentions: int` (int64) · `lastMsgFromMemberTs?: str` (ISO-8601 timestamp)

### InvitationLinkPlan_ok

[L2342](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2342) · `type: Literal["ok"]` · `contactSLinkData_?: ContactShortLinkData` → [ContactShortLinkData](records.md#contactshortlinkdata) · `ownerVerification?: OwnerVerification` → [OwnerVerification](variants.md#ownerverification)

### InvitationLinkPlan_ownLink

[L2347](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2347) · `type: Literal["ownLink"]`

### InvitationLinkPlan_connecting

[L2350](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2350) · `type: Literal["connecting"]` · `contact_?: Contact` → [Contact](records.md#contact)

### InvitationLinkPlan_known

[L2354](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2354) · `type: Literal["known"]` · `contact: Contact` → [Contact](records.md#contact)

### InvitedBy_contact

[L2367](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2367) · `type: Literal["contact"]` · `byContactId: int` (int64)

### InvitedBy_user

[L2371](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2371) · `type: Literal["user"]`

### InvitedBy_unknown

[L2374](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2374) · `type: Literal["unknown"]`

### KeepAliveOpts

[L2381](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2381) · `keepIdle: int` (int) · `keepIntvl: int` (int) · `keepCnt: int` (int)

### LinkContent_page

[L2386](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2386) · `type: Literal["page"]`

### LinkContent_image

[L2389](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2389) · `type: Literal["image"]`

### LinkContent_video

[L2392](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2392) · `type: Literal["video"]` · `duration?: int` (int)

### LinkContent_unknown

[L2396](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2396) · `type: Literal["unknown"]` · `tag: str` · `json: dict[str, object]`

### LinkOwnerSig

[L2405](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2405) · `ownerId?: str` · `chatBinding: str` · `ownerSig: str`

### LinkPreview

[L2410](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2410) · `uri: str` · `title: str` · `description: str` · `image: str` · `content?: LinkContent` → [LinkContent](variants.md#linkcontent)

### ListEntry

[L2417](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2417) · `number?: str` · `content: SegmentRange` → [SegmentRange](records.md#segmentrange) · `items: list[ListEntry]` → [ListEntry](records.md#listentry)

### LocalBadge

[L2422](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2422) · `badge: BadgeInfo` → [BadgeInfo](records.md#badgeinfo) · `status: BadgeStatus` → [BadgeStatus](variants.md#badgestatus)

### LocalProfile

[L2426](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2426) · `profileId: int` (int64) · `displayName: str` · `fullName: str` · `shortDescr?: str` · `description?: str` · `image?: str` · `contactLink?: str` · `preferences?: Preferences` → [Preferences](records.md#preferences) · `peerType?: ChatPeerType` → [ChatPeerType](variants.md#chatpeertype) · `localBadge?: LocalBadge` → [LocalBadge](records.md#localbadge) · `localAlias: str` · `contactDomain?: SimplexDomainClaim` → [SimplexDomainClaim](records.md#simplexdomainclaim) · `contactDomainVerified?: bool`

### MarkdownBlock_paragraph

[L2441](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2441) · `type: Literal["paragraph"]` · `content: SegmentRange` → [SegmentRange](records.md#segmentrange)

### MarkdownBlock_heading

[L2445](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2445) · `type: Literal["heading"]` · `level: int` (int) · `content: SegmentRange` → [SegmentRange](records.md#segmentrange)

### MarkdownBlock_codeBlock

[L2450](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2450) · `type: Literal["codeBlock"]` · `language?: str` · `content: SegmentRange` → [SegmentRange](records.md#segmentrange)

### MarkdownBlock_quote

[L2455](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2455) · `type: Literal["quote"]` · `content: SegmentRange` → [SegmentRange](records.md#segmentrange)

### MarkdownBlock_list

[L2459](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2459) · `type: Literal["list"]` · `items: list[ListEntry]` (non-empty) → [ListEntry](records.md#listentry)

### MarkdownBlock_table

[L2463](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2463) · `type: Literal["table"]` · `columns: list[TableAlign]` (non-empty) → [TableAlign](variants.md#tablealign) · `header: list[SegmentRange]` → [SegmentRange](records.md#segmentrange) · `rows: list[list[SegmentRange]]` → [SegmentRange](records.md#segmentrange)

### MarkdownBlock_rule

[L2469](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2469) · `type: Literal["rule"]` · `mark: SegmentRange` → [SegmentRange](records.md#segmentrange)

### MemberDeliveryStatus

[L2487](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2487) · `groupMemberId: int` (int64) · `memberDeliveryStatus: GroupSndStatus` → [GroupSndStatus](variants.md#groupsndstatus) · `sentViaProxy?: bool`

### MsgChatLink_contact

[L2494](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2494) · `type: Literal["contact"]` · `connLink: str` · `profile: Profile` → [Profile](records.md#profile) · `business: bool`

### MsgChatLink_invitation

[L2500](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2500) · `type: Literal["invitation"]` · `invLink: str` · `profile: Profile` → [Profile](records.md#profile)

### MsgChatLink_group

[L2505](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2505) · `type: Literal["group"]` · `connLink: str` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

### MsgContent_text

[L2514](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2514) · `type: Literal["text"]` · `text: str`

### MsgContent_link

[L2518](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2518) · `type: Literal["link"]` · `text: str` · `preview: LinkPreview` → [LinkPreview](records.md#linkpreview)

### MsgContent_image

[L2523](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2523) · `type: Literal["image"]` · `text: str` · `image: str`

### MsgContent_video

[L2528](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2528) · `type: Literal["video"]` · `text: str` · `image: str` · `duration: int` (int)

### MsgContent_voice

[L2534](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2534) · `type: Literal["voice"]` · `text: str` · `duration: int` (int)

### MsgContent_file

[L2539](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2539) · `type: Literal["file"]` · `text: str`

### MsgContent_report

[L2543](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2543) · `type: Literal["report"]` · `text: str` · `reason: ReportReason` → [ReportReason](variants.md#reportreason)

### MsgContent_chat

[L2548](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2548) · `type: Literal["chat"]` · `text: str` · `chatLink: MsgChatLink` → [MsgChatLink](variants.md#msgchatlink) · `ownerSig?: LinkOwnerSig` → [LinkOwnerSig](records.md#linkownersig)

### MsgContent_unknown

[L2554](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2554) · `type: Literal["unknown"]` · `tag: str` · `text: str` · `json: dict[str, object]`

### MsgErrorType_msgSkipped

[L2580](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2580) · `type: Literal["msgSkipped"]` · `fromMsgId: int` (int64) · `toMsgId: int` (int64)

### MsgErrorType_msgBadId

[L2585](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2585) · `type: Literal["msgBadId"]` · `msgId: int` (int64)

### MsgErrorType_msgBadHash

[L2589](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2589) · `type: Literal["msgBadHash"]`

### MsgErrorType_msgDuplicate

[L2592](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2592) · `type: Literal["msgDuplicate"]`

### MsgReaction_emoji

[L2606](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2606) · `type: Literal["emoji"]` · `emoji: str`

### MsgReaction_unknown

[L2610](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2610) · `type: Literal["unknown"]` · `tag: str` · `json: dict[str, object]`

### MsgVerified_signed

[L2623](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2623) · `type: Literal["signed"]` · `sigStatus: MsgSigStatus` → [MsgSigStatus](variants.md#msgsigstatus)

### MsgVerified_sigMissing

[L2627](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2627) · `type: Literal["sigMissing"]`

### NameErrorType_NO_RESOLVER

[L2634](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2634) · `type: Literal["NO_RESOLVER"]`

### NameErrorType_NOT_FOUND

[L2637](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2637) · `type: Literal["NOT_FOUND"]`

### NameErrorType_RESOLVER

[L2640](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2640) · `type: Literal["RESOLVER"]` · `resolverErr: str`

### NavigationInfo

[L2648](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2648) · `afterUnread: int` (int) · `afterTotal: int` (int)

### NetworkConfig

[L2652](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2652) · `socksProxy?: str` · `socksMode: SocksMode` → [SocksMode](variants.md#socksmode) · `hostMode: HostMode` → [HostMode](variants.md#hostmode) · `requiredHostMode: bool` · `sessionMode: TransportSessionMode` → [TransportSessionMode](variants.md#transportsessionmode) · `smpProxyMode: SMPProxyMode` → [SMPProxyMode](variants.md#smpproxymode) · `smpProxyFallback: SMPProxyFallback` → [SMPProxyFallback](variants.md#smpproxyfallback) · `smpWebPortServers: SMPWebPortServers` → [SMPWebPortServers](variants.md#smpwebportservers) · `tcpConnectTimeout: NetworkTimeout` → [NetworkTimeout](records.md#networktimeout) · `tcpTimeout: NetworkTimeout` → [NetworkTimeout](records.md#networktimeout) · `tcpTimeoutPerKb: int` (int64) · `rcvConcurrency: int` (int) · `tcpKeepAlive?: KeepAliveOpts` → [KeepAliveOpts](records.md#keepaliveopts) · `smpPingInterval: int` (int64) · `smpPingCount: int` (int) · `logTLSErrors: bool`

### NetworkError_connectError

[L2670](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2670) · `type: Literal["connectError"]` · `connectError: str`

### NetworkError_tLSError

[L2674](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2674) · `type: Literal["tLSError"]` · `tlsError: str`

### NetworkError_unknownCAError

[L2678](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2678) · `type: Literal["unknownCAError"]`

### NetworkError_failedError

[L2681](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2681) · `type: Literal["failedError"]`

### NetworkError_timeoutError

[L2684](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2684) · `type: Literal["timeoutError"]`

### NetworkError_subscribeError

[L2687](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2687) · `type: Literal["subscribeError"]` · `subscribeError: str`

### NetworkTimeout

[L2702](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2702) · `backgroundTimeout: int` (int) · `interactiveTimeout: int` (int)

### NewUser

[L2706](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2706) · `profile?: Profile` → [Profile](records.md#profile) · `pastTimestamp: bool` · `userChatRelay: bool` · `clientService: bool`

### NoteFolder

[L2712](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2712) · `noteFolderId: int` (int64) · `userId: int` (int64) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp) · `chatTs: str` (ISO-8601 timestamp) · `favorite: bool` · `unread: bool`

### OwnerVerification_verified

[L2723](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2723) · `type: Literal["verified"]`

### OwnerVerification_failed

[L2726](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2726) · `type: Literal["failed"]` · `reason: str`

### PaginationByTime_last

[L2734](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2734) · `type: Literal["last"]` · `count: int` (int)

### PendingContactConnection

[L2746](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2746) · `pccConnId: int` (int64) · `pccAgentConnId: str` · `pccConnStatus: ConnStatus` → [ConnStatus](variants.md#connstatus) · `viaContactUri: bool` · `viaUserContactLink?: int` (int64) · `groupLinkId?: str` · `customUserProfileId?: int` (int64) · `connLinkInv?: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `localAlias: str` · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp)

### PrefEnabled

[L2765](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2765) · `forUser: bool` · `forContact: bool`

### Preferences

[L2769](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2769) · `timedMessages?: TimedMessagesPreference` → [TimedMessagesPreference](records.md#timedmessagespreference) · `fullDelete?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `reactions?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `voice?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `files?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `calls?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `sessions?: SimplePreference` → [SimplePreference](records.md#simplepreference) · `commands?: list[ChatBotCommand]` → [ChatBotCommand](variants.md#chatbotcommand)

### PreparedContact

[L2779](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2779) · `connLinkToConnect: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `uiConnLinkType: ConnectionMode` → [ConnectionMode](variants.md#connectionmode) · `welcomeSharedMsgId?: str` · `requestSharedMsgId?: str`

### PreparedGroup

[L2785](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2785) · `connLinkToConnect: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `connLinkPreparedConnection: bool` · `connLinkStartedConnection: bool` · `welcomeSharedMsgId?: str` · `requestSharedMsgId?: str`

### Profile

[L2792](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2792) · `displayName: str` · `fullName: str` · `shortDescr?: str` · `description?: str` · `image?: str` · `contactLink?: str` · `preferences?: Preferences` → [Preferences](records.md#preferences) · `peerType?: ChatPeerType` → [ChatPeerType](variants.md#chatpeertype) · `badge?: BadgeProof` → [BadgeProof](records.md#badgeproof) · `contactDomain?: SimplexDomainClaim` → [SimplexDomainClaim](records.md#simplexdomainclaim)

### ProxyClientError_protocolError

[L2804](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2804) · `type: Literal["protocolError"]` · `protocolErr: ErrorType` → [ErrorType](variants.md#errortype)

### ProxyClientError_unexpectedResponse

[L2808](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2808) · `type: Literal["unexpectedResponse"]` · `responseStr: str`

### ProxyClientError_responseError

[L2812](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2812) · `type: Literal["responseError"]` · `responseErr: ErrorType` → [ErrorType](variants.md#errortype)

### ProxyError_PROTOCOL

[L2824](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2824) · `type: Literal["PROTOCOL"]` · `protocolErr: ErrorType` → [ErrorType](variants.md#errortype)

### ProxyError_BROKER

[L2828](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2828) · `type: Literal["BROKER"]` · `brokerErr: BrokerErrorType` → [BrokerErrorType](variants.md#brokererrortype)

### ProxyError_BASIC_AUTH

[L2832](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2832) · `type: Literal["BASIC_AUTH"]`

### ProxyError_NO_SESSION

[L2835](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2835) · `type: Literal["NO_SESSION"]`

### PublicGroupAccess

[L2842](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2842) · `groupWebPage?: str` · `groupDomainClaim?: SimplexDomainClaim` → [SimplexDomainClaim](records.md#simplexdomainclaim) · `domainWebPage: bool` · `allowEmbedding: bool`

### PublicGroupData

[L2848](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2848) · `publicMemberCount: int` (int64)

### PublicGroupProfile

[L2851](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2851) · `groupType: GroupType` → [GroupType](variants.md#grouptype) · `groupLink: str` · `publicGroupId: str` · `publicGroupAccess?: PublicGroupAccess` → [PublicGroupAccess](records.md#publicgroupaccess)

### RCErrorType_internal

[L2859](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2859) · `type: Literal["internal"]` · `internalErr: str`

### RCErrorType_identity

[L2863](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2863) · `type: Literal["identity"]`

### RCErrorType_noLocalAddress

[L2866](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2866) · `type: Literal["noLocalAddress"]`

### RCErrorType_newController

[L2869](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2869) · `type: Literal["newController"]`

### RCErrorType_notDiscovered

[L2872](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2872) · `type: Literal["notDiscovered"]`

### RCErrorType_tLSStartFailed

[L2875](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2875) · `type: Literal["tLSStartFailed"]`

### RCErrorType_exception

[L2878](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2878) · `type: Literal["exception"]` · `exception: str`

### RCErrorType_ctrlAuth

[L2882](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2882) · `type: Literal["ctrlAuth"]`

### RCErrorType_ctrlNotFound

[L2885](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2885) · `type: Literal["ctrlNotFound"]`

### RCErrorType_ctrlError

[L2888](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2888) · `type: Literal["ctrlError"]` · `ctrlErr: str`

### RCErrorType_invitation

[L2892](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2892) · `type: Literal["invitation"]`

### RCErrorType_version

[L2895](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2895) · `type: Literal["version"]`

### RCErrorType_encrypt

[L2898](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2898) · `type: Literal["encrypt"]`

### RCErrorType_decrypt

[L2901](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2901) · `type: Literal["decrypt"]`

### RCErrorType_blockSize

[L2904](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2904) · `type: Literal["blockSize"]`

### RCErrorType_syntax

[L2907](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2907) · `type: Literal["syntax"]` · `syntaxErr: str`

### RcvConnEvent_switchQueue

[L2934](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2934) · `type: Literal["switchQueue"]` · `phase: SwitchPhase` → [SwitchPhase](variants.md#switchphase)

### RcvConnEvent_ratchetSync

[L2938](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2938) · `type: Literal["ratchetSync"]` · `syncStatus: RatchetSyncState` → [RatchetSyncState](variants.md#ratchetsyncstate)

### RcvConnEvent_verificationCodeReset

[L2942](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2942) · `type: Literal["verificationCodeReset"]`

### RcvConnEvent_pqEnabled

[L2945](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2945) · `type: Literal["pqEnabled"]` · `enabled: bool`

### RcvDirectEvent_contactDeleted

[L2958](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2958) · `type: Literal["contactDeleted"]`

### RcvDirectEvent_profileUpdated

[L2961](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2961) · `type: Literal["profileUpdated"]` · `fromProfile: Profile` → [Profile](records.md#profile) · `toProfile: Profile` → [Profile](records.md#profile)

### RcvDirectEvent_groupInvLinkReceived

[L2966](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2966) · `type: Literal["groupInvLinkReceived"]` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

### RcvFileDescr

[L2978](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2978) · `fileDescrId: int` (int64) · `fileDescrText: str` · `fileDescrPartNo: int` (int) · `fileDescrComplete: bool`

### RcvFileStatus_new

[L2984](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2984) · `type: Literal["new"]`

### RcvFileStatus_accepted

[L2987](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2987) · `type: Literal["accepted"]` · `filePath: str`

### RcvFileStatus_connected

[L2991](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2991) · `type: Literal["connected"]` · `filePath: str`

### RcvFileStatus_complete

[L2995](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2995) · `type: Literal["complete"]` · `filePath: str`

### RcvFileStatus_cancelled

[L2999](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2999) · `type: Literal["cancelled"]` · `filePath_?: str`

### RcvFileTransfer

[L3013](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3013) · `fileId: int` (int64) · `xftpRcvFile?: XFTPRcvFile` → [XFTPRcvFile](records.md#xftprcvfile) · `fileInvitation: FileInvitation` → [FileInvitation](records.md#fileinvitation) · `fileProhibited?: FileProhibited` → [FileProhibited](records.md#fileprohibited) · `fileStatus: RcvFileStatus` → [RcvFileStatus](variants.md#rcvfilestatus) · `fileType: FileType` → [FileType](variants.md#filetype) · `rcvFileInline?: InlineFileMode` → [InlineFileMode](variants.md#inlinefilemode) · `senderDisplayName: str` · `chunkSize: int` (int64) · `cancelled: bool` · `grpMemberId?: int` (int64) · `cryptoArgs?: CryptoFileArgs` → [CryptoFileArgs](records.md#cryptofileargs)

### RcvGroupEvent_memberAdded

[L3027](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3027) · `type: Literal["memberAdded"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### RcvGroupEvent_memberConnected

[L3032](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3032) · `type: Literal["memberConnected"]`

### RcvGroupEvent_memberAccepted

[L3035](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3035) · `type: Literal["memberAccepted"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### RcvGroupEvent_userAccepted

[L3040](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3040) · `type: Literal["userAccepted"]`

### RcvGroupEvent_memberLeft

[L3043](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3043) · `type: Literal["memberLeft"]`

### RcvGroupEvent_memberRole

[L3046](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3046) · `type: Literal["memberRole"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile) · `role: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### RcvGroupEvent_memberBlocked

[L3052](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3052) · `type: Literal["memberBlocked"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile) · `blocked: bool`

### RcvGroupEvent_userRole

[L3058](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3058) · `type: Literal["userRole"]` · `role: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### RcvGroupEvent_memberDeleted

[L3062](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3062) · `type: Literal["memberDeleted"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### RcvGroupEvent_userDeleted

[L3067](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3067) · `type: Literal["userDeleted"]`

### RcvGroupEvent_groupDeleted

[L3070](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3070) · `type: Literal["groupDeleted"]`

### RcvGroupEvent_groupUpdated

[L3073](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3073) · `type: Literal["groupUpdated"]` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

### RcvGroupEvent_invitedViaGroupLink

[L3077](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3077) · `type: Literal["invitedViaGroupLink"]`

### RcvGroupEvent_memberCreatedContact

[L3080](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3080) · `type: Literal["memberCreatedContact"]`

### RcvGroupEvent_memberProfileUpdated

[L3083](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3083) · `type: Literal["memberProfileUpdated"]` · `fromProfile: Profile` → [Profile](records.md#profile) · `toProfile: Profile` → [Profile](records.md#profile)

### RcvGroupEvent_newMemberPendingReview

[L3088](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3088) · `type: Literal["newMemberPendingReview"]`

### RcvGroupEvent_msgBadSignature

[L3091](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3091) · `type: Literal["msgBadSignature"]`

### RcvMsgError_dropped

[L3116](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3116) · `type: Literal["dropped"]` · `attempts: int` (int)

### RcvMsgError_parseError

[L3120](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3120) · `type: Literal["parseError"]` · `parseError: str`

### RcvQueueInfo

[L3128](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3128) · `rcvServer: str` · `status: QueueStatus` → [QueueStatus](variants.md#queuestatus) · `rcvSwitchStatus?: RcvSwitchStatus` → [RcvSwitchStatus](variants.md#rcvswitchstatus) · `canAbortSwitch: bool` · `subStatus: SubscriptionStatus` → [SubscriptionStatus](variants.md#subscriptionstatus)

### RelayCapabilities

[L3137](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3137) · `webDomain?: str`

### RelayConnectionResult

[L3140](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3140) · `relayMember: GroupMember` → [GroupMember](records.md#groupmember) · `relayError?: ChatError` → [ChatError](variants.md#chaterror)

### RelayProfile

[L3144](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3144) · `displayName: str` · `fullName: str` · `shortDescr?: str` · `image?: str`

### RemoteCtrlInfo

[L3152](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3152) · `remoteCtrlId: int` (int64) · `ctrlDeviceName: str` · `sessionState?: RemoteCtrlSessionState` → [RemoteCtrlSessionState](variants.md#remotectrlsessionstate)

### RemoteCtrlSessionState_starting

[L3157](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3157) · `type: Literal["starting"]`

### RemoteCtrlSessionState_searching

[L3160](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3160) · `type: Literal["searching"]`

### RemoteCtrlSessionState_connecting

[L3163](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3163) · `type: Literal["connecting"]`

### RemoteCtrlSessionState_pendingConfirmation

[L3166](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3166) · `type: Literal["pendingConfirmation"]` · `sessionCode: str`

### RemoteCtrlSessionState_connected

[L3170](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3170) · `type: Literal["connected"]` · `sessionCode: str`

### RemoteCtrlStopReason_discoveryFailed

[L3184](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3184) · `type: Literal["discoveryFailed"]` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

### RemoteCtrlStopReason_connectionFailed

[L3188](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3188) · `type: Literal["connectionFailed"]` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

### RemoteCtrlStopReason_setupFailed

[L3192](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3192) · `type: Literal["setupFailed"]` · `chatError: ChatError` → [ChatError](variants.md#chaterror)

### RemoteCtrlStopReason_disconnected

[L3196](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3196) · `type: Literal["disconnected"]`

### RoleGroupPreference

[L3210](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3210) · `enable: GroupFeatureEnabled` → [GroupFeatureEnabled](variants.md#groupfeatureenabled) · `role?: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### SMPAgentError_A_MESSAGE

[L3214](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3214) · `type: Literal["A_MESSAGE"]` · `messageErr: str`

### SMPAgentError_A_PROHIBITED

[L3218](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3218) · `type: Literal["A_PROHIBITED"]` · `prohibitedErr: str`

### SMPAgentError_A_VERSION

[L3222](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3222) · `type: Literal["A_VERSION"]`

### SMPAgentError_A_LINK

[L3225](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3225) · `type: Literal["A_LINK"]` · `linkErr: str`

### SMPAgentError_A_CRYPTO

[L3229](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3229) · `type: Literal["A_CRYPTO"]` · `cryptoErr: AgentCryptoError` → [AgentCryptoError](variants.md#agentcryptoerror)

### SMPAgentError_A_DUPLICATE

[L3233](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3233) · `type: Literal["A_DUPLICATE"]` · `droppedMsg_?: DroppedMsg` → [DroppedMsg](records.md#droppedmsg)

### SMPAgentError_A_QUEUE

[L3237](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3237) · `type: Literal["A_QUEUE"]` · `queueErr: str`

### SMPAgentError_A_SERVICE

[L3241](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3241) · `type: Literal["A_SERVICE"]` · `serviceError: AgentServiceError` → [AgentServiceError](variants.md#agentserviceerror)

### SecurityCode

[L3264](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3264) · `securityCode: str` · `verifiedAt: str` (ISO-8601 timestamp)

### SegmentRange

[L3268](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3268) · `from: int` (int) · `to: int` (int)

### ServerOperator

[L3273](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3273) · `operatorId: int` (int64) · `operatorTag?: OperatorTag` → [OperatorTag](variants.md#operatortag) · `tradeName: str` · `legalName?: str` · `serverDomains: list[str]` · `conditionsAcceptance: ConditionsAcceptance` → [ConditionsAcceptance](variants.md#conditionsacceptance) · `enabled: bool` · `smpRoles: ServerRoles` → [ServerRoles](records.md#serverroles) · `xftpRoles: ServerRoles` → [ServerRoles](records.md#serverroles)

### ServerRoles

[L3284](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3284) · `storage: bool` · `proxy: bool` · `names: bool`

### ServerRolesOverride

[L3289](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3289) · `storage?: bool` · `proxy?: bool` · `names?: bool`

### SimplePreference

[L3294](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3294) · `allow: FeatureAllowed` → [FeatureAllowed](variants.md#featureallowed)

### SimplexDomain

[L3297](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3297) · `nameTLD: SimplexTLD` → [SimplexTLD](variants.md#simplextld) · `domain: str` · `subDomain: list[str]`

### SimplexDomainClaim

[L3302](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3302) · `domain: str` · `proof?: SimplexDomainProof` → [SimplexDomainProof](records.md#simplexdomainproof)

### SimplexDomainError_noValidLink

[L3306](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3306) · `type: Literal["noValidLink"]`

### SimplexDomainError_unknownDomain

[L3309](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3309) · `type: Literal["unknownDomain"]`

### SimplexDomainProof

[L3316](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3316) · `linkOwnerId?: str` · `presHeader: str` · `signature: str`

### SimplexNameInfo

[L3323](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3323) · `nameType: SimplexNameType` → [SimplexNameType](variants.md#simplexnametype) · `nameDomain: SimplexDomain` → [SimplexDomain](records.md#simplexdomain)

### SndConnEvent_switchQueue

[L3333](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3333) · `type: Literal["switchQueue"]` · `phase: SwitchPhase` → [SwitchPhase](variants.md#switchphase) · `member?: GroupMemberRef` → [GroupMemberRef](records.md#groupmemberref)

### SndConnEvent_ratchetSync

[L3338](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3338) · `type: Literal["ratchetSync"]` · `syncStatus: RatchetSyncState` → [RatchetSyncState](variants.md#ratchetsyncstate) · `member?: GroupMemberRef` → [GroupMemberRef](records.md#groupmemberref)

### SndConnEvent_pqEnabled

[L3343](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3343) · `type: Literal["pqEnabled"]` · `enabled: bool`

### SndError_auth

[L3351](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3351) · `type: Literal["auth"]`

### SndError_quota

[L3354](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3354) · `type: Literal["quota"]`

### SndError_expired

[L3357](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3357) · `type: Literal["expired"]`

### SndError_relay

[L3360](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3360) · `type: Literal["relay"]` · `srvError: SrvError` → [SrvError](variants.md#srverror)

### SndError_proxy

[L3364](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3364) · `type: Literal["proxy"]` · `proxyServer: str` · `srvError: SrvError` → [SrvError](variants.md#srverror)

### SndError_proxyRelay

[L3369](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3369) · `type: Literal["proxyRelay"]` · `proxyServer: str` · `srvError: SrvError` → [SrvError](variants.md#srverror)

### SndError_other

[L3374](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3374) · `type: Literal["other"]` · `sndError: str`

### SndFileTransfer

[L3390](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3390) · `fileId: int` (int64) · `fileName: str` · `filePath: str` · `fileSize: int` (int64) · `chunkSize: int` (int64) · `recipientDisplayName: str` · `connId: int` (int64) · `agentConnId: str` · `groupMemberId?: int` (int64) · `fileStatus: FileStatus` → [FileStatus](variants.md#filestatus) · `fileDescrId?: int` (int64) · `fileInline?: InlineFileMode` → [InlineFileMode](variants.md#inlinefilemode)

### SndGroupEvent_memberRole

[L3404](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3404) · `type: Literal["memberRole"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile) · `role: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### SndGroupEvent_memberBlocked

[L3410](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3410) · `type: Literal["memberBlocked"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile) · `blocked: bool`

### SndGroupEvent_userRole

[L3416](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3416) · `type: Literal["userRole"]` · `role: GroupMemberRole` → [GroupMemberRole](variants.md#groupmemberrole)

### SndGroupEvent_memberDeleted

[L3420](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3420) · `type: Literal["memberDeleted"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### SndGroupEvent_userLeft

[L3425](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3425) · `type: Literal["userLeft"]`

### SndGroupEvent_groupUpdated

[L3428](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3428) · `type: Literal["groupUpdated"]` · `groupProfile: GroupProfile` → [GroupProfile](records.md#groupprofile)

### SndGroupEvent_memberAccepted

[L3432](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3432) · `type: Literal["memberAccepted"]` · `groupMemberId: int` (int64) · `profile: Profile` → [Profile](records.md#profile)

### SndGroupEvent_userPendingReview

[L3437](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3437) · `type: Literal["userPendingReview"]`

### SndQueueInfo

[L3453](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3453) · `sndServer: str` · `status: QueueStatus` → [QueueStatus](variants.md#queuestatus) · `sndSwitchStatus?: SndSwitchStatus` → [SndSwitchStatus](variants.md#sndswitchstatus)

### SrvError_host

[L3462](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3462) · `type: Literal["host"]`

### SrvError_version

[L3465](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3465) · `type: Literal["version"]`

### SrvError_other

[L3468](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3468) · `type: Literal["other"]` · `srvError: str`

### StoreError_duplicateName

[L3476](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3476) · `type: Literal["duplicateName"]`

### StoreError_userNotFound

[L3479](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3479) · `type: Literal["userNotFound"]` · `userId: int` (int64)

### StoreError_relayUserNotFound

[L3483](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3483) · `type: Literal["relayUserNotFound"]`

### StoreError_userNotFoundByName

[L3486](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3486) · `type: Literal["userNotFoundByName"]` · `contactName: str`

### StoreError_userNotFoundByContactId

[L3490](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3490) · `type: Literal["userNotFoundByContactId"]` · `contactId: int` (int64)

### StoreError_userNotFoundByGroupId

[L3494](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3494) · `type: Literal["userNotFoundByGroupId"]` · `groupId: int` (int64)

### StoreError_userNotFoundByFileId

[L3498](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3498) · `type: Literal["userNotFoundByFileId"]` · `fileId: int` (int64)

### StoreError_userNotFoundByContactRequestId

[L3502](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3502) · `type: Literal["userNotFoundByContactRequestId"]` · `contactRequestId: int` (int64)

### StoreError_contactNotFound

[L3506](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3506) · `type: Literal["contactNotFound"]` · `contactId: int` (int64)

### StoreError_contactNotFoundByName

[L3510](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3510) · `type: Literal["contactNotFoundByName"]` · `contactName: str`

### StoreError_contactNotFoundByMemberId

[L3514](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3514) · `type: Literal["contactNotFoundByMemberId"]` · `groupMemberId: int` (int64)

### StoreError_contactNotReady

[L3518](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3518) · `type: Literal["contactNotReady"]` · `contactName: str`

### StoreError_duplicateContactLink

[L3522](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3522) · `type: Literal["duplicateContactLink"]`

### StoreError_userContactLinkNotFound

[L3525](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3525) · `type: Literal["userContactLinkNotFound"]`

### StoreError_contactRequestNotFound

[L3528](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3528) · `type: Literal["contactRequestNotFound"]` · `contactRequestId: int` (int64)

### StoreError_contactRequestNotFoundByName

[L3532](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3532) · `type: Literal["contactRequestNotFoundByName"]` · `contactName: str`

### StoreError_invalidContactRequestEntity

[L3536](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3536) · `type: Literal["invalidContactRequestEntity"]` · `contactRequestId: int` (int64)

### StoreError_invalidBusinessChatContactRequest

[L3540](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3540) · `type: Literal["invalidBusinessChatContactRequest"]`

### StoreError_groupNotFound

[L3543](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3543) · `type: Literal["groupNotFound"]` · `groupId: int` (int64)

### StoreError_groupNotFoundByName

[L3547](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3547) · `type: Literal["groupNotFoundByName"]` · `groupName: str`

### StoreError_groupMemberNameNotFound

[L3551](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3551) · `type: Literal["groupMemberNameNotFound"]` · `groupId: int` (int64) · `groupMemberName: str`

### StoreError_groupMemberNotFound

[L3556](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3556) · `type: Literal["groupMemberNotFound"]` · `groupMemberId: int` (int64)

### StoreError_groupMemberNotFoundByIndex

[L3560](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3560) · `type: Literal["groupMemberNotFoundByIndex"]` · `groupMemberIndex: int` (int64)

### StoreError_memberRelationsVectorNotFound

[L3564](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3564) · `type: Literal["memberRelationsVectorNotFound"]` · `groupMemberId: int` (int64)

### StoreError_groupHostMemberNotFound

[L3568](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3568) · `type: Literal["groupHostMemberNotFound"]` · `groupId: int` (int64)

### StoreError_groupMemberNotFoundByMemberId

[L3572](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3572) · `type: Literal["groupMemberNotFoundByMemberId"]` · `memberId: str`

### StoreError_memberContactGroupMemberNotFound

[L3576](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3576) · `type: Literal["memberContactGroupMemberNotFound"]` · `contactId: int` (int64)

### StoreError_invalidMemberRelationUpdate

[L3580](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3580) · `type: Literal["invalidMemberRelationUpdate"]`

### StoreError_groupWithoutUser

[L3583](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3583) · `type: Literal["groupWithoutUser"]`

### StoreError_duplicateGroupMember

[L3586](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3586) · `type: Literal["duplicateGroupMember"]`

### StoreError_duplicateMemberId

[L3589](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3589) · `type: Literal["duplicateMemberId"]`

### StoreError_groupAlreadyJoined

[L3592](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3592) · `type: Literal["groupAlreadyJoined"]`

### StoreError_groupInvitationNotFound

[L3595](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3595) · `type: Literal["groupInvitationNotFound"]`

### StoreError_noteFolderAlreadyExists

[L3598](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3598) · `type: Literal["noteFolderAlreadyExists"]` · `noteFolderId: int` (int64)

### StoreError_noteFolderNotFound

[L3602](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3602) · `type: Literal["noteFolderNotFound"]` · `noteFolderId: int` (int64)

### StoreError_userNoteFolderNotFound

[L3606](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3606) · `type: Literal["userNoteFolderNotFound"]`

### StoreError_sndFileNotFound

[L3609](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3609) · `type: Literal["sndFileNotFound"]` · `fileId: int` (int64)

### StoreError_sndFileInvalid

[L3613](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3613) · `type: Literal["sndFileInvalid"]` · `fileId: int` (int64)

### StoreError_rcvFileNotFound

[L3617](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3617) · `type: Literal["rcvFileNotFound"]` · `fileId: int` (int64)

### StoreError_rcvFileDescrNotFound

[L3621](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3621) · `type: Literal["rcvFileDescrNotFound"]` · `fileId: int` (int64)

### StoreError_fileNotFound

[L3625](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3625) · `type: Literal["fileNotFound"]` · `fileId: int` (int64)

### StoreError_rcvFileInvalid

[L3629](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3629) · `type: Literal["rcvFileInvalid"]` · `fileId: int` (int64)

### StoreError_rcvFileInvalidDescrPart

[L3633](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3633) · `type: Literal["rcvFileInvalidDescrPart"]`

### StoreError_localFileNoTransfer

[L3636](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3636) · `type: Literal["localFileNoTransfer"]` · `fileId: int` (int64)

### StoreError_sharedMsgIdNotFoundByFileId

[L3640](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3640) · `type: Literal["sharedMsgIdNotFoundByFileId"]` · `fileId: int` (int64)

### StoreError_fileIdNotFoundBySharedMsgId

[L3644](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3644) · `type: Literal["fileIdNotFoundBySharedMsgId"]` · `sharedMsgId: str`

### StoreError_sndFileNotFoundXFTP

[L3648](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3648) · `type: Literal["sndFileNotFoundXFTP"]` · `agentSndFileId: str`

### StoreError_rcvFileNotFoundXFTP

[L3652](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3652) · `type: Literal["rcvFileNotFoundXFTP"]` · `agentRcvFileId: str`

### StoreError_connectionNotFound

[L3656](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3656) · `type: Literal["connectionNotFound"]` · `agentConnId: str`

### StoreError_connectionNotFoundById

[L3660](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3660) · `type: Literal["connectionNotFoundById"]` · `connId: int` (int64)

### StoreError_connectionNotFoundByMemberId

[L3664](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3664) · `type: Literal["connectionNotFoundByMemberId"]` · `groupMemberId: int` (int64)

### StoreError_pendingConnectionNotFound

[L3668](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3668) · `type: Literal["pendingConnectionNotFound"]` · `connId: int` (int64)

### StoreError_uniqueID

[L3672](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3672) · `type: Literal["uniqueID"]`

### StoreError_largeMsg

[L3675](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3675) · `type: Literal["largeMsg"]`

### StoreError_internalError

[L3678](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3678) · `type: Literal["internalError"]` · `message: str`

### StoreError_dBException

[L3682](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3682) · `type: Literal["dBException"]` · `message: str`

### StoreError_dBBusyError

[L3686](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3686) · `type: Literal["dBBusyError"]` · `message: str`

### StoreError_badChatItem

[L3690](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3690) · `type: Literal["badChatItem"]` · `itemId: int` (int64) · `itemTs?: str` (ISO-8601 timestamp)

### StoreError_chatItemNotFound

[L3695](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3695) · `type: Literal["chatItemNotFound"]` · `itemId: int` (int64)

### StoreError_chatItemNotFoundByText

[L3699](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3699) · `type: Literal["chatItemNotFoundByText"]` · `text: str`

### StoreError_chatItemSharedMsgIdNotFound

[L3703](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3703) · `type: Literal["chatItemSharedMsgIdNotFound"]` · `sharedMsgId: str`

### StoreError_chatItemNotFoundByFileId

[L3707](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3707) · `type: Literal["chatItemNotFoundByFileId"]` · `fileId: int` (int64)

### StoreError_chatItemNotFoundByContactId

[L3711](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3711) · `type: Literal["chatItemNotFoundByContactId"]` · `contactId: int` (int64)

### StoreError_chatItemNotFoundByGroupId

[L3715](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3715) · `type: Literal["chatItemNotFoundByGroupId"]` · `groupId: int` (int64)

### StoreError_profileNotFound

[L3719](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3719) · `type: Literal["profileNotFound"]` · `profileId: int` (int64)

### StoreError_duplicateGroupLink

[L3723](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3723) · `type: Literal["duplicateGroupLink"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

### StoreError_groupLinkNotFound

[L3727](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3727) · `type: Literal["groupLinkNotFound"]` · `groupInfo: GroupInfo` → [GroupInfo](records.md#groupinfo)

### StoreError_hostMemberIdNotFound

[L3731](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3731) · `type: Literal["hostMemberIdNotFound"]` · `groupId: int` (int64)

### StoreError_contactNotFoundByFileId

[L3735](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3735) · `type: Literal["contactNotFoundByFileId"]` · `fileId: int` (int64)

### StoreError_noGroupSndStatus

[L3739](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3739) · `type: Literal["noGroupSndStatus"]` · `itemId: int` (int64) · `groupMemberId: int` (int64)

### StoreError_duplicateGroupMessage

[L3744](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3744) · `type: Literal["duplicateGroupMessage"]` · `groupId: int` (int64) · `sharedMsgId: str` · `authorGroupMemberId?: int` (int64) · `forwardedByGroupMemberId?: int` (int64)

### StoreError_remoteHostNotFound

[L3751](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3751) · `type: Literal["remoteHostNotFound"]` · `remoteHostId: int` (int64)

### StoreError_remoteHostUnknown

[L3755](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3755) · `type: Literal["remoteHostUnknown"]`

### StoreError_remoteHostDuplicateCA

[L3758](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3758) · `type: Literal["remoteHostDuplicateCA"]`

### StoreError_remoteCtrlNotFound

[L3761](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3761) · `type: Literal["remoteCtrlNotFound"]` · `remoteCtrlId: int` (int64)

### StoreError_remoteCtrlDuplicateCA

[L3765](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3765) · `type: Literal["remoteCtrlDuplicateCA"]`

### StoreError_prohibitedDeleteUser

[L3768](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3768) · `type: Literal["prohibitedDeleteUser"]` · `userId: int` (int64) · `contactId: int` (int64)

### StoreError_operatorNotFound

[L3773](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3773) · `type: Literal["operatorNotFound"]` · `serverOperatorId: int` (int64)

### StoreError_usageConditionsNotFound

[L3777](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3777) · `type: Literal["usageConditionsNotFound"]`

### StoreError_userChatRelayNotFound

[L3780](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3780) · `type: Literal["userChatRelayNotFound"]` · `chatRelayId: int` (int64)

### StoreError_groupRelayNotFound

[L3784](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3784) · `type: Literal["groupRelayNotFound"]` · `groupRelayId: int` (int64)

### StoreError_groupRelayNotFoundByMemberId

[L3788](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3788) · `type: Literal["groupRelayNotFoundByMemberId"]` · `groupMemberId: int` (int64)

### StoreError_invalidQuote

[L3792](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3792) · `type: Literal["invalidQuote"]`

### StoreError_invalidMention

[L3795](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3795) · `type: Literal["invalidMention"]`

### StoreError_invalidDeliveryTask

[L3798](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3798) · `type: Literal["invalidDeliveryTask"]` · `taskId: int` (int64)

### StoreError_deliveryTaskNotFound

[L3802](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3802) · `type: Literal["deliveryTaskNotFound"]` · `taskId: int` (int64)

### StoreError_invalidDeliveryJob

[L3806](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3806) · `type: Literal["invalidDeliveryJob"]` · `jobId: int` (int64)

### StoreError_deliveryJobNotFound

[L3810](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3810) · `type: Literal["deliveryJobNotFound"]` · `jobId: int` (int64)

### StoreError_workItemError

[L3814](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3814) · `type: Literal["workItemError"]` · `errContext: str`

### SubscriptionStatus_active

[L3912](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3912) · `type: Literal["active"]`

### SubscriptionStatus_pending

[L3915](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3915) · `type: Literal["pending"]`

### SubscriptionStatus_removed

[L3918](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3918) · `type: Literal["removed"]` · `subError: str`

### SubscriptionStatus_noSub

[L3922](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3922) · `type: Literal["noSub"]`

### SupportGroupPreference

[L3934](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3934) · `enable: GroupFeatureEnabled` → [GroupFeatureEnabled](variants.md#groupfeatureenabled)

### TimedMessagesGroupPreference

[L3941](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3941) · `enable: GroupFeatureEnabled` → [GroupFeatureEnabled](variants.md#groupfeatureenabled) · `ttl?: int` (int)

### TimedMessagesPreference

[L3945](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3945) · `allow: FeatureAllowed` → [FeatureAllowed](variants.md#featureallowed) · `ttl?: int` (int)

### TransportError_badBlock

[L3949](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3949) · `type: Literal["badBlock"]`

### TransportError_version

[L3952](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3952) · `type: Literal["version"]`

### TransportError_largeMsg

[L3955](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3955) · `type: Literal["largeMsg"]`

### TransportError_badSession

[L3958](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3958) · `type: Literal["badSession"]`

### TransportError_noServerAuth

[L3961](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3961) · `type: Literal["noServerAuth"]`

### TransportError_handshake

[L3964](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3964) · `type: Literal["handshake"]` · `handshakeErr: HandshakeError` → [HandshakeError](variants.md#handshakeerror)

### UIColors

[L3983](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3983) · `accent?: str` · `accentVariant?: str` · `secondary?: str` · `secondaryVariant?: str` · `background?: str` · `menus?: str` · `title?: str` · `accentVariant2?: str` · `sentMessage?: str` · `sentReply?: str` · `receivedMessage?: str` · `receivedReply?: str`

### UIThemeEntityOverride

[L3997](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3997) · `mode: UIColorMode` → [UIColorMode](variants.md#uicolormode) · `wallpaper?: ChatWallpaper` → [ChatWallpaper](records.md#chatwallpaper) · `colors: UIColors` → [UIColors](records.md#uicolors)

### UIThemeEntityOverrides

[L4002](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4002) · `light?: UIThemeEntityOverride` → [UIThemeEntityOverride](records.md#uithemeentityoverride) · `dark?: UIThemeEntityOverride` → [UIThemeEntityOverride](records.md#uithemeentityoverride) · `chatLayout?: ChatLayout` → [ChatLayout](variants.md#chatlayout)

### UpdatedMessage

[L4007](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4007) · `msgContent: MsgContent` → [MsgContent](variants.md#msgcontent) · `mentions: dict[str, int]` (str )

### User

[L4011](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4011) · `userId: int` (int64) · `agentUserId: int` (int64) · `userContactId: int` (int64) · `localDisplayName: str` · `profile: LocalProfile` → [LocalProfile](records.md#localprofile) · `fullPreferences: FullPreferences` → [FullPreferences](records.md#fullpreferences) · `activeUser: bool` · `activeOrder: int` (int64) · `viewPwdHash?: UserPwdHash` → [UserPwdHash](records.md#userpwdhash) · `showNtfs: bool` · `sendRcptsContacts: bool` · `sendRcptsSmallGroups: bool` · `autoAcceptMemberContacts: bool` · `autoAcceptGroupInvitations: bool` · `userMemberProfileUpdatedAt?: str` (ISO-8601 timestamp) · `userChatRelay: bool` · `clientService: bool` · `uiThemes?: UIThemeEntityOverrides` → [UIThemeEntityOverrides](records.md#uithemeentityoverrides)

**Vena** verifies `sendRcptsContacts` and `sendRcptsSmallGroups` with a [fresh directory](../independent.md#receipt-defaults). The optional [per-chat setting](#chatsettings) can override the account default.

[User notifications](../independent.md#user-notification-settings) map `showNtfs` to `UserRecord.show_notifications`. Muting sets it to `false`. Unmuting sets it to `true`. Both operations refuse a hidden target. The review never saves `viewPwdHash`.

### UserChatRelay

[L4031](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4031) · `chatRelayId: int` (int64) · `address: str` · `relayProfile: RelayProfile` → [RelayProfile](records.md#relayprofile) · `domains: list[str]` · `preset: bool` · `tested?: bool` · `enabled: bool` · `deleted: bool`

### UserContact

[L4041](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4041) · `userContactLinkId: int` (int64) · `connReqContact: str` · `groupId?: int` (int64)

### UserContactLink

[L4046](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4046) · `userContactLinkId: int` (int64) · `connLinkContact: CreatedConnLink` → [CreatedConnLink](records.md#createdconnlink) · `shortLinkDataSet: bool` · `shortLinkLargeDataSet: bool` · `addressSettings: AddressSettings` → [AddressSettings](records.md#addresssettings)

### UserContactRequest

[L4053](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4053) · `contactRequestId: int` (int64) · `agentInvitationId: str` · `contactId_?: int` (int64) · `businessGroupId_?: int` (int64) · `userContactLinkId_?: int` (int64) · `cReqChatVRange: VersionRange` → [VersionRange](records.md#versionrange) · `localDisplayName: str` · `profileId: int` (int64) · `profile: LocalProfile` → [LocalProfile](records.md#localprofile) · `createdAt: str` (ISO-8601 timestamp) · `updatedAt: str` (ISO-8601 timestamp) · `xContactId?: str` · `pqSupport: bool` · `welcomeSharedMsgId?: str` · `requestSharedMsgId?: str` · `rejectionSupported: bool`

### UserContactRequestRef

[L4071](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4071) · `contactRequestId: int` (int64) · `rejectionSupported: bool`

### UserInfo

[L4075](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4075) · `user: User` → [User](records.md#user) · `unreadCount: int` (int)

### UserOperatorServers

[L4079](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4079) · `operator?: ServerOperator` → [ServerOperator](records.md#serveroperator) · `smpServers: list[UserServer]` → [UserServer](records.md#userserver) · `xftpServers: list[UserServer]` → [UserServer](records.md#userserver) · `chatRelays: list[UserChatRelay]` → [UserChatRelay](records.md#userchatrelay)

### UserProfileUpdateSummary

[L4085](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4085) · `updateSuccesses: int` (int) · `updateFailures: int` (int) · `changedContacts: list[Contact]` → [Contact](records.md#contact)

### UserPwdHash

[L4090](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4090) · `hash: str` · `salt: str`

### UserServer

[L4094](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4094) · `serverId: int` (int64) · `server: str` · `preset: bool` · `tested?: bool` · `enabled: bool` · `roles: ServerRolesOverride` → [ServerRolesOverride](records.md#serverrolesoverride) · `deleted: bool`

### VersionRange

[L4103](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4103) · `minVersion: int` (int) · `maxVersion: int` (int)

### XFTPErrorType_BLOCK

[L4107](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4107) · `type: Literal["BLOCK"]`

### XFTPErrorType_SESSION

[L4110](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4110) · `type: Literal["SESSION"]`

### XFTPErrorType_HANDSHAKE

[L4113](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4113) · `type: Literal["HANDSHAKE"]`

### XFTPErrorType_CMD

[L4116](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4116) · `type: Literal["CMD"]` · `cmdErr: CommandError` → [CommandError](variants.md#commanderror)

### XFTPErrorType_AUTH

[L4120](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4120) · `type: Literal["AUTH"]`

### XFTPErrorType_BLOCKED

[L4123](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4123) · `type: Literal["BLOCKED"]` · `blockInfo: BlockingInfo` → [BlockingInfo](records.md#blockinginfo)

### XFTPErrorType_SIZE

[L4127](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4127) · `type: Literal["SIZE"]`

### XFTPErrorType_QUOTA

[L4130](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4130) · `type: Literal["QUOTA"]`

### XFTPErrorType_DIGEST

[L4133](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4133) · `type: Literal["DIGEST"]`

### XFTPErrorType_CRYPTO

[L4136](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4136) · `type: Literal["CRYPTO"]`

### XFTPErrorType_NO_FILE

[L4139](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4139) · `type: Literal["NO_FILE"]`

### XFTPErrorType_HAS_FILE

[L4142](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4142) · `type: Literal["HAS_FILE"]`

### XFTPErrorType_FILE_IO

[L4145](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4145) · `type: Literal["FILE_IO"]`

### XFTPErrorType_TIMEOUT

[L4148](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4148) · `type: Literal["TIMEOUT"]`

### XFTPErrorType_INTERNAL

[L4151](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4151) · `type: Literal["INTERNAL"]`

### XFTPErrorType_DUPLICATE_

[L4154](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4154) · `type: Literal["DUPLICATE_"]`

### XFTPRcvFile

[L4178](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4178) · `rcvFileDescription: RcvFileDescr` → [RcvFileDescr](records.md#rcvfiledescr) · `agentRcvFileId?: str` · `agentRcvFileDeleted: bool` · `userApprovedRelays: bool`

### XFTPSndFile

[L4184](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4184) · `agentSndFileId: str` · `privateSndFileDescr?: str` · `agentSndFileDeleted: bool` · `cryptoArgs?: CryptoFileArgs` → [CryptoFileArgs](records.md#cryptofileargs)
