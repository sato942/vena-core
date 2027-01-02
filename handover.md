# Vena Core handover

**Resume with [hide and unhide](#next-independent-task).** Account mute and unmute are complete. On 2 January 2027, local and public `main` matched [`c5827a0`](https://github.com/sato942/vena-core/commit/c5827a070126ed8eef01f436f6b059fea74f807d). The working tree was clean before this rewrite.

Vena Core is an independent Blood implementation of the [SimpleX Chat SDK 7.1.3 and core 7.1.3.0](docs/sdk-7.1.3/README.md#source-identity). Use the `vena_core` namespace and [Blood only](AGENTS.md#blood-only), including tests and temporary helpers. Use synthetic responses and disposable stores. **Stage 4 live integration is on hold.**

## Start a new conversation

1. Run `git status -sb --untracked-files=all` and compare `HEAD` with the baseline above. Preserve local work.
2. Follow the [Blood release and test procedure](AGENTS.md#start-every-development-cycle-with-blood) on Windows and Debian under WSL. Check the latest stable release even if the pins still match. Review [capability adoption](docs/blood-adoption.md) for any new release.
3. Read the [next change](PLAN.md#next-change), [progress tracker](PROGRESS.md) and [user source map](SOURCE_MAP.md#engine-and-profiles). Progress is **58 of 83 milestones (70%)**. Keep the [daily dependency check](AGENTS.md#daily-stage-4-check) separate. Reuse any [attempt recorded for today in Dubai](PLAN.md#stage-4-blood-dependencies).

## Next independent task

**Review user visibility changes.** The [raw command inventory](docs/raw-coverage.md#what-still-needs-comparison) still lists four gaps. Start by comparing the [parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L6697-L6704) with the [handlers](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L567-L593) for both account roles.

| Target | Hide | Unhide | Password input |
| --- | --- | --- | --- |
| Explicit user ID | `/_hide user <id> <password>` | `/_unhide user <id> <password>` | JSON string |
| Active user | `/hide user <password>` | `/unhide user <password>` | [JSON string or one token](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L7230) |

The pinned core establishes these cases for the next implementation.

- **Hide** requires a known, visible account, a nonempty password and at least one other visible account. Success sets the hidden marker and turns notifications off.
- **Unhide** requires a hidden account and a nonempty password. The [controller checks the password](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L4457-L4474) even for the active user. A mismatch returns the same error as an unknown user. Success clears the marker and turns notifications on, even if the user was muted before hiding.
- **Confirmation** requires both [`userPrivacy` records](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L4481-L4489). For a self change both describe the updated account. Otherwise `user` is the unchanged active account and `updatedUser` is the target. Check unrelated fields for changes. A supplied response cannot prove authentication.

Start in [`read_directory`](src/users/user_reads.blood). It exposes only the ID of an inactive hidden user. Keep that boundary when matching the target privately. The [notification selector](src/users/user_notifications.blood) rejects hidden targets, so it cannot select a user to unhide. Review [raw user commands](src/commands/raw_users.blood) and [activation](src/users/user_activation.blood) for credential handling. Never persist or log passwords, verifiers, salts or credential-bearing commands.

Exercise both roles, stale and replayed responses, interrupted saves and reopen. Check that rejected operations leave the account unchanged and that revealing one profile never exposes another hidden profile.

## Where we stopped

[Account notifications](docs/guide.md#mute-or-unmute-a-user) support typed requests and all four [raw mute and unmute forms](src/commands/raw_user_notifications.blood). A fresh `/users` response binds the selection. Hidden targets refuse both operations. A change updates the existing snapshot’s `show_notifications` flag and revision. A never-active target gets no new snapshot. Confirming a self change also expires old [receipt echoes](docs/independent.md#receipt-defaults), even on a no-op. Chat filters and receipt defaults remain separate.

[Schema 54](docs/local-engine.md#conversion-to-schema-54) remains current. Keep the original of any schema 1–53 store. Run `.Migrate` on a disposable copy with the same owner and key, then reopen with `.Existing`.

## What was verified

On 2 January, both Windows x64 and Debian x64 under WSL passed dependency fetch, check and lint. Each native development run executed all **2,241 SDK tests** and **5 probes** with zero failures, skips or refusals. [Notification tests](src/users/user_notifications_tests.blood) cover commands and responses. [Store tests](src/users/user_notifications_store_tests.blood) include 20 simulated interruptions.

The [published baseline audit](docs/compatibility.md#implementation-audit) also records both native modes on each host with 2,241 full tests, 2,203 isolated tests without relay code, five probes and six examples. Debian passed the full suite under AddressSanitizer. These are offline results. Peer delivery remains unverified.

The [schema 46 cross-build check](docs/local-engine.md#conversion-to-schema-46) used a schema 45 snapshot from Windows build `67d490b`. Both hosts refused `.Existing` without changing the file, migrated copies, refreshed the roster and reacted to reply 11. Each reopened with four hearts, the sender mark on item 8 and the original quote intact. Each read the other host’s copy and confirmed four members without rewriting it.

## Compiler upgrade

[Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) was published on 1 January 2027 and was current on 2 January. Both [SDK](package.blood) and [probe](probes/package.blood) pins selected it without overrides. The [lockfile](package.lock) pins first-party `image` and `regex` at 0.1.0. See [local compiler paths](docs/guide.md#setup-notes).

The compiler comparison used a disposable schema 44 store written on Windows with 0.0.29. Debian 0.0.30, Windows 0.0.30 and Windows 0.0.29 reopened it in sequence. Each reader checked private support history, read state, attention and both queues before advancing the outbox. The SDK schema stayed at 44 throughout that comparison.
