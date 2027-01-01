# Blood capability adoption

[Upgrade rules](../AGENTS.md#adopt-every-applicable-blood-capability) · [Pinned SimpleX scope](sdk-7.1.3/README.md#source-identity) · [Build evidence](compatibility.md#implementation-audit) · [Work in order](#work-in-order)

**1 January 2027 · Blood 0.0.27 through 0.0.29.** The SDK now resizes PNG and JPEG images, limits optional filter compilation, validates stored signing keys and uses the new type and collection APIs. All 24 lexicon findings are resolved. Both native modes passed on Windows and Debian. [Image codec equivalence](#image-resizing) and [live interoperability](relay.md#live-prerequisites) remain unverified.

## Release evidence

The table pairs each official release with its migration sheet, counts from the published signature diff, the Vena source inspected and the locked Blood commit for `regex` 0.1.0. Counts describe all Blood packages. Each release has changes outside this SDK.

| Release and date in UTC | Migration sheet | Removed / changed / added | Vena version inspected | Regex revision |
| --- | --- | --- | --- | --- |
| [0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27) · 30 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.27/UPGRADE.md) | [41 / 297 / 757](https://github.com/anomalyco/blood/releases/download/v0.0.27/api-diff.txt) | [3edfe9f](https://github.com/sato942/vena-core/commit/3edfe9f) | `635fdfc3b31d` |
| [0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28) · 30 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.28/UPGRADE.md) | [4 / 3 / 47](https://github.com/anomalyco/blood/releases/download/v0.0.28/api-diff.txt) | [2543ae8](https://github.com/sato942/vena-core/commit/2543ae8) | `c3b7430d145e` |
| [0.0.29](https://github.com/anomalyco/blood/releases/tag/v0.0.29) · 31 Dec 2026 | [Upgrade](https://github.com/anomalyco/blood/releases/download/v0.0.29/UPGRADE.md) | [193 / 182 / 545](https://github.com/anomalyco/blood/releases/download/v0.0.29/api-diff.txt) | Upgrade from [23dd5a7](https://github.com/sato942/vena-core/commit/23dd5a7) | `e81cbcb1b714` |

All six migration and diff files matched their published SHA-256 values. SDK and probe pins matched each release at the corresponding snapshot. The [current lock](../package.lock) selects first-party `image` and `regex` 0.1.0 at the same 0.0.29 commit. Neither brings in a runtime dependency. The [probes](../probes/package.blood) have no package dependencies. Production grants remain empty.

The [earlier results](compatibility.md#earlier-results) record the original migrations. On the updated tree, [native verification](compatibility.md#implementation-audit) passed 1,850 SDK tests, 1,812 isolated tests, six examples and five probes in each mode on each platform. Debian also passed the full suite under AddressSanitizer. The [earlier Windows refusals](compatibility.md#windows-test-runner) did not recur. A [fresh store](../handover.md#compiler-upgrade) passed from the previous Windows build to the current Debian build and back. All data was synthetic.

## Changes since the original migrations

### Supplied keys

Both the [0.0.27 skill](https://github.com/anomalyco/blood/blob/v0.0.27/skills/blood/SKILL.md#L127) and [0.0.28 skill](https://github.com/anomalyco/blood/blob/v0.0.28/skills/blood/SKILL.md#L127) warned about unseeded hash tables. A search for `Map`, `Set` and `OrderedMap` types or constructors matched 51 source files at `3edfe9f` and 67 at `2543ae8`. These counts measure use across files. They do not establish which individual inputs were untrusted.

**Closed in [23dd5a7](https://github.com/sato942/vena-core/commit/23dd5a7).** The [ordered indexes](compatibility.md#supplied-keys-and-duplicate-batches) avoid hashing supplied keys without a new randomness grant. No matching unseeded use remains in the SDK or probes. Retain the input vectors wherever order matters. Check future updates for new input-keyed tables and rerun the duplicate, replay, large-input and recovery cases.

### Image resizing

**Implemented.** Blood 0.0.27 added `image.resample_region`, `image.crop` and DIB decoding. The [pinned SDK](sdk-7.1.3/native.md#files-and-images) needs aspect-preserving resizing of PNG and JPEG. The [Blood implementation](../src/files/image_resize.blood) keeps the full frame and restricts input formats. Existing [supplied previews](../src/files/attachment_content.blood) and [profile prefixes](../src/client/client_utilities.blood) still have their own checks.

The [image manifest](https://github.com/anomalyco/blood/blob/v0.0.29/pkg/image/package.blood) declares no runtime grants or native provider. Three identical Blood tests passed in a separate native development package on Debian **on each of 0.0.27, 0.0.28 and 0.0.29**. Each lock selected `image` 0.1.0 at the corresponding release commit above.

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

[Input checks and scaling](../src/files/image_scale.blood) inspect dimensions before decoding. The JPEG ceiling is 268,435,456 pixels. PNG allows up to 67,108,864 pixels and 16,384 per side. [Blood codecs](https://github.com/anomalyco/blood/blob/v0.0.29/pkg/image/README.md) may enforce tighter limits. The SDK halves large dimensions to fit 4,320 per side, uses reduced JPEG decoding where possible and applies all eight EXIF orientations.

[Metadata handling](../src/files/image_metadata.blood) limits optional profile data to 1 MiB. If the RGB primaries match Display P3 within two fixed-point units, the SDK can emit the [pinned 480-byte profile](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Image/DisplayP3-v4.icc) from [CC0 Compact ICC Profiles](https://github.com/saucecontrol/Compact-ICC-Profiles). This requires a budget of at least ten times the profile length, counting 640 bytes for Base64. The final size check includes the entire encoded result. No arbitrary source profile or EXIF block is copied.

**Codec differences.** Blood uses bicubic resampling and a five-tap unsharp mask with sigma 0.6 and amount 0.5. JPEG uses 4:2:0 encoding. PNG takes the smaller result from adaptive encoding and a level-nine pass with filter zero. The reference uses STB Catmull-Rom and different encoders. [Synthetic tests](../src/files/image_resize_tests.blood) check output limits, formats, transparency, portraits, orientation, colour metadata and malformed input. Pixel values, selected dimensions and encoded bytes can differ. Independent native-core comparisons remain open.

### Lint review

0.0.27 made lexicon advice opt-in, 0.0.28 extended naming checks and 0.0.29 included private functions in the boolean flag rule. In a disposable copy of each package, enable `{"lexicon":true}` in `blood-lint.json` alongside any existing settings and run `blood --frozen lint` after fetching dependencies. Retain the regular lint run separately.

| Source and matching compiler | Original SDK advice | Original probe advice |
| --- | --- | --- |
| 0.0.27 and 0.0.28 | One each, [HistoryErrorKind.Other](../src/engine/history.blood) | 0 each |
| 0.0.29 | 21 private functions with several booleans, two `None` variants and the same `Other` | 0 |

**Final result on 0.0.29.** Both the default and opt-in lint passes returned zero findings for the SDK and probes on Windows and Debian. No rule was suppressed. Three [source names changed](guide.md#compatibility-notes-for-existing-callers) to [GroupNotifications.Muted](../src/groups/invitations/invitation_policy.blood), [MemberMessage.NoMessage](../src/groups/member_contacts/member_message.blood) and [HistoryErrorKind.UnrecognizedTag](../src/engine/history.blood). A [round-trip test](../src/groups/invitations/named_join_tests.blood) verifies the stored `"None"` spelling. The wire spelling remains `"none"`.

All 21 private functions now group options by name, use a mode for exclusive choices or drop redundant flags. This includes [project_attachment](../src/files/attachment_content.blood), [release_file_rows](../src/files/file_journal.blood), [complete_receive_transfer](../src/files/transfer_records.blood) and the 18 functions below. The full suite includes rejection and interrupted publication cases.

| Area | Functions |
| --- | --- |
| Commands, connections and notices | `raw_link_name`, `connection_profile`, `pending_connection`, `check_prepared_members`, `item_connection_notice` |
| Profiles and invitations | `profile_fields`, `validate_group_fields`, `named_join_text` |
| Direct messages and edits | `direct_deletion_entry`, `check_reaction_review`, `check_live_media_actor`, `check_live_media_contact`, `ordered_versions` |
| Groups, forwarding and previews | `group_observations`, `composed_group_text`, `incoming_group_body`, `item_preview`, `batch_link_previews` |

## Which helpers preserve SDK behavior

The path comparison passed on all three compilers. The query, decoding and regex comparisons used 0.0.29. [Unicode tests](../src/groups/group_names_tests.blood) now verify composition and decomposition by encoding the resulting scalars with `push_char`.

| Capability | Evidence and decision |
| --- | --- |
| 0.0.27 Windows paths | `std.path.anchor_in` accepted `c:photo.jpg` under `C:\out` on all three versions. The current [file destination checks](../src/files/file_actions.blood) reject that leaf. Keep the explicit leaf and owner checks. 0.0.29 case folding in `relative_in` cannot verify file identity. |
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
| All three releases, outside current use | No pinned SDK operation requires a UI toolkit, fonts, audio synthesis, document rendering, telemetry exports, MCP, gRPC, a web server, S3 signing or a new archive format. Likewise there is no requirement for a C bridge, host installer, hot reload, raw SIMD or a new target ABI. Revisit when a pinned operation needs one. |

## Work in order

1. Keep [direct reply shortcuts](../PLAN.md#next-change) next in the independent parser queue. Live relay work remains on hold.
2. For [Stage 8](../PLAN.md#8-files-and-media), compare synthetic portraits, alpha edges, EXIF, Display P3 and exact size boundaries against pinned reference outputs when available. Record dimensions, decoded pixels and encoded size separately.
3. Keep the [full SDK comparison](../PROGRESS.md#10-release-assessment) open until independent evidence is available. Local tests alone cannot establish codec equivalence or peer behavior.
4. At the next release, [repeat the adoption review](../AGENTS.md#adopt-every-applicable-blood-capability) for all intervening versions. Carry forward these comparison limits and check the [Windows result](compatibility.md#windows-test-runner) on the new compiler.
