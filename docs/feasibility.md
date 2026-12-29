# Blood capabilities and provider gaps

[Stage 2](../PLAN.md#2-blood-dependencies) · [Audit results](compatibility.md#implementation-audit) · [Local recovery](local-engine.md#protected-recovery) · [Stage 4 hold](relay.md#live-prerequisites)

The December 29, 2026 check found [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26), published December 28. The [latest release](https://github.com/anomalyco/blood/releases/latest) and [release history](https://github.com/anomalyco/blood/releases) both showed 0.0.26 at the latest check. The [library](../package.blood) and [probes](../probes/package.blood) still pin [0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25). The Windows compiler reported `02fef4fd` and store vintage `e480e909`. Debian under WSL reported the same vintage. Both production manifests grant no host capabilities. The root uses the first-party [regex package](#message-filter-dependency).

The new release changes shorthand field patterns, tightens `for` bindings and changes some standard APIs and the regex reader. A separate upgrade would need a pin and dependency review, a refreshed regex lock and fresh Windows and Linux runs of the parsing, filter, migration, interruption and probe cases. The group profile work uses existing JSON and [Unicode property matching](#message-filter-dependency) on the pin. Mixed messages use the pinned JSON and byte APIs. No upgrade was needed.

The 0.0.26 [crypto manifest](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/crypto/package.blood) offers an opt-in Blood provider with no default implementation or host grants. Both it and [TLS](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/tls/package.blood) carry explicit warnings against production use. The [OpenSSL backend](https://github.com/anomalyco/blood/blob/v0.0.26/pkg/tls/openssl/package.blood) is Linux-only and requires a C shim, which excludes it under the [Blood-only rule](../AGENTS.md#blood-only). This source check provides no new live transport evidence.

## Stage 2 results

Five opt-in tests passed on Windows x64 and Debian x64 under WSL on the same host. Both packages passed check and lint on each target. Two tests exercise loopback or scheduling and three exercise storage. History decoding belongs to the root suite. The two storage suites have separate snapshot layouts and separate simulated failure runs.

| Boundary | Exercise and observed outcome | What remains open |
| --- | --- | --- |
| [History decoding](compatibility.md#offline-history) | The root suite exercised exact IDs, optional navigation, malformed and duplicate fields, scope conflicts, unknown tags, nesting and input bounds. Vena's own store returned local pages after reopen. | Full nested type validation and results from an official controller. |
| [TCP](../probes/transport_tests.blood) | Bound only IPv4 loopback on an OS-selected port. Two separately received bytes formed the expected sequence. A stalled read reported cancellation, the timeout returned and a later byte arrived through the same socket. All three descriptors closed on exit. | Negotiation, authenticated relay identity, real network loss and reconnect. |
| [Scheduling](../probes/transport_tests.blood) | A capacity-one channel kept its pending item while a blocked send woke on cancellation. An idle receive woke too. A fresh send and receive succeeded after cancellation. | Integrated shutdown under load, slow subscribers and failed controller stop. |
| [File ownership](../probes/storage_tests.blood) | With one exclusive lock held, another independently opened handle reported `WouldBlock`. After close it acquired the lock. | Cross-process and multi-host ownership. Use a separate lock file so atomic replacement cannot move the lock to an obsolete file. |
| [Encrypted snapshot](../probes/storage_tests.blood) | A random disposable key protected synthetic numeric rows via the standard AES-GCM provider. Reopening after an aborted replacement returned version 1. A committed migration retained exact row IDs in version 2. A later schema was refused. Bounded reads handled zero, short and excessive counts. Wrong associated data and modified ciphertext released no plaintext. | The key and nonces lived only in the test. The probe does not solve key custody, rollback across restarts, multi-record transactions or backend parity. |
| [Simulated failure](../probes/storage_tests.blood) | A separate simulated disk tested atomic publication before and after five mutating operations and after success, with 16 outcomes each. All 176 recoveries contained a complete old or new snapshot. | Physical power loss and filesystem-specific durability remain unverified. |

The cancellation assertions check that the waiting task woke and that later work succeeded. The migration probe decodes, transforms, reopens and queries rows. The simulated disk records the number of mutating operations. A separate temporary Blood check during Stage 2 matched [NIST GCM-AES256 example 1, pages 21–22](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_GCM.pdf#page=21) on both targets. That historical check is outside the five committed probes.

## What the library uses

[LocalStore](../src/engine/local_store.blood) now holds an exclusive lock on a separate owner file. It authenticates the snapshot with a caller-owned key and store ID, checks the schema, advances the generation on reopen and stages durable changes together. [Store tests](../src/engine/local_store_tests.blood) cover contention, migration, interrupted writes, stale sessions and a refused stop. The [client dispatcher](../src/client/client_dispatch.blood) is synchronous. The isolated scheduler and socket tests do not create a library receive loop.

## Run the probes

Run the following commands from `probes` with the pinned compiler. On Windows, the repository-local compiler path from there is `..\.tools\blood-0.0.25\bin\blood.exe`.

```text
blood test --engine native
blood check
blood lint
```

The root suite excludes the nested package. The [root manifest](../package.blood) grants tests `Fs`, `Env`, `Random` and `Scheduler`. The scheduler runs the [expiry worker](../src/messages/direct/expiry_worker_tests.blood) on native tasks with a fixed clock so tests can cancel a waiting task and join it. Neither production manifest grants host capabilities. Only the probe tests also have `Net`. The listener binds IPv4 loopback on a system-selected port. The probes use disposable files or a simulated disk.

To inspect the underlying behavior, use `blood show std.sys.AtomicFile.commit_durable_staged std.os.sync_dir_bytes`, `blood guide concurrency` and `blood map std.crypto --sig`. The pinned Windows directory sync returns after checking the path. The POSIX implementation attempts directory sync but tolerates some unsupported-operation errors. A failure after rename can mean the new snapshot was published. Reopen and reconcile before retrying. Keep the lock while doing so.

## Message filter dependency

The [root manifest](../package.blood) uses `Dep { name: "regex", source: .Blood }`. [package.lock](../package.lock) fixes the [v0.0.25 source](https://github.com/anomalyco/blood/tree/427981f4d5a53da52eaa1f70b75170bd23c2de46/pkg/regex) and content digest. The package reports version `0.1.0`. Inspection of the cached package found 73 Blood files and one README. Its [manifest](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/regex/package.blood) lists `verify` only for its own tests. `blood pkg info regex` reported no runtime dependencies, no host capabilities and FFI disabled. No foreign build or callback grant was added. The probe package remains separate.

Use `blood pkg fetch` on a clean cache, then `blood pkg fetch --offline` to verify the local dependency. The Windows and Debian runs used the same lock. [Filter tests](../src/client/client_pattern_tests.blood) use the non-backtracking `regex.Matcher.compile` and `regex.is_match` with Unicode character properties enabled. An isolated check also matched Arabic-Indic digits and a substring after a Greek prefix on both platforms. A compiled expression is limited to 4,096 input bytes. The matcher can reject unsupported constructs. Full equivalence to Python's regular expressions is unverified.

## Provider decisions

The [pinned chat core](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/cabal.project#L21-L24) selects SimpleXMQ `71179c4d4e96893fbddc25770d279a0f52fc41f7`. The table uses those protocol sources and the tagged Blood package declarations. No protocol or storage dependency was added.

| Capability | Evidence and decision |
| --- | --- |
| Protected storage | The [experimental store](local-engine.md#protected-recovery) uses `std.sys.Random`, a linear `std.crypto.Secret`, authenticated encryption and staged file replacement. A successful synthetic reopen establishes local recovery. Key custody, rollback defense and production security review remain open. |
| SQLite and PostgreSQL | [bsqlite](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/bsqlite/package.blood) declares no runtime dependency. Its [Windows lock and WAL limits](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/bsqlite/README.md#L48-L60) need separate tests. Keep the nested C ABI package out. [pg](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/pg/package.blood) depends on [tls](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/tls/package.blood) and [tls.io](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/tls/io/package.blood), which itself depends on tls. These manifests declare no FFI or callbacks. Neither backend was integrated or exercised. Verify protected storage, dependency source, transactions and reopen per [platform](sdk-7.1.3/native.md#native-loader-and-installation) before claiming support. |
| Relay transport | [SMP transport](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/simplex-messaging.md#L1645-L1653) requires the specified TLS 1.3 suite, Ed25519, X25519, router chain checks and no resumption. [Blood TLS](https://github.com/anomalyco/blood/blob/v0.0.25/pkg/tls/README.md#L16-L33) documents the relevant algorithms. The required router fingerprint checks and [session binding](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/simplex-messaging.md#L1756) have no verified implementation here. Verify both against a disposable official relay before claiming Stage 4. |
| Message protection | [SMP](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/simplex-messaging.md#L393-L411) specifies NaCl crypto_box. The [agent](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/agent-protocol.md#L507-L520) includes X448 and SNTRUP761 parameters. The pinned standard library exposes X25519, Ed25519, SHA-512, HKDF and AES-GCM. The inspected map provides no XSalsa20-Poly1305, X448 or SNTRUP761 implementation. Require compatible Blood providers and protocol vectors for each applicable version. Keep direct and group delivery unavailable until then. |
| Files | [XFTP](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/xftp.md#L255-L265) specifies secret_box file protection and [transport binding](https://github.com/simplex-chat/simplexmq/blob/71179c4d4e96893fbddc25770d279a0f52fc41f7/protocol/xftp.md#L374). SHA-512 alone cannot establish file interoperability. Verify the format and authenticated transfer independently at Stage 8. |

Before production, require reviewed providers and independent review of the integrated client. Keep provider availability, protocol interoperability and review status separate.
