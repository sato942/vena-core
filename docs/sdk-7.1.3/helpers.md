# Python ChatApi helpers and local equivalents

[SDK map](README.md) · [Exact signatures and defaults](signatures.md#api) · [Generated commands](commands.md) · [Responses](messages.md#responses) · [Client](client.md) · [Errors](native.md#errors)

This page follows [api.py](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/api.py) in declaration order. Each row gives the helper, the local command it builds and what the caller receives. Follow the command link for every input and declared response. An unlisted response normally raises `ChatCommandError`. An error in the outer envelope raises `ChatAPIError` before the helper sees a response. Direct key access can also fail for malformed objects. The wrapper does no general schema validation.

## Compare helper results

The Python methods below include 56 asynchronous `api_*` helpers. Vena implements selected parts through separate Blood types. Use the [command map](../compatibility.md#capability-map) to check the distinction between creating text, interpreting supplied results and changing state.

| Python behavior | Closest working Blood path |
| --- | --- |
| The [user helpers](#users-and-member-contacts) return users, a list, absence or acknowledgment. | [User reads](../../src/users/user_reads.blood) check optional fields before returning the selected details. [Profile display](../independent.md#profile-and-image-reads) is a native command path. [Creation and selection](../independent.md#create-or-select-a-profile) return a new session. [Removal](../../src/users/user_removal.blood) also requires the follow-up list. |
| [Address helpers](#addresses) and [profile updates](#users-and-member-contacts) return links, settings or summaries. | [Profile results](../../src/profiles/profile_results.blood) retain the local change despite partial contact failures. [Bot menu shortcuts](../independent.md#bot-command-shortcuts) and [user feature shortcuts](../independent.md#user-feature-shortcuts) use the profile update result. An unchanged update omits the summary. An unchanged address toggle supplies a zero summary. |
| [Group and contact helpers](#chats-and-custom-data) can return a list or a generic success. | [Metadata reads](../../src/chats/metadata_reads.blood) keep registration separate from group listing. [Custom data changes](../../src/chats/metadata_changes.blood) require a second read. [Auto-accept changes](../../src/profiles/profile_accept.blood) require a fresh user list. |
| `api_get_chat` returns the nested chat. | [`HistoryRequest.decode`](../../src/engine/history.blood) also retains the supplied user, target, statistics and navigation. [`LocalEngine.history`](../../src/engine/local_history.blood) queries Vena rows and can correct member attention. |
| `api_get_chats` returns the available list. | [Chat list reads](../independent.md#chat-lists-and-shortcuts) separate registered local previews from supplied records and explicitly paired store errors. Both filter flags and name search are supported. |
| `api_send_messages` submits through the core and returns items. | [`prepare_text` and `prepare_composed_text`](../../src/messages/direct/text_batch.blood) prepare direct batches. [`prepare_group_text`](../independent.md#ordinary-group-sends) checks the current ordinary group and member role. [`prepare_composed_group_text`](../independent.md#composing-group-mentions) also accepts explicit group member IDs. [Public sends](../independent.md#posting-to-public-groups-and-channels) require an explicit sender and the current roster. `apply_text` returns ordered IDs for a complete local commit. [`decode_send`](../../src/client/client_events.blood) preserves [supplied order](../independent.md#supplied-envelopes), including an empty result, without changing history. [Attachment batches](../../src/files/outgoing_file.blood) return item and file ID pairs. [Mixed batches](../independent.md#mixed-message-batches) return ordered item IDs and the file subset. [Direct](../independent.md#outgoing-direct-links) and [ordinary group links](../independent.md#outgoing-group-link-previews) use supplied previews and create no file IDs. The caller supplies the response. No command is submitted. [Note creation](../independent.md#local-notes) uses a separate native command outside this helper. |
| `api_send_text_message` and `api_send_text_reply` can refer to a source item. | [`prepare_reply`](../../src/messages/direct/text_quote.blood) resolves the source in the exact direct chat and retains a snapshot after a matching supplied response. A [quoted link](../independent.md#quoted-direct-links) keeps its preview in a text reply. |
| `api_update_chat_item` returns the nested item for either success tag. | [`apply_edit`](../../src/messages/edits/text_edit.blood) returns a local row and distinguishes changed, unchanged and replayed outcomes. A [direct link](../independent.md#direct-link-edits) or [sent ordinary group link](../independent.md#sent-group-link-edits) can change with the same text. A group mention map change alone leaves the item unchanged. [Notes](../independent.md#note-edits-and-versions) support text and caption edits. |
| `api_delete_chat_items` returns a list of deletions. | [`apply_delete`](../../src/messages/direct/direct_delete.blood) returns direct removal or marking effects and missing IDs for text, [links](../independent.md#deleting-direct-links) and attachments. [Local notes](../independent.md#note-removal) always yield removal effects. |
| `api_chat_item_reaction` returns the reaction wrapper. | [`apply_reaction`](../../src/messages/direct/direct_reaction.blood) returns the direct row with updated counts and the reaction time. A [direct link](../independent.md#direct-reactions) keeps its saved preview. |
| `api_receive_file` requests relay approval. | [Transient commands](../../src/files/incoming_file.blood) and [journaled receipt](../../src/files/file_actions.blood) require explicit consent. The journal checks a caller-selected destination. |
| `api_cancel_file` accepts either cancellation response. | [`cancel_file`](../../src/files/file_actions.blood) records intent. [`observe_file`](../../src/files/file_events.blood) checks the matching direction, receiver and effect. |
| `api_create_member_contact` and `api_send_member_contact_invitation` return a contact. | [Member chat results](../../src/groups/member_contacts/member_chat_commit.blood) expose the private contact record, projection, registration status and required refresh. Only a [named creation](../independent.md#member-contact-shortcuts) also returns an in-memory invitation for the approved text. [Message options](../../src/groups/member_contacts/member_message.blood) cover the helper's plain string and JSON forms. |
| `api_accept_member_contact` uses raw text and returns a contact. | [Durable acceptance](../../src/groups/member_contacts/member_acceptance.blood) requires a live dispatcher and a matched invitation, either prepared or [without a connection](../independent.md#older-member-invitations). [Named acceptance](../../src/commands/raw_member_chat.blood) verifies the local contact name. [Lease-only tracking](../../src/groups/member_contacts/member_contact.blood) remains available for a separately trusted mapping. |
| Group link helpers return a preferred string, a full record or no value. | [GroupLink.preferred](../../src/groups/links/group_links.blood) uses the short string when nonempty. [Typed results](../../src/groups/links/group_link_results.blood) expose the observed record and local change, a conflict or a pending deletion. Inspect again to confirm absence. |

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

The Python list shorthand loses support scope. Update, deletion and reaction helpers also construct a fresh reference from type and ID alone. Vena keeps the complete target in [`LocalChat`](../../src/engine/local_engine.blood). Use [reviewed support text](../independent.md#private-support) for a private thread. Its local row deletion has no peer effect. Upstream file sends travel with [composed messages](records.md#composedmessage) and generate later [transfer events](events.md#files).

## Groups and links

The table describes the Python return values. Vena exposes [reviewed members](../independent.md#reviewed-group-members) and a [change report](../../src/groups/member_results.blood) even where a helper returns no value. The [core approval branch](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L2940-L2969) can move an invitee to pending review without granting the requested role.

Vena checks both [invitation results](../../src/groups/invitations/invitation_results.blood) against the approved source and returns a member report. For [joining and leaving](../../src/groups/invitations/group_transition.blood) it returns the local metadata outcome. Acceptance still requires an independent member list before acting. The numeric join command cannot select a mute mode. Vena exposes [named joins](../independent.md#joining-by-local-name) separately from this helper.

For [ordinary group creation and updates](../independent.md#group-creation-and-profile-updates), Vena returns `GroupWriteReport` with the scoped chat, recorded metadata, publication outcome and optional reported signature flag. The Python helper fixes incognito to false. The typed creation request also supports true, as in the generated serializer. [Public replacements](../independent.md#channel-profile-updates) use the same report. The helper returns the updated group only. The access-only command has no generated Python helper.

[Public creation](../independent.md#public-group-creation) and [relay management](../independent.md#channel-relay-management) have separate typed Vena operations. The pinned Python package exposes those commands without dedicated convenience methods.

| Helper | Command | Accepted result and transformation |
| --- | --- | --- |
| `api_add_member` | [APIAddMember](commands.md#apiaddmember) | `sentGroupInvitation.member` from a contact and role. |
| `api_add_member_via_group` | [APIAddMemberViaGroup](commands.md#apiaddmemberviagroup) | `sentGroupInvitationViaGroup.member` using the source group and member ID. |
| `api_join_group` | [APIJoinGroup](commands.md#apijoingroup) | `userAcceptedGroupSent.groupInfo`. |
| `api_accept_member` | [APIAcceptMember](commands.md#apiacceptmember) | `memberAccepted.member` which can still be pending review. |
| `api_set_members_role` | [APIMembersRole](commands.md#apimembersrole) | `membersRoleUser` → no value. |
| `api_block_members_for_all` | [APIBlockMembersForAll](commands.md#apiblockmembersforall) | `membersBlockedForAllUser` → no value. Boolean controls block or unblock. |
| `api_remove_members` | [APIRemoveMembers](commands.md#apiremovemembers) | `userDeletedMembers.members`. Maps `member_ids` to `groupMemberIds`. Defaults to keeping messages. |
| `api_leave_group` | [APILeaveGroup](commands.md#apileavegroup) | `leftMemberUser.groupInfo`. |
| `api_list_members` | [APIListMembers](commands.md#apilistmembers) | `groupMembers.group.members`. Vena verifies the full response, including the separate membership, for [personal member settings](../independent.md#personal-member-settings). |
| `api_new_group` | [APINewGroup](commands.md#apinewgroup) | `groupCreated.groupInfo`. Forces incognito false. |
| `api_update_group_profile` | [APIUpdateGroupProfile](commands.md#apiupdategroupprofile) | `groupUpdated.toGroup`. Vena checks both group records for [named settings](../independent.md#group-feature-shortcuts). |
| `api_create_group_link` | [APICreateGroupLink](commands.md#apicreategrouplink) | `groupLinkCreated.groupLink.connLinkContact` → preferred link string. |
| `api_set_group_link_member_role` | [APIGroupLinkMemberRole](commands.md#apigrouplinkmemberrole) | `groupLink` → no value. |
| `api_delete_group_link` | [APIDeleteGroupLink](commands.md#apideletegrouplink) | `groupLinkDeleted` → no value. |
| `api_get_group_link` | [APIGetGroupLink](commands.md#apigetgrouplink) | `groupLink.groupLink`, the full record. |
| `api_get_group_link_str` | Via `api_get_group_link` | Selects `connLinkContact` then returns the preferred string. |

Preferred link means a nonempty short link, otherwise the full link. A successful invitation, approval or role response alone cannot establish what another member saw. The [source role notes](syntax.md#role-and-scope-limits) identify the declared prerequisites.

## Connections

Vena implements [preferred link and connection results](../../src/connections/connection_results.blood), [literal link planning](../../src/connections/connection_plan.blood) and [contact decisions](../../src/contacts/contact_requests.blood) for supplied inputs. The [raw contact review](../independent.md#contact-requests-by-name) resolves a local request name to the same numeric command. A pending invitation or acceptance alone never enables a chat. Use `decode_complete_connection` to require all mandatory fields on the [supported replies](../independent.md#prepared-connections).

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
| `api_get_chats` | [APIGetChats](commands.md#apigetchats) | `apiChats.chats`. Requires pagination. Absent query becomes filters with favorite and unread false. Pending connections default off. In Vena a [saved favorite](../independent.md#chat-notification-settings) overrides the per-read flag on a local page. See [Vena's last-page review](../independent.md#chat-lists-and-shortcuts). |
| `api_delete_chat` | [APIDeleteChat](commands.md#apideletechat) | Defaults to full deletion with notify true. Only direct plus `contactDeleted` or group plus `groupDeletedUser` returns normally. Local targets and `contactConnectionDeleted` lack a success branch. [Vena’s deletion review](../independent.md#chat-deletion-modes) checks the supplied target and the effective scope. The separate native [clear command](../independent.md#clearing-chat-history) returns `chatCleared`. |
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
| `api_list_users` | [ListUsers](commands.md#listusers) | `usersList.users`. The [receipt](../independent.md#receipt-defaults) and [account notification](../independent.md#user-notification-settings) reviews use this list to verify the affected accounts. There is no generated setter helper. |
| `api_set_active_user` | [APISetActiveUser](commands.md#apisetactiveuser) | `activeUser.user`. Omits an absent view password. |
| `api_delete_user` | [APIDeleteUser](commands.md#apideleteuser) | `cmdOk` → no value. Explicit queue deletion flag and optional view password. |
| `api_update_profile` | [APIUpdateProfile](commands.md#apiupdateprofile) | `userProfileUpdated.updateSummary` or `None` on `userProfileNoChange`. Differs from `api_set_profile_address`. |
| `api_set_contact_prefs` | [APISetContactPrefs](commands.md#apisetcontactprefs) | `contactPrefsUpdated` → no value. Vena checks the paired contacts for [numeric and named changes](../independent.md#contact-feature-shortcuts). |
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
