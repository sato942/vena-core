# Vena Core

An independent SimpleX Chat client SDK written in [Blood](https://github.com/anomalyco/blood). Prepare commands, resize images, query local history and dispatch supplied events without installing Python or running a SimpleX client.

**Offline preview.** Use disposable profiles and synthetic data. Live relay integration is on hold. Peer messaging and file transfers are unavailable.

[SDK guide](docs/guide.md) · [Examples](docs/guide.md#examples) · [Project layout](docs/guide.md#project-layout) · [Compatibility](docs/compatibility.md) · [Contributing](AGENTS.md)

## Build and test

Install [Blood 0.0.30](https://github.com/anomalyco/blood/releases/tag/v0.0.30) and a native toolchain with [a compatible Clang version](docs/guide.md#setup-notes). Then clone the repository and run the offline suite.

```text
git clone https://github.com/sato942/vena-core.git
cd vena-core
blood version
blood pkg fetch
blood load .
blood test --engine native
blood test --engine native --release
blood check
blood lint
```

For a quick first run, use `blood test --engine native src/engine/chat_ref_tests.blood`. See the [setup notes](docs/guide.md#setup-notes) for Windows and offline use. The [compiler upgrade](docs/blood-adoption.md#blood-0030) and [SDK store migration](docs/local-engine.md#conversion-to-schema-54) are separate steps.

## Project progress

**70% overall · 58 of 83 milestones verified** · 1 January 2027

| Area | Verified | Progress |
| --- | ---: | ---: |
| [1. Offline history](PROGRESS.md#1-offline-history) | 5/6 | 83% |
| [2. Blood dependencies](PROGRESS.md#2-blood-dependencies) | 4/6 | 67% |
| [3. Local engine and recovery](PROGRESS.md#3-local-engine-and-recovery) | 7/8 | 88% |
| [4. Relay and agent](PROGRESS.md#4-relay-and-agent) · **Live work on hold** | 2/7 | 29% |
| [5. Direct conversations](PROGRESS.md#5-direct-conversations) | 9/11 | 82% |
| [6. Client and bot behavior](PROGRESS.md#6-client-and-bot-behavior) | 7/9 | 78% |
| [7. Groups and channels](PROGRESS.md#7-groups-and-channels) | 9/11 | 82% |
| [8. Files and media](PROGRESS.md#8-files-and-media) | 7/9 | 78% |
| [9. Raw operations, remote control and platforms](PROGRESS.md#9-raw-operations-remote-control-and-platforms) | 5/8 | 63% |
| [10. Release assessment](PROGRESS.md#10-release-assessment) | 3/8 | 38% |

The [milestone checklist](PROGRESS.md) counts verified outcomes across all ten stages, including blocked work in the total. The percentage doesn’t estimate remaining effort or release readiness.

[Image resizing](docs/guide.md#resize-an-image) matched the [pinned SimpleX core in 120 cases](docs/blood-adoption.md#comparison-with-the-official-core), including 13 expected rejections. [Mute or unmute a user](docs/guide.md#mute-or-unmute-a-user) without changing chat filters. [Receipt defaults](docs/guide.md#change-receipt-defaults) preserve individual [chat settings](docs/guide.md#change-chat-settings) unless you explicitly request a reset. Resets require a single-profile store. [Personal member filters](docs/guide.md#change-member-message-settings) control new messages and leave prior history intact.

**Local storage** · For [schema 54](docs/local-engine.md#conversion-to-schema-54), back up any schema 1–53 store and open a copy once with `.Migrate` using the original owner ID and key. Reopen with `.Existing`.

**Next up** · [Review user visibility changes](PLAN.md#remaining-work-independent-of-stage-4).

[Verification results](docs/compatibility.md#implementation-audit) · [Reference SDK](docs/guide.md#reference-sdk) · [Implementation plan](PLAN.md)
