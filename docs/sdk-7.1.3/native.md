# Native SDK storage, errors and file services

[SDK map](README.md) · [Wrapper signatures](signatures.md#core) · [Loader signatures](signatures.md#_native) · [ChatApi lifecycle](helpers.md#controller-lifecycle)

These are observations from the Python [core wrapper](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py) and [internal loader](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_native.py). The native calls describe the comparison target. They are outside Vena's dependency graph. No database, runtime, cryptography or transfer was exercised here.

## Vena equivalents and gaps

| Upstream responsibility | Current implementation |
| --- | --- |
| Database open and migration | [LocalStore](../../src/engine/local_store.blood) uses one protected Vena snapshot and a separate owner lock. `Create`, `Existing` and `Migrate` apply only to that format. [Schema 28](../local-engine.md#conversion-to-schema-28) binds [sent](../independent.md#outgoing-group-link-previews) and [received group previews](../independent.md#received-group-link-previews) to the author and item. It preserves the original kind and ordered bodies through [sent](../independent.md#sent-group-link-edits) and [received group preview edits](../independent.md#received-group-link-edits). [Group links recovered without an original](../independent.md#recovering-group-link-edits) preserve the first known stamp and begin at revision one. It distinguishes recreated [direct](../independent.md#recovering-direct-captions) and [group](../independent.md#recovering-group-captions) captions from invitations and records which earlier direct and group link versions have only display evidence. It saves [prior link previews](../independent.md#direct-link-edits), [quoted links](../independent.md#quoted-direct-links), [sent](../independent.md#outgoing-direct-links) and [received direct link previews](../independent.md#received-direct-links), missing-original flags for direct and ordinary group items, retired direct identity fingerprints, direct contact decisions, ordinary group edit origins, channel metadata, member-contact attempts, group link reviews, group profiles, member rosters and invitation sources alongside profile snapshots and chat metadata. [Direct link copies](../independent.md#forwarding-direct-links) use the existing preview and attribution fields. [Direct links forwarded into ordinary groups](../independent.md#forwarding-direct-links-into-ordinary-groups) bind the actor and original lookup fingerprint. Earlier schema 28 readers may reject these copies. The store distinguishes forwarded files from preview-only images and preserves mention fingerprints, received group reports, local attribution, quotes, prior bodies, file jobs, retired IDs and the held relay records in the combined build. It cannot open official database files. |
| Controller lifetime | [LocalEngine](../../src/engine/local_engine.blood) tracks the active profile and generation. One receiver must finish before close. [Close and recovery tests](../../src/engine/local_store_tests.blood) cover retry, reopen and interrupted publication. |
| API errors and events | [HistoryRequest.decode](../../src/engine/history.blood) and [direct text application](../../src/messages/direct/text_batch.blood) distinguish outer errors from generated command errors. [Client events and send successes](../../src/client/client_events.blood) require local origin and an active profile. [Unified receipt](../../src/client/client_receive.blood) checks the active receiver, including for the eight event tags without a user field. |
| Files and images | [Attachments](../../src/files/attachment_content.blood) check encoded preview size, framing and signatures. [Journal entries](../../src/files/file_journal.blood) retain observed state. [`profile_image_supported`](../../src/client/client_utilities.blood) checks a prefix only. [Direct and local attachment forwarding](../independent.md#direct-attachment-forwarding) checks supplied plans and outcomes. [Note files](../independent.md#local-notes) have no network phase. [Image helpers](../../src/files/image_resize.blood) resize supplied PNG and JPEG data offline with [tested output limits](../../src/files/image_resize_tests.blood). File copying, encryption and peer transfer remain separate. The [official Linux core comparison](../blood-adoption.md#comparison-with-the-official-core) matched all 120 sampled inputs and budgets. |
| Backend and platform | Windows x64 and Debian x64 under WSL have [local test evidence](../compatibility.md#implementation-audit). The SQLite and PostgreSQL entries below describe upstream loader choices. Neither backend is integrated. |

See [snapshot limits and migration behavior](../local-engine.md#protected-recovery) before using disposable data. The remaining sections document the pinned native wrapper.

## Opening a store

| Option | First migration input | Second migration input | Backend |
| --- | --- | --- | --- |
| `SqliteDb` | Required string `file_prefix` | Optional `encryption_key`, default None, mapped to empty string if falsey | `sqlite` |
| `PostgresDb` | Optional `schema_prefix`, default None, mapped to empty string if falsey | Required `connection_string` | `postgres` |

Both are slotted data classes. PostgreSQL's constructor takes the connection string first. `Db` is their union. The [argument conversion](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/api.py#L20-L41) raises `TypeError` for other objects. The reference error may contain a representation of the object. Keep all configuration and native error details private.

`MigrationConfirmation` is a string enum. `YES_UP` maps to `yesUp`, `YES_UP_DOWN` to `yesUpDown`, `CONSOLE` to `console` and `ERROR` to `error`. The Python wrapper forwards these values. The core controls migration decisions.

`chat_migrate_init` UTF-8 encodes both inputs and the confirmation setting. Omitted queue size selects ordinary initialization. An explicit size must round-trip through a C integer and requires the optional queue initializer. The check establishes representability only. Initialization returns a JSON object and an output controller handle. Type `ok` with a nonzero handle succeeds. A missing handle on success raises `RuntimeError`. Other result types raise `ChatInitError` retaining the migration result. `chat_close_store` treats an empty string as success and any other string as a runtime error. See [stop and close ordering](helpers.md#controller-lifecycle).

The [pinned core](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile.hs#L281-L282) uses 4,096 when the queue override is absent. It [requires a positive size](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile.hs#L345-L379), decodes the migration choice, opens the chat and agent stores in order and initializes the controller with the current user if one exists. Closing visits the chat store and then the agent store. A failure in the first step can prevent the second. The native reopen function has no corresponding Python wrapper in this release.

The [migration result](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile.hs#L75-L85) alternatives cover success, invalid confirmation, invalid queue size, non-database file, migration failure, SQL failure and agent failure. The three database failure variants carry the database name and, where applicable, migration detail or SQL text. Agent failure carries the agent error. These details are independent of the generated command responses.

## Request and event envelopes

[Send and receive](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py#L105-L142) run blocking calls in workers. Send passes a UTF-8 local command. Receive accepts a caller-supplied executor or uses the default worker pool. It passes a microsecond wait as a C integer. The wrapper does not apply its explicit integer round-trip check to this argument.

| Outer response | SDK action |
| --- | --- |
| Empty string on receive | Return None. A null pointer is an error. |
| JSON object containing a dictionary `result` | Return the dictionary unchanged, even if `error` also exists or the tag is outside the generated vocabulary. |
| Otherwise a dictionary `error` | Raise `ChatAPIError` carrying the error. |
| Neither dictionary in a valid object | Raise `ChatAPIError` for an invalid result. The reference includes up to 200 characters of the raw result. |
| Invalid encoding, malformed JSON or a non-object | Decoding, type or attribute errors can propagate directly. A generated union annotation does not validate runtime data. |

A `result` whose tag is [chatCmdError](messages.md#response-chatcmderror) is a returned response. An outer `error` is an exception. A delivered [chatError](messages.md#event-chaterror) is an event. These paths require distinct handling.

**What the pinned core actually declares.** Neither `CRChatCmdError` nor `CEvtChatError` is a constructor in the [native index](core-index.md). A [parse rejection](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L433-L450) becomes a [command error](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L1765-L1767) on the error side. The [native envelope](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile.hs#L87-L93) carries either a result or an error, plus an optional remote host ID. The Python wrapper extracts only the inner object. [Native receive](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile.hs#L389-L405) skips terminal events and uses the same envelope for other output. The plural `chatErrors` does have a corresponding native event. Do not count the two generated singular error tags as observed callbacks or results.

## Errors

| Class | Meaning and exposed information |
| --- | --- |
| `ChatError` | Common exception base for the following API and command failures. Distinct from the similarly named T data union and CEvt event. |
| `ChatAPIError` | Holds optional `chat_error`. `error_type` reads `errorType.type` and `store_error_type` reads `storeError.type`. Missing or non-dictionary nested values yield None. `command_error` exposes the nested message only for `commandError`. |
| `ChatCommandError` | The helper received an unexpected result or an explicitly rejected alternative. Retains `response`. `response_type` reads its tag, defaulting to the empty string if absent. |
| `ContactAlreadyExistsError` | A `ChatCommandError` subtype used by the two connection helpers. The client can continue to await connection completion. |
| `ChatInitError` | Separate exception under Exception. Exposes `db_migration_error` and is outside the `ChatError` hierarchy. |

The [ChatError union](variants.md#chaterror) has three branches. Each linked union lists every alternative and connects to its complete payload.

| Branch | Required detail | Reference behavior |
| --- | --- | --- |
| [error](records.md#chaterror_error) | [77 chat errors](variants.md#chaterrortype) under `errorType` | Includes [commandError](records.md#chaterrortype_commanderror) and [noActiveUser](records.md#chaterrortype_noactiveuser). Only the active-user helper treats the latter as absence. |
| [errorStore](records.md#chaterror_errorstore) | [89 store errors](variants.md#storeerror) under `storeError` | Includes [userContactLinkNotFound](records.md#storeerror_usercontactlinknotfound), converted to absence by address lookup. |
| [errorAgent](records.md#chaterror_erroragent) | [16 agent errors](variants.md#agenterrortype) under `agentError`, agent connection ID and optional connection entity | Includes nested command, connection, SMP, notification, XFTP, file, proxy, broker and agent details. [CRITICAL](records.md#agenterrortype_critical) carries a restart suggestion. See [receive failures](client.md#receive-failures-and-diagnostics). |

The [native error type](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Controller.hs#L1492-L1499) also includes database, remote controller and remote host failures. Those three are outside the generated T union. Preserve unknown details privately and fail safely. Other failures include validation errors, missing keys, task cancellation, timeout, unsupported backend and export errors, I/O errors and native runtime errors. A single catch for `ChatError` does not handle all of these.

## Files and images

[CryptoArgs](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py#L81-L83) requires string fields `fileKey` and `fileNonce`. They are private. Local encrypted file operations differ from [transfer commands](helpers.md#messages-and-files).

| Operation | Native result and wrapper behavior |
| --- | --- |
| `chat_write_file` | Controller, path, bytes and length. Passes the buffer and C integer length directly. A JSON `result` returns `cryptoArgs`. A JSON `error` raises `RuntimeError` with `writeError` or the generic fallback. Other shapes fail. |
| `chat_encrypt_file` | Controller, source and destination paths. Same result handling as write. |
| `chat_read_file` | Path and both argument strings. Null fails. A leading status byte of zero is followed by a native unsigned 32-bit length and exactly that many bytes at offset five. One means a UTF-8 error starting at offset one. Other status values raise `RuntimeError`. Frees the returned buffer even on failure. |
| `chat_decrypt_file` | Source, key, nonce and destination. Empty string succeeds. Nonempty string raises `RuntimeError`. |
| `chat_resize_image_uri` | Input and maximum sizes must fit a C integer. Calls the optional URI export and returns a nonempty string. |
| `chat_resize_image` | Same size checks. Requests PNG with flag 1 or JPEG with 0. Decodes the returned Base64 text to bytes. |
| `resize_image` | [Three overloads](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py#L281-L304). The `ImageSize` value `IMAGE` (`image`) uses automatic format flag −1 and limit 261,120, returning bytes. `PROFILE_PREVIEW` (`profilePreview`) and `MESSAGE_PREVIEW` (`messagePreview`) return URI strings with limits 12,500 and 14,000 respectively. |

A size outside the checked integer range raises `ValueError`. An empty resize result raises `RuntimeError` for undecodable or oversize output. The file write length does not get the same explicit size check. No atomic overwrite, destination policy or interruption recovery guarantee follows from these wrappers.

[Blood callers](../guide.md#resize-an-image) receive `ResizeError.InvalidLength` for a size outside the signed 32-bit range and `ResizeError.ResizeFailed` for a failed decode or an output that cannot fit. The preset helper returns `ResizedImage.Bytes` or `ResizedImage.Uri`. The two explicit helpers return bytes or a URI directly. See [codec and resource limits](../blood-adoption.md#image-resizing).

## Native loader and installation

The module [entry point](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/__main__.py) accepts the `install` subcommand with `--backend` set to `sqlite` by default or `postgres`. Argument parsing rejects unsupported choices. Resolution success reports the directory and returns zero. Ordinary failures report to standard error and return one. This path prefetches files. Successful resolution alone does not load a working controller.

| Platform token and architecture | Library | Published backend pins |
| --- | --- | --- |
| Linux x86_64 | `libsimplex.so` | SQLite and PostgreSQL |
| Linux aarch64 | `libsimplex.so` | SQLite |
| Darwin x86_64 or arm64 | `libsimplex.dylib` | SQLite, arm64 asset named aarch64 |
| Windows win32 AMD64 or x86_64 | `libsimplex.dll` | SQLite x86_64 |

The [six archive SHA-256 values](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_version.py#L7-L16) belong to `core-7.1.3.0`. The loader builds asset names from OS, architecture and an optional PostgreSQL suffix. The [Linux x86_64 SQLite archive](../blood-adoption.md#comparison-with-the-official-core) matched its hash and its image entry points ran in isolation. The Python loader, other archives and database operations were outside this comparison.

1. A nonempty `SIMPLEX_LIBS_DIR` wins before normal platform/backend resolution. Otherwise unsupported platforms or architectures fail and PostgreSQL is restricted to Linux x86_64. Cache roots use macOS Library/Caches, Windows LOCALAPPDATA or XDG_CACHE_HOME with a home-cache fallback. Each uses a simplex-chat directory followed by release and backend.
2. A missing library triggers a download from the SimpleX library release into a sibling temporary directory. The loader uses 64 KiB chunks, a 60-second request timeout, stderr progress and a required SHA-256 match before extraction. It requires the archive's libs directory. Rename races with an existing or nonempty target are accepted only if the expected library exists there. Other errors propagate. An existing library or explicit override does not follow that download verification path.
3. `lib_for` serializes initialization with one process lock. It binds eight required chat functions, initializes the runtime and resolves the deallocator. Runtime settings include 64 MiB allocation and heap parameters, disabled runtime signal handlers and an additional non-Windows `-xn` flag. Reuse of the same backend returns the cached handle. Switching backend in-process raises `RuntimeError` even after a store closes.
4. The eight required functions are migrate, close, send, receive, write, read, encrypt and decrypt, named as above. The optional `chat_migrate_init_queue`, `chat_resize_image` and `chat_resize_image_uri` exports are resolved on demand. Missing optional exports fail their operation. Reading an uninitialized library or allocator handle fails.
5. The wrapper copies null-terminated UTF-8 results and frees the native allocation in cleanup, using UCRT on Windows and the process allocator on POSIX. Binary file reads follow the separate status layout above. Worker cancellation alone cannot demonstrate that an in-progress native operation stopped.

Vena has no dependency on this loader, foreign runtime, allocator or process-global control path. The [provider record](../feasibility.md#provider-decisions) distinguishes capabilities exercised by the library from packages reviewed only through their declarations.
