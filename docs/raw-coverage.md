# Raw command coverage

[Native index](sdk-7.1.3/core-index.md#commands) · [Argument grammar](sdk-7.1.3/raw.md#shared-grammar) · [SDK behavior](independent.md#local-raw-operations)

The numbers below are starting lines in the [pinned command parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L6672-L7096). Follow the native index for each spelling, constructor, argument type and build condition. The table covers the 405 alternatives listed there. Multiple aliases on one line share a row. Branches that consume more than one line count once. `UpdateLiveMessage` has no direct parser entry.

**Local** means the [executor](../src/commands/raw_commands.blood) can run a scoped command against local state. **Review** means a specific API accepts exact command text with independently supplied choices. Some reviews reserve work. None forwards text to a native controller. **Typed** means there is related SDK behavior, with no general parser for that spelling. **Gap** marks unsupported forms. **Outside** covers host, process and database administration, client presentation and extensions. **Held** requires an external provider or peer. Each row describes only the stated subset, including its limitations.

For [numeric chat targets](../src/commands/raw_commands.blood), supply canonical decimal IDs. The byte parser accepts more spellings than the SDK. Vena requires the value to fit a nonnegative signed 64-bit integer and round-trip to the same text, so `@01` and `@+1` fail. The selected operation still checks the target and session.

## Users, storage and messages

| Parser lines | Route | Evidence and limits |
| --- | --- | --- |
| 6675–6678 | Review | [Mute, unmute, mentions and receipts](independent.md#chat-notification-settings) require a unique local `@` or `#` name and a complete saved record. |
| 6679–6680 | Review | [Personal block and unblock](independent.md#personal-member-settings) require both name prefixes, a unique member and an actor below moderator. |
| 6681 | Review | [User creation](../src/commands/raw_users.blood) compares the full helper JSON with the requested profile and defaults. |
| 6682 | Review | [Named creation](independent.md#raw-user-commands) accepts a display name and optional lossless short description with default flags. |
| 6683–6684 | Gap | Interactive relay users and bot syntax. |
| 6685–6687 | Review | [User list and selection](../src/commands/raw_users_tests.blood) use a current read, numeric ID or visible local name and a separately supplied optional JSON credential. [User reads](independent.md#read-users) check optional fields and the exact roster entry shape. |
| 6688–6692 | Review | [Receipt defaults](independent.md#receipt-defaults) compare all five forms with an independent scope and choice. [Clearing a table](../src/chats/receipt_overrides_tests.blood) requires one registered profile and complete list evidence. |
| 6693–6696 | Review | [Explicit](../src/commands/raw_profile_tests.blood) and [implicit acceptance](independent.md#implicit-profile-commands) require the selected setting and a confirmation read. |
| 6697–6698 | Gap | Numeric hide and unhide. |
| 6699–6700 | Review | [Numeric mute and unmute](independent.md#user-notification-settings) require an independently selected visible account. Check the actor and the changed account in `userPrivacy`. |
| 6701–6702 | Gap | Current-user hide and unhide. |
| 6703–6704 | Review | [Active-user mute and unmute](../src/commands/raw_user_notifications.blood) produce the corresponding numeric command. [Tests](../src/users/user_notifications_tests.blood) reject another target and stale receipts. |
| 6705 | Gap | Changing the client service. |
| 6706–6708 | Review | [Removal and active user](independent.md#raw-user-commands) check explicit consent, the SMP flag and survivor identities. `/user` and `/u` decode active-user results. |
| 6709–6716 | Typed | [Local lifecycle](../src/engine/local_engine.blood) only. The two native starts use different defaults. There is no raw controller start or stop. |
| 6717–6721 | Held | App activation, suspension, connection changes and resubscription. |
| 6723–6729 | Outside | Host folders, file paths and default file encryption settings. |
| 6730 | Gap | Contact merging. |
| 6732–6746 | Outside | Database operations, app settings and SQL. The [store](local-engine.md) is private to Vena. |
| 6747 | Local | [Saved tags](../src/commands/raw_commands_tests.blood) for the receiver's user. |
| 6748 | Review | [Last-page list](../src/commands/raw_chat_list.blood) with explicit user, count, pending option, favorite and unread filters or name search. An implicit limit needs the controller maximum. [Supplied responses](../src/engine/chat_list_tests.blood) can include requests and pending connections. Native before and after pagination remains open. |
| 6755 | Local | [History](../src/commands/raw_commands_tests.blood) round-trips the scoped canonical command. [Named shortcuts](independent.md#scoped-history-shortcuts) also use this numeric request. [Supplied pages](../src/engine/history_tests.blood) are decoded separately. |
| 6756 | Review | [Chat content types](independent.md#chat-content-types) bind one selected chat and receiver. [Tests](../src/commands/raw_content_types_tests.blood) compare the unscoped reply with distinct local tags, including both private scopes. |
| 6757 | Review | [Cross-chat history](independent.md#cross-chat-history) checks all five page modes and requires an explicit approved set for the current user. [Supplied pages](../src/engine/cross_history_reply_tests.blood) cannot change local access. Note anchors are unsupported. |
| 6758 | Local and review | [Stored item lookup](../src/commands/raw_commands_tests.blood) and [item detail requests](../src/commands/raw_item_info_tests.blood) have different results. [Named requests](independent.md#item-details-by-message-prefix) format the same numeric read. |
| 6759 | Review | [JSON batches](../src/commands/raw_messages.blood), [support](../src/groups/support/support_store_tests.blood) and [ordinary groups](../src/messages/groups/group_send_tests.blood) need independent target and input checks. [Quoted group text](independent.md#quoted-text-in-ordinary-groups) also requires the selected source observation. No free-form text fallback. |
| 6760–6764 | Gap | Tag creation, assignment, deletion, changes and ordering. |
| 6765 | Review | [Notes](../src/messages/notes/local_notes.blood) use the chosen local folder. [Attachment inputs](../src/messages/notes/note_media_tests.blood) require separate review. |
| 6766–6767 | Gap | Numeric and named reports. |
| 6768–6770 | Review | [Edits](../src/commands/raw_edit_tests.blood), [direct deletion](../src/commands/raw_direct_tests.blood), [sent group text deletion](../src/messages/groups/group_delete_tests.blood) and [member item moderation](../src/commands/raw_groups_tests.blood) have separate authority checks. |
| 6771–6772 | Gap | Archive and delete reports. |
| 6773 | Review | [Direct reactions](../src/commands/raw_direct_tests.blood), [ordinary group text](../src/messages/groups/group_reaction_tests.blood), [group web links](../src/messages/links/group_link_reaction_tests.blood) and [group attachments](../src/messages/groups/group_attachment_reaction_tests.blood) require a supported original and current permission. |
| 6774 | Review | [Reaction member lists](independent.md#group-reaction-member-lists) require the independently selected account, ordinary group, item (text, [web link](independent.md#reactions-to-ordinary-group-web-links) or [attachment](independent.md#reactions-to-ordinary-group-attachments)) and emoji. The response lacks the item ID and emoji. |
| 6775–6778 | Review | [Forward plans and copies](../src/commands/raw_forward.blood), [group sources](../src/messages/forwarding/group_forward_tests.blood) and [sharing](../src/messages/links/chat_share.blood) require reviewed scopes. |
| 6779–6780 | Local | [Account read](independent.md#account-and-chat-read-state) checks the active user and all registered scopes. No new deadline or support counter reset. |
| 6781 | Local | [Whole-chat reads](independent.md#account-and-chat-read-state) cover contacts, groups and notes. [Private support](../src/groups/support/support_receiver_tests.blood) requires a separate review with the member result. |
| 6782 | Local | [Selected items](../src/commands/raw_commands_tests.blood) use scoped local IDs. Timed items require a clock. |
| 6783 | Local | [Manual unread markers](independent.md#account-and-chat-read-state) update the chat flag for contacts, groups and notes separately from individual items. |
| 6784 | Review | [Chat deletion](independent.md#chat-deletion-modes) checks direct modes and group ownership. A pending connection needs an independent ID and a complete chat list. Groups and connections ignore the supplied mode. |
| 6785 | Review | [Clear history](independent.md#clearing-chat-history) by numeric direct, group or note ID. Require independent consent for all registered private threads and a matching result. |
| 6786–6787 | Review | [Numeric acceptance and rejection](../src/commands/raw_contact_decision.blood) check an independently reviewed request and decision. Explicit `incognito=off` and `notify=off` match the SDK defaults. Enabled options are unsupported. |
| 6788–6796 | Gap | Service requests and badge operations. |
| 6797 | Typed | [Service replies](../src/client/client_services.blood) use a saved request and [submission recovery](../src/client/service_recovery.blood). |
| 6798–6806 | Gap | Call signaling and call lists. |
| 6807–6808 | Review | [Profile fields and user domain](../src/commands/raw_profile.blood) require a matching action. [Domain reports](../src/profiles/user_domain_tests.blood) cannot prove verification. |
| 6809–6811 | Gap | Contact, group and connection aliases. |
| 6812 | Review | [Contact preferences](../src/commands/raw_metadata_tests.blood) check the direct target, approved settings and before and after contacts. [Peer choices](../src/commands/raw_contact_feature_tests.blood) must stay fixed. |
| 6813–6814 | Outside | User and chat themes. |
| 6815–6816 | Review | [Group and contact custom data](independent.md#raw-metadata-commands) require a registered chat, exact replacement or merge, acknowledgement and readback. |
| 6817–6823 | Held | Notification tokens and notification connection operations. |

## Groups, service settings and identity

| Parser lines | Route | Evidence and limits |
| --- | --- | --- |
| 6824–6825 | Review | [Group invitations](../src/commands/raw_groups.blood) check the contact or source group separately. [Invitation tests](../src/groups/invitations/group_invitations_tests.blood) cover role and authority. |
| 6826–6827 | Review | [Joining](../src/groups/invitations/group_transition_tests.blood) and [member acceptance](../src/commands/raw_groups_tests.blood) use separate requests. |
| 6828 | Review | [Named member thread deletion](../src/groups/support/support_results_tests.blood) requires a current member and the private scope. |
| 6829–6832 | Review | [Roles, blocks, removals and leaving](../src/commands/raw_groups.blood) require a registered group. [Group action tests](../src/commands/raw_groups_tests.blood) exercise the numeric forms. |
| 6833 | Local | [Members](../src/commands/raw_commands_tests.blood) returns a saved roster. No implicit refresh. |
| 6836–6845 | Held | Server and relay testing or configuration. The SDK never tests an operator's servers via raw text. |
| 6846–6847 | Review | [Relay allowance](../src/channels/relay_allowance_tests.blood) checks the reviewed group by ID or local name. |
| 6848–6852 | Gap | User relay settings and global operator commands. |
| 6853 | Review | [User servers](../src/commands/user_servers_tests.blood) accepts the read form for the current user. |
| 6854–6858 | Gap | Changes, validation and operator conditions. |
| 6859–6865 | Gap | User or chat retention commands. Timers on individual items are separate. |
| 6866 | Outside | Host network information. |
| 6867 | Review | [Network configuration](../src/commands/network_changes_tests.blood) checks JSON and rollback against supplied snapshots. No host effects. |
| 6868 | Gap | Interactive network options. |
| 6869 | Local | [Bare `/network` or `/net`](../src/commands/raw_commands_tests.blood) reads the saved snapshot. |
| 6870–6871 | Held | Reconnect one server or all servers. |
| 6872 | Review | [Chat settings](../src/commands/raw_chat_settings.blood) compare a complete object to the selected contact or group and intended change. [Confirmation](../src/chats/chat_settings_tests.blood) requires `cmdOk.user_` and a fresh `contactInfo` or `groupsList`. |
| 6873 | Review | [Numeric member settings](../src/commands/raw_member_settings.blood) require one boolean and a [verified roster](../src/groups/member_settings_tests.blood). After `cmdOk.user_`, confirm the choice with a fresh `groupMembers` result. |
| 6874 | Review | [Group member details](../src/groups/member_info_tests.blood) require both group and member ID. |
| 6875 | Review | [Single group information](independent.md#group-information-commands) checks `groupInfo` against the registered group. |
| 6876 | Held | Updating group data from a link requires an independent remote lookup. |
| 6877 | Review | [Preference refresh](../src/chats/preference_refresh_tests.blood) or [member contact inspection](../src/commands/raw_member_chat_tests.blood) with a matching direct target. [Direct info](independent.md#raw-metadata-commands) checks a supplied observation without saving it. |
| 6878–6879 | Review | [Named information tests](../src/commands/raw_group_info_tests.blood) check `/info` and `/i`, local group names and an optional member with or without `@`. |
| 6880 | Review | [Contact details](independent.md#raw-metadata-commands) by local name with `/info` or `/i` and optional `@`. |
| 6881–6908 | Held | Queue details, switching, synchronization, security codes and connection enablement. |
| 6909–6918 | Outside | Interactive help topics and shortcuts. |
| 6919 | Review | [Ordinary creation](independent.md#named-group-profile-commands) checks `/group` and `/g`, incognito and explicit defaults. |
| 6920 | Review | [Group creation](../src/commands/raw_group_profiles_tests.blood) uses an explicit user and JSON profile. |
| 6921 | Review | [Public creation](../src/commands/raw_named_profiles_tests.blood) requires channel defaults and the same ordered relay IDs. |
| 6922–6924 | Review | [Public creation](../src/channels/public_group_creation_tests.blood), [relay list](../src/channels/channel_queries_tests.blood) and [addition](../src/channels/relay_addition_tests.blood) require independent choices. |
| 6925 | Review | [Named invitations](independent.md#named-group-invitations) accept `/add` and `/a` for an independently selected contact. Both prefixes are optional. Numeric staging preserves the reviewed role. |
| 6926 | Review | [Named join](independent.md#joining-by-local-name) accepts `/join` and `/j`, including mute, with independent registration. |
| 6927–6931 | Review | [Named member actions](independent.md#named-member-actions) compare approval, role, blocking and ordered removals with numeric requests at 6827 and 6829–6831. | [Prefix rules](independent.md#group-and-member-name-prefixes) allow mixed member lists. Blocking still requires `#`.
| 6932 | Review | [Leaving by name](independent.md#named-rosters-and-leaving) accepts `/leave` and `/l` after checking the group and pending work. |
| 6933–6934 | Review | [Named deletion](../src/commands/raw_chat_delete.blood) compares `/delete` and `/d` with the selected contact or group. Only contacts take a mode by name. |
| 6935–6937 | Review | [Clear by name](../src/commands/raw_chat_clear.blood) with an independently selected group, contact or sole note folder. Recheck lookup before applying the numeric result. |
| 6938 | Review | [Named roster](../src/commands/raw_named_groups_tests.blood) accepts `/members` and `/ms` for a separately selected group. Returns visible saved rows only. |
| 6939 | Review | [Private thread list](../src/groups/support/support_receiver_tests.blood) checks the group name, original receiver and member scope. |
| 6940 | Review | [Numeric group list](independent.md#raw-contact-and-group-lists) checks the user, optional contact and search. The pinned store ignores the contact ID. |
| 6941 | Review | [Named group lists](../src/commands/raw_lists_tests.blood) check `/groups` or `/gs` and an optional contact by local name. |
| 6942 | Review | [Numeric group profile](../src/commands/raw_group_profiles_tests.blood) matches the registered group. |
| 6943 | Review | [Named renames](independent.md#named-group-profile-commands) check `/group_profile` and `/gp` against the full profile. |
| 6944 | Review | [Group profile display](independent.md#group-information-commands) requires a `groupProfile` reply. |
| 6945 | Review | [Named public access](../src/commands/raw_group_profiles.blood) accepts an optional `#` and rechecks a unique local group. |
| 6946–6948 | Review | [Welcome changes](../src/commands/raw_named_profiles.blood) distinguish absent, empty, plain and JSON string descriptions. |
| 6949 | Review | [Welcome display](independent.md#group-information-commands) requires a `groupDescription` reply. |
| 6950 | Review | [Numeric public access](../src/commands/raw_group_profiles_tests.blood) checks a separate group selection. |
| 6951–6959 | Review | [Group link commands](../src/commands/raw_group_links_tests.blood) support create, role, delete and inspect by ID or name. Short links require the numeric form. | [Named links](../src/commands/raw_group_prefix_tests.blood) require `#` and reject later ambiguity.
| 6960–6962 | Review | [Member contacts](../src/commands/raw_member_chat_tests.blood) reserve creation and invitation. [Acceptance](../src/commands/raw_member_acceptance_tests.blood) requires an inspected invitation and the original dispatcher. |
| 6963–6964 | Review | [Ordinary group replies](../src/commands/raw_named_group_reply_tests.blood) accept `>#Room` or `> #Room`, an optional author with or without `@`, a literal prefix and an approved body. Supply the selected ID, source and any required roster. |
| 6965 | Review | [Contact list](../src/commands/raw_lists.blood) checks the numeric user. |
| 6966 | Review | [Bare `/contacts`](independent.md#raw-contact-and-group-lists) supports both reduced and complete observations. |
| 6967–6969 | Review | [Link and name plans and preparation](independent.md#raw-connection-commands) compare the exact typed command, including any signature and message. |
| 6970–6971 | Gap | Changing the user on a prepared contact or group. |
| 6972–6973 | Review | [Prepared connections](../src/connections/connection_message_tests.blood) compare destination, options and optional content with the reviewed request. |
| 6974–6975 | Review | [Numeric connection review](../src/commands/raw_connections.blood) requires a separate choice of invitation or full link and the approved incognito mode. |
| 6976–6977 | Gap | Changing incognito or user on a pending connection. |
| 6978–6979 | Review | [Invitation and target aliases](../src/commands/raw_connections_tests.blood) compare `/connect` and `/c`. Only an invitation accepts `i` or `incognito` here. |
| 6980 | Held | Independent contact domain verification. |
| 6981 | Review | [Group domain reports](../src/channels/channel_queries_tests.blood) validate supplied data. No domain lookup occurs. |

## Interactive messages, files and remote operations

| Parser lines | Route | Evidence and limits |
| --- | --- | --- |
| 6982–6985 | Review | [Named forwards](../src/commands/raw_named_forward_tests.blood) check one independently selected item from a contact, group or notes. An explicit group author requires the matching member ID and roster. File approval remains separate. |
| 6986–6987 | Review | [Named shares](../src/commands/raw_named_share.blood) check an address or public group against the selected destination. Only the content request is prepared. Sending a group card remains open. |
| 6988 | Review | [Named text](../src/commands/raw_named_text_tests.blood) for a known direct contact, group, private support thread or unique note folder. No fallback to member contact creation. |
| 6989–6990 | Review | [Member messages](independent.md#member-contact-shortcuts) compare the selected group, member and body. Create and inspect before inviting, or send to the approved existing direct chat. [Named acceptance](../src/commands/raw_member_message_tests.blood) uses the invited contact’s local name. |
| 6991 | Review | [Live text](independent.md#named-text-sends) starts with nonempty direct or group text. Empty drafts and live support sends are unsupported. |
| 6992–6993 | Review | [Received and sent replies](../src/commands/raw_named_reply_tests.blood) require an exact direction, independent source ID, literal prefix and approved body. |
| 6994 | Review | [Direct](../src/commands/raw_named_changes_tests.blood) and [ordinary group](independent.md#deleting-sent-group-text) broadcasts require one independently selected sent item. A group prefix cannot search private support history. Notes and moderation have separate operations. |
| 6995 | Review | [Moderation](../src/commands/raw_named_group_items_tests.blood) checks a selected ordinary group author with an explicit `@` and a current roster. |
| 6996 | Review | [Text edits](../src/commands/raw_named_changes.blood) cover sent direct, group and note text with an explicit source prefix. No implicit last item. Group mentions require reviewed names. |
| 6997 | Review | [Direct reactions](independent.md#message-shortcuts) and [ordinary group reactions](independent.md#reactions-to-ordinary-group-text) accept the seven one-byte aliases with an independently chosen reaction, permission and add or remove decision. On a [group web link](independent.md#reactions-to-ordinary-group-web-links), the prefix selects visible message text. For [attachments](independent.md#reactions-to-ordinary-group-attachments) it selects the displayed caption or voice label. |
| 6998 | Review | [Feed broadcasts](independent.md#feed-broadcasts) compare plain or JSON text and every approved contact with a complete list. [Tests](../src/commands/raw_feed_tests.blood) cover changes before formatting, partial failures and replay. Results identify no individual recipient. |
| 6999 | Review | [Chat list shortcuts](independent.md#chat-lists-and-shortcuts) compare `/chats` and `/cs` against an approved last page. [Tests](../src/commands/raw_chat_list_tests.blood) cover default 20, explicit counts, a known maximum, ties, private threads and partial failures. |
| 7000–7001 | Review | [Named tail and search](independent.md#scoped-history-shortcuts) select one registered chat. [Unnamed forms](independent.md#cross-chat-history) require the full approved set. Both alias pairs use the requested last page and default to ten. |
| 7002 | Review | [Named](../src/commands/raw_named_history.blood) and [cross-chat](../src/commands/raw_cross_history.blood) last-ID reads take the first item on the selected last page. [Global comparisons](../src/commands/raw_cross_history_tests.blood) also cover the positional reply. |
| 7003 | Outside | Bare `/show`, `/show on` and `/show off` change the [client display setting](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3549-L3550). |
| 7004 | Review | [Item lookup by ID](independent.md#item-lookup-by-id) accepts a single known direct or ordinary group item. [Tests](../src/commands/raw_show_item_tests.blood) cover collisions, private scopes, author changes and stale approvals after restart. |
| 7005 | Review | [Item details by prefix](independent.md#item-details-by-message-prefix) require a unique literal match in one chosen chat. [Tests](../src/commands/raw_named_item_info_tests.blood) cover both directions, received group authors, private history, forwards and reopen. |
| 7006–7007 | Review | [File and image shortcuts](independent.md#file-and-image-shortcuts) compare `/file`, `/f`, `/image` and `/img` for one plain file or image in a direct chat or ordinary group. [Tests](../src/commands/raw_named_attachment_tests.blood) check name lookup, the supplied path, size, preview, permissions and restart. Note targets and encryption options stay open. |
| 7008–7009 | Review | [Forwarding by file ID](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L4349-L4356) starts a [new attachment](independent.md#forwarding-by-file-id). [Both alias pairs](../src/messages/forwarding/file_resend_tests.blood) require one approved source and an independently selected destination. Local notes, private support, public posts and encrypted sources stay outside this review. |
| 7010 | Gap | The [pinned handler](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L3567-L3567) returns a command error for file descriptions. |
| 7011 | Review | [Receipt](../src/commands/raw_files_tests.blood) accepts `/freceive` and `/fr` with explicit approval, an independent destination and matching inline choice. Encryption overrides and omitted paths are unsupported. |
| 7012 | Review | [Deferred file receipt](independent.md#deferred-file-receipt) checks the selected offer and both options, then saves local intent. The reply cannot confirm a write or start a download. |
| 7013–7014 | Review | [Cancellation](../src/commands/raw_files.blood) accepts `/fcancel` and `/fc`. [Status](../src/files/file_status_tests.blood) accepts `/fstatus` and `/fs` for an active XFTP job. |
| 7015 | Review | [Contact via address](../src/commands/raw_connections.blood) binds the account, contact revision and incognito choice. |
| 7016 | Gap | Connecting to the default contact. |
| 7017–7022 | Review | [Address commands](independent.md#implicit-profile-commands) cover create, delete and show, including `/ad`, `/da` and `/sa`. The extra link argument on numeric creation is unsupported. |
| 7023–7024 | Gap | Short address and key rotation. |
| 7025–7028 | Review | [Profile address and settings](independent.md#implicit-profile-commands) include `/pa` and `/auto_accept`, an optional layout and exact reviewed replies. |
| 7029–7030 | Review | [Contact requests by name](independent.md#contact-requests-by-name) cover `/accept`, `/ac`, `/reject` and `/rc` with an optional `@`. [Tests](../src/commands/raw_contact_decision_tests.blood) check names, receiver changes, paired responses and restart. Incognito and notification options remain unsupported. |
| 7031–7032 | Outside | Interactive Markdown and welcome display. |
| 7033 | Outside | Reading a profile image from a host path. |
| 7034–7035 | Review | [Inline image and deletion](../src/commands/raw_implicit_profile_tests.blood) preserve other profile fields. |
| 7036 | Review | [Show profile image](independent.md#profile-and-image-reads) requires `userProfileImage` and the full supported profile. The image can be absent. |
| 7037 | Review | [Name and short description](independent.md#implicit-profile-commands) require the matching full profile with the full name cleared. |
| 7038 | Review | [Show profile](../src/commands/raw_profile_read_tests.blood) compares `/profile` or `/p` with `userProfile` on the selected receiver. |
| 7039 | Gap | Badge addition. |
| 7040–7041 | Review | [Bot command shortcuts](independent.md#bot-command-shortcuts) compare the ordered menu and bot type with the selected profile update. [Tests](../src/commands/raw_bot_commands_tests.blood) cover nested commands, explicit deletion, unchanged fields and recovery. |
| 7042 | Review | [Group voice](independent.md#group-feature-shortcuts) accepts an optional role in regular groups. |
| 7043 | Review | [Contact voice](independent.md#contact-feature-shortcuts) checks one explicit choice or removal. |
| 7044 | Review | [Account voice choice](independent.md#user-feature-shortcuts) sets one explicit preference. |
| 7045 | Review | [Group files](independent.md#group-feature-shortcuts) compare the complete settings and optional role. |
| 7046 | Review | [Contact files](independent.md#contact-feature-shortcuts) preserve all other overrides. |
| 7047 | Review | [Account file choice](independent.md#user-feature-shortcuts) preserves other settings. |
| 7048–7049 | Review | [History and reactions](independent.md#group-feature-shortcuts) accept `on` or `off` without a role. |
| 7050 | Review | [Contact calls](independent.md#contact-feature-shortcuts) use the selected contact and unique local name. |
| 7051 | Review | [Account calls](independent.md#user-feature-shortcuts) accept `always`, `yes` or `no`. |
| 7052 | Review | [Deletion](independent.md#group-feature-shortcuts) supports a minimum role in the expanded native record. |
| 7053 | Review | [Contact deletion](independent.md#contact-feature-shortcuts) changes only the `fullDelete` override. |
| 7054 | Review | [Account deletion preference](independent.md#user-feature-shortcuts) sets `fullDelete`. No message is removed. |
| 7055–7056 | Review | [Direct messages and timers](independent.md#group-feature-shortcuts) check the role or duration. Relayed groups support the timer only. |
| 7057 | Review | [Contact timers](independent.md#contact-feature-shortcuts) clear, retain or replace the duration. Vena accepts seven names or canonical positive seconds through 2,147,483,647. |
| 7058 | Review | [Account timing](../src/commands/raw_user_feature_tests.blood) accepts `yes` or `no` and clears the profile duration. Running deadlines remain intact. |
| 7059–7064 | Review | [Group settings](independent.md#group-feature-shortcuts) cover regular reports, relayed signing, support, regular link roles, admission review and layout. Relayed groups can only disable admission review. |
| 7065 | Outside | The incognito shortcut displays help. |
| 7066–7073 | Outside | Device settings, remote host administration and file operations. |
| 7074–7080 | Typed and held | The [pairing model](../src/client/remote_pairing_tests.blood) formats a connection and code check at 7074 and 7077 and handles supplied observations. No raw remote sessions, discovery, controller list or remote control. |
| 7081 | Review | [Standalone upload](../src/files/standalone_upload_tests.blood) checks the user and selected source. Progress and redirects are supplied observations. |
| 7082–7083 | Gap | Standalone download info and download. The journaled offer path at 7011 is separate. |
| 7084–7096 | Outside | Quit, version, debugging, server statistics, worker and queue inspection, and custom extension hooks. |

## What still needs comparison

The [raw-operation milestone](../PROGRESS.md#9-raw-operations-remote-control-and-platforms) stays open. The table accounts for parser entries. It does not establish equivalence for every optional operand, error or side effect.

[Group requests](../src/commands/raw_group_receiver_tests.blood) and [private support](../src/groups/support/support_receiver_tests.blood) now reject obsolete raw receivers, including late results.

1. Compare numeric and current-user hide and unhide at 6697–6698 and 6701–6702. Check the last visible profile, credential handling, both returned identities and effects on the notification choice.
2. Extend the [reviewed shortcuts](independent.md#message-shortcuts) where the typed operation supports the same outcome. Keep group cards and [quotes in live or mixed group sends](independent.md#quoted-text-in-ordinary-groups) open.
3. Compare additional forms only where the typed operation has a matching behavior. Preserve unsupported cases and the [live integration hold](../PLAN.md#stage-4-blood-dependencies).
