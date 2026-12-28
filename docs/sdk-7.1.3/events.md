# Event meanings and correlation

[SDK map](README.md) · [Exact payloads](messages.md#events) · [Dispatch order](client.md#event-dispatch) · [Command results](messages.md#responses)

Each link identifies a distinct [declared event](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_events.py#L8-L407). The tables group related signals by workflow. They do not prescribe an arrival sequence. A command response, a callback, an observation by another peer and history after restart require separate evidence. Even a matching tag in two channels need not identify the same occurrence.

## Direct connections and business chats

| Signal | What it distinguishes |
| --- | --- |
| [receivedContactRequest](messages.md#event-receivedcontactrequest) | Request under a user, with an optional chat preview. The request ID and contact ID have different meanings. |
| [acceptingContactRequest](messages.md#event-acceptingcontactrequest) | Acceptance in progress for a contact. There is also a [response](messages.md#response-acceptingcontactrequest) of this name. |
| [contactConnecting](messages.md#event-contactconnecting), [contactConnected](messages.md#event-contactconnected), [contactSndReady](messages.md#event-contactsndready) | Connection progress, connection with an optional custom profile, and send readiness. Only the middle tag resolves the client's connect queue. |
| [contactUpdated](messages.md#event-contactupdated), [contactDeletedByContact](messages.md#event-contactdeletedbycontact) | Previous and replacement contact versus a connection removed by the peer. |
| [newMemberContactReceivedInv](messages.md#event-newmembercontactreceivedinv) | Direct invitation with group, member and contact. Follow the [raw acceptance path](raw.md#member-contact-acceptance). |
| [acceptingBusinessRequest](messages.md#event-acceptingbusinessrequest), [businessLinkConnecting](messages.md#event-businesslinkconnecting) | Business acceptance carries group information. Link progress adds the host member and originating contact. Preserve the group identity. |

## Items

| Signal | What it distinguishes |
| --- | --- |
| [newChatItems](messages.md#event-newchatitems) | Ordered list as received. Only incoming message content enters the message callback path. A [send response](messages.md#response-newchatitems) is a separate source of items. |
| [chatItemUpdated](messages.md#event-chatitemupdated), [chatItemsStatusesUpdated](messages.md#event-chatitemsstatusesupdated) | One updated item versus a batch of item statuses. Inspect nested metadata before treating an item as delivered or read. |
| [chatItemReaction](messages.md#event-chatitemreaction) | Added flag plus reaction with chat context. |
| [chatItemsDeleted](messages.md#event-chatitemsdeleted), [groupChatItemsDeleted](messages.md#event-groupchatitemsdeleted) | General deletions include user and timer flags. Group deletion supplies item IDs, attribution flag and optional member. Preserve exact ID casing. |

## Membership, roles and relays

| Signal | What it distinguishes |
| --- | --- |
| [receivedGroupInvitation](messages.md#event-receivedgroupinvitation), [receivedGroupInvitationViaGroup](messages.md#event-receivedgroupinvitationviagroup) | Contact invitation versus source group and source member. Both carry inviting and proposed roles. |
| [groupLinkConnecting](messages.md#event-grouplinkconnecting), [joinedGroupMemberConnecting](messages.md#event-joinedgroupmemberconnecting) | The host member and target group, with an additional joining member in the latter. |
| [userJoinedGroup](messages.md#event-userjoinedgroup), [joinedGroupMember](messages.md#event-joinedgroupmember), [connectedToGroupMember](messages.md#event-connectedtogroupmember) | Local user joined, another member joined, or an individual member connection with optional contact. |
| [memberAcceptedByOther](messages.md#event-memberacceptedbyother) | Identifies both the approving and approved member. |
| [groupUpdated](messages.md#event-groupupdated), [groupMemberUpdated](messages.md#event-groupmemberupdated) | Before and after group or member records. Do not replace group state with a member snapshot. |
| [memberRole](messages.md#event-memberrole), [memberBlockedForAll](messages.md#event-memberblockedforall) | Actor, subject and role change or block flag. A block can also be reversed. |
| [deletedMember](messages.md#event-deletedmember), [deletedMemberUser](messages.md#event-deletedmemberuser) | Distinguish a removed member from removal of the local user. Preserve the with-messages flag. |
| [leftMember](messages.md#event-leftmember), [groupDeleted](messages.md#event-groupdeleted) | A member leaving and deletion of the group have different scopes. |
| [groupLinkDataUpdated](messages.md#event-grouplinkdataupdated), [groupRelayUpdated](messages.md#event-grouprelayupdated) | Link data includes a relay list and change flag. A relay update identifies a member and an individual relay. |

Some group events carry optional [message signature status](variants.md#msgsigstatus). Absence alone cannot establish verification. Roles and membership in a snapshot do not authorize subsequent writes.

## Files

| Signal | What it distinguishes |
| --- | --- |
| [rcvFileDescrReady](messages.md#event-rcvfiledescrready) | File description and receive transfer state are available. |
| [rcvFileAccepted](messages.md#event-rcvfileaccepted), [rcvFileStart](messages.md#event-rcvfilestart), [rcvFileComplete](messages.md#event-rcvfilecomplete) | Acceptance, start and completion are separate signals. Match the item and file in the owning profile. |
| [rcvFileSndCancelled](messages.md#event-rcvfilesndcancelled) | Sender cancellation during a receive. The [acceptance response](messages.md#response-rcvfileacceptedsndcancelled) can also report cancellation. |
| [sndFileCompleteXFTP](messages.md#event-sndfilecompletexftp) | Sender-side XFTP completion with transfer metadata. Verify receiver bytes independently. |
| [rcvFileWarning](messages.md#event-rcvfilewarning), [rcvFileError](messages.md#event-rcvfileerror) | Agent error and receive transfer record. The chat item can be absent. |
| [sndFileWarning](messages.md#event-sndfilewarning), [sndFileError](messages.md#event-sndfileerror) | Transfer metadata and error text. The chat item can be absent. Do not assume warnings imply a terminal failure. |

## Transport, services, remote control and errors

| Signal | What it distinguishes |
| --- | --- |
| [hostConnected](messages.md#event-hostconnected), [hostDisconnected](messages.md#event-hostdisconnected) | Protocol and transport host only. Neither proves an individual contact's status. |
| [subscriptionStatus](messages.md#event-subscriptionstatus) | Server, subscription state and a list of connection identifiers. |
| [serviceRequest](messages.md#event-servicerequest) | User and request ID, data and optional signer key. [APISendServiceResponse](commands.md#apisendserviceresponse) uses the request ID. The default ChatApi start disables service requests. |
| [serviceReplySent](messages.md#event-servicereplysent) | Match the connection ID returned by [serviceReplyAccepted](messages.md#response-servicereplyaccepted), distinct from the incoming request ID. Confirm receipt separately. |
| [remoteCtrlSessionCode](messages.md#event-remotectrlsessioncode), [remoteCtrlStopped](messages.md#event-remotectrlstopped) | A sensitive code with optional controller info versus session state and stop reason. The [verification command](commands.md#verifyremotectrlsession) has a separate response. |
| [messageError](messages.md#event-messageerror) | User, severity and diagnostic text. |
| [chatError](messages.md#event-chaterror), [chatErrors](messages.md#event-chaterrors) | One structured error versus a list. See [exception and payload distinctions](native.md#errors). |

Eight tags have no required top-level `user` field. They are the three transport signals, `serviceReplySent`, the two remote control signals and the two structured error signals. Bind them to the originating session and, where applicable, a previously correlated operation. Never silently assign them to whichever user or conversation is active when a subscriber wakes.
