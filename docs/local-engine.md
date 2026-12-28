# Local engine and recovery

[Stage 3](../PLAN.md#3-local-engine-and-recovery) · [Evidence](compatibility.md#local-execution) · [Security providers](feasibility.md#provider-decisions)

This synchronous engine operates on disposable local data. It accepts typed inputs from the trusted application that owns the store. It has no peer, worker threads or network access. Its rows project the fields used in local queries. Use the [response decoder](../history.blood) separately for supplied SDK envelopes.

## Session ownership

The [controller](../local_engine.blood) starts with no profiles. Creating one makes it active. An application can select an existing profile with `activate`. Each change, running stop and durable reopen invalidates older sessions. The generation catches stale work within that owner. It cannot authenticate a caller or distinguish unrelated stores.

- `start` reports `Started` or `Running`. A second start preserves the existing options. An omitted file setting follows `main_app`. The flags model [effective settings](sdk-7.1.3/syntax.md#differences-to-retain) only. File workers and services remain unavailable.
- Each profile registers its own known targets. Public group, group support and each member's private thread have distinct records and queues. Registration is a trusted provisioning action. Group membership and role verification belong to Stage 7.
- `previews` returns healthy previews, newest first. When a registered target is unavailable, the list is incomplete and a separate `PreviewErrors` event identifies the affected targets. This models the two [native outcomes](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L708-L749). A full 64-event queue rejects the request. Changing profiles clears transient events.
- One receiver can poll at a time. A live lease prevents switching and closing. End it and retry. Successful shutdown clears transient events, retaining durable queues. These [controller checks](../local_engine_tests.blood) exercise synchronous polling. Blocking sockets and cancellation have [separate probe evidence](feasibility.md#stage-2-results).

## History selection

The [query engine](../local_history.blood) requires a current session and the exact registered scope. The [matrix](../local_history_tests.blood) uses five rows inserted out of order and IDs shared across all five targets.

| Request | Selection |
| --- | --- |
| Last | Return up to the requested number of matching rows in chronological order. |
| Before or after | Resolve an anchor inside the conversation. Exclude it and take the closest matching neighbors on the requested side. |
| Around | Include the anchor even if it fails the filter. Take up to the requested count on each side. Count zero still returns the anchor. |
| Initial | With unread rows, pivot on the last viewed row or the first unread row. Notes use the first unread row. With no unread rows, return the last page. |

[Direct chats](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L1243-L1370) and [notes](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L1832-L1937) use creation time. [Group scopes](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L1464-L1610) use item time. Signed microseconds represent time and item ID breaks ties. Around and initial return navigation and statistics. Other page modes return zeroed statistics with absent navigation. Vena keeps anchors and totals inside the requested scope, including where [native aggregate queries](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Store/Messages.hs#L1680-L1785) span a group. A missing private thread fails closed.

Link filtering uses the stored link flag. Search supports ASCII case folding, `%` for a sequence and `_` for one Unicode scalar. Vena rejects a nonempty search with initial paging and content filters on support threads. A query charges text and pattern bytes plus wildcard steps against a budget of 16,777,216. The [request limits](compatibility.md#offline-history) still apply.

For [member support](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L722-L749), the last uninterrupted run of unread items from that member on the **returned page** sets the new attention count. A zero run clears it. Missing support data stays absent. The result carries the scoped group and member IDs, attention and change flag. Reading the page leaves item read markers intact. `mark_read` checks all IDs before mutation and rejects [note targets](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L1326-L1351). Local deletion and clearing refuse outstanding work. No peer deletion occurs.

## Protected recovery

Use [LocalStore](../local_store.blood) with a private, trusted directory on a local volume. The application supplies and protects a random 32-byte key and stable store ID. It controls the transaction callback and must confine its changes to the provided engine. External side effects cannot be rolled back.

1. Acquire the advisory lock on `vena.owner` before reading `vena.snapshot`. `Create` requires absence, `Existing` requires a current snapshot and `Migrate` allows conversion from Vena schema 1 to 2. Migration preserves rows and adds empty work queues. A newer schema fails closed.
2. Bound the file to 16 MiB. Authenticate the encrypted snapshot before decoding its schema, profiles, rows or queue. AES-256-GCM uses a fresh 12-byte nonce per write and binds the format domain and store ID as associated data. Validate the decoded state. Persist a new generation on reopen.
3. Apply the callback to a candidate copy. An error discards its changes. For a changed durable state, validate and publish one staged snapshot covering both chat and agent data before releasing the result. An ambiguous rename or directory sync failure suspends transactions. End any lease, close, reopen and inspect pending IDs before retrying.
4. Close stops the engine first. `Retry` returns ownership on a refused stop or unlock failure. `CloseFailed` reports an error after the descriptor was consumed. Never reuse that descriptor. `release` is emergency cleanup. The store wipes its secret and temporary plaintext buffers. Decoded fields and allocator copies can remain in memory.

Limits are 32 profiles and 512 conversations per store, 100,000 rows and 256 pending items per conversation, and 65,536 bytes per text or work payload. A pending ID is unique within the conversation and queue direction. Identical retries are idempotent while pending. Conflicting reuse fails. Acknowledgment removes pending work. The queue alone cannot deduplicate a replay after acknowledgment.

The [store tests](../local_store_tests.blood) cover wrong keys, wrong store IDs, contention, failed stop, retry, stale sessions, tampering, truncation, rollback, migration and actual file reopen. The simulated disk exercises 16 crash outcomes after success and before and after each of five mutating operations. Recovery must preserve the successful batch or, after interruption, one whole version. The batch changes attention, a read marker, a row and an inbox acknowledgment while retaining an outbox entry.

This implementation rewrites the full snapshot. Throughput, malicious rollback resistance, key management, real power loss and the official database backends remain open. Windows directory sync has [platform limits](feasibility.md#run-the-probes). The [pinned compiler](https://github.com/anomalyco/blood/releases/tag/v0.0.25) warns against production cryptography.
