# ChatApi behavior

[SDK map](README.md) · [Exact signatures and defaults](signatures.md#api) · [Generated commands](commands.md) · [Responses](messages.md#responses) · [Client](client.md) · [Errors](native.md#errors)

This page follows [api.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/api.py) in declaration order. Each row gives the helper, the local command it builds and what the caller receives. Follow the command link for every input and declared response. An unlisted response normally raises `ChatCommandError`. An error in the outer envelope raises `ChatAPIError` before the helper sees a response. Direct key access can also fail for malformed objects. The wrapper does no general schema validation.

## Controller lifecycle

| Member | Source behavior |
| --- | --- |
| `ChatApi` constructor | Wraps an integer controller. Starts with the started flag false and no receive executor. The constructor itself does not open a database. |
| `init` | Converts the [database options](native.md#opening-a-store), loads the matching native backend off the event loop, awaits migration and wraps the resulting controller. Defaults to upward migrations and the core queue size. |
| `ctrl`, `initialized`, `started` | Reading a cleared controller raises `RuntimeError`. Initialized means a handle is retained. Started reflects successful wrapper calls. Raw commands bypass these flag updates. |
| `start_chat` | [StartChat](commands.md#startchat) with main and file sending enabled, service requests disabled. Accepts `chatStarted` or `chatRunning` and sets started. |
| `stop_chat` | Sends `/_stop` directly. Requires `chatStopped` and clears started. |
| `close` | Always attempts stop first. A failed stop leaves the store open. After stop, waits off-loop for the receive worker to shut down, drops that executor, closes the store and finally clears the controller and started flag. A store-close failure retains the handle. A second successful-close attempt cannot use the cleared controller. |
| `send_chat_cmd` | Sends arbitrary local text to the [core parser](raw.md). Returns the result object without checking membership in the generated response union. |
| `recv_chat_event` | Checks the handle before lazily creating a dedicated single-worker executor. Polls with a default wait of 500,000 microseconds. Empty return means timeout. See [event dispatch](client.md#event-dispatch). |

## Addresses

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_create_user_address` | [APICreateMyAddress](commands.md#apicreatemyaddress) | `userContactLinkCreated.connLinkContact`. Omits the ratchet option. |
| `api_delete_user_address` | [APIDeleteMyAddress](commands.md#apideletemyaddress) | `userContactLinkDeleted` → no value. |
| `api_get_user_address` | [APIShowMyAddress](commands.md#apishowmyaddress) | `userContactLink.contactLink`. Only the store error `userContactLinkNotFound` becomes `None`. |
| `api_set_profile_address` | [APISetProfileAddress](commands.md#apisetprofileaddress) | `userProfileUpdated.updateSummary`. For `userProfileNoChange` synthesizes zero successes, zero failures and an empty changed-contact list. |
| `api_set_address_settings` | [APISetAddressSettings](commands.md#apisetaddresssettings) | `userContactLinkUpdated` → no value. Passes settings without a ratchet override. |

## Messages and files

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_send_messages` | [APISendMessages](commands.md#apisendmessages) | `newChatItems.chatItems`. Accepts a list's first two elements as type and ID, an explicit ref, or convertible chat info. Unconvertible info raises `ValueError`. Forwards live flag, sets signing false, omits TTL. |
| `api_send_text_message` | Via `api_send_messages` | One text item with empty mentions. Adds `quotedItemId` for any non-None reply ID. Returns the item list. |
| `api_send_text_reply` | Via `api_send_text_message` | Uses the supplied item's chat info and `chatItem.meta.itemId` for the quote. Returns the list. |
| `api_update_chat_item` | [APIUpdateChatItem](commands.md#apiupdatechatitem) | `chatItemUpdated` or `chatItemNotChanged` → `chatItem.chatItem`. Supplies empty mentions and optional live mode. Both outcomes look alike to callers. |
| `api_delete_chat_items` | [APIDeleteChatItem](commands.md#apideletechatitem) | `chatItemsDeleted.chatItemDeletions` for the ID list and deletion mode. |
| `api_delete_member_chat_item` | [APIDeleteMemberChatItem](commands.md#apideletememberchatitem) | `chatItemsDeleted.chatItemDeletions` for group moderation. Takes multiple item IDs despite the singular name. |
| `api_chat_item_reaction` | [APIChatItemReaction](commands.md#apichatitemreaction) | `chatItemReaction.reaction` on add or remove. |
| `api_receive_file` | [ReceiveFile](commands.md#receivefile) | Sets `userApprovedRelays` true. No encryption, inline or path override. `rcvFileAccepted.chatItem` is acceptance only. `rcvFileAcceptedSndCancelled` raises a sender-cancelled `ChatCommandError`. |
| `api_cancel_file` | [CancelFile](commands.md#cancelfile) | `sndFileCancelled` or `rcvFileCancelled` → no value. |

The list shorthand loses support scope. The update, deletion and reaction helpers assemble a fresh ref with only type and ID. Preserve a scoped ref explicitly for any Vena operation and reject a path that cannot represent it. File sends travel with [composed messages](records.md#composedmessage). See [transfer events](events.md#files) for later progress and terminal signals.

## Groups and links

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_add_member` | [APIAddMember](commands.md#apiaddmember) | `sentGroupInvitation.member` from a contact and role. |
| `api_add_member_via_group` | [APIAddMemberViaGroup](commands.md#apiaddmemberviagroup) | `sentGroupInvitationViaGroup.member` using the source group and member ID. |
| `api_join_group` | [APIJoinGroup](commands.md#apijoingroup) | `userAcceptedGroupSent.groupInfo`. |
| `api_accept_member` | [APIAcceptMember](commands.md#apiacceptmember) | `memberAccepted.member` for the requested role. |
| `api_set_members_role` | [APIMembersRole](commands.md#apimembersrole) | `membersRoleUser` → no value. |
| `api_block_members_for_all` | [APIBlockMembersForAll](commands.md#apiblockmembersforall) | `membersBlockedForAllUser` → no value. Boolean controls block or unblock. |
| `api_remove_members` | [APIRemoveMembers](commands.md#apiremovemembers) | `userDeletedMembers.members`. Maps `member_ids` to `groupMemberIds`. Defaults to keeping messages. |
| `api_leave_group` | [APILeaveGroup](commands.md#apileavegroup) | `leftMemberUser.groupInfo`. |
| `api_list_members` | [APIListMembers](commands.md#apilistmembers) | `groupMembers.group.members`. |
| `api_new_group` | [APINewGroup](commands.md#apinewgroup) | `groupCreated.groupInfo`. Forces incognito false. |
| `api_update_group_profile` | [APIUpdateGroupProfile](commands.md#apiupdategroupprofile) | `groupUpdated.toGroup`. |
| `api_create_group_link` | [APICreateGroupLink](commands.md#apicreategrouplink) | `groupLinkCreated.groupLink.connLinkContact` → preferred link string. |
| `api_set_group_link_member_role` | [APIGroupLinkMemberRole](commands.md#apigrouplinkmemberrole) | `groupLink` → no value. |
| `api_delete_group_link` | [APIDeleteGroupLink](commands.md#apideletegrouplink) | `groupLinkDeleted` → no value. |
| `api_get_group_link` | [APIGetGroupLink](commands.md#apigetgrouplink) | `groupLink.groupLink`, the full record. |
| `api_get_group_link_str` | Via `api_get_group_link` | Selects `connLinkContact` then returns the preferred string. |

Preferred link means a nonempty short link, otherwise the full link. A successful invitation, approval or role response alone cannot establish what another member saw. The [source role notes](syntax.md#role-and-scope-limits) identify the declared prerequisites.

## Connections

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_create_link` | [APIAddContact](commands.md#apiaddcontact) | `invitation.connLinkInvitation` → preferred string. Forces incognito false. |
| `api_connect_plan` | [APIConnectPlan](commands.md#apiconnectplan) | `connectionPlan` → pair of `connectionPlan` and `connLink`. Supplies target, resolution mode `unknown` and no owner signature. |
| `api_connect` | [APIConnect](commands.md#apiconnect) | Requires prepared link and explicit incognito flag. Uses the shared result handling below. |
| `api_connect_active_user` | [Connect](commands.md#connect) | Passes false for incognito and provides a target string. Uses the same result handling. |
| `api_accept_contact_request` | [APIAcceptContact](commands.md#apiacceptcontact) | `acceptingContactRequest.contact`. |
| `api_reject_contact_request` | [APIRejectContact](commands.md#apirejectcontact) | `contactRequestRejected` → no value. Provides false for the unused notification field. |

`_handle_connect_result` maps `sentConfirmation` to `invitation` and `sentInvitation` to `contact`. These two strings form `ConnReqType`. `contactAlreadyExists` raises `ContactAlreadyExistsError`. Other results raise `ChatCommandError`, even when [Connect](commands.md#connect) declares them. Neither return value proves connection completion.

## Chats and custom data

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_list_contacts` | [APIListContacts](commands.md#apilistcontacts) | `contactsList.contacts`. Unpaged. |
| `api_list_groups` | [APIListGroups](commands.md#apilistgroups) | `groupsList.groups`. Includes `contactId_` and search independently when supplied. Unpaged. |
| `api_get_chats` | [APIGetChats](commands.md#apigetchats) | `apiChats.chats`. Requires pagination. Absent query becomes filters with favorite and unread false. Pending connections default off. |
| `api_delete_chat` | [APIDeleteChat](commands.md#apideletechat) | Defaults to full deletion with notify true. Only direct plus `contactDeleted` or group plus `groupDeletedUser` returns normally. Local targets and `contactConnectionDeleted` lack a success branch. |
| `api_set_group_custom_data` | [APISetGroupCustomData](commands.md#apisetgroupcustomdata) | `cmdOk` → no value. Omit absent data to clear. Empty object remains explicit. |
| `api_set_contact_custom_data` | [APISetContactCustomData](commands.md#apisetcontactcustomdata) | Same replacement and omission rules. Requires `cmdOk`. |
| `api_merge_contact_custom_data` | Via `api_set_contact_custom_data` | Uses the caller's contact ID and snapshot. Replaces the column after a one-key edit. |
| `api_merge_group_custom_data` | Via `api_set_group_custom_data` | Same using the group ID and snapshot. Neither merge re-reads the row or checks a revision. |
| `api_set_auto_accept_member_contacts` | [APISetUserAutoAcceptMemberContacts](commands.md#apisetuserautoacceptmembercontacts) | `cmdOk` → no value. |
| `api_get_chat` | Hand-built subset of [APIGetChat](commands.md#apigetchat) | `/_get chat {type-prefix}{id} count={count}` → `apiChat.chat` only. Discards user and navigation. No support member, search, content filter or other page modes in this helper. |

## Users and member contacts

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_get_active_user` | [ShowActiveUser](commands.md#showactiveuser) | `activeUser.user`. Only `ChatAPIError.error_type` equal to `noActiveUser` becomes `None`. |
| `api_create_active_user` | [CreateActiveUser](commands.md#createactiveuser) | `activeUser.user`. Sets `pastTimestamp`, `userChatRelay` and `clientService` false. Adds profile only when supplied. |
| `api_list_users` | [ListUsers](commands.md#listusers) | `usersList.users`. |
| `api_set_active_user` | [APISetActiveUser](commands.md#apisetactiveuser) | `activeUser.user`. Omits an absent view password. |
| `api_delete_user` | [APIDeleteUser](commands.md#apideleteuser) | `cmdOk` → no value. Explicit queue deletion flag and optional view password. |
| `api_update_profile` | [APIUpdateProfile](commands.md#apiupdateprofile) | `userProfileUpdated.updateSummary` or `None` on `userProfileNoChange`. Differs from `api_set_profile_address`. |
| `api_set_contact_prefs` | [APISetContactPrefs](commands.md#apisetcontactprefs) | `contactPrefsUpdated` → no value. |
| `api_create_member_contact` | Hand-built [APICreateMemberContact](commands.md#apicreatemembercontact) | `newMemberContact.contact` from group and member IDs. |
| `api_send_member_contact_invitation` | Hand-built [APISendMemberContactInvitation](commands.md#apisendmembercontactinvitation) | `newMemberContactSentInv.contact`. Absent message adds nothing. A string uses `text`, a structured message uses `json`. The generated serializer has only the JSON option. |
| `api_accept_member_contact` | [Raw accept](raw.md#member-contact-acceptance) | `/_accept member contact @{contact_id}` → `memberContactAccepted.contact`. Neither this command nor its result is in the generated lists. |

## Commands without a convenience method

The following 25 commands have no corresponding `api_*` method, counting the three hand-built equivalents above as covered. Start and stop have lifecycle wrappers. The remaining commands use generated inputs plus raw dispatch.

| Area | Commands |
| --- | --- |
| Identity and sharing | `APISetUserDomain`, `APIShareMyAddress`, `APIShareChatMsgContent` |
| Public groups and relays | `APINewPublicGroup`, `APIGetGroupRelays`, `APIAddGroupRelays`, `APIAllowRelayGroup`, `APIVerifyGroupDomain` |
| Preparation and connection | `APIPrepareContact`, `APIPrepareGroup`, `APIConnectPreparedContact`, `APIConnectPreparedGroup`, `APIConnectContactViaAddress` |
| Items, contacts and invitations | `APIChatItemsRead`, `APIContactInfo`, `APIGetChatItemInfo`, `APISetUserAutoAcceptGroupInvitations` |
| Controller and networking | `StartChat`, `APIStopChat`, `APIGetNetworkConfig`, `APISetNetworkConfig`, `APIGetUserServers` |
| Service and remote control | `APISendServiceResponse`, `ConnectRemoteCtrl`, `VerifyRemoteCtrlSession` |
