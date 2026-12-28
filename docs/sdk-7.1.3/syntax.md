# Local command serialization

[SDK map](README.md) · [All templates](commands.md) · [Helper behavior](helpers.md) · [Core parser](raw.md)

The [generated command module](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py) defines a record, a matching `_cmd_string` formatter and a `_Response` alias for each command. A formatter takes the corresponding input and returns local text. A response alias names the alternatives listed under that command. The text is consumed by a local controller. It is never the relay protocol.

## Reading the templates

| Notation | Expansion |
| --- | --- |
| `{field}` | Insert the string or scalar representation. Preserve spelling and case. Numeric IDs are decimal. Literal words, punctuation and spaces outside markers are part of the output. |
| `{switch:field}` | Boolean becomes `on` or `off`. |
| `{csv:field}` | Convert each element to text and join with commas, preserving order without spaces. Some list inputs are annotated nonempty. |
| `{json:field}` | Python's default JSON text serialization, including double-quoted string values, ASCII escaping by default and insertion order. The literal word `json` is emitted only where shown. |
| `[ …{field}… ]` | Include the entire segment, including its leading space, when the optional field is present and non-None. Empty text, zero and false remain distinct from absence. Spaces shown inside the actual template are significant. |
| `[ live=on?liveMessage]` | Emit the part before the question mark only when the condition is true. A leading `!` on a condition inverts it. Never emit the condition itself. |
| `key?` in a field list | The dictionary may omit the key. This does not make null a declared value. |

Required inputs are looked up directly. Typed dictionaries, integer annotations and nonempty comments do not enforce runtime bounds. Extra keys outside a serialized subobject generally do not affect the result. A missing required key or non-serializable value can fail before any command is sent. The raw string positions for search, names, paths and links are not generic quoted tokens. See [parser boundaries](raw.md#input-boundaries) for whitespace and NUL handling.

## The nine type formatters

The links open each `_cmd_string` function in the pinned type module. Each takes the named type and produces a string.

| Type | Template notation | Output rule |
| --- | --- | --- |
| [ChatType](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1409-L1410) | type prefix | `direct` → `@`, `group` → `#`, `local` → `*`. Outside the declared literals the fallback is empty. |
| [GroupChatScope](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2082-L2083) | support suffix | `(_support)` or `(_support:{groupMemberId_})`. A present zero ID is included. |
| [ChatRef](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1391-L1392) | `ref` | Prefix, decimal `chatId` and optional scope suffix, without intervening spaces. Only groups have a defined support scope. The Python formatter itself concatenates a supplied scope. |
| [ChatPagination](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1378-L1379) | `page` | `last` produces `count={count}`. `after`, `before` and `around` produce `{kind}={chatItemId} count={count}`. `initial` produces `initial={count}`. The final fallback also formats unknown kinds as initial. |
| [PaginationByTime](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2743-L2744) | `time` | Only `last` is declared. Produces `count={count}`. |
| [ChatDeleteMode](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L866-L867) | `delete` | Print `full` or `entity`, adding ` notify=off` for false. `messages` has no notify field. Item deletion instead uses [CIDeleteMode](variants.md#cideletemode). |
| [CreatedConnLink](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L1759-L1760) | `link` | Full link, then a space and short link if supplied. A display helper instead prefers one link. |
| [GroupOwnerContact](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2232-L2233) | `owner` | `contact={contactId} owner={memberId}`. The owner member ID is a string. |
| [PlanResolveMode](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_types.py#L2762-L2763) | `resolve` | `allGroups` and `never` contribute a leading space and `resolve=` followed by the value. `unknown` contributes nothing. |

## Role and scope limits

The generated [message and group descriptions](https://github.com/simplex-chat/simplex-chat/blob/b7b05a261860395c234528ecb09d31b99d38ec8d/packages/simplex-chat-python/src/simplex_chat/types/_commands.py#L137-L318) associate moderation with moderator authority above the author's role, blocking with moderator authority and adding, accepting, reassigning or removing members with admin authority. Adding via another group also requires direct messaging permission there. Business chats use group operations. Relay allowance is described as a relay-operator action. These are declared prerequisites. Effective permissions also depend on current membership and core state.

The [declared group roles](variants.md#groupmemberrole) include relay and author. The pinned [role parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L7245-L7252) accepts only owner, admin, moderator, member and observer in branches that use it. A role that can be observed in a record may be unavailable as a command argument. The [send parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L7258-L7266) accepts only direct and group targets, while a general chat reference also supports local notes. A malformed private target must fail closed.

## Differences to retain

| Declaration or call | Source finding | Consequence for comparison |
| --- | --- | --- |
| [Connect](commands.md#connect) | `incognito` is required but never serialized. With no target the output is bare `/connect`, which [the core](raw.md#ambiguous-routes) can parse as creating an invitation. | Test omission separately. A true field cannot prove an incognito connection. |
| [APIRejectContact](commands.md#apirejectcontact) | Required `notify` is unused. The [parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L6786-L6787) defaults it to false and the [handler](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L1504-L1516) uses it when selecting a rejection reason. | Keep the emitted text, selected default and peer observation separate. |
| [APIConnectPlan](commands.md#apiconnectplan) | `connectTarget` is optional in the type, but concatenation uses it unconditionally. Missing or None would cause a type error. | An empty string and omission take different paths. The helper always supplies a string. |
| [APIConnect](commands.md#apiconnect) | Omitting `preparedLink_` can produce the same text as [APIAddContact](commands.md#apiaddcontact). | A nominal class alone cannot identify which core branch runs. |
| [StartChat](commands.md#startchat) | Only false file sending emits an override. With `mainApp` false and `enableSndFiles` true, the [parser](https://github.com/simplex-chat/simplex-chat/blob/9764699e0fca7c6d226331f3043aadf80ba3a945/src/Simplex/Chat/Library/Commands.hs#L6709-L6714) defaults the omitted file flag to false. | Preserve this discrepancy rather than inferring effective flags from the input. |
| [APIGetChats](commands.md#apigetchats) | Generated pagination can be absent. The wrapper requires it. The parser also recognizes time-based before and after forms missing from the Python type. | Separate raw grammar from the typed SDK. |
| [APIGetChat](commands.md#apigetchat) | Content precedes pagination. Search follows it and occupies the remaining text. The high-level helper only requests a count. | Compare the exact level of abstraction. No automatic expansion of support scope is safe. |

## Worked history trace

A fictional member-support request for group 42, member 17, before item 81 with a count of 20, a text filter and search string `/help now` yields the following declaration-derived local text.

`/_get chat #42(_support:17) content=text before=81 count=20 search=/help now`

An omitted search removes the final segment. An explicit empty search emits the delimiter with an empty remainder. The parser trims trailing whitespace before parsing. [ApiChat](messages.md#response-apichat) carries the user, [AChat](records.md#achat) and optional [NavigationInfo](records.md#navigationinfo) with `afterUnread` and `afterTotal`. Group scope in the result lives in [ChatInfo_group](records.md#chatinfo_group) and the nested [member support record](records.md#groupchatscopeinfo_membersupport). Validate both owning profile and exact target before exposing any item. [Core history behavior](raw.md#history-and-tags) can involve a state update. This example was derived from source. No read was executed.
