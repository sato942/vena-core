# Vena Core

**An independent SimpleX Chat SDK written entirely in [Blood](https://github.com/anomalyco/blood).**

Vena Core aims to give Blood applications every capability of the official SimpleX Python SDK. The package will own the client engine, from local chat history to message delivery through existing SimpleX relays. It will run without a desktop application, a Python interpreter, the Haskell runtime or `libsimplex`.

**Available today** · Vena formats, decodes and executes history requests offline across five targets and five pagination modes. The local engine can reopen an experimental protected store and resume pending work. Use fictional data only. Relay connections and peer messaging are unavailable.

[Implementation plan](PLAN.md) · [Python SDK source map](docs/sdk-7.1.3/README.md) · [Compatibility and evidence](docs/compatibility.md) · [Contributor instructions](AGENTS.md)

The [local client guide](docs/independent.md) lists the operations available while live relay work is on hold, their evidence and the remaining peer checks.

## Build and test

Use [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25), pinned in [package.blood](package.blood). Native checks ran on Windows x64 with Clang 21, MSVC build tools and the Windows SDK. Windows support in this compiler release is experimental.

From the repository root, with `blood` on your PATH, run the following commands. The test command compiles and runs the native tests. No SimpleX account, server or external SDK is required.

```text
blood version
blood test --engine native
blood check
blood lint
```

If the compiler is unpacked locally on Windows, use `.tools\blood-0.0.25\bin\blood.exe` in place of `blood`. The toolchain is excluded from Git.

## Address a conversation

A public group and a member's private support thread can share the same group ID. The [`ChatRef` type](chat_ref.blood) makes the choice explicit.

```blood
namespace example

test "select a group or a private support thread" {
    let group = vena_core.ChatRef.Group(42)
    let thread = vena_core.ChatRef.MemberSupport { group_id: 42, member_id: 17 }
    assert group.command_arg() == "#42"
    assert thread.command_arg() == "#42(_support:17)"
}
```

The strings are arguments for local commands. IDs are meaningful within the owning profile. Formatting a target neither checks permissions nor contacts a server. See [all five target forms and the 64-bit boundary](chat_ref_tests.blood).

## Request and decode history

[`HistoryRequest`](history.blood) binds the target and page to a user and a session generation. The caller supplies both. Change the generation whenever the session is replaced, even if the user ID stays the same. Only the conversation, optional content filter, page and optional search appear in the local command.

```blood
namespace example

test "request a private history page" {
    let session = vena_core.HistorySession { user_id: 7, generation: 3 }
    let req = vena_core.HistoryRequest {
        session
        target: .MemberSupport { group_id: 42, member_id: 17 }
        page: .Before { item_id: 81, count: 20 }
        content: .Some(.Text)
        search: .Some("/help now")
    }
    assert req.command()? == "/_get chat #42(_support:17) content=text before=81 count=20 search=/help now"
    let response = r#"{"result":{"type":"apiChat","user":{"userId":7,"activeUser":true},"chat":{"chatInfo":{"type":"group","groupInfo":{"groupId":42},"groupChatScope":{"type":"memberSupport","groupMember_":{"groupId":42,"groupMemberId":17}}},"chatItems":[],"chatStats":{"unreadCount":0,"unreadMentions":0,"reportsCount":0,"minUnreadItemId":0,"unreadChat":false}}}}"#
    let .Page(page) = req.decode(session, response)? else { fail vena_core.HistoryError.UnexpectedResult }
    assert page.target == req.target
    assert page.items.is_empty()
    assert page.nav_info is .None
}
```

Pass the **current** session to `decode`. It checks the request against that session and the response against the expected active user and exact chat scope. The envelope cannot establish its own generation or prove who sent it. Keep the original request paired with its response.

`HistoryResponse.Page` gives the validated target, ordered items, statistics and optional navigation. The decoded `user`, `chat_info` and each item's `record` retain nested fields as private JSON data. Do not log them. A generated `chatCmdError` returns `HistoryResponse.CommandError`. An outer `error` fails with `HistoryError.ApiError`. See the [native tests](history_tests.blood) and [accepted inputs and limits](docs/compatibility.md#offline-history).

## Execute a local history query

Create a profile with `LocalEngine.create_profile` or obtain its current session with `current`. Start the engine and register each authorized conversation separately. Append synthetic items, then pass a `HistoryRequest` to `history`. The result carries the exact target, selected items, statistics, navigation and any change to support attention. See the [25 executable examples](local_history_tests.blood) and [session tests](local_engine_tests.blood).

For a disposable store, use `LocalStore.open` with a private directory, stable store ID and caller-managed 32-byte key. Apply changes through `transaction`. Finish a receive lease before closing. See the [open, retry and recovery tests](local_store_tests.blood) and [storage limits](docs/local-engine.md#protected-recovery). The root suite uses test-only filesystem, environment and randomness grants. Production grants remain empty. Blood's cryptography is unaudited.

## Reference SDK

The [versioned SDK map](docs/sdk-7.1.3/README.md) covers all 15 Python modules in `simplex-chat==7.1.3` and traces the boundary with `core-7.1.3.0`. Follow a [helper](docs/sdk-7.1.3/helpers.md) to its [command](docs/sdk-7.1.3/commands.md), [response or event](docs/sdk-7.1.3/messages.md) and [nested types](docs/sdk-7.1.3/records.md). The [raw command guide](docs/sdk-7.1.3/raw.md) covers operations outside the generated classes.

The [name inventory](docs/python-sdk-7.1.3.json) lists 75 generated commands, 73 response tags, 54 event tags and 56 async convenience methods. These counts describe upstream. The [evidence record](docs/compatibility.md#verified-behavior) tracks what Vena Core can actually do.

## What comes next

Stage 4 begins with the SMP relay and messaging agent. The [first network demonstration](PLAN.md#first-peer-demonstration) requires [compatible security providers](docs/feasibility.md#provider-decisions) and a disposable relay.

All code in this project uses Blood, including examples, tests, benchmarks and developer tools. The project covers the client SDK and its engine. User interfaces, moderation policy and hosting services live elsewhere.
