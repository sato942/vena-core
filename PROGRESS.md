# Vena Core progress

**70% overall · 58 of 83 milestones verified** · 1 January 2027

[Stage summary](README.md#project-progress) · [Development queue](PLAN.md#remaining-work-independent-of-stage-4) · [Verification record](docs/compatibility.md#implementation-audit) · [Maintenance rules](AGENTS.md#maintain-the-progress-tracker)

The goal is to create a profile, communicate with an official SimpleX peer and recover after restart. **Live integration is on hold.** The next independent task is [reviewing user notification settings](PLAN.md#remaining-work-independent-of-stage-4).

## How to read the percentages

Each checkbox represents one milestone from the [ten-stage plan](PLAN.md#build-order). A check applies only to the behavior described on that line. A supplied response can establish local behavior. A delivery claim requires independent evidence from a peer.

Each milestone has equal weight. Divide the number checked by the total in the stage. For the overall figure, pool the counts across all ten stages, including blocked work. Round to the nearest whole percent, with halves rounded up. Award 100% only when every milestone in scope has evidence.

Milestones vary in size. This shows how many planned outcomes have been demonstrated. It cannot predict remaining effort, percentage of SDK parity or production readiness. The [release criteria](PLAN.md#what-counts-as-complete) still apply.

## 1. Offline history

**83% · 5/6** · [Scope](PLAN.md#1-offline-history) · [Decoder evidence](docs/compatibility.md#offline-history)

- [x] Distinguish contacts, groups, notes and both support scopes even when [numeric IDs overlap](src/engine/chat_ref_tests.blood).
- [x] Format all [25 target and pagination combinations](src/engine/history_tests.blood), including filter and search placement.
- [x] Decode [empty and populated pages](docs/compatibility.md#offline-history) with exact IDs, statistics and optional navigation.
- [x] Reject [stale sessions, wrong scope, conflicting records and malformed replies](src/engine/history_tests.blood).
- [x] Validate nested history records against the [pinned types](docs/sdk-7.1.3/records.md) across all five supported targets. [Complete page tests](src/engine/history_complete_tests.blood) cover required fields and [shared checks](docs/independent.md#history-and-event-records) cover supplied nested values.
- [ ] Compare pages, errors and helper results with an isolated official controller.

## 2. Blood dependencies

**67% · 4/6** · [Scope](PLAN.md#2-blood-dependencies) · [Probe results](docs/feasibility.md#stage-2-results)

- [x] Verify the locked [image](docs/blood-adoption.md#image-resizing) and [regex](docs/feasibility.md#message-filter-dependency) packages and their permissions on both target platforms. [Blood 0.0.30 verification](docs/blood-adoption.md#blood-0030) confirmed unchanged package contents and runtime grants.
- [x] Demonstrate [loopback reuse and task cancellation](probes/transport_tests.blood) on Windows and Debian.
- [x] Exercise [exclusive locks, protected replacement and explicit migration](probes/storage_tests.blood) with synthetic data.
- [x] Recover a complete old or new snapshot across the [176 simulated storage outcomes](docs/feasibility.md#stage-2-results).
- [ ] Verify the required Blood storage providers against the [backend requirements](docs/feasibility.md#provider-decisions) on supported platforms.
- [ ] Demonstrate compatible Blood providers for the outstanding [transport, agent and file protection needs](docs/compatibility.md#open-dependencies) with reference vectors.

## 3. Local engine and recovery

**88% · 7/8** · [Scope](PLAN.md#3-local-engine-and-recovery) · [State and storage](docs/local-engine.md)

- [x] Isolate [profiles, sessions and receive leases](src/engine/local_engine_tests.blood) by owner and generation.
- [x] Execute [scoped history queries](src/engine/local_history_tests.blood) and persist read markers and support attention. [Account read recovery](src/engine/read_marks_store_tests.blood) checks that a single save covers every affected chat.
- [x] Recover [history and both pending queues](src/engine/local_store_tests.blood) together after reopening or interrupted publication.
- [x] Require explicit [schema migration](docs/local-engine.md#conversion-to-schema-54) and reject damaged or incorrectly scoped stores. Each test below names the source schema. [Upgrades from schema 46](src/engine/schema_46_migration_tests.blood) cover both writers and interruptions. [Upgrades from schema 47](src/messages/groups/group_attachment_reaction_store_tests.blood) cover file jobs, read-only receipts and reaction evidence. [Upgrades from schema 48](src/engine/schema_48_migration_tests.blood) preserve reactions, queues and the business default. [Upgrades from schema 49](src/files/deferred_file_store_tests.blood) preserve file identities and start without inferred approval. [Upgrades from schema 50](src/engine/read_marks_store_tests.blood) preserve existing offers, queues and timer state. [Upgrades from schema 51](src/engine/chat_delete_store_tests.blood) preserve manual read flags and unscheduled timers and reject invalid retirement records. [Upgrades from schema 52](src/chats/chat_settings_store_tests.blood) preserve retired IDs and group filters without guessing missing choices. [Upgrades from schema 53](src/groups/member_settings_store_tests.blood) keep chat settings and history while leaving personal choices unknown.
- [x] Preserve confirmed [user changes](src/users/user_store_tests.blood), [profile settings](src/profiles/profile_store_tests.blood) and [receipt defaults with chat overrides](src/users/receipt_defaults_store_tests.blood) across restart.
- [x] Reconcile [uncertain user changes after restart](src/users/user_change_store_tests.blood), including a [remaining roster of hidden users](src/users/user_change_tests.blood).
- [x] Demonstrate [shutdown with active workers and outstanding writes](src/engine/worker_shutdown_tests.blood).
- [ ] Verify recovery after real power loss and protection against restoring an older snapshot.

## 4. Relay and agent

**29% · 2/7** · **Live work is on hold.** [Dependencies](PLAN.md#stage-4-blood-dependencies) · [Live prerequisites](docs/relay.md#live-prerequisites)

- [x] Inspect supplied [handshakes](docs/relay.md#endpoint-and-handshake) and [full invitations](docs/relay.md#full-invitation-inspection) offline.
- [x] Simulate [signed queue creation, subscriptions, retries and settlement](src/relay/smp_receiver_tests.blood) with disposable identities.
- [ ] Authenticate a disposable official relay and verify the required session binding.
- [ ] Exchange protected SMP blocks with the official relay.
- [ ] Complete agent key agreement for each supported negotiated mode.
- [ ] Demonstrate live queue creation, subscription, receipt and acknowledgment.
- [ ] Reconnect with pending acknowledgments and verify retry and queue retirement.

## 5. Direct conversations

**82% · 9/11** · [Scope](PLAN.md#5-direct-conversations) · [First peer demonstration](PLAN.md#first-peer-demonstration)

- [x] Prepare [connections](docs/independent.md#connection-plans) with optional [first messages](src/connections/connection_message_tests.blood), check [supplied replies](src/connections/connection_results_tests.blood), [prepared starts](src/connections/prepared_connection_tests.blood) and [contact details](src/contacts/complete_contact_reads_tests.blood), and reconcile [contact decisions](docs/independent.md#recovering-direct-contact-decisions) with [complete request and recovery checks](src/contacts/complete_decision_tests.blood) and [profile binding](src/contacts/decision_profile_tests.blood).
- [x] Apply [text batches and replies](docs/independent.md#direct-text-batches) with collision and replay checks.
- [x] Record [incoming batches](docs/independent.md#receiving-direct-batches) and reconcile [partial outcomes](docs/independent.md#partial-direct-results).
- [x] Preserve [edit history](docs/independent.md#retained-edit-history) and check [delayed changes](docs/independent.md#checking-delayed-direct-edits).
- [x] Apply scoped [deletion](docs/independent.md#direct-deletion), [reactions](docs/independent.md#direct-reactions) and [timed expiry](docs/independent.md#running-direct-expiry).
- [x] Create, edit, forward and remove [local notes](docs/independent.md#local-notes).
- [x] Forward rich links [between direct chats](docs/independent.md#forwarding-direct-links) and [into ordinary groups](docs/independent.md#forwarding-direct-links-into-ordinary-groups).
- [x] Forward rich links [from ordinary groups into direct chats and ordinary groups](docs/independent.md#forwarding-rich-links-from-ordinary-groups) with author, mention, [replay and recovery checks](src/messages/forwarding/group_source_link_store_tests.blood).
- [x] Reconcile rich direct messages and live edits in local history. Tested [text](docs/independent.md#live-direct-text), [links](docs/independent.md#direct-preview-extensions), [captions](docs/independent.md#live-direct-attachment-captions), [cards](docs/independent.md#live-direct-card-edits), [missing originals](docs/independent.md#recovering-live-chat-cards), [earlier versions](docs/independent.md#reactions-on-earlier-previews-captions-and-drafts), [delayed reactions](src/messages/links/live_card_reaction_tests.blood), [ordered results](src/client/send_result_tests.blood) and [mixed batch replay after restart](src/messages/links/share_batch_store_tests.blood).
- [ ] Exchange invitations and messages with an official peer, with each side acting as inviter.
- [ ] Confirm exactly one recipient history item after offline delivery, reconnect and interruption during a send.

## 6. Client and bot behavior

**78% · 7/9** · [Scope](PLAN.md#6-client-and-bot-behavior) · [Client contract](docs/sdk-7.1.3/client.md)

- [x] Route supplied events across the [54 SDK event tags](docs/independent.md#receive-a-supplied-event).
- [x] Apply [message filters](src/client/client_pattern_tests.blood) and preserve original events through [middleware](src/client/client_middleware_tests.blood).
- [x] Exercise ordered [waiters](src/client/client_dispatch_tests.blood), [bounded subscriptions](src/client/client_subscriptions_tests.blood) and [shutdown](src/client/client_shutdown_tests.blood).
- [x] Prepare [bot profiles](src/client/bot_profile_tests.blood) and track [service responses](src/client/client_services_tests.blood) with supplied outcomes.
- [ ] Complete [profile and address](docs/independent.md#address-auto-replies), [sharing](docs/independent.md#preparing-direct-chat-shares), [welcome](docs/independent.md#prepared-welcome-messages) and [domain](docs/independent.md#contact-domain-claims) operations for the pinned SDK. [Full results](src/profiles/complete_profile_tests.blood), [group destinations](src/messages/links/group_chat_share_tests.blood), [complete prepared chats](src/connections/complete_preparation_tests.blood) and [user domain changes](src/profiles/user_domain_tests.blood) have local checks. [Profile aliases](src/commands/raw_implicit_profile_tests.blood) and [rename confirmations](src/profiles/profile_results_tests.blood) check unchanged fields and allocated local names. [Bot menu changes](docs/independent.md#bot-command-shortcuts) preserve unrelated preferences through restart. [User feature shortcuts](docs/independent.md#user-feature-shortcuts) check one setting and keep existing deadlines. The verified domain option and non-relayed public share profiles remain open.
- [x] Validate remaining [nested event payloads](docs/independent.md#system-events-and-error-details) and compare [complex filter behavior](docs/independent.md#message-pattern-search) with the reference. [Complete event checks](src/client/event_complete_tests.blood) cover users, chats and items. [Transfer checks](src/files/transfer_records_tests.blood) cover nested descriptions, progress and errors. [Filter comparisons](src/client/message_pattern_tests.blood) cover mixed assertions, character classes and command fallback. [Error tests](src/client/complete_error_tests.blood) cover embedded identities. [Group event tests](src/client/group_event_identity_tests.blood) check roles, relay lists and invalidation across restart. Regex differences remain documented.
- [x] Demonstrate a [cancellable asynchronous receive loop and iterator](src/client/client_stream_task_tests.blood) under [backpressure, timeouts and source failures](src/client/client_stream_tests.blood).
- [ ] [Reconcile uncertain service submissions after restart](docs/independent.md#recovering-service-replies) and confirm actual receipt independently. [Late acceptance and replay](src/client/service_identity_tests.blood) survive a second reopen. Missing responses stay unresolved and independent receipt is on hold.
- [x] Compare remaining helper results, callback ordering and client lifecycle behavior against the reference. [Utility tests](src/client/utility_results_tests.blood) cover the [eleven helper results](docs/sdk-7.1.3/client.md#utilities). [Callback tests](src/client/callback_order_tests.blood) compare four paths. [Startup and profile sync](src/client/client_profile_tests.blood) and [cancellation, close and reopen](src/client/client_lifecycle_tests.blood) document the [lifecycle differences](docs/independent.md#client-startup-and-profile-sync).

## 7. Groups and channels

**82% · 9/11** · [Scope](PLAN.md#7-groups-and-channels) · [Group operations](docs/independent.md#group-operations)

- [x] Review [rosters and member authority](docs/independent.md#reviewed-group-members) and invalidate them after relevant events.
- [x] Apply supplied [group creation and profile updates](docs/independent.md#group-creation-and-profile-updates) and check [group links](docs/independent.md#group-links). [Group feature changes](src/commands/raw_group_feature_tests.blood) use the same owner review.
- [x] Handle supplied [membership changes](docs/independent.md#group-invitations-and-membership) and [member contact decisions](docs/independent.md#member-contacts), including [crossed invitations](docs/independent.md#crossed-member-invitations) and [older contacts](docs/independent.md#older-member-invitations). [Named requests](src/commands/raw_member_message_tests.blood) share those reservations and [restart checks](src/commands/raw_member_message_store_tests.blood).
- [x] Process [ordinary sends](docs/independent.md#ordinary-group-sends), [incoming messages](docs/independent.md#receiving-ordinary-group-messages), [sent](src/messages/groups/group_reply_tests.blood) and [received](src/messages/groups/received_group_reply_tests.blood) text replies, [mentions](docs/independent.md#composing-group-mentions) and [edits](docs/independent.md#ordinary-group-edits). Process reactions to [text](src/messages/groups/group_reaction_tests.blood), [web links](src/messages/links/group_link_reaction_tests.blood) and [attachments](src/messages/groups/group_attachment_reaction_tests.blood).
- [x] Verify scoped [support sends](docs/independent.md#private-support), [lists, reads and deletions](docs/independent.md#private-support-results).
- [x] Check supplied [public creation](docs/independent.md#public-group-creation), [channel changes](docs/independent.md#channel-profile-updates) and [posting permissions](docs/independent.md#posting-to-public-groups-and-channels).
- [x] Handle [incoming private support batches](src/groups/support/support_messages_store_tests.blood), [changing scope and larger histories](src/groups/support/support_messages_tests.blood).
- [x] Reconcile unresolved creation and relay requests, account-specific links and business profile variants. [Creation recovery](src/groups/creation_recovery_tests.blood) and [interrupted writes](src/groups/creation_interruption_tests.blood) cover ordinary and public groups. [Related relay requests](src/channels/related_relay_tests.blood) require new evidence. [Owner and relay links](src/channels/relay_account_link_tests.blood) use separate reviews. [Business profile reads](src/groups/business_profile_tests.blood) retain both identities. [Owner edits](src/groups/business_update_tests.blood) cover both member version branches and [recovery](src/groups/business_update_store_tests.blood). [Profile sizes](src/profiles/profile_size_tests.blood) include the configured range and UTF-8 escapes.
- [x] Resolve moderation and invitation cases, including concurrent and replaced member contacts. [Missing outgoing group replies](docs/independent.md#recovering-outgoing-group-invitations) now have [local](src/groups/invitations/invitation_recovery_tests.blood) and [restart coverage](src/groups/invitations/invitation_recovery_store_tests.blood). [Moderation commands](src/groups/moderation_tests.blood) now check authority and message identity. [Result checks](src/groups/moderation_results_tests.blood) distinguish reported and omitted messages. [Restart checks](src/groups/moderation_store_tests.blood) cover both moderation policies and interrupted saves. [Member details](src/groups/member_info_tests.blood) recheck the roster and withhold private connection data. [Crossed](src/groups/member_contacts/crossed_invitation_tests.blood) and [later invitations](src/groups/member_contacts/later_invitation_tests.blood) cover competing attempts, identity changes, failure, abandonment and [replacement after restart](src/groups/member_contacts/later_invitation_store_tests.blood). [Personal filters](src/groups/member_settings_tests.blood) leave administrator blocks in effect.
- [ ] Verify domains, sender identity and post signing with independent evidence.
- [ ] Confirm delivery, withheld content and privacy separately for each peer role.

## 8. Files and media

**78% · 7/9** · [Scope](PLAN.md#8-files-and-media) · [Incoming transfers](docs/independent.md#incoming-files)

[Image tests](src/files/image_resize_tests.blood) cover full images and bounded profile and message previews. All [120 cases against the pinned core](docs/blood-adoption.md#comparison-with-the-official-core) matched. The [full SDK assessment](#10-release-assessment), protected transfer and independent receipt remain open.

- [x] Match [file, image, video and voice records](docs/independent.md#outgoing-attachments) and explicitly paired partial results.
- [x] Bind [captions](docs/independent.md#direct-attachment-captions) and [forward approvals](docs/independent.md#direct-attachment-forwarding) to reviewed media.
- [x] Require a separate [receive decision](docs/independent.md#incoming-files), destination and [deadline check](src/files/file_timing_tests.blood).
- [x] Reopen [transfer journals](src/files/file_store_tests.blood) and recover after [interrupted publication](src/files/file_interruption_tests.blood). [Named sends](src/commands/raw_named_attachment_tests.blood) retain the pending review type through restart. [File ID sends](src/messages/forwarding/file_resend_store_tests.blood) also retain the selected source across interruptions. [Deferred decisions](src/files/deferred_file_store_tests.blood) survive reopening while old reviews expire.
- [x] Recover uncertain submissions and handle group timers, redirects, inline transfers and per-recipient changes. [Outgoing submissions](src/files/submission_tests.blood) have [recovery](src/files/submission_store_tests.blood) and [interruption coverage](src/files/submission_interruption_tests.blood). [File status](src/files/file_status_tests.blood) can settle matching observations [after restart](src/files/file_status_store_tests.blood). Invitation resets alone remain ambiguous. [Timed group sends](src/messages/groups/group_timer_tests.blood) cover [expiry and restart](src/messages/groups/group_timer_store_tests.blood). [Received timers](src/messages/groups/received_timer_tests.blood) cover first reads, replay and [retirement after restart](src/messages/groups/received_timer_store_tests.blood). [Timed forwards](src/messages/forwarding/timed_group_forward_tests.blood) preserve the destination deadline. [Timed text](src/messages/groups/timed_group_text_tests.blood) includes explicit mentions, partial replies and edited history. [Standalone upload redirects](src/files/standalone_upload_tests.blood) keep the original and child transfer distinct under one receiver. [Inline offers](src/files/inline_offer_tests.blood) cover consent, matching paths, cancellation and restart. [Already accepted voice](src/files/inline_voice_tests.blood) requires a fresh observation after reopening. [Recipient reports](src/files/file_recipients_tests.blood) cover outgoing cancellation, receiver and roster changes, reopening and ten interrupted writes. [Individual inline starts](src/files/inline_start_tests.blood) preserve upload progress and require a current connection. [Receive cancellations](src/files/receive_cancellation_tests.blood) check the sender and descriptor, including [restart and twenty interrupted writes](src/files/receive_cancellation_store_tests.blood).
- [x] Complete restricted link detection and remaining live and channel media variants. [Formatted target tests](src/messages/links/restricted_link_tests.blood) cover hidden destinations, sender roles and replay. [Web link checks](src/messages/links/group_web_link_tests.blood) cover public posts, file captions and forwards. [Received edits](src/messages/links/group_web_edit_tests.blood) cover delayed versions and recovered captions. [Sent](src/messages/groups/live_group_tests.blood) and [received](src/messages/groups/received_live_group_tests.blood) live group text cover known originals. [Recovered text](src/messages/groups/missing_live_group_tests.blood) retains the first observed stamp. [Sent](src/messages/links/live_group_link_tests.blood) and [received](src/messages/links/received_live_group_link_tests.blood) live previews retain prior versions. [Recovered previews](src/messages/links/missing_live_group_link_tests.blood) keep the first real version. [Sent](src/messages/edits/live_group_caption_tests.blood) and [received](src/messages/edits/received_live_group_caption_tests.blood) live captions cover all four media kinds. [Caption recovery](src/messages/edits/missing_live_group_caption_tests.blood) creates no transfer. [Public preview intake](src/channels/public_preview_tests.blood) covers channels and named authors. [Public preview sends](src/channels/public_preview_send_tests.blood) bind the selected author and signing report. [Copies from public sources](src/channels/public_preview_forward_tests.blood) preserve attribution. [Public destinations](src/channels/public_preview_destination_tests.blood) keep mentions only in the same group. [Sent public captions](src/channels/public_caption_tests.blood) preserve file identity. [Sent public edits](src/channels/public_edit_tests.blood) preserve earlier previews. [Received public captions](src/channels/public_received_caption_tests.blood) preserve the original transfer. [Received public edits](src/channels/public_received_edit_tests.blood) retain earlier text and previews. [Live public text sends](src/channels/public_live_text_tests.blood) cover both sender choices. [Live public media](src/channels/public_live_media_tests.blood) covers previews and all four file types. [Public intake](src/channels/public_link_policy_tests.blood) and [ordinary file offers](src/messages/links/restricted_link_tests.blood) check restricted captions. [Received live public posts](src/channels/public_received_live_tests.blood) retain authorship through finalization. [Public recovery](src/channels/public_missing_edit_tests.blood) covers missing originals and thirty interrupted writes. [Pinned forms](docs/independent.md#restricted-group-links) cover full and short connection shapes under the local policy. The detector can reject malformed lookalikes.
- [x] Verify safe byte publication, destination aliases and cleanup in disposable directories. [Private directory tests](src/files/file_publication_tests.blood) cover competing entries, directory and staging replacements, interruption before and after the link, expiry and reopen.
- [ ] Protect, transfer and resume files through a relay.
- [ ] Verify received bytes, cancellation and access independently at the other peer.

## 9. Raw operations, remote control and platforms

**63% · 5/8** · [Scope](PLAN.md#9-raw-operations-remote-control-and-platforms) · [Native boundary](docs/sdk-7.1.3/native.md)

- [x] Execute the [25 scoped raw history cases](src/commands/raw_commands_tests.blood), item reads and markers locally. [Scoped shortcuts](src/commands/raw_named_history_tests.blood) also cover direct chats, groups and notes. [Account and chat reads](src/engine/read_marks_tests.blood) cover all five scopes and manual flags.
- [x] Bind supported [raw message and group requests](docs/independent.md#local-raw-operations) to the same review as typed requests.
- [x] Read [network settings as scoped snapshots](src/commands/raw_commands_tests.blood) without mutating the host.
- [ ] Reconcile remaining reachable [parser forms](docs/sdk-7.1.3/raw.md) with typed operations. The [branch map](docs/raw-coverage.md) accounts for all 405 alternatives. [Users](src/commands/raw_users_tests.blood), [account and chat reads](src/engine/read_marks_tests.blood), [chat clearing](src/engine/chat_clear_tests.blood), [receipt defaults](src/users/receipt_defaults_tests.blood), [override clearing](src/chats/receipt_overrides_tests.blood), [chat settings](src/chats/chat_settings_tests.blood), [personal member settings](src/groups/member_settings_tests.blood), [chat deletion](src/engine/chat_delete_tests.blood), [profile changes](src/commands/raw_implicit_profile_tests.blood), [profile and image reads](src/commands/raw_profile_read_tests.blood), [bot command shortcuts](src/commands/raw_bot_commands_tests.blood), [user feature shortcuts](src/commands/raw_user_feature_tests.blood), [contact feature shortcuts](src/commands/raw_contact_feature_tests.blood), [lists](src/commands/raw_lists_tests.blood), [metadata](src/commands/raw_metadata_tests.blood), [connections](src/commands/raw_connections_tests.blood), [contact decisions](src/commands/raw_contact_decision_tests.blood), [files](src/commands/raw_files_tests.blood), [deferred receipt](src/files/deferred_file_tests.blood), [group details](src/commands/raw_group_info_tests.blood), [name prefixes](src/commands/raw_group_prefix_tests.blood), [group profiles](src/commands/raw_named_profiles_tests.blood), [feature settings](src/commands/raw_group_feature_tests.blood), [member contact shortcuts](src/commands/raw_member_message_tests.blood), [feed broadcasts](src/commands/raw_feed_tests.blood), [scoped history](src/commands/raw_named_history_tests.blood), [item lookup by ID](src/commands/raw_show_item_tests.blood), [cross-chat history](src/commands/raw_cross_history_tests.blood), [chat content types](src/commands/raw_content_types_tests.blood), [chat lists](src/commands/raw_chat_list_tests.blood), [supplied preview results](src/engine/chat_list_tests.blood), [item detail shortcuts](src/commands/raw_named_item_info_tests.blood), [named text and live sends](src/commands/raw_named_text_tests.blood), [file and image shortcuts](src/commands/raw_named_attachment_tests.blood), [file ID sends](src/messages/forwarding/file_resend_tests.blood), [direct replies](src/commands/raw_named_reply_tests.blood), [group replies](src/commands/raw_named_group_reply_tests.blood), [changes](src/commands/raw_named_changes_tests.blood), [group sender deletion](src/messages/groups/group_delete_tests.blood), [group reactions](src/messages/groups/group_reaction_tests.blood), [web link reactions](src/messages/links/group_link_reaction_tests.blood), [attachment reactions](src/messages/groups/group_attachment_reaction_tests.blood), [reaction members](src/messages/groups/group_reaction_members_tests.blood), [forwards](src/commands/raw_named_forward_tests.blood), [moderation and sharing](src/commands/raw_named_group_items_tests.blood), [groups](src/commands/raw_group_receiver_tests.blood) and [private support](src/groups/support/support_receiver_tests.blood) have scoped comparisons. [Remaining aliases and arguments](docs/raw-coverage.md#what-still-needs-comparison) stay open.
- [x] Validate [configuration changes and rollback](src/commands/network_changes_tests.blood) and [server discovery](src/commands/user_servers_tests.blood) with supplied results.
- [x] Model [pairing, denial, timeout and revocation](src/client/remote_pairing_tests.blood) locally and [discard the review on shutdown](src/client/remote_pairing_store_tests.blood).
- [ ] Verify remote sessions and revocation with official peers.
- [ ] Demonstrate the supported operating system and database combinations against the reference.

## 10. Release assessment

**38% · 3/8** · [Scope](PLAN.md#10-release-assessment) · [Completion criteria](PLAN.md#what-counts-as-complete)

- [x] Match the [15 pinned SDK modules](docs/sdk-7.1.3/README.md#module-audit) and inventory the [command, response and event contracts](docs/compatibility.md#reference-contract).
- [x] Verify [independent native builds](docs/compatibility.md#implementation-audit) on Windows and Debian, including the isolated build.
- [x] Measure [local history latency and allocation](docs/independent.md#local-load-evidence) with 1,000 and 100,000 rows.
- [ ] Reconcile every required feature, helper and raw operation with its documented differences and applicable local, peer and restart evidence.
- [ ] Repeat clean builds and recovery checks for the intended release revision on the declared targets.
- [ ] Measure the [remaining workloads](PLAN.md#performance) and compare equivalent operations against the official implementation.
- [ ] Resolve production security blockers and complete independent review of the integrated design and implementation.
- [ ] Complete licensing, packaging and distribution review for the release candidate.
