# Python unions, literals and supported choices

[SDK map](README.md) · [Record fields](records.md) · [Responses and events](messages.md)

The 195 aliases below include 69 record aliases or unions and 126 literal aliases in the pinned `T` module. Links enumerate records in source order. The `_Tag` aliases supply discriminator strings. Read the [record definitions](records.md) for the fields required by each choice.

**Current Blood choices** depend on the operation. A value accepted in a supplied record can still be unavailable as a command argument.

| Reference vocabulary | Current behavior |
| --- | --- |
| [ChatPagination](#chatpagination) and [MsgContentTag](#msgcontenttag) | [HistoryRequest](../../src/engine/history.blood) formats five page modes and eight content tags. [Local execution](../local-engine.md#history-selection) rejects filtered support and nonempty initial search. |
| [ChatInfo](#chatinfo) and [CIDirection](#cidirection) | [ChatRef](../../src/engine/chat_ref.blood) distinguishes five targets. History checks all seven directions against the selected target. A channel direction is accepted only for the public group target. |
| [MsgContent](#msgcontent) and [CIStatus](#cistatus) | The [item decoder](../../src/engine/item_status.blood) checks all nine status records, including progress, receipt and error fields. [Formatting checks](../independent.md#item-status-and-formatting) cover inline formats, tokens and block ranges. [New direct text](../../src/messages/direct/text_batch.blood) requires `text` and `sndNew`. An [edit result](../../src/messages/edits/text_edit.blood) can also carry `sndSent` or `sndRcvd`. [Incoming text](../../src/messages/direct/incoming_text.blood) checks `rcvNew` or `rcvRead`. [Media](../../src/files/attachment_content.blood) accepts file, image, video and voice. [Mixed results](../../src/messages/message_results.blood) check each variant against the corresponding ordered input. [Ordinary group results](../independent.md#ordinary-group-sends) require `groupSnd` and `sndNew`. No edit or send projection establishes a delivery receipt. |
| [CIForwardedFrom](#ciforwardedfrom) | [Forwarding](../independent.md#direct-text-forwarding) checks reviewed `contact` and [`group`](../independent.md#forwarding-from-ordinary-groups) originals. Received text and file offers can carry `unknown`, [`groupLink` or a group without an item ID](../independent.md#received-group-attribution). A later copy retains a reported group origin. An ordinary [note](../independent.md#forwarding-notes) carries no attribution. |
| [GroupSndStatus](#groupsndstatus) | [Group item details](../independent.md#ordinary-group-item-details) classify all eight variants, both receipt outcomes, nested errors and warnings. Member observations are read-only. |
| [CIFileStatus](#cifilestatus) and [FileProtocol](#fileprotocol) | [Initial records](../../src/files/attachment_content.blood) require `sndStored` for XFTP sends and LOCAL note files or `rcvInvitation` for XFTP or SMP offers. [Transfer events](../../src/files/file_events.blood) check the corresponding status and saved quote where an item is supplied. |
| [CIDeleteMode](#cideletemode) and [MsgReaction](#msgreaction) | [Direct deletion](../../src/messages/direct/direct_delete.blood) accepts three modes and rejects history deletion. [Note removal](../independent.md#note-removal) supports all four modes through explicit preparation. None leaves a marker. [Direct reactions](../../src/messages/direct/direct_reaction.blood) require one known emoji scalar. |
| [ConnectionPlan](#connectionplan) | [Plan results](../../src/connections/connection_plan.blood) distinguish invitation, address and group variants plus nested plan errors. The core's owner and relay claims stay unverified. |
| [GroupMemberRole](#groupmemberrole) | [GroupRole.observed](../../src/groups/group_roles.blood) recognizes seven roles. `argument` accepts owner, admin, moderator, member and observer. Author and relay cannot be assigned through that formatter. |
| [AgentErrorType](#agenterrortype) | The [incoming file observer](../../src/files/incoming_file.blood) checks the alert discriminator. [History errors](../../src/engine/history.blood) retain only an error family. Neither projects every nested error variant. |

The [network snapshot reader](../../src/commands/network_settings.blood) separately checks allowed configuration values. Recording a choice never applies a host setting.

### AgentCryptoError

[L41](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L41) · [AgentCryptoError_DECRYPT_AES](records.md#agentcryptoerror_decrypt_aes), [AgentCryptoError_DECRYPT_CB](records.md#agentcryptoerror_decrypt_cb), [AgentCryptoError_RATCHET_HEADER](records.md#agentcryptoerror_ratchet_header), [AgentCryptoError_RATCHET_SYNC](records.md#agentcryptoerror_ratchet_sync)

### AgentCryptoError_Tag

[L48](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L48) · Literal · `"DECRYPT_AES"`, `"DECRYPT_CB"`, `"RATCHET_HEADER"`, `"RATCHET_SYNC"`

### AgentErrorType

[L122](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L122) · [AgentErrorType_CMD](records.md#agenterrortype_cmd), [AgentErrorType_CONN](records.md#agenterrortype_conn), [AgentErrorType_NO_USER](records.md#agenterrortype_no_user), [AgentErrorType_SMP](records.md#agenterrortype_smp), [AgentErrorType_NTF](records.md#agenterrortype_ntf), [AgentErrorType_XFTP](records.md#agenterrortype_xftp), [AgentErrorType_FILE](records.md#agenterrortype_file), [AgentErrorType_NO_NAME_SERVERS](records.md#agenterrortype_no_name_servers), [AgentErrorType_PROXY](records.md#agenterrortype_proxy), [AgentErrorType_RCP](records.md#agenterrortype_rcp), [AgentErrorType_BROKER](records.md#agenterrortype_broker), [AgentErrorType_AGENT](records.md#agenterrortype_agent), [AgentErrorType_NOTICE](records.md#agenterrortype_notice), [AgentErrorType_INTERNAL](records.md#agenterrortype_internal), [AgentErrorType_CRITICAL](records.md#agenterrortype_critical), [AgentErrorType_INACTIVE](records.md#agenterrortype_inactive)

### AgentErrorType_Tag

[L141](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L141) · Literal · `"CMD"`, `"CONN"`, `"NO_USER"`, `"SMP"`, `"NTF"`, `"XFTP"`, `"FILE"`, `"NO_NAME_SERVERS"`, `"PROXY"`, `"RCP"`, `"BROKER"`, `"AGENT"`, `"NOTICE"`, `"INTERNAL"`, `"CRITICAL"`, `"INACTIVE"`

### AgentServiceError

[L159](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L159) · [AgentServiceError_rejected](records.md#agentserviceerror_rejected), [AgentServiceError_timeout](records.md#agentserviceerror_timeout), [AgentServiceError_noPendingRequest](records.md#agentserviceerror_nopendingrequest), [AgentServiceError_notDRAddress](records.md#agentserviceerror_notdraddress), [AgentServiceError_badSignature](records.md#agentserviceerror_badsignature)

### AgentServiceError_Tag

[L167](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L167) · Literal · `"rejected"`, `"timeout"`, `"noPendingRequest"`, `"notDRAddress"`, `"badSignature"`

### BadgeRedeemError

[L218](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L218) · [BadgeRedeemError_invalidCode](records.md#badgeredeemerror_invalidcode), [BadgeRedeemError_invalidReceipt](records.md#badgeredeemerror_invalidreceipt), [BadgeRedeemError_serviceNotConfigured](records.md#badgeredeemerror_servicenotconfigured), [BadgeRedeemError_badgeActive](records.md#badgeredeemerror_badgeactive), [BadgeRedeemError_storePurchaseOpen](records.md#badgeredeemerror_storepurchaseopen), [BadgeRedeemError_serviceError](records.md#badgeredeemerror_serviceerror), [BadgeRedeemError_invalidResponse](records.md#badgeredeemerror_invalidresponse), [BadgeRedeemError_unknownKeyIndex](records.md#badgeredeemerror_unknownkeyindex), [BadgeRedeemError_credentialNotVerified](records.md#badgeredeemerror_credentialnotverified)

### BadgeRedeemError_Tag

[L230](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L230) · Literal · `"invalidCode"`, `"invalidReceipt"`, `"serviceNotConfigured"`, `"badgeActive"`, `"storePurchaseOpen"`, `"serviceError"`, `"invalidResponse"`, `"unknownKeyIndex"`, `"credentialNotVerified"`

### BadgeServiceErrorCode

[L232](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L232) · Literal · `"bad_request"`, `"unsupported_version"`, `"unknown_purchase_key"`, `"unknown_offer_id"`, `"offer_disabled"`, `"offer_mismatch"`, `"product_unavailable"`, `"payment_not_entitled"`, `"payment_pending"`, `"provider_unavailable"`, `"provider_not_configured"`, `"rate_limited"`, `"code_invalid"`, `"code_used"`, `"code_expired"`, `"receipt_invalid"`, `"receipt_used"`, `"transfer_limited"`, `"test_purchase"`, `"internal"`

### BadgeStatus

[L234](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L234) · Literal · `"active"`, `"expired"`, `"expiredOld"`, `"failed"`, `"unknownKey"`

### BadgeType

[L236](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L236) · Literal · `"supporter"`, `"legend"`, `"investor"`

### BlockToken

[L289](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L289) · [BlockToken_lineBreak](records.md#blocktoken_linebreak), [BlockToken_softBreak](records.md#blocktoken_softbreak), [BlockToken_hardBreak](records.md#blocktoken_hardbreak), [BlockToken_paragraphBreak](records.md#blocktoken_paragraphbreak), [BlockToken_indent](records.md#blocktoken_indent), [BlockToken_headingMark](records.md#blocktoken_headingmark), [BlockToken_headingClose](records.md#blocktoken_headingclose), [BlockToken_headingUnderline](records.md#blocktoken_headingunderline), [BlockToken_listMark](records.md#blocktoken_listmark), [BlockToken_quoteMark](records.md#blocktoken_quotemark), [BlockToken_fenceMark](records.md#blocktoken_fencemark), [BlockToken_rowMark](records.md#blocktoken_rowmark), [BlockToken_cellMark](records.md#blocktoken_cellmark), [BlockToken_delimiterRow](records.md#blocktoken_delimiterrow), [BlockToken_ruleMark](records.md#blocktoken_rulemark)

### BlockToken_Tag

[L307](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L307) · Literal · `"lineBreak"`, `"softBreak"`, `"hardBreak"`, `"paragraphBreak"`, `"indent"`, `"headingMark"`, `"headingClose"`, `"headingUnderline"`, `"listMark"`, `"quoteMark"`, `"fenceMark"`, `"rowMark"`, `"cellMark"`, `"delimiterRow"`, `"ruleMark"`

### BlockingReason

[L313](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L313) · Literal · `"spam"`, `"content"`

### BrokerErrorType

[L340](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L340) · [BrokerErrorType_RESPONSE](records.md#brokererrortype_response), [BrokerErrorType_UNEXPECTED](records.md#brokererrortype_unexpected), [BrokerErrorType_NETWORK](records.md#brokererrortype_network), [BrokerErrorType_HOST](records.md#brokererrortype_host), [BrokerErrorType_NO_SERVICE](records.md#brokererrortype_no_service), [BrokerErrorType_TRANSPORT](records.md#brokererrortype_transport), [BrokerErrorType_TIMEOUT](records.md#brokererrortype_timeout)

### BrokerErrorType_Tag

[L350](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L350) · Literal · `"RESPONSE"`, `"UNEXPECTED"`, `"NETWORK"`, `"HOST"`, `"NO_SERVICE"`, `"TRANSPORT"`, `"TIMEOUT"`

### BusinessChatType

[L358](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L358) · Literal · `"business"`, `"customer"`

### CICallStatus

[L360](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L360) · Literal · `"pending"`, `"missed"`, `"rejected"`, `"accepted"`, `"negotiated"`, `"progress"`, `"ended"`, `"error"`

### CIContent

[L505](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L505) · [CIContent_sndMsgContent](records.md#cicontent_sndmsgcontent), [CIContent_rcvMsgContent](records.md#cicontent_rcvmsgcontent), [CIContent_sndDeleted](records.md#cicontent_snddeleted), [CIContent_rcvDeleted](records.md#cicontent_rcvdeleted), [CIContent_sndCall](records.md#cicontent_sndcall), [CIContent_rcvCall](records.md#cicontent_rcvcall), [CIContent_rcvIntegrityError](records.md#cicontent_rcvintegrityerror), [CIContent_rcvDecryptionError](records.md#cicontent_rcvdecryptionerror), [CIContent_rcvMsgError](records.md#cicontent_rcvmsgerror), [CIContent_rcvGroupInvitation](records.md#cicontent_rcvgroupinvitation), [CIContent_sndGroupInvitation](records.md#cicontent_sndgroupinvitation), [CIContent_rcvDirectEvent](records.md#cicontent_rcvdirectevent), [CIContent_rcvGroupEvent](records.md#cicontent_rcvgroupevent), [CIContent_sndGroupEvent](records.md#cicontent_sndgroupevent), [CIContent_rcvConnEvent](records.md#cicontent_rcvconnevent), [CIContent_sndConnEvent](records.md#cicontent_sndconnevent), [CIContent_rcvChatFeature](records.md#cicontent_rcvchatfeature), [CIContent_sndChatFeature](records.md#cicontent_sndchatfeature), [CIContent_rcvChatPreference](records.md#cicontent_rcvchatpreference), [CIContent_sndChatPreference](records.md#cicontent_sndchatpreference), [CIContent_rcvGroupFeature](records.md#cicontent_rcvgroupfeature), [CIContent_sndGroupFeature](records.md#cicontent_sndgroupfeature), [CIContent_rcvChatFeatureRejected](records.md#cicontent_rcvchatfeaturerejected), [CIContent_rcvGroupFeatureRejected](records.md#cicontent_rcvgroupfeaturerejected), [CIContent_sndModerated](records.md#cicontent_sndmoderated), [CIContent_rcvModerated](records.md#cicontent_rcvmoderated), [CIContent_rcvBlocked](records.md#cicontent_rcvblocked), [CIContent_sndDirectE2EEInfo](records.md#cicontent_snddirecte2eeinfo), [CIContent_rcvDirectE2EEInfo](records.md#cicontent_rcvdirecte2eeinfo), [CIContent_sndGroupE2EEInfo](records.md#cicontent_sndgroupe2eeinfo), [CIContent_rcvGroupE2EEInfo](records.md#cicontent_rcvgroupe2eeinfo), [CIContent_chatBanner](records.md#cicontent_chatbanner)

### CIContent_Tag

[L540](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L540) · Literal · `"sndMsgContent"`, `"rcvMsgContent"`, `"sndDeleted"`, `"rcvDeleted"`, `"sndCall"`, `"rcvCall"`, `"rcvIntegrityError"`, `"rcvDecryptionError"`, `"rcvMsgError"`, `"rcvGroupInvitation"`, `"sndGroupInvitation"`, `"rcvDirectEvent"`, `"rcvGroupEvent"`, `"sndGroupEvent"`, `"rcvConnEvent"`, `"sndConnEvent"`, `"rcvChatFeature"`, `"sndChatFeature"`, `"rcvChatPreference"`, `"sndChatPreference"`, `"rcvGroupFeature"`, `"sndGroupFeature"`, `"rcvChatFeatureRejected"`, `"rcvGroupFeatureRejected"`, `"sndModerated"`, `"rcvModerated"`, `"rcvBlocked"`, `"sndDirectE2EEInfo"`, `"rcvDirectE2EEInfo"`, `"sndGroupE2EEInfo"`, `"rcvGroupE2EEInfo"`, `"chatBanner"`

### CIDeleteMode

[L542](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L542) · Literal · `"broadcast"`, `"internal"`, `"internalMark"`, `"history"`

### CIDeleted

[L562](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L562) · [CIDeleted_deleted](records.md#cideleted_deleted), [CIDeleted_blocked](records.md#cideleted_blocked), [CIDeleted_blockedByAdmin](records.md#cideleted_blockedbyadmin), [CIDeleted_moderated](records.md#cideleted_moderated)

### CIDeleted_Tag

[L564](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L564) · Literal · `"deleted"`, `"blocked"`, `"blockedByAdmin"`, `"moderated"`

### CIDirection

[L588](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L588) · [CIDirection_directSnd](records.md#cidirection_directsnd), [CIDirection_directRcv](records.md#cidirection_directrcv), [CIDirection_groupSnd](records.md#cidirection_groupsnd), [CIDirection_groupRcv](records.md#cidirection_grouprcv), [CIDirection_channelRcv](records.md#cidirection_channelrcv), [CIDirection_localSnd](records.md#cidirection_localsnd), [CIDirection_localRcv](records.md#cidirection_localrcv)

### CIDirection_Tag

[L598](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L598) · Literal · `"directSnd"`, `"directRcv"`, `"groupSnd"`, `"groupRcv"`, `"channelRcv"`, `"localSnd"`, `"localRcv"`

### CIFileStatus

[L664](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L664) · [CIFileStatus_sndStored](records.md#cifilestatus_sndstored), [CIFileStatus_sndTransfer](records.md#cifilestatus_sndtransfer), [CIFileStatus_sndCancelled](records.md#cifilestatus_sndcancelled), [CIFileStatus_sndComplete](records.md#cifilestatus_sndcomplete), [CIFileStatus_sndError](records.md#cifilestatus_snderror), [CIFileStatus_sndWarning](records.md#cifilestatus_sndwarning), [CIFileStatus_rcvInvitation](records.md#cifilestatus_rcvinvitation), [CIFileStatus_rcvAccepted](records.md#cifilestatus_rcvaccepted), [CIFileStatus_rcvTransfer](records.md#cifilestatus_rcvtransfer), [CIFileStatus_rcvAborted](records.md#cifilestatus_rcvaborted), [CIFileStatus_rcvComplete](records.md#cifilestatus_rcvcomplete), [CIFileStatus_rcvCancelled](records.md#cifilestatus_rcvcancelled), [CIFileStatus_rcvError](records.md#cifilestatus_rcverror), [CIFileStatus_rcvWarning](records.md#cifilestatus_rcvwarning), [CIFileStatus_invalid](records.md#cifilestatus_invalid)

### CIFileStatus_Tag

[L682](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L682) · Literal · `"sndStored"`, `"sndTransfer"`, `"sndCancelled"`, `"sndComplete"`, `"sndError"`, `"sndWarning"`, `"rcvInvitation"`, `"rcvAccepted"`, `"rcvTransfer"`, `"rcvAborted"`, `"rcvComplete"`, `"rcvCancelled"`, `"rcvError"`, `"rcvWarning"`, `"invalid"`

### CIForwardedFrom

[L714](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L714) · [CIForwardedFrom_unknown](records.md#ciforwardedfrom_unknown), [CIForwardedFrom_contact](records.md#ciforwardedfrom_contact), [CIForwardedFrom_group](records.md#ciforwardedfrom_group), [CIForwardedFrom_groupLink](records.md#ciforwardedfrom_grouplink)

### CIForwardedFrom_Tag

[L721](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L721) · Literal · `"unknown"`, `"contact"`, `"group"`, `"groupLink"`

### CIGroupInvitationStatus

[L730](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L730) · Literal · `"pending"`, `"accepted"`, `"rejected"`, `"expired"`

### CIStatus

[L817](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L817) · [CIStatus_sndNew](records.md#cistatus_sndnew), [CIStatus_sndSent](records.md#cistatus_sndsent), [CIStatus_sndRcvd](records.md#cistatus_sndrcvd), [CIStatus_sndErrorAuth](records.md#cistatus_snderrorauth), [CIStatus_sndError](records.md#cistatus_snderror), [CIStatus_sndWarning](records.md#cistatus_sndwarning), [CIStatus_rcvNew](records.md#cistatus_rcvnew), [CIStatus_rcvRead](records.md#cistatus_rcvread), [CIStatus_invalid](records.md#cistatus_invalid)

### CIStatus_Tag

[L829](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L829) · Literal · `"sndNew"`, `"sndSent"`, `"sndRcvd"`, `"sndErrorAuth"`, `"sndError"`, `"sndWarning"`, `"rcvNew"`, `"rcvRead"`, `"invalid"`

### ChatBotCommand

[L846](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L846) · [ChatBotCommand_command](records.md#chatbotcommand_command), [ChatBotCommand_menu](records.md#chatbotcommand_menu)

### ChatBotCommand_Tag

[L848](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L848) · Literal · `"command"`, `"menu"`

### ChatDeleteMode

[L861](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L861) · [ChatDeleteMode_full](records.md#chatdeletemode_full), [ChatDeleteMode_entity](records.md#chatdeletemode_entity), [ChatDeleteMode_messages](records.md#chatdeletemode_messages)

### ChatDeleteMode_Tag

[L863](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L863) · Literal · `"full"`, `"entity"`, `"messages"`

### ChatError

[L883](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L883) · [ChatError_error](records.md#chaterror_error), [ChatError_errorAgent](records.md#chaterror_erroragent), [ChatError_errorStore](records.md#chaterror_errorstore)

### ChatError_Tag

[L885](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L885) · Literal · `"error"`, `"errorAgent"`, `"errorStore"`

### ChatErrorType

[L1183](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1183) · [ChatErrorType_noActiveUser](records.md#chaterrortype_noactiveuser), [ChatErrorType_noConnectionUser](records.md#chaterrortype_noconnectionuser), [ChatErrorType_noSndFileUser](records.md#chaterrortype_nosndfileuser), [ChatErrorType_noRcvFileUser](records.md#chaterrortype_norcvfileuser), [ChatErrorType_userUnknown](records.md#chaterrortype_userunknown), [ChatErrorType_userExists](records.md#chaterrortype_userexists), [ChatErrorType_chatRelayExists](records.md#chaterrortype_chatrelayexists), [ChatErrorType_differentActiveUser](records.md#chaterrortype_differentactiveuser), [ChatErrorType_cantDeleteActiveUser](records.md#chaterrortype_cantdeleteactiveuser), [ChatErrorType_cantDeleteLastUser](records.md#chaterrortype_cantdeletelastuser), [ChatErrorType_cantHideLastUser](records.md#chaterrortype_canthidelastuser), [ChatErrorType_hiddenUserAlwaysMuted](records.md#chaterrortype_hiddenuseralwaysmuted), [ChatErrorType_emptyUserPassword](records.md#chaterrortype_emptyuserpassword), [ChatErrorType_userAlreadyHidden](records.md#chaterrortype_useralreadyhidden), [ChatErrorType_userNotHidden](records.md#chaterrortype_usernothidden), [ChatErrorType_invalidDisplayName](records.md#chaterrortype_invaliddisplayname), [ChatErrorType_chatNotStarted](records.md#chaterrortype_chatnotstarted), [ChatErrorType_chatNotStopped](records.md#chaterrortype_chatnotstopped), [ChatErrorType_chatStoreChanged](records.md#chaterrortype_chatstorechanged), [ChatErrorType_invalidConnReq](records.md#chaterrortype_invalidconnreq), [ChatErrorType_simplexDomainNotReady](records.md#chaterrortype_simplexdomainnotready), [ChatErrorType_notResolvedLocally](records.md#chaterrortype_notresolvedlocally), [ChatErrorType_unsupportedConnReq](records.md#chaterrortype_unsupportedconnreq), [ChatErrorType_connReqMessageProhibited](records.md#chaterrortype_connreqmessageprohibited), [ChatErrorType_contactNotReady](records.md#chaterrortype_contactnotready), [ChatErrorType_contactNotActive](records.md#chaterrortype_contactnotactive), [ChatErrorType_contactDisabled](records.md#chaterrortype_contactdisabled), [ChatErrorType_connectionDisabled](records.md#chaterrortype_connectiondisabled), [ChatErrorType_groupUserRole](records.md#chaterrortype_groupuserrole), [ChatErrorType_groupMemberInitialRole](records.md#chaterrortype_groupmemberinitialrole), [ChatErrorType_contactIncognitoCantInvite](records.md#chaterrortype_contactincognitocantinvite), [ChatErrorType_groupIncognitoCantInvite](records.md#chaterrortype_groupincognitocantinvite), [ChatErrorType_groupContactRole](records.md#chaterrortype_groupcontactrole), [ChatErrorType_groupDuplicateMember](records.md#chaterrortype_groupduplicatemember), [ChatErrorType_groupDuplicateMemberId](records.md#chaterrortype_groupduplicatememberid), [ChatErrorType_groupNotJoined](records.md#chaterrortype_groupnotjoined), [ChatErrorType_groupMemberNotActive](records.md#chaterrortype_groupmembernotactive), [ChatErrorType_cantBlockMemberForSelf](records.md#chaterrortype_cantblockmemberforself), [ChatErrorType_groupMemberUserRemoved](records.md#chaterrortype_groupmemberuserremoved), [ChatErrorType_groupMemberNotFound](records.md#chaterrortype_groupmembernotfound), [ChatErrorType_groupCantResendInvitation](records.md#chaterrortype_groupcantresendinvitation), [ChatErrorType_groupInternal](records.md#chaterrortype_groupinternal), [ChatErrorType_fileNotFound](records.md#chaterrortype_filenotfound), [ChatErrorType_fileSize](records.md#chaterrortype_filesize), [ChatErrorType_fileAlreadyReceiving](records.md#chaterrortype_filealreadyreceiving), [ChatErrorType_fileCancelled](records.md#chaterrortype_filecancelled), [ChatErrorType_fileCancel](records.md#chaterrortype_filecancel), [ChatErrorType_fileAlreadyExists](records.md#chaterrortype_filealreadyexists), [ChatErrorType_fileWrite](records.md#chaterrortype_filewrite), [ChatErrorType_fileSend](records.md#chaterrortype_filesend), [ChatErrorType_fileRcvChunk](records.md#chaterrortype_filercvchunk), [ChatErrorType_fileInternal](records.md#chaterrortype_fileinternal), [ChatErrorType_fileImageType](records.md#chaterrortype_fileimagetype), [ChatErrorType_fileImageSize](records.md#chaterrortype_fileimagesize), [ChatErrorType_fileNotReceived](records.md#chaterrortype_filenotreceived), [ChatErrorType_fileNotApproved](records.md#chaterrortype_filenotapproved), [ChatErrorType_fallbackToSMPProhibited](records.md#chaterrortype_fallbacktosmpprohibited), [ChatErrorType_inlineFileProhibited](records.md#chaterrortype_inlinefileprohibited), [ChatErrorType_invalidForward](records.md#chaterrortype_invalidforward), [ChatErrorType_invalidChatItemUpdate](records.md#chaterrortype_invalidchatitemupdate), [ChatErrorType_invalidChatItemDelete](records.md#chaterrortype_invalidchatitemdelete), [ChatErrorType_hasCurrentCall](records.md#chaterrortype_hascurrentcall), [ChatErrorType_noCurrentCall](records.md#chaterrortype_nocurrentcall), [ChatErrorType_callContact](records.md#chaterrortype_callcontact), [ChatErrorType_directMessagesProhibited](records.md#chaterrortype_directmessagesprohibited), [ChatErrorType_agentVersion](records.md#chaterrortype_agentversion), [ChatErrorType_agentNoSubResult](records.md#chaterrortype_agentnosubresult), [ChatErrorType_commandError](records.md#chaterrortype_commanderror), [ChatErrorType_badgeRedeemError](records.md#chaterrortype_badgeredeemerror), [ChatErrorType_agentCommandError](records.md#chaterrortype_agentcommanderror), [ChatErrorType_invalidFileDescription](records.md#chaterrortype_invalidfiledescription), [ChatErrorType_connectionIncognitoChangeProhibited](records.md#chaterrortype_connectionincognitochangeprohibited), [ChatErrorType_connectionUserChangeProhibited](records.md#chaterrortype_connectionuserchangeprohibited), [ChatErrorType_peerChatVRangeIncompatible](records.md#chaterrortype_peerchatvrangeincompatible), [ChatErrorType_relayTestError](records.md#chaterrortype_relaytesterror), [ChatErrorType_internalError](records.md#chaterrortype_internalerror), [ChatErrorType_exception](records.md#chaterrortype_exception)

### ChatErrorType_Tag

[L1263](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1263) · Literal · `"noActiveUser"`, `"noConnectionUser"`, `"noSndFileUser"`, `"noRcvFileUser"`, `"userUnknown"`, `"userExists"`, `"chatRelayExists"`, `"differentActiveUser"`, `"cantDeleteActiveUser"`, `"cantDeleteLastUser"`, `"cantHideLastUser"`, `"hiddenUserAlwaysMuted"`, `"emptyUserPassword"`, `"userAlreadyHidden"`, `"userNotHidden"`, `"invalidDisplayName"`, `"chatNotStarted"`, `"chatNotStopped"`, `"chatStoreChanged"`, `"invalidConnReq"`, `"simplexDomainNotReady"`, `"notResolvedLocally"`, `"unsupportedConnReq"`, `"connReqMessageProhibited"`, `"contactNotReady"`, `"contactNotActive"`, `"contactDisabled"`, `"connectionDisabled"`, `"groupUserRole"`, `"groupMemberInitialRole"`, `"contactIncognitoCantInvite"`, `"groupIncognitoCantInvite"`, `"groupContactRole"`, `"groupDuplicateMember"`, `"groupDuplicateMemberId"`, `"groupNotJoined"`, `"groupMemberNotActive"`, `"cantBlockMemberForSelf"`, `"groupMemberUserRemoved"`, `"groupMemberNotFound"`, `"groupCantResendInvitation"`, `"groupInternal"`, `"fileNotFound"`, `"fileSize"`, `"fileAlreadyReceiving"`, `"fileCancelled"`, `"fileCancel"`, `"fileAlreadyExists"`, `"fileWrite"`, `"fileSend"`, `"fileRcvChunk"`, `"fileInternal"`, `"fileImageType"`, `"fileImageSize"`, `"fileNotReceived"`, `"fileNotApproved"`, `"fallbackToSMPProhibited"`, `"inlineFileProhibited"`, `"invalidForward"`, `"invalidChatItemUpdate"`, `"invalidChatItemDelete"`, `"hasCurrentCall"`, `"noCurrentCall"`, `"callContact"`, `"directMessagesProhibited"`, `"agentVersion"`, `"agentNoSubResult"`, `"commandError"`, `"badgeRedeemError"`, `"agentCommandError"`, `"invalidFileDescription"`, `"connectionIncognitoChangeProhibited"`, `"connectionUserChangeProhibited"`, `"peerChatVRangeIncompatible"`, `"relayTestError"`, `"internalError"`, `"exception"`

### ChatFeature

[L1265](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1265) · Literal · `"timedMessages"`, `"fullDelete"`, `"reactions"`, `"voice"`, `"files"`, `"calls"`, `"sessions"`

### ChatInfo

[L1288](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1288) · [ChatInfo_direct](records.md#chatinfo_direct), [ChatInfo_group](records.md#chatinfo_group), [ChatInfo_local](records.md#chatinfo_local), [ChatInfo_contactRequest](records.md#chatinfo_contactrequest), [ChatInfo_contactConnection](records.md#chatinfo_contactconnection)

### ChatInfo_Tag

[L1296](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1296) · Literal · `"direct"`, `"group"`, `"local"`, `"contactRequest"`, `"contactConnection"`

### ChatLayout

[L1329](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1329) · Literal · `"classic"`, `"terminal"`

### ChatListQuery

[L1340](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1340) · [ChatListQuery_filters](records.md#chatlistquery_filters), [ChatListQuery_search](records.md#chatlistquery_search)

### ChatListQuery_Tag

[L1342](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1342) · Literal · `"filters"`, `"search"`

### ChatPagination

[L1367](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1367) · [ChatPagination_last](records.md#chatpagination_last), [ChatPagination_after](records.md#chatpagination_after), [ChatPagination_before](records.md#chatpagination_before), [ChatPagination_around](records.md#chatpagination_around), [ChatPagination_initial](records.md#chatpagination_initial)

### ChatPagination_Tag

[L1375](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1375) · Literal · `"last"`, `"after"`, `"before"`, `"around"`, `"initial"`

### ChatPeerType

[L1381](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1381) · Literal · `"human"`, `"bot"`, `"business"`, `"agent"`

### ChatType

[L1406](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1406) · Literal · `"direct"`, `"group"`, `"local"`

### ChatWallpaperScale

[L1420](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1420) · Literal · `"fill"`, `"fit"`, `"repeat"`

### Color

[L1425](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1425) · Literal · `"black"`, `"red"`, `"green"`, `"yellow"`, `"blue"`, `"magenta"`, `"cyan"`, `"white"`

### CommandError

[L1445](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1445) · [CommandError_UNKNOWN](records.md#commanderror_unknown), [CommandError_SYNTAX](records.md#commanderror_syntax), [CommandError_PROHIBITED](records.md#commanderror_prohibited), [CommandError_NO_AUTH](records.md#commanderror_no_auth), [CommandError_HAS_AUTH](records.md#commanderror_has_auth), [CommandError_NO_ENTITY](records.md#commanderror_no_entity)

### CommandError_Tag

[L1454](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1454) · Literal · `"UNKNOWN"`, `"SYNTAX"`, `"PROHIBITED"`, `"NO_AUTH"`, `"HAS_AUTH"`, `"NO_ENTITY"`

### CommandErrorType

[L1471](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1471) · [CommandErrorType_PROHIBITED](records.md#commanderrortype_prohibited), [CommandErrorType_SYNTAX](records.md#commanderrortype_syntax), [CommandErrorType_NO_CONN](records.md#commanderrortype_no_conn), [CommandErrorType_SIZE](records.md#commanderrortype_size), [CommandErrorType_LARGE](records.md#commanderrortype_large)

### CommandErrorType_Tag

[L1479](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1479) · Literal · `"PROHIBITED"`, `"SYNTAX"`, `"NO_CONN"`, `"SIZE"`, `"LARGE"`

### ConditionsAcceptance

[L1500](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1500) · [ConditionsAcceptance_accepted](records.md#conditionsacceptance_accepted), [ConditionsAcceptance_required](records.md#conditionsacceptance_required)

### ConditionsAcceptance_Tag

[L1502](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1502) · Literal · `"accepted"`, `"required"`

### ConnStatus

[L1532](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1532) · [ConnStatus_new](records.md#connstatus_new), [ConnStatus_prepared](records.md#connstatus_prepared), [ConnStatus_joined](records.md#connstatus_joined), [ConnStatus_requested](records.md#connstatus_requested), [ConnStatus_accepted](records.md#connstatus_accepted), [ConnStatus_sndReady](records.md#connstatus_sndready), [ConnStatus_ready](records.md#connstatus_ready), [ConnStatus_deleted](records.md#connstatus_deleted), [ConnStatus_failed](records.md#connstatus_failed)

### ConnStatus_Tag

[L1544](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1544) · Literal · `"new"`, `"prepared"`, `"joined"`, `"requested"`, `"accepted"`, `"sndReady"`, `"ready"`, `"deleted"`, `"failed"`

### ConnType

[L1546](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1546) · Literal · `"contact"`, `"member"`, `"user_contact"`

### ConnectionEntity

[L1590](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1590) · [ConnectionEntity_rcvDirectMsgConnection](records.md#connectionentity_rcvdirectmsgconnection), [ConnectionEntity_rcvGroupMsgConnection](records.md#connectionentity_rcvgroupmsgconnection), [ConnectionEntity_userContactConnection](records.md#connectionentity_usercontactconnection)

### ConnectionEntity_Tag

[L1596](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1596) · Literal · `"rcvDirectMsgConnection"`, `"rcvGroupMsgConnection"`, `"userContactConnection"`

### ConnectionErrorType

[L1613](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1613) · [ConnectionErrorType_NOT_FOUND](records.md#connectionerrortype_not_found), [ConnectionErrorType_DUPLICATE](records.md#connectionerrortype_duplicate), [ConnectionErrorType_SIMPLEX](records.md#connectionerrortype_simplex), [ConnectionErrorType_NOT_ACCEPTED](records.md#connectionerrortype_not_accepted), [ConnectionErrorType_NOT_AVAILABLE](records.md#connectionerrortype_not_available)

### ConnectionErrorType_Tag

[L1621](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1621) · Literal · `"NOT_FOUND"`, `"DUPLICATE"`, `"SIMPLEX"`, `"NOT_ACCEPTED"`, `"NOT_AVAILABLE"`

### ConnectionMode

[L1623](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1623) · Literal · `"INV"`, `"CON"`

### ConnectionPlan

[L1641](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1641) · [ConnectionPlan_invitationLink](records.md#connectionplan_invitationlink), [ConnectionPlan_contactAddress](records.md#connectionplan_contactaddress), [ConnectionPlan_groupLink](records.md#connectionplan_grouplink), [ConnectionPlan_error](records.md#connectionplan_error)

### ConnectionPlan_Tag

[L1648](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1648) · Literal · `"invitationLink"`, `"contactAddress"`, `"groupLink"`, `"error"`

### ContactAddressPlan

[L1707](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1707) · [ContactAddressPlan_ok](records.md#contactaddressplan_ok), [ContactAddressPlan_ownLink](records.md#contactaddressplan_ownlink), [ContactAddressPlan_connectingConfirmReconnect](records.md#contactaddressplan_connectingconfirmreconnect), [ContactAddressPlan_connectingProhibit](records.md#contactaddressplan_connectingprohibit), [ContactAddressPlan_known](records.md#contactaddressplan_known), [ContactAddressPlan_contactViaAddress](records.md#contactaddressplan_contactviaaddress)

### ContactAddressPlan_Tag

[L1716](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1716) · Literal · `"ok"`, `"ownLink"`, `"connectingConfirmReconnect"`, `"connectingProhibit"`, `"known"`, `"contactViaAddress"`

### ContactStatus

[L1725](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1725) · Literal · `"active"`, `"deleted"`, `"deletedByUser"`, `"rejected"`

### ContactUserPref

[L1735](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1735) · [ContactUserPref_contact](records.md#contactuserpref_contact), [ContactUserPref_user](records.md#contactuserpref_user)

### ContactUserPref_Tag

[L1737](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1737) · Literal · `"contact"`, `"user"`

### ErrorType

[L1838](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1838) · [ErrorType_BLOCK](records.md#errortype_block), [ErrorType_SESSION](records.md#errortype_session), [ErrorType_CMD](records.md#errortype_cmd), [ErrorType_PROXY](records.md#errortype_proxy), [ErrorType_AUTH](records.md#errortype_auth), [ErrorType_BLOCKED](records.md#errortype_blocked), [ErrorType_SERVICE](records.md#errortype_service), [ErrorType_CRYPTO](records.md#errortype_crypto), [ErrorType_QUOTA](records.md#errortype_quota), [ErrorType_STORE](records.md#errortype_store), [ErrorType_NO_MSG](records.md#errortype_no_msg), [ErrorType_LARGE_MSG](records.md#errortype_large_msg), [ErrorType_EXPIRED](records.md#errortype_expired), [ErrorType_INTERNAL](records.md#errortype_internal), [ErrorType_NAME](records.md#errortype_name), [ErrorType_DUPLICATE_](records.md#errortype_duplicate_)

### ErrorType_Tag

[L1857](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1857) · Literal · `"BLOCK"`, `"SESSION"`, `"CMD"`, `"PROXY"`, `"AUTH"`, `"BLOCKED"`, `"SERVICE"`, `"CRYPTO"`, `"QUOTA"`, `"STORE"`, `"NO_MSG"`, `"LARGE_MSG"`, `"EXPIRED"`, `"INTERNAL"`, `"NAME"`, `"DUPLICATE_"`

### FeatureAllowed

[L1859](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1859) · Literal · `"always"`, `"yes"`, `"no"`

### FileError

[L1885](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1885) · [FileError_auth](records.md#fileerror_auth), [FileError_blocked](records.md#fileerror_blocked), [FileError_noFile](records.md#fileerror_nofile), [FileError_relay](records.md#fileerror_relay), [FileError_other](records.md#fileerror_other)

### FileError_Tag

[L1893](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1893) · Literal · `"auth"`, `"blocked"`, `"noFile"`, `"relay"`, `"other"`

### FileErrorType

[L1912](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1912) · [FileErrorType_NOT_APPROVED](records.md#fileerrortype_not_approved), [FileErrorType_SIZE](records.md#fileerrortype_size), [FileErrorType_REDIRECT](records.md#fileerrortype_redirect), [FileErrorType_FILE_IO](records.md#fileerrortype_file_io), [FileErrorType_NO_FILE](records.md#fileerrortype_no_file)

### FileErrorType_Tag

[L1920](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1920) · Literal · `"NOT_APPROVED"`, `"SIZE"`, `"REDIRECT"`, `"FILE_IO"`, `"NO_FILE"`

### FileProtocol

[L1935](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1935) · Literal · `"SMP"`, `"XFTP"`, `"LOCAL"`

### FileStatus

[L1937](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1937) · Literal · `"new"`, `"accepted"`, `"connected"`, `"complete"`, `"cancelled"`

### FileType

[L1950](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1950) · Literal · `"normal"`, `"roster"`

### Format

[L2017](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2017) · [Format_bold](records.md#format_bold), [Format_italic](records.md#format_italic), [Format_strikeThrough](records.md#format_strikethrough), [Format_snippet](records.md#format_snippet), [Format_secret](records.md#format_secret), [Format_small](records.md#format_small), [Format_colored](records.md#format_colored), [Format_uri](records.md#format_uri), [Format_hyperLink](records.md#format_hyperlink), [Format_simplexLink](records.md#format_simplexlink), [Format_simplexName](records.md#format_simplexname), [Format_command](records.md#format_command), [Format_mention](records.md#format_mention), [Format_email](records.md#format_email), [Format_phone](records.md#format_phone), [Format_escape](records.md#format_escape), [Format_markup](records.md#format_markup)

### Format_Tag

[L2037](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2037) · Literal · `"bold"`, `"italic"`, `"strikeThrough"`, `"snippet"`, `"secret"`, `"small"`, `"colored"`, `"uri"`, `"hyperLink"`, `"simplexLink"`, `"simplexName"`, `"command"`, `"mention"`, `"email"`, `"phone"`, `"escape"`, `"markup"`

### GroupChatScope

[L2077](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2077) · [GroupChatScope_memberSupport](records.md#groupchatscope_membersupport)

### GroupChatScope_Tag

[L2079](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2079) · Literal · `"memberSupport"`

### GroupChatScopeInfo

[L2089](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2089) · [GroupChatScopeInfo_memberSupport](records.md#groupchatscopeinfo_membersupport)

### GroupChatScopeInfo_Tag

[L2091](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2091) · Literal · `"memberSupport"`

### GroupFeature

[L2100](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2100) · Literal · `"timedMessages"`, `"directMessages"`, `"fullDelete"`, `"reactions"`, `"voice"`, `"files"`, `"simplexLinks"`, `"reports"`, `"history"`, `"support"`, `"sessions"`, `"comments"`, `"signMessages"`

### GroupFeatureEnabled

[L2102](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2102) · Literal · `"on"`, `"off"`

### GroupLinkPlan

[L2174](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2174) · [GroupLinkPlan_ok](records.md#grouplinkplan_ok), [GroupLinkPlan_ownLink](records.md#grouplinkplan_ownlink), [GroupLinkPlan_connectingConfirmReconnect](records.md#grouplinkplan_connectingconfirmreconnect), [GroupLinkPlan_connectingProhibit](records.md#grouplinkplan_connectingprohibit), [GroupLinkPlan_known](records.md#grouplinkplan_known), [GroupLinkPlan_noRelays](records.md#grouplinkplan_norelays), [GroupLinkPlan_updateRequired](records.md#grouplinkplan_updaterequired)

### GroupLinkPlan_Tag

[L2184](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2184) · Literal · `"ok"`, `"ownLink"`, `"connectingConfirmReconnect"`, `"connectingProhibit"`, `"known"`, `"noRelays"`, `"updateRequired"`

### GroupMemberCategory

[L2214](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2214) · Literal · `"user"`, `"invitee"`, `"host"`, `"pre"`, `"post"`

### GroupMemberRole

[L2220](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2220) · Literal · `"relay"`, `"observer"`, `"author"`, `"member"`, `"moderator"`, `"admin"`, `"owner"`

### GroupMemberStatus

[L2225](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2225) · Literal · `"rejected"`, `"removed"`, `"left"`, `"deleted"`, `"unknown"`, `"invited"`, `"pending_approval"`, `"pending_review"`, `"introduced"`, `"intro-inv"`, `"accepted"`, `"announced"`, `"connected"`, `"complete"`, `"creator"`

### GroupSndStatus

[L2310](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2310) · [GroupSndStatus_new](records.md#groupsndstatus_new), [GroupSndStatus_forwarded](records.md#groupsndstatus_forwarded), [GroupSndStatus_inactive](records.md#groupsndstatus_inactive), [GroupSndStatus_sent](records.md#groupsndstatus_sent), [GroupSndStatus_rcvd](records.md#groupsndstatus_rcvd), [GroupSndStatus_error](records.md#groupsndstatus_error), [GroupSndStatus_warning](records.md#groupsndstatus_warning), [GroupSndStatus_invalid](records.md#groupsndstatus_invalid)

### GroupSndStatus_Tag

[L2321](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2321) · Literal · `"new"`, `"forwarded"`, `"inactive"`, `"sent"`, `"rcvd"`, `"error"`, `"warning"`, `"invalid"`

### GroupType

[L2334](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2334) · Literal · `"channel"`, `"group"`

### HandshakeError

[L2336](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2336) · Literal · `"PARSE"`, `"IDENTITY"`, `"BAD_AUTH"`, `"BAD_SERVICE"`

### HostMode

[L2338](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2338) · Literal · `"onionViaSocks"`, `"onion"`, `"public"`

### InlineFileMode

[L2340](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2340) · Literal · `"offer"`, `"sent"`

### InvitationLinkPlan

[L2358](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2358) · [InvitationLinkPlan_ok](records.md#invitationlinkplan_ok), [InvitationLinkPlan_ownLink](records.md#invitationlinkplan_ownlink), [InvitationLinkPlan_connecting](records.md#invitationlinkplan_connecting), [InvitationLinkPlan_known](records.md#invitationlinkplan_known)

### InvitationLinkPlan_Tag

[L2365](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2365) · Literal · `"ok"`, `"ownLink"`, `"connecting"`, `"known"`

### InvitedBy

[L2377](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2377) · [InvitedBy_contact](records.md#invitedby_contact), [InvitedBy_user](records.md#invitedby_user), [InvitedBy_unknown](records.md#invitedby_unknown)

### InvitedBy_Tag

[L2379](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2379) · Literal · `"contact"`, `"user"`, `"unknown"`

### LinkContent

[L2401](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2401) · [LinkContent_page](records.md#linkcontent_page), [LinkContent_image](records.md#linkcontent_image), [LinkContent_video](records.md#linkcontent_video), [LinkContent_unknown](records.md#linkcontent_unknown)

### LinkContent_Tag

[L2403](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2403) · Literal · `"page"`, `"image"`, `"video"`, `"unknown"`

### MarkdownBlock

[L2473](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2473) · [MarkdownBlock_paragraph](records.md#markdownblock_paragraph), [MarkdownBlock_heading](records.md#markdownblock_heading), [MarkdownBlock_codeBlock](records.md#markdownblock_codeblock), [MarkdownBlock_quote](records.md#markdownblock_quote), [MarkdownBlock_list](records.md#markdownblock_list), [MarkdownBlock_table](records.md#markdownblock_table), [MarkdownBlock_rule](records.md#markdownblock_rule)

### MarkdownBlock_Tag

[L2483](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2483) · Literal · `"paragraph"`, `"heading"`, `"codeBlock"`, `"quote"`, `"list"`, `"table"`, `"rule"`

### MemberCriteria

[L2485](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2485) · Literal · `"all"`

### MsgChatLink

[L2510](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2510) · [MsgChatLink_contact](records.md#msgchatlink_contact), [MsgChatLink_invitation](records.md#msgchatlink_invitation), [MsgChatLink_group](records.md#msgchatlink_group)

### MsgChatLink_Tag

[L2512](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2512) · Literal · `"contact"`, `"invitation"`, `"group"`

### MsgContent

[L2560](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2560) · [MsgContent_text](records.md#msgcontent_text), [MsgContent_link](records.md#msgcontent_link), [MsgContent_image](records.md#msgcontent_image), [MsgContent_video](records.md#msgcontent_video), [MsgContent_voice](records.md#msgcontent_voice), [MsgContent_file](records.md#msgcontent_file), [MsgContent_report](records.md#msgcontent_report), [MsgContent_chat](records.md#msgcontent_chat), [MsgContent_unknown](records.md#msgcontent_unknown)

### MsgContent_Tag

[L2572](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2572) · Literal · `"text"`, `"link"`, `"image"`, `"video"`, `"voice"`, `"file"`, `"report"`, `"chat"`, `"unknown"`

### MsgContentTag

[L2574](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2574) · Literal · `"text"`, `"link"`, `"image"`, `"video"`, `"voice"`, `"file"`, `"report"`, `"chat"`

The [native tag type](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Protocol.hs#L641-L685) also carries unfamiliar strings. [Chat content type comparisons](../independent.md#chat-content-types) preserve those strings as observations. Only the eight literals above can select a typed history filter.

### MsgDecryptError

[L2576](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2576) · Literal · `"ratchetHeader"`, `"tooManySkipped"`, `"ratchetEarlier"`, `"other"`, `"ratchetSync"`

### MsgDirection

[L2578](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2578) · Literal · `"rcv"`, `"snd"`

### MsgErrorType

[L2595](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2595) · [MsgErrorType_msgSkipped](records.md#msgerrortype_msgskipped), [MsgErrorType_msgBadId](records.md#msgerrortype_msgbadid), [MsgErrorType_msgBadHash](records.md#msgerrortype_msgbadhash), [MsgErrorType_msgDuplicate](records.md#msgerrortype_msgduplicate)

### MsgErrorType_Tag

[L2602](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2602) · Literal · `"msgSkipped"`, `"msgBadId"`, `"msgBadHash"`, `"msgDuplicate"`

### MsgFilter

In [Vena chat settings](../independent.md#chat-notification-settings), `GroupNotifications.Muted`, `.All` and `.Mentions` correspond to the three literals below. These choices also apply to contacts.

[L2604](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2604) · Literal · `"none"`, `"all"`, `"mentions"`

### MsgReaction

[L2615](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2615) · [MsgReaction_emoji](records.md#msgreaction_emoji), [MsgReaction_unknown](records.md#msgreaction_unknown)

### MsgReaction_Tag

[L2617](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2617) · Literal · `"emoji"`, `"unknown"`

### MsgReceiptStatus

[L2619](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2619) · Literal · `"ok"`, `"badMsgHash"`

### MsgSigStatus

[L2621](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2621) · Literal · `"verified"`, `"signedNoKey"`

### MsgVerified

[L2630](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2630) · [MsgVerified_signed](records.md#msgverified_signed), [MsgVerified_sigMissing](records.md#msgverified_sigmissing)

### MsgVerified_Tag

[L2632](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2632) · Literal · `"signed"`, `"sigMissing"`

### NameErrorType

[L2644](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2644) · [NameErrorType_NO_RESOLVER](records.md#nameerrortype_no_resolver), [NameErrorType_NOT_FOUND](records.md#nameerrortype_not_found), [NameErrorType_RESOLVER](records.md#nameerrortype_resolver)

### NameErrorType_Tag

[L2646](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2646) · Literal · `"NO_RESOLVER"`, `"NOT_FOUND"`, `"RESOLVER"`

### NetworkError

[L2691](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2691) · [NetworkError_connectError](records.md#networkerror_connecterror), [NetworkError_tLSError](records.md#networkerror_tlserror), [NetworkError_unknownCAError](records.md#networkerror_unknowncaerror), [NetworkError_failedError](records.md#networkerror_failederror), [NetworkError_timeoutError](records.md#networkerror_timeouterror), [NetworkError_subscribeError](records.md#networkerror_subscribeerror)

### NetworkError_Tag

[L2700](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2700) · Literal · `"connectError"`, `"tLSError"`, `"unknownCAError"`, `"failedError"`, `"timeoutError"`, `"subscribeError"`

### OperatorTag

[L2721](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2721) · Literal · `"simplex"`, `"flux"`

### OwnerVerification

[L2730](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2730) · [OwnerVerification_verified](records.md#ownerverification_verified), [OwnerVerification_failed](records.md#ownerverification_failed)

### OwnerVerification_Tag

[L2732](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2732) · Literal · `"verified"`, `"failed"`

### PaginationByTime

[L2738](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2738) · [PaginationByTime_last](records.md#paginationbytime_last)

### PaginationByTime_Tag

[L2740](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2740) · Literal · `"last"`

### PlanResolveMode

[L2759](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2759) · Literal · `"allGroups"`, `"unknown"`, `"never"`

### ProxyClientError

[L2816](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2816) · [ProxyClientError_protocolError](records.md#proxyclienterror_protocolerror), [ProxyClientError_unexpectedResponse](records.md#proxyclienterror_unexpectedresponse), [ProxyClientError_responseError](records.md#proxyclienterror_responseerror)

### ProxyClientError_Tag

[L2822](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2822) · Literal · `"protocolError"`, `"unexpectedResponse"`, `"responseError"`

### ProxyError

[L2838](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2838) · [ProxyError_PROTOCOL](records.md#proxyerror_protocol), [ProxyError_BROKER](records.md#proxyerror_broker), [ProxyError_BASIC_AUTH](records.md#proxyerror_basic_auth), [ProxyError_NO_SESSION](records.md#proxyerror_no_session)

### ProxyError_Tag

[L2840](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2840) · Literal · `"PROTOCOL"`, `"BROKER"`, `"BASIC_AUTH"`, `"NO_SESSION"`

### QueueStatus

[L2857](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2857) · Literal · `"new"`, `"confirmed"`, `"secured"`, `"active"`, `"disabled"`

### RCErrorType

[L2911](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2911) · [RCErrorType_internal](records.md#rcerrortype_internal), [RCErrorType_identity](records.md#rcerrortype_identity), [RCErrorType_noLocalAddress](records.md#rcerrortype_nolocaladdress), [RCErrorType_newController](records.md#rcerrortype_newcontroller), [RCErrorType_notDiscovered](records.md#rcerrortype_notdiscovered), [RCErrorType_tLSStartFailed](records.md#rcerrortype_tlsstartfailed), [RCErrorType_exception](records.md#rcerrortype_exception), [RCErrorType_ctrlAuth](records.md#rcerrortype_ctrlauth), [RCErrorType_ctrlNotFound](records.md#rcerrortype_ctrlnotfound), [RCErrorType_ctrlError](records.md#rcerrortype_ctrlerror), [RCErrorType_invitation](records.md#rcerrortype_invitation), [RCErrorType_version](records.md#rcerrortype_version), [RCErrorType_encrypt](records.md#rcerrortype_encrypt), [RCErrorType_decrypt](records.md#rcerrortype_decrypt), [RCErrorType_blockSize](records.md#rcerrortype_blocksize), [RCErrorType_syntax](records.md#rcerrortype_syntax)

### RCErrorType_Tag

[L2930](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2930) · Literal · `"internal"`, `"identity"`, `"noLocalAddress"`, `"newController"`, `"notDiscovered"`, `"tLSStartFailed"`, `"exception"`, `"ctrlAuth"`, `"ctrlNotFound"`, `"ctrlError"`, `"invitation"`, `"version"`, `"encrypt"`, `"decrypt"`, `"blockSize"`, `"syntax"`

### RatchetSyncState

[L2932](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2932) · Literal · `"ok"`, `"allowed"`, `"required"`, `"started"`, `"agreed"`

### RcvConnEvent

[L2949](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2949) · [RcvConnEvent_switchQueue](records.md#rcvconnevent_switchqueue), [RcvConnEvent_ratchetSync](records.md#rcvconnevent_ratchetsync), [RcvConnEvent_verificationCodeReset](records.md#rcvconnevent_verificationcodereset), [RcvConnEvent_pqEnabled](records.md#rcvconnevent_pqenabled)

### RcvConnEvent_Tag

[L2956](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2956) · Literal · `"switchQueue"`, `"ratchetSync"`, `"verificationCodeReset"`, `"pqEnabled"`

### RcvDirectEvent

[L2970](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2970) · [RcvDirectEvent_contactDeleted](records.md#rcvdirectevent_contactdeleted), [RcvDirectEvent_profileUpdated](records.md#rcvdirectevent_profileupdated), [RcvDirectEvent_groupInvLinkReceived](records.md#rcvdirectevent_groupinvlinkreceived)

### RcvDirectEvent_Tag

[L2976](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2976) · Literal · `"contactDeleted"`, `"profileUpdated"`, `"groupInvLinkReceived"`

### RcvFileStatus

[L3003](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3003) · [RcvFileStatus_new](records.md#rcvfilestatus_new), [RcvFileStatus_accepted](records.md#rcvfilestatus_accepted), [RcvFileStatus_connected](records.md#rcvfilestatus_connected), [RcvFileStatus_complete](records.md#rcvfilestatus_complete), [RcvFileStatus_cancelled](records.md#rcvfilestatus_cancelled)

### RcvFileStatus_Tag

[L3011](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3011) · Literal · `"new"`, `"accepted"`, `"connected"`, `"complete"`, `"cancelled"`

### RcvGroupEvent

[L3094](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3094) · [RcvGroupEvent_memberAdded](records.md#rcvgroupevent_memberadded), [RcvGroupEvent_memberConnected](records.md#rcvgroupevent_memberconnected), [RcvGroupEvent_memberAccepted](records.md#rcvgroupevent_memberaccepted), [RcvGroupEvent_userAccepted](records.md#rcvgroupevent_useraccepted), [RcvGroupEvent_memberLeft](records.md#rcvgroupevent_memberleft), [RcvGroupEvent_memberRole](records.md#rcvgroupevent_memberrole), [RcvGroupEvent_memberBlocked](records.md#rcvgroupevent_memberblocked), [RcvGroupEvent_userRole](records.md#rcvgroupevent_userrole), [RcvGroupEvent_memberDeleted](records.md#rcvgroupevent_memberdeleted), [RcvGroupEvent_userDeleted](records.md#rcvgroupevent_userdeleted), [RcvGroupEvent_groupDeleted](records.md#rcvgroupevent_groupdeleted), [RcvGroupEvent_groupUpdated](records.md#rcvgroupevent_groupupdated), [RcvGroupEvent_invitedViaGroupLink](records.md#rcvgroupevent_invitedviagrouplink), [RcvGroupEvent_memberCreatedContact](records.md#rcvgroupevent_membercreatedcontact), [RcvGroupEvent_memberProfileUpdated](records.md#rcvgroupevent_memberprofileupdated), [RcvGroupEvent_newMemberPendingReview](records.md#rcvgroupevent_newmemberpendingreview), [RcvGroupEvent_msgBadSignature](records.md#rcvgroupevent_msgbadsignature)

### RcvGroupEvent_Tag

[L3114](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3114) · Literal · `"memberAdded"`, `"memberConnected"`, `"memberAccepted"`, `"userAccepted"`, `"memberLeft"`, `"memberRole"`, `"memberBlocked"`, `"userRole"`, `"memberDeleted"`, `"userDeleted"`, `"groupDeleted"`, `"groupUpdated"`, `"invitedViaGroupLink"`, `"memberCreatedContact"`, `"memberProfileUpdated"`, `"newMemberPendingReview"`, `"msgBadSignature"`

### RcvMsgError

[L3124](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3124) · [RcvMsgError_dropped](records.md#rcvmsgerror_dropped), [RcvMsgError_parseError](records.md#rcvmsgerror_parseerror)

### RcvMsgError_Tag

[L3126](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3126) · Literal · `"dropped"`, `"parseError"`

### RcvSwitchStatus

[L3135](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3135) · Literal · `"switch_started"`, `"sending_qadd"`, `"sending_quse"`, `"received_message"`, `"received_qend"`

### RelayStatus

[L3150](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3150) · Literal · `"new"`, `"invited"`, `"accepted"`, `"acknowledgedRoster"`, `"active"`, `"inactive"`, `"rejected"`

### RemoteCtrlSessionState

[L3174](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3174) · [RemoteCtrlSessionState_starting](records.md#remotectrlsessionstate_starting), [RemoteCtrlSessionState_searching](records.md#remotectrlsessionstate_searching), [RemoteCtrlSessionState_connecting](records.md#remotectrlsessionstate_connecting), [RemoteCtrlSessionState_pendingConfirmation](records.md#remotectrlsessionstate_pendingconfirmation), [RemoteCtrlSessionState_connected](records.md#remotectrlsessionstate_connected)

### RemoteCtrlSessionState_Tag

[L3182](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3182) · Literal · `"starting"`, `"searching"`, `"connecting"`, `"pendingConfirmation"`, `"connected"`

### RemoteCtrlStopReason

[L3199](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3199) · [RemoteCtrlStopReason_discoveryFailed](records.md#remotectrlstopreason_discoveryfailed), [RemoteCtrlStopReason_connectionFailed](records.md#remotectrlstopreason_connectionfailed), [RemoteCtrlStopReason_setupFailed](records.md#remotectrlstopreason_setupfailed), [RemoteCtrlStopReason_disconnected](records.md#remotectrlstopreason_disconnected)

### RemoteCtrlStopReason_Tag

[L3206](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3206) · Literal · `"discoveryFailed"`, `"connectionFailed"`, `"setupFailed"`, `"disconnected"`

### ReportReason

[L3208](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3208) · Literal · `"spam"`, `"content"`, `"community"`, `"profile"`, `"other"`

### SMPAgentError

[L3245](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3245) · [SMPAgentError_A_MESSAGE](records.md#smpagenterror_a_message), [SMPAgentError_A_PROHIBITED](records.md#smpagenterror_a_prohibited), [SMPAgentError_A_VERSION](records.md#smpagenterror_a_version), [SMPAgentError_A_LINK](records.md#smpagenterror_a_link), [SMPAgentError_A_CRYPTO](records.md#smpagenterror_a_crypto), [SMPAgentError_A_DUPLICATE](records.md#smpagenterror_a_duplicate), [SMPAgentError_A_QUEUE](records.md#smpagenterror_a_queue), [SMPAgentError_A_SERVICE](records.md#smpagenterror_a_service)

### SMPAgentError_Tag

[L3256](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3256) · Literal · `"A_MESSAGE"`, `"A_PROHIBITED"`, `"A_VERSION"`, `"A_LINK"`, `"A_CRYPTO"`, `"A_DUPLICATE"`, `"A_QUEUE"`, `"A_SERVICE"`

### SMPProxyFallback

[L3258](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3258) · Literal · `"allow"`, `"allowProtected"`, `"prohibit"`

### SMPProxyMode

[L3260](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3260) · Literal · `"always"`, `"unknown"`, `"unprotected"`, `"never"`

### SMPWebPortServers

[L3262](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3262) · Literal · `"all"`, `"preset"`, `"off"`

### SimplexDomainError

[L3312](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3312) · [SimplexDomainError_noValidLink](records.md#simplexdomainerror_novalidlink), [SimplexDomainError_unknownDomain](records.md#simplexdomainerror_unknowndomain)

### SimplexDomainError_Tag

[L3314](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3314) · Literal · `"noValidLink"`, `"unknownDomain"`

### SimplexLinkType

[L3321](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3321) · Literal · `"contact"`, `"invitation"`, `"group"`, `"channel"`, `"relay"`

### SimplexNameType

[L3327](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3327) · Literal · `"publicGroup"`, `"contact"`

### SimplexTLD

[L3329](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3329) · Literal · `"simplex"`, `"testing"`, `"web"`

### SndCIStatusProgress

[L3331](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3331) · Literal · `"partial"`, `"complete"`

### SndConnEvent

[L3347](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3347) · [SndConnEvent_switchQueue](records.md#sndconnevent_switchqueue), [SndConnEvent_ratchetSync](records.md#sndconnevent_ratchetsync), [SndConnEvent_pqEnabled](records.md#sndconnevent_pqenabled)

### SndConnEvent_Tag

[L3349](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3349) · Literal · `"switchQueue"`, `"ratchetSync"`, `"pqEnabled"`

### SndError

[L3378](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3378) · [SndError_auth](records.md#snderror_auth), [SndError_quota](records.md#snderror_quota), [SndError_expired](records.md#snderror_expired), [SndError_relay](records.md#snderror_relay), [SndError_proxy](records.md#snderror_proxy), [SndError_proxyRelay](records.md#snderror_proxyrelay), [SndError_other](records.md#snderror_other)

### SndError_Tag

[L3388](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3388) · Literal · `"auth"`, `"quota"`, `"expired"`, `"relay"`, `"proxy"`, `"proxyRelay"`, `"other"`

### SndGroupEvent

[L3440](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3440) · [SndGroupEvent_memberRole](records.md#sndgroupevent_memberrole), [SndGroupEvent_memberBlocked](records.md#sndgroupevent_memberblocked), [SndGroupEvent_userRole](records.md#sndgroupevent_userrole), [SndGroupEvent_memberDeleted](records.md#sndgroupevent_memberdeleted), [SndGroupEvent_userLeft](records.md#sndgroupevent_userleft), [SndGroupEvent_groupUpdated](records.md#sndgroupevent_groupupdated), [SndGroupEvent_memberAccepted](records.md#sndgroupevent_memberaccepted), [SndGroupEvent_userPendingReview](records.md#sndgroupevent_userpendingreview)

### SndGroupEvent_Tag

[L3451](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3451) · Literal · `"memberRole"`, `"memberBlocked"`, `"userRole"`, `"memberDeleted"`, `"userLeft"`, `"groupUpdated"`, `"memberAccepted"`, `"userPendingReview"`

### SndSwitchStatus

[L3458](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3458) · Literal · `"sending_qkey"`, `"sending_qtest"`, `"securing_queue"`, `"sending_qend"`

### SocksMode

[L3460](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3460) · Literal · `"always"`, `"onion"`

### SrvError

[L3472](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3472) · [SrvError_host](records.md#srverror_host), [SrvError_version](records.md#srverror_version), [SrvError_other](records.md#srverror_other)

### SrvError_Tag

[L3474](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3474) · Literal · `"host"`, `"version"`, `"other"`

### StoreError

[L3818](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3818) · [StoreError_duplicateName](records.md#storeerror_duplicatename), [StoreError_userNotFound](records.md#storeerror_usernotfound), [StoreError_relayUserNotFound](records.md#storeerror_relayusernotfound), [StoreError_userNotFoundByName](records.md#storeerror_usernotfoundbyname), [StoreError_userNotFoundByContactId](records.md#storeerror_usernotfoundbycontactid), [StoreError_userNotFoundByGroupId](records.md#storeerror_usernotfoundbygroupid), [StoreError_userNotFoundByFileId](records.md#storeerror_usernotfoundbyfileid), [StoreError_userNotFoundByContactRequestId](records.md#storeerror_usernotfoundbycontactrequestid), [StoreError_contactNotFound](records.md#storeerror_contactnotfound), [StoreError_contactNotFoundByName](records.md#storeerror_contactnotfoundbyname), [StoreError_contactNotFoundByMemberId](records.md#storeerror_contactnotfoundbymemberid), [StoreError_contactNotReady](records.md#storeerror_contactnotready), [StoreError_duplicateContactLink](records.md#storeerror_duplicatecontactlink), [StoreError_userContactLinkNotFound](records.md#storeerror_usercontactlinknotfound), [StoreError_contactRequestNotFound](records.md#storeerror_contactrequestnotfound), [StoreError_contactRequestNotFoundByName](records.md#storeerror_contactrequestnotfoundbyname), [StoreError_invalidContactRequestEntity](records.md#storeerror_invalidcontactrequestentity), [StoreError_invalidBusinessChatContactRequest](records.md#storeerror_invalidbusinesschatcontactrequest), [StoreError_groupNotFound](records.md#storeerror_groupnotfound), [StoreError_groupNotFoundByName](records.md#storeerror_groupnotfoundbyname), [StoreError_groupMemberNameNotFound](records.md#storeerror_groupmembernamenotfound), [StoreError_groupMemberNotFound](records.md#storeerror_groupmembernotfound), [StoreError_groupMemberNotFoundByIndex](records.md#storeerror_groupmembernotfoundbyindex), [StoreError_memberRelationsVectorNotFound](records.md#storeerror_memberrelationsvectornotfound), [StoreError_groupHostMemberNotFound](records.md#storeerror_grouphostmembernotfound), [StoreError_groupMemberNotFoundByMemberId](records.md#storeerror_groupmembernotfoundbymemberid), [StoreError_memberContactGroupMemberNotFound](records.md#storeerror_membercontactgroupmembernotfound), [StoreError_invalidMemberRelationUpdate](records.md#storeerror_invalidmemberrelationupdate), [StoreError_groupWithoutUser](records.md#storeerror_groupwithoutuser), [StoreError_duplicateGroupMember](records.md#storeerror_duplicategroupmember), [StoreError_duplicateMemberId](records.md#storeerror_duplicatememberid), [StoreError_groupAlreadyJoined](records.md#storeerror_groupalreadyjoined), [StoreError_groupInvitationNotFound](records.md#storeerror_groupinvitationnotfound), [StoreError_noteFolderAlreadyExists](records.md#storeerror_notefolderalreadyexists), [StoreError_noteFolderNotFound](records.md#storeerror_notefoldernotfound), [StoreError_userNoteFolderNotFound](records.md#storeerror_usernotefoldernotfound), [StoreError_sndFileNotFound](records.md#storeerror_sndfilenotfound), [StoreError_sndFileInvalid](records.md#storeerror_sndfileinvalid), [StoreError_rcvFileNotFound](records.md#storeerror_rcvfilenotfound), [StoreError_rcvFileDescrNotFound](records.md#storeerror_rcvfiledescrnotfound), [StoreError_fileNotFound](records.md#storeerror_filenotfound), [StoreError_rcvFileInvalid](records.md#storeerror_rcvfileinvalid), [StoreError_rcvFileInvalidDescrPart](records.md#storeerror_rcvfileinvaliddescrpart), [StoreError_localFileNoTransfer](records.md#storeerror_localfilenotransfer), [StoreError_sharedMsgIdNotFoundByFileId](records.md#storeerror_sharedmsgidnotfoundbyfileid), [StoreError_fileIdNotFoundBySharedMsgId](records.md#storeerror_fileidnotfoundbysharedmsgid), [StoreError_sndFileNotFoundXFTP](records.md#storeerror_sndfilenotfoundxftp), [StoreError_rcvFileNotFoundXFTP](records.md#storeerror_rcvfilenotfoundxftp), [StoreError_connectionNotFound](records.md#storeerror_connectionnotfound), [StoreError_connectionNotFoundById](records.md#storeerror_connectionnotfoundbyid), [StoreError_connectionNotFoundByMemberId](records.md#storeerror_connectionnotfoundbymemberid), [StoreError_pendingConnectionNotFound](records.md#storeerror_pendingconnectionnotfound), [StoreError_uniqueID](records.md#storeerror_uniqueid), [StoreError_largeMsg](records.md#storeerror_largemsg), [StoreError_internalError](records.md#storeerror_internalerror), [StoreError_dBException](records.md#storeerror_dbexception), [StoreError_dBBusyError](records.md#storeerror_dbbusyerror), [StoreError_badChatItem](records.md#storeerror_badchatitem), [StoreError_chatItemNotFound](records.md#storeerror_chatitemnotfound), [StoreError_chatItemNotFoundByText](records.md#storeerror_chatitemnotfoundbytext), [StoreError_chatItemSharedMsgIdNotFound](records.md#storeerror_chatitemsharedmsgidnotfound), [StoreError_chatItemNotFoundByFileId](records.md#storeerror_chatitemnotfoundbyfileid), [StoreError_chatItemNotFoundByContactId](records.md#storeerror_chatitemnotfoundbycontactid), [StoreError_chatItemNotFoundByGroupId](records.md#storeerror_chatitemnotfoundbygroupid), [StoreError_profileNotFound](records.md#storeerror_profilenotfound), [StoreError_duplicateGroupLink](records.md#storeerror_duplicategrouplink), [StoreError_groupLinkNotFound](records.md#storeerror_grouplinknotfound), [StoreError_hostMemberIdNotFound](records.md#storeerror_hostmemberidnotfound), [StoreError_contactNotFoundByFileId](records.md#storeerror_contactnotfoundbyfileid), [StoreError_noGroupSndStatus](records.md#storeerror_nogroupsndstatus), [StoreError_duplicateGroupMessage](records.md#storeerror_duplicategroupmessage), [StoreError_remoteHostNotFound](records.md#storeerror_remotehostnotfound), [StoreError_remoteHostUnknown](records.md#storeerror_remotehostunknown), [StoreError_remoteHostDuplicateCA](records.md#storeerror_remotehostduplicateca), [StoreError_remoteCtrlNotFound](records.md#storeerror_remotectrlnotfound), [StoreError_remoteCtrlDuplicateCA](records.md#storeerror_remotectrlduplicateca), [StoreError_prohibitedDeleteUser](records.md#storeerror_prohibiteddeleteuser), [StoreError_operatorNotFound](records.md#storeerror_operatornotfound), [StoreError_usageConditionsNotFound](records.md#storeerror_usageconditionsnotfound), [StoreError_userChatRelayNotFound](records.md#storeerror_userchatrelaynotfound), [StoreError_groupRelayNotFound](records.md#storeerror_grouprelaynotfound), [StoreError_groupRelayNotFoundByMemberId](records.md#storeerror_grouprelaynotfoundbymemberid), [StoreError_invalidQuote](records.md#storeerror_invalidquote), [StoreError_invalidMention](records.md#storeerror_invalidmention), [StoreError_invalidDeliveryTask](records.md#storeerror_invaliddeliverytask), [StoreError_deliveryTaskNotFound](records.md#storeerror_deliverytasknotfound), [StoreError_invalidDeliveryJob](records.md#storeerror_invaliddeliveryjob), [StoreError_deliveryJobNotFound](records.md#storeerror_deliveryjobnotfound), [StoreError_workItemError](records.md#storeerror_workitemerror)

### StoreError_Tag

[L3910](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3910) · Literal · `"duplicateName"`, `"userNotFound"`, `"relayUserNotFound"`, `"userNotFoundByName"`, `"userNotFoundByContactId"`, `"userNotFoundByGroupId"`, `"userNotFoundByFileId"`, `"userNotFoundByContactRequestId"`, `"contactNotFound"`, `"contactNotFoundByName"`, `"contactNotFoundByMemberId"`, `"contactNotReady"`, `"duplicateContactLink"`, `"userContactLinkNotFound"`, `"contactRequestNotFound"`, `"contactRequestNotFoundByName"`, `"invalidContactRequestEntity"`, `"invalidBusinessChatContactRequest"`, `"groupNotFound"`, `"groupNotFoundByName"`, `"groupMemberNameNotFound"`, `"groupMemberNotFound"`, `"groupMemberNotFoundByIndex"`, `"memberRelationsVectorNotFound"`, `"groupHostMemberNotFound"`, `"groupMemberNotFoundByMemberId"`, `"memberContactGroupMemberNotFound"`, `"invalidMemberRelationUpdate"`, `"groupWithoutUser"`, `"duplicateGroupMember"`, `"duplicateMemberId"`, `"groupAlreadyJoined"`, `"groupInvitationNotFound"`, `"noteFolderAlreadyExists"`, `"noteFolderNotFound"`, `"userNoteFolderNotFound"`, `"sndFileNotFound"`, `"sndFileInvalid"`, `"rcvFileNotFound"`, `"rcvFileDescrNotFound"`, `"fileNotFound"`, `"rcvFileInvalid"`, `"rcvFileInvalidDescrPart"`, `"localFileNoTransfer"`, `"sharedMsgIdNotFoundByFileId"`, `"fileIdNotFoundBySharedMsgId"`, `"sndFileNotFoundXFTP"`, `"rcvFileNotFoundXFTP"`, `"connectionNotFound"`, `"connectionNotFoundById"`, `"connectionNotFoundByMemberId"`, `"pendingConnectionNotFound"`, `"uniqueID"`, `"largeMsg"`, `"internalError"`, `"dBException"`, `"dBBusyError"`, `"badChatItem"`, `"chatItemNotFound"`, `"chatItemNotFoundByText"`, `"chatItemSharedMsgIdNotFound"`, `"chatItemNotFoundByFileId"`, `"chatItemNotFoundByContactId"`, `"chatItemNotFoundByGroupId"`, `"profileNotFound"`, `"duplicateGroupLink"`, `"groupLinkNotFound"`, `"hostMemberIdNotFound"`, `"contactNotFoundByFileId"`, `"noGroupSndStatus"`, `"duplicateGroupMessage"`, `"remoteHostNotFound"`, `"remoteHostUnknown"`, `"remoteHostDuplicateCA"`, `"remoteCtrlNotFound"`, `"remoteCtrlDuplicateCA"`, `"prohibitedDeleteUser"`, `"operatorNotFound"`, `"usageConditionsNotFound"`, `"userChatRelayNotFound"`, `"groupRelayNotFound"`, `"groupRelayNotFoundByMemberId"`, `"invalidQuote"`, `"invalidMention"`, `"invalidDeliveryTask"`, `"deliveryTaskNotFound"`, `"invalidDeliveryJob"`, `"deliveryJobNotFound"`, `"workItemError"`

### SubscriptionStatus

[L3925](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3925) · [SubscriptionStatus_active](records.md#subscriptionstatus_active), [SubscriptionStatus_pending](records.md#subscriptionstatus_pending), [SubscriptionStatus_removed](records.md#subscriptionstatus_removed), [SubscriptionStatus_noSub](records.md#subscriptionstatus_nosub)

### SubscriptionStatus_Tag

[L3932](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3932) · Literal · `"active"`, `"pending"`, `"removed"`, `"noSub"`

### SwitchPhase

[L3937](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3937) · Literal · `"started"`, `"confirmed"`, `"secured"`, `"completed"`

### TableAlign

[L3939](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3939) · Literal · `"none"`, `"left"`, `"center"`, `"right"`

### TransportError

[L3968](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3968) · [TransportError_badBlock](records.md#transporterror_badblock), [TransportError_version](records.md#transporterror_version), [TransportError_largeMsg](records.md#transporterror_largemsg), [TransportError_badSession](records.md#transporterror_badsession), [TransportError_noServerAuth](records.md#transporterror_noserverauth), [TransportError_handshake](records.md#transporterror_handshake)

### TransportError_Tag

[L3977](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3977) · Literal · `"badBlock"`, `"version"`, `"largeMsg"`, `"badSession"`, `"noServerAuth"`, `"handshake"`

### TransportSessionMode

[L3979](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3979) · Literal · `"user"`, `"session"`, `"server"`, `"entity"`

### UIColorMode

[L3981](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L3981) · Literal · `"light"`, `"dark"`

### XFTPErrorType

[L4157](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4157) · [XFTPErrorType_BLOCK](records.md#xftperrortype_block), [XFTPErrorType_SESSION](records.md#xftperrortype_session), [XFTPErrorType_HANDSHAKE](records.md#xftperrortype_handshake), [XFTPErrorType_CMD](records.md#xftperrortype_cmd), [XFTPErrorType_AUTH](records.md#xftperrortype_auth), [XFTPErrorType_BLOCKED](records.md#xftperrortype_blocked), [XFTPErrorType_SIZE](records.md#xftperrortype_size), [XFTPErrorType_QUOTA](records.md#xftperrortype_quota), [XFTPErrorType_DIGEST](records.md#xftperrortype_digest), [XFTPErrorType_CRYPTO](records.md#xftperrortype_crypto), [XFTPErrorType_NO_FILE](records.md#xftperrortype_no_file), [XFTPErrorType_HAS_FILE](records.md#xftperrortype_has_file), [XFTPErrorType_FILE_IO](records.md#xftperrortype_file_io), [XFTPErrorType_TIMEOUT](records.md#xftperrortype_timeout), [XFTPErrorType_INTERNAL](records.md#xftperrortype_internal), [XFTPErrorType_DUPLICATE_](records.md#xftperrortype_duplicate_)

### XFTPErrorType_Tag

[L4176](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L4176) · Literal · `"BLOCK"`, `"SESSION"`, `"HANDSHAKE"`, `"CMD"`, `"AUTH"`, `"BLOCKED"`, `"SIZE"`, `"QUOTA"`, `"DIGEST"`, `"CRYPTO"`, `"NO_FILE"`, `"HAS_FILE"`, `"FILE_IO"`, `"TIMEOUT"`, `"INTERNAL"`, `"DUPLICATE_"`
