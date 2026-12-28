# Vena Core

**An independent SimpleX Chat SDK written entirely in [Blood](https://github.com/anomalyco/blood).**

Vena Core aims to give Blood applications every capability of the official SimpleX Python SDK. The package will own the client engine, from local chat history to message delivery through existing SimpleX relays. It will run without a desktop application, a Python interpreter, the Haskell runtime or `libsimplex`.

**Available today** · The library formats local chat references offline. It distinguishes contacts, groups, notes and two private support scopes. It has no persistent store, network client or encrypted messaging yet. Use fictional data only.

[Implementation plan](PLAN.md) · [Compatibility and evidence](docs/compatibility.md) · [Contributor instructions](AGENTS.md)

## Build and test

Use [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23), pinned in [package.blood](package.blood). The initial native checks ran on Windows x64 with Clang 21, MSVC build tools and the Windows SDK. Windows support in this compiler release is experimental.

From the repository root, with `blood` on your PATH, run the following commands. The first compiles and runs the native tests. No SimpleX account, server or external SDK is required.

```text
blood version
blood test --engine native
blood check
blood lint
```

If the compiler is unpacked locally on Windows, use `.tools\blood-0.0.23\bin\blood.exe` in place of `blood`. The toolchain is excluded from Git.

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

## What comes next

The [next change](PLAN.md#first-change) builds a typed history request on top of `ChatRef`. The [first network demonstration](PLAN.md#first-peer-demonstration) will exchange messages with an official client and recover an offline message after a restart.

The [reference inventory](docs/python-sdk-7.1.3.json) records the target surface of `simplex-chat==7.1.3` with `core-7.1.3.0`. It lists 75 commands, 73 response tags, 54 event tags and 56 async convenience methods. These counts describe upstream. The [evidence record](docs/compatibility.md#verified-behavior) tracks what Vena Core can actually do.

All code in this project uses Blood, including examples, tests, benchmarks and developer tools. The project covers the client SDK and its engine. User interfaces, moderation policy and hosting services live elsewhere.
