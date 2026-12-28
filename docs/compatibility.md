# SimpleX compatibility

## Reference

The first comparison uses [simplex-chat 7.1.3](https://pypi.org/project/simplex-chat/7.1.3/) and the [core-7.1.3.0 release](https://github.com/simplex-chat/simplex-chat-libs/releases/tag/core-7.1.3.0) selected by that package. Keep later releases separate so a version change cannot silently move the target.

The [reference inventory](python-sdk-7.1.3.json) contains public names from the installed Python distribution. These counts describe the reference. They do not measure implementation progress.

| Surface | Count | Source inside `simplex_chat` |
| --- | ---: | --- |
| Generated commands | 75 | Classes in `types/_commands.py` |
| Response tags | 73 | `ChatResponse_Tag` in `types/_responses.py` |
| Event tags | 54 | `ChatEvent_Tag` in `types/_events.py` |
| Async convenience methods | 56 | `ChatApi.api_*` in `api.py` |

Full capability parity includes nested arguments, errors, raw command handling, file and image helpers, client and bot lifecycles, filters, middleware, asynchronous event delivery and storage backends. For each feature compare observable behavior, including timeouts, cancellation and recovery. Record differences between generated declarations and actual runtime behavior. The Blood API can use idiomatic types.

## First offline comparison

The native Blood tests and Python's `simplex_chat.types.T.ChatRef_cmd_string` produced the following strings for the same example inputs.

| Target | Expected command argument |
| --- | --- |
| Direct contact 42 | `@42` |
| Group 42 | `#42` |
| Local folder 42 | `*42` |
| Group 42 support | `#42(_support)` |
| Group 42 support for member 17 | `#42(_support:17)` |
| Direct contact at the maximum signed 64-bit ID | `@9223372036854775807` |

These are arguments to a local command. They are never a relay address. No whole command, transport or peer behavior has been verified yet.

## First interoperability milestone

Use the [messaging protocols](https://github.com/simplex-chat/simplexmq), [agent specification](https://github.com/simplex-chat/simplexmq/blob/stable/protocol/agent-protocol.md) and [chat protocol](https://github.com/simplex-chat/simplex-chat/blob/master/docs/protocol/simplex-chat.md) as guides. Record the exact revisions and negotiated versions alongside each run.

Build a Blood client that can exchange an invitation and direct text with an official peer through an isolated SMP relay. Run the official implementation in its own process with a separate disposable identity. Test both directions, take one peer offline, queue a message, restart it and verify the recipient sees the message once. Inspect actual recipient state separately from local acknowledgments.

Extend that comparison to groups, channels, permissions, XFTP transfers, multiple profiles, services and remote control. Track existing database import separately from network interoperability. Benchmark startup, idle memory, CPU, throughput and tail latency with matching workloads, persistence settings and security properties.
