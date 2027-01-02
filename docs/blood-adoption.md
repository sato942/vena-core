# Blood capability adoption

[Upgrade rules](../AGENTS.md#adopt-every-applicable-blood-capability) · [Pinned SimpleX scope](sdk-7.1.3/README.md#source-identity) · [Build evidence](compatibility.md#implementation-audit) · [Work in order](#work-in-order)

**2 January 2027 · Blood 0.0.27 through 0.0.30.** The [0.0.30 upgrade](#blood-0030) changes compiler checks and the dependency lock. The SDK resizes PNG and JPEG images, limits optional filter compilation, validates stored signing keys and uses the new type and collection APIs. All 24 lexicon findings are resolved. Both native modes passed on Windows and Debian. The [pinned image comparison](#comparison-with-the-official-core) matched all 120 cases. [Live interoperability](relay.md#live-prerequisites) remains unverified.

## Release evidence

The table pairs each official release with its migration sheet, counts from the published signature diff, the Vena source inspected and the locked Blood commit for `regex` 0.1.0. Counts describe all Blood packages. Each release has changes outside this SDK.

| Release and date in UTC | Migration sheet | Removed / changed / added | Vena version inspected | Regex revision |
| --- | --- | --- | --- | --- |
| [0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27) · 30 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.27/UPGRADE.md) | [41 / 297 / 757](https://github.com/anomalyco/blood/releases/download/v0.0.27/api-diff.txt) | [3edfe9f](https://github.com/sato942/vena-core/commit/3edfe9f) | `635fdfc3b31d` |
| [0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) · 30 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.28/UPGRADE.md) | [4 / 3 / 47](https://github.com/anomalyco/blood/releases/download/v0.0.28/api-diff.txt) | [2543ae8](https://github.com/sato942/vena-core/commit/2543ae8) | `c3b7430d145e` |
| [0.0.29](https://github.com/anomalyco/blood/releases/tag/v0.0.29) · 31 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.29/UPGRADE.md) | [193 / 182 / 545](https://github.com/anomalyco/blood/releases/download/v0.0.29/api-diff.txt) | Upgrade from [23dd5a7](https://github.com/sato942/vena-core/commit/23dd5a7) | `e81cbcb1b714` |
| [0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) · 1 Jan 2027 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.30/UPGRADE.md) | [0 / 0 / 0](https://github.com/anomalyco/blood/releases/download/v0.0.30/api-diff.txt) | Upgrade from [6f9f1d0](https://github.com/sato942/vena-core/commit/6f9f1d0) | `c28f09053cb2` |

All eight migration and diff files matched their published SHA-256 values. SDK and probe pins matched each release at the corresponding snapshot. The [current lock](../package.lock) selects first-party `image` and `regex` 0.1.0 at the same 0.0.30 commit. Neither brings in a runtime dependency. The [probes](../probes/package.blood) have no package dependencies. Production grants remain empty.

The [earlier results](compatibility.md#earlier-results) record the original migrations. On the updated tree, [native verification](compatibility.md#implementation-audit) passed 2,228 SDK tests, 2,190 isolated tests, six examples and five probes in each mode on each platform. Debian also passed the full suite under AddressSanitizer. The [earlier Windows refusals](compatibility.md#windows-test-runner) did not recur. A [fresh store](../handover.md#compiler-upgrade) passed from the previous Windows build to the current Debian build and back. All data was synthetic. The [schema 54 upgrade](local-engine.md#conversion-to-schema-54) uses the same compiler on both sides. It changes the Vena store version independently of Blood’s compiler store.

## Changes since the original migrations

### Supplied keys

Both the [0.0.27 skill](https://github.com/anomalyco/blood/blob/v0.0.27/skills/blood/SKILL.md#L127) and [0.0.28 skill](https://github.com/anomalyco/blood/blob/v0.0.28/skills/blood/SKILL.md#L127) warned about unseeded hash tables. A search for `Map`, `Set` and `OrderedMap` types or constructors matched 51 source files at `3edfe9f` and 67 at `2543ae8`. These counts measure use across files. They do not establish which individual inputs were untrusted.

**Closed in [23dd5a7](https://github.com/sato942/vena-core/commit/23dd5a7).** The [ordered indexes](compatibility.md#supplied-keys-and-duplicate-batches) avoid hashing supplied keys without a new randomness grant. No matching unseeded use remains in the SDK or probes. Retain the input vectors wherever order matters. Check future updates for new input-keyed tables and rerun the duplicate, replay, large-input and recovery cases.

### Image resizing

**Implemented.** Blood 0.0.27 added `image.resample_region`, `image.crop` and DIB decoding. The [pinned SDK](sdk-7.1.3/native.md#files-and-images) needs aspect-preserving resizing of PNG and JPEG. The [Blood implementation](../src/files/image_resize.blood) keeps the full frame and restricts input formats. Existing [supplied previews](../src/files/attachment_content.blood) and [profile prefixes](../src/client/client_utilities.blood) still have their own checks.

The [image manifest](https://github.com/anomalyco/blood/blob/v0.0.30/pkg/image/package.blood) declares no runtime grants or native provider. Three identical Blood tests passed in a separate native development package on Debian **on each of 0.0.27, 0.0.28 and 0.0.29**. Each lock selected `image` 0.1.0 at the corresponding release commit above.

| Synthetic check | Observed result |
| --- | --- |
| Malformed bytes | Decode failed. |
| Two-pixel transparent PNG | A one-pixel cap refused the image. A two-pixel cap preserved the original RGBA bytes. Cropping and resampling the opaque pixel agreed. |
| Opaque 2×2 input | Full-frame bicubic resampling produced a 1×1 thumbnail that encoded at JPEG quality 65 and decoded to one RGBA pixel. |

The [SDK wrappers](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/core.py#L264-L318) and [native entry points](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile/File.hs#L192-L209) define the public behavior. The [guide](guide.md#resize-an-image) shows how to call the Blood equivalents.

| Operation | Implemented behavior |
| --- | --- |
| `chat_resize_image` and `chat_resize_image_uri` | Both enforce signed C integer bounds and the requested maximum. The byte API takes an explicit format. The URI API chooses automatically. `InvalidLength` distinguishes a range error from a `ResizeFailed` decode or fit failure. |
| `resize_image(IMAGE)` | Returns at most 261,120 bytes. Nonopaque pixels select PNG and fully opaque input selects JPEG. |
| `resize_image(PROFILE_PREVIEW)` and `resize_image(MESSAGE_PREVIEW)` | The complete data URI including `image/jpg` or `image/png` and padded Base64 fits 12,500 or 14,000 bytes respectively. |

The pinned core defines [PNG/JPEG admission, orientation and colour profile handling](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image.hs#L51-L114), [size and quality search](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image.hs#L216-L326), [scaling and sharpening](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image.hs#L331-L358) and [URI spelling](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image.hs#L455-L461).

[Input checks and scaling](../src/files/image_scale.blood) inspect dimensions before decoding. The JPEG ceiling is 268,435,456 pixels. PNG allows up to 67,108,864 pixels and 16,384 per side. [Blood codecs](https://github.com/anomalyco/blood/blob/v0.0.30/pkg/image/README.md) may enforce tighter limits. The SDK halves large dimensions to fit 4,320 per side, uses reduced JPEG decoding where possible and applies all eight EXIF orientations.

[Metadata handling](../src/files/image_metadata.blood) limits optional profile data to 1 MiB. If the RGB primaries match Display P3 within two fixed-point units, the SDK can emit the [pinned 480-byte profile](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image/DisplayP3-v4.icc) from [CC0 Compact ICC Profiles](https://github.com/saucecontrol/Compact-ICC-Profiles). This requires a budget of at least ten times the profile length, counting 640 bytes for Base64. The final size check includes the entire encoded result. No arbitrary source profile or EXIF block is copied.

[Catmull-Rom filtering](../src/files/image_filter.blood) keeps the horizontal pass in single precision and clamps the edges. For PNG, Vena premultiplies colour by alpha before scaling, sharpens with a five-tap kernel and restores straight alpha afterward. The encoder compares unfiltered and adaptive RGBA rows with [bounded DEFLATE compression](../src/files/image_deflate.blood). The [JPEG encoder](../src/files/image_jpeg.blood) uses 4:2:0 sampling, [coefficient selection](../src/files/image_quantize.blood) and [progressive scans](../src/files/image_progressive.blood) with [per-scan Huffman tables](../src/files/image_scans.blood). These choices affect the size and quality that fit a given budget.

#### Comparison with the official core

**1 January 2027 · 120 of 120 cases matched.** Vena on Windows and Debian produced 78 identical binary images, 29 identical complete data URIs and the same 13 rejections as the Linux x86_64 SimpleX core. The 34 synthetic inputs covered opaque and transparent pixels, noisy portraits, narrow images, gradients, clipped highlights, 16-bit PNG, all eight JPEG orientations, Display P3, malformed data, unsupported GIF and the 16,384-pixel side limit. Both native modes on both hosts reproduced the 0.0.29 comparison byte for byte on Blood 0.0.30 using the saved inputs and official in-memory results.

The [official Linux archive](https://github.com/simplex-chat/simplex-chat-libs/releases/download/core-7.1.3.0/simplex-chat-libs-linux-x86_64.zip) matched the [SDK pin](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/_version.py#L7-L16) for `core-7.1.3.0` (SHA-256 `12b6ea97c64a5ea53a66f47e827dc8c0d6bc767fd44b22aab47786ac90e91d01`). The library ran in a separate process under GDB. Its [file and memory entry points](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Mobile/File.hs#L147-L209) share the same resize functions after input loading. The SDK build and tests remain Blood-only.

For each of the 120 input and budget combinations, the memory and file entry points returned identical results. The byte calls (`chat_resize_image` and `chat_resize_image_file`) used forced PNG in 47 cases, forced JPEG in 30 and automatic format in eight. Vena matched the images after decoding the native Base64. The 35 preview cases matched the complete strings returned by `chat_resize_image_uri` and `chat_resize_image_file_uri`, including MIME spelling and padding. An empty native result counted as a rejection. [Regression tests](../src/files/image_resize_tests.blood) check representative sizes, dimensions and CRC-32 values from those results. The external comparison used full byte equality.

| Input and budget | Before the fix at `df6628b` | Official core and updated Vena |
| --- | --- | --- |
| Translucent 1×1 PNG, 70 bytes or 118 URI characters | Accepted both | Rejected both. Minimums are 73 bytes and 122 characters for this input. |
| Opaque 1×1 JPEG, 630 bytes | Rejected | 332 bytes |
| Display P3 PNG, 4,800 bytes | 409 bytes | 418 bytes with the canonical profile |
| Opaque 64×48 gradient, 1,000 JPEG bytes | 22×17, 811 bytes | 64×48, 997 bytes |
| 11×7 noise with varying alpha, 185 PNG bytes | 7×4, 184 bytes with 86 differing channel values | 7×4, 184 bytes with identical pixels |
| Half-transparent 240×360 portrait, 14,000 URI characters | 54×81, 10,339 PNG bytes | 52×78, 10,459 PNG bytes |
| Opaque 256×160 noise, 11,000 JPEG bytes | 190×119, 10,704 bytes | 216×135, 10,884 bytes |

The first 69 comparisons found three disagreements on acceptance and ten on dimensions. The next 30 exercised adjacent size limits, including a 1,000-byte JPEG that must fit at 77×48. The final 21 included fully transparent 1×1 and 3×3 PNGs where matching pixels alone missed a difference in compression. These results apply to the sampled inputs and the pinned Linux library. They leave other decoder limits, other core builds, the Python loader and peer transfers unverified.

To reproduce the first boundary, decode the following input as standard Base64 and pass the resulting 70 bytes to `chat_resize_image_uri`. A budget of 121 fails. At 122 the entire second line is the expected output.

```text
iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR4nGNgZGJuAAAAlQCHE8j2iQAAAABJRU5ErkJggg==
data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAAEElEQVR42gEFAPr/AAECA4AAlQCH7x1qIQAAAABJRU5ErkJggg==
```

### Lint review

0.0.27 made lexicon advice opt-in, 0.0.28 extended naming checks and 0.0.29 included private functions in the boolean flag rule. In a disposable copy of each package, enable `{"lexicon":true}` in `blood-lint.json` alongside any existing settings and run `blood --frozen lint` after fetching dependencies. Retain the regular lint run separately.

| Source and matching compiler | Original SDK advice | Original probe advice |
| --- | --- | --- |
| 0.0.27 and 0.0.28 | One each, [HistoryErrorKind.Other](../src/engine/history.blood) | 0 each |
| 0.0.29 | 21 private functions with several booleans, two `None` variants and the same `Other` | 0 |
| 0.0.30 | None on the migrated source | 0 |

**Results on 0.0.29 and 0.0.30.** Both the default and opt-in lint passes returned zero findings for the SDK and probes on Windows and Debian. No rule was suppressed. In 0.0.29, three [source names changed](guide.md#compatibility-notes-for-existing-callers) to [GroupNotifications.Muted](../src/groups/invitations/invitation_policy.blood), [MemberMessage.NoMessage](../src/groups/member_contacts/member_message.blood) and [HistoryErrorKind.UnrecognizedTag](../src/engine/history.blood). A [round-trip test](../src/groups/invitations/named_join_tests.blood) verifies the stored `"None"` spelling. The wire spelling remains `"none"`.

All 21 private functions now group options by name, use a mode for exclusive choices or drop redundant flags. This includes [project_attachment](../src/files/attachment_content.blood), [release_file_rows](../src/files/file_journal.blood), [complete_receive_transfer](../src/files/transfer_records.blood) and the 18 functions below. The full suite includes rejection and interrupted publication cases.

| Area | Functions |
| --- | --- |
| Commands, connections and notices | `raw_link_name`, `connection_profile`, `pending_connection`, `check_prepared_members`, `item_connection_notice` |
| Profiles and invitations | `profile_fields`, `validate_group_fields`, `named_join_text` |
| Direct messages and edits | `direct_deletion_entry`, `check_reaction_review`, `check_live_media_actor`, `check_live_media_contact`, `ordered_versions` |
| Groups, forwarding and previews | `group_observations`, `composed_group_text`, `incoming_group_body`, `item_preview`, `batch_link_previews` |

## Which helpers preserve SDK behavior

The path comparison passed on 0.0.27 through 0.0.29. The query, decoding and regex comparisons used 0.0.29. [Unicode tests](../src/groups/group_names_tests.blood) now verify composition and decomposition by encoding the resulting scalars with `push_char`.

| Capability | Evidence and decision |
| --- | --- |
| 0.0.27 Windows paths | `std.path.anchor_in` accepted `c:photo.jpg` under `C:\out` on 0.0.27 through 0.0.29. The current [file destination checks](../src/files/file_actions.blood) reject that leaf. Keep the explicit leaf and owner checks. 0.0.29 case folding in `relative_in` cannot verify file identity. |
| 0.0.27 Unicode 18 and regex | [Group names](../src/groups/group_names.blood) preserve both é and e followed by U+0301 as distinct spellings. Tests check mark kind, combining class, leading marks, marks after punctuation and spaces, and a 50-scalar name using 100 UTF-16 units. [Mention offsets](../src/messages/mentions/mention_offsets.blood) retain their existing units. The PCRE script extension switch belongs to a different matcher. |
| 0.0.29 text lengths | For `a🌙`, UTF-16 gives 3 units, Unicode gives 2 scalars and UTF-8 gives 5 bytes. Use `utf16_count` only for an explicitly UTF-16 field. |
| 0.0.29 queries and numbers | `QueryParams.parse` kept both names in `v=1&%76=2` after decoding and accepted bare keys and empty segments. [Invitation parsing](../src/relay/invitation_uri.blood) refused them. Keep the 16-field cap and allowlist. `parse_u64_bytes` accepted `+01`. Invitations rejected it and [raw IDs](../src/commands/raw_commands.blood) rejected `01`. Raw decimal IDs now use the byte parser with independent canonical digit and signed-range checks. Invitation escaping stays intact. |
| 0.0.29 Base64 and JSON | `base64_decoded_len` returned 3 for `!!!!` while strict decoding rejected it. Use length only as a preflight. Keep strict decoding for previews, [links](../src/groups/links/group_link_results.blood) and [channels](../src/channels/channel_metadata.blood). `Cursor.depth` cannot replace [recursive duplicate-key checks](../src/engine/history.blood) or the [16-level custom data limit](../src/chats/custom_fields.blood). |
| 0.0.29 regex costs | [Caller filters](../src/client/message_pattern.blood) now accept optional `MessageFilter.max_pattern_ops` with `text_pattern`. The default bounded matcher and both 4,096-byte limits remain. [Tests](../src/client/client_pattern_search_tests.blood) exercise `Parsed.node_cost` and `Matcher.op_count` on counted runs, alternatives and translated Unicode. A budget of 2 refused `^(ab){12}$` where the default accepted it. A matcher cost of zero alone cannot establish that compilation was free. |

## Other release decisions

| Release and area | Current decision and evidence needed |
| --- | --- |
| 0.0.27 ownership and services | The compiler enforces clone requirements, ownership, fork scopes and grant sources. Review [worker cancellation](../src/engine/worker_shutdown_tests.blood) and [storage simulation](../probes/storage_tests.blood) on updates. No boxed linear payload or custom service needs `Box.into_inner` or default operation arguments today. |
| 0.0.28 compiler and testing | All four removals concerned OpenSSL. The three changed signatures concerned UI. None of the 47 additions was in `std` or `regex`. The compiler's selection and store changes apply automatically. Seeded VM simulation applies to `verify` trials. Current native interruption cases use explicit cut points. Revisit simulation for a reproducible scheduler case. No CLI output path uses `cli.report`. |
| 0.0.29 public types | `@sealed` protects [Receiver](../src/engine/local_engine.blood), [ClientEvent](../src/client/client_events.blood) and [PendingTextBatch](../src/messages/direct/text_batch.blood). A separate consumer obtained a receiver through the API. Direct construction, event update and batch destructuring were rejected. [History requests](../src/engine/history.blood) and pending items remain caller-built. |
| 0.0.29 collections | [Roster](../src/groups/roster_reads.blood) and [support](../src/groups/support/support_review.blood) now use `Vec.sorted_by_key` for member IDs. Ties retain input order. A Windows check on 2,048 reversed entries with repeated IDs found equal output and one allocation each, 16,392 bytes for `sort_by` and 32,776 for `sorted_by_key`. This costs extra scratch space. [History](../src/engine/local_history.blood) retains its tie-breakers. `Option.view_of` borrows pattern text, `std.slice.last` reads the oldest [version](../src/messages/edits/direct_versions.blood), and `BTreeMap.into_values` orders JPEG profile segments. |
| 0.0.29 tooling and runtime | Both stores were reloaded. `blood pkg graph` and the optional lint pass now form part of review. Scoped workspace checks do not combine these two packages. The [probes](feasibility.md#run-the-probes) use virtual files and loopback. There is no raw descriptor bridge or direct poller to migrate. Compiler, allocator, regex, hash and Base64 optimizations need no SDK switch. Measure before claiming a speedup. |
| 0.0.29 tests | `std.test.assert_ne` compares synthetic Unicode spellings. Avoid printing sensitive data and preserve deterministic cancellation tests. `wait_until` needs a clock. Use `std.Log.Sim` for leak checks if a logging path is added. The SDK has no logging requirement. |
| 0.0.27–0.0.29 databases | SQLite oracle, FTS, WAL, writer and reopen changes warrant a new [provider comparison](feasibility.md#provider-decisions) when storage work resumes. Verify exclusive ownership, protection, rollback and interrupted recovery on both systems. PostgreSQL IPv6 dialing does not establish backend compatibility. |
| 0.0.27–0.0.29 security and transport | Explicit TLS and crypto services, AWS-LC replacing OpenSSL, group selection and RSA/ECDSA support leave the [relay requirements](relay.md#live-prerequisites) open. AWS-LC uses native code. Disabled providers do not implement the missing operations. Offline validation now uses `ed25519_public_key_valid` on stored signing keys in [sender](../src/relay/smp_sender.blood) and [receiver](../src/relay/smp_receiver.blood) state. Tests reject zero keys and check synthetic recovery. Identity binding and key agreement stay separate. |
| All four releases, outside current use | No pinned SDK operation requires a UI toolkit, fonts, audio synthesis, document rendering, telemetry exports, MCP, gRPC, a web server, S3 signing or a new archive format. Likewise there is no requirement for a C bridge, host installer, hot reload, raw SIMD or a new target ABI. Revisit when a pinned operation needs one. |

## Blood 0.0.30

[Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) was published on 1 January 2027 at 02:42 UTC. The [tag comparison](https://github.com/anomalyco/blood/compare/v0.0.29...v0.0.30) and [migration rules](https://github.com/anomalyco/blood/blob/v0.0.30/releases/migrations/to-0.0.30.blood) show no public signature changes or automatic symbol rewrites. The [SDK and probe upgrade](feasibility.md#blood-capabilities-and-provider-gaps) picks up the compiler fixes. Both locked packages have identical content hashes across the two tags. No SDK operation, wire format or caller migration changed.

On 2 January 2027 in Dubai, the latest compiler was still 0.0.30. The separate [bwc 0.1.0 tag](https://github.com/anomalyco/blood/blob/bwc-v0.1.0/apps/bwc/README.md) covers the command-line word counter. It changes neither compiler pin nor the locked SDK packages.

| Change | Application to Vena and evidence |
| --- | --- |
| [Borrow lifetimes](https://github.com/anomalyco/blood/blob/v0.0.30/compiler/own/rebind_slot_loan_tests.blood) | Vena's [bot menu](../src/client/bot_profile.blood) builds an owned buffer. The [image filter](../src/files/image_filter.blood) reads source samples into separate rows. Both compile under the tighter rules. In disposable checks, a sibling argument rebinding a borrowed buffer failed with `live_view`, and returning a view of a local buffer header failed with `view_escapes`. Using a separate local and borrowing directly from the input passed. |
| Constant layout during incremental builds | In a Windows development build, a disposable copy of [AttachmentLimits](../src/files/file_journal.blood) preserved a 33-byte file limit and a 65,536-byte preview limit after reordering its fields and rebuilding the unchanged consumer. The [JPEG tables](../src/files/image_jpeg.blood) and [PNG tables](../src/files/image_deflate.blood) also passed the [120 image cases](#comparison-with-the-official-core). |
| Checkout pin and toolchain | The [upgrade guide](https://github.com/anomalyco/blood/blob/v0.0.30/docs/guide/upgrading.md) requires an explicit compiler for an older trusted pin. Both packages now select 0.0.30 without an override. Windows and Debian x64 passed the [full verification](compatibility.md#implementation-audit). The [arm64 Clang floor](guide.md#setup-notes), Mach-O scratch linking and iOS workflow changes do not establish support for those targets. |
| Package fixes | Neither package depends on `grammar`, `grpc`, `tar`, `walk` or `otel`. The tag-dispatch limits, reactor buffer compaction, ordered archive lookup, glob scanning and telemetry version stamp therefore require no SDK changes. [Message filters](../src/client/message_pattern.blood) use the unchanged `regex` package. |
| Security and live integration | This release adds no [missing relay capability](../PLAN.md#stage-4-blood-dependencies). The pre-alpha crypto and TLS warning still applies. No live traffic or production credentials were used. |

## Work in order

1. Keep [sent](independent.md#quoted-text-in-ordinary-groups) and [received](independent.md#receiving-quoted-group-text) group replies, [sender deletion](independent.md#deleting-sent-group-text), [ordinary group reactions](independent.md#reactions-to-ordinary-group-text), [web link reactions](independent.md#reactions-to-ordinary-group-web-links), [member list checks](independent.md#group-reaction-member-lists), [attachment reactions](independent.md#reactions-to-ordinary-group-attachments) and [message shortcuts](independent.md#message-shortcuts) in the compiler comparison. The [independent queue](../PLAN.md#next-change) moves from [file and image shortcuts](independent.md#file-and-image-shortcuts), [file ID sends](independent.md#forwarding-by-file-id), [scoped history](independent.md#scoped-history-shortcuts), [item details](independent.md#item-details-by-message-prefix), [chat lists](independent.md#chat-lists-and-shortcuts), [chat content types](independent.md#chat-content-types), [cross-chat history](independent.md#cross-chat-history), [item lookup by ID](independent.md#item-lookup-by-id), [contact requests by name](independent.md#contact-requests-by-name), [profile and image reads](independent.md#profile-and-image-reads), [bot command shortcuts](independent.md#bot-command-shortcuts), [user feature shortcuts](independent.md#user-feature-shortcuts), [contact feature shortcuts](independent.md#contact-feature-shortcuts), [group feature shortcuts](independent.md#group-feature-shortcuts), [member contact shortcuts](independent.md#member-contact-shortcuts), [feed broadcasts](independent.md#feed-broadcasts), [deferred receipt](independent.md#deferred-file-receipt), [account and chat reads](independent.md#account-and-chat-read-state), [chat clearing](independent.md#clearing-chat-history), [chat deletion](independent.md#chat-deletion-modes), [chat settings](independent.md#chat-notification-settings), [personal member settings](independent.md#personal-member-settings) and [receipt defaults](independent.md#receipt-defaults) to user notification settings. Live relay work remains on hold.
2. For [Stage 8](../PLAN.md#8-files-and-media), repeat the [core comparison](#comparison-with-the-official-core) when a codec or core pin changes. Extend coverage to large reduced-resolution JPEG decodes and unusual colour profiles.
3. Keep the [full SDK comparison](../PROGRESS.md#10-release-assessment) open until the remaining operations have independent evidence. The image comparison covers the sampled inputs only.
4. At the next release, [repeat the adoption review](../AGENTS.md#adopt-every-applicable-blood-capability) for all intervening versions. Carry forward these comparison limits and check the [Windows result](compatibility.md#windows-test-runner) on the new compiler.
