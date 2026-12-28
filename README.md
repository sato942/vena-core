# Vena Core

Vena Core is an independent [Blood](https://github.com/anomalyco/blood) SDK for SimpleX Chat. The goal is to implement the full capabilities of the official Python SDK in Blood, including the client engine that communicates with existing SimpleX relays and clients. Applications can use the library without a desktop client, Python runtime or `libsimplex`.

**Current status** — The first build formats local chat references offline. It cannot connect, store messages or deliver them yet. The [compatibility plan](docs/compatibility.md) records the reference versions and how to check behavior as the engine grows.

## Try it

In a Blood program that depends on `vena_core`, a group and its private support conversation are different targets.

```blood
let group = vena_core.ChatRef.Group(42)
let thread = vena_core.ChatRef.MemberSupport { group_id: 42, member_id: 17 }
let public_arg = group.command_arg()    // "#42"
let private_arg = thread.command_arg()  // "#42(_support:17)"
```

These are local command arguments. The numeric IDs belong to the current profile. A formatted reference confers no permission to use the chat.

## Build and test

Use [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) and a native toolchain. On Windows x64 the initial checks used Clang 21, the MSVC build tools and the Windows SDK. If you have the local Windows toolchain under `.tools`, add it to the current PowerShell session from the repository root.

```powershell
$env:Path = "$PWD\.tools\blood-0.0.23\bin;$env:Path"
```

Run the native tests to compile and exercise the library. The tests use fictional IDs and need no account or network.

```sh
blood test --engine native
blood check
blood lint
```

See [the Blood implementation](chat_ref.blood), [examples and assertions](chat_ref_tests.blood) and [the pinned SDK inventory](docs/python-sdk-7.1.3.json).
