# Local client operations

[Plan](../PLAN.md#build-order) · [Compatibility](compatibility.md) · [SDK reference](sdk-7.1.3/README.md)

The live relay is on hold pending [compatible providers](feasibility.md#provider-decisions). This record follows each independent part of stages 5 through 9. Test inputs are synthetic. Full stage completion still requires the original peer, restart and platform checks. Stage 10 remains open.

## Stage 5 · Connection intent and message batches

[ConnectionIntent](../connections.blood) selects invitation creation, a target, a prepared link, prepared contact or group, contact via address, or rejection. Call `LocalEngine.connection_command` with a running session. Existing chat destinations require the exact registered scope. The output is sensitive local controller text. No link is opened. Prepared links are checked as tokens, without validating their contents. Optional prepared messages and group owner options remain outside this subset.

The [pinned parser](sdk-7.1.3/raw.md#ambiguous-routes) can turn an omitted target into invitation creation. Empty and whitespace-bearing tokens fail, as do bare option tokens in a target. The [generated commands](sdk-7.1.3/syntax.md#differences-to-retain) omit the incognito flag on `Connect` and the notify flag on rejection. Requests for those guarantees fail explicitly.

[LocalEngine.decode_send and decode_event](../client_events.blood) decode separate [response](sdk-7.1.3/messages.md#response-newchatitems) and [event](sdk-7.1.3/messages.md#event-newchatitems) envelopes. The caller identifies the source. A send result requires outgoing message content for one chat. Event batches can mix registered scopes, incoming and outgoing items, and system records. Nested message text and preview text remain distinct. Both paths preserve the original item. A malformed or unauthorized item rejects the entire batch. A connection event requires a registered direct chat. These projections establish no remote receipt.

[Native cases](../client_events_tests.blood) exercise explicit command choices, option refusal, ordered batches, member support isolation, inactive users, duplicate fields, remote envelopes and stale receive leases. Live invitation exchange in both roles, actual delivery and redelivery after restart are deferred.
