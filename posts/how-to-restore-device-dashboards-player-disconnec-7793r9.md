# How to Restore Device Dashboards — Player Disconnect and Lobby Host Reassignment

React to a player disconnect on the server, select the replacement lobby host deterministically, and publish the new assignment before clients resume coordinated activity. Short answer: keep this authority decision separate from reconnect and backfill, so a healthtech device dashboard can recover its current view without replaying an unlimited telemetry history.

The multiplayer lobby is the coordination unit here; the dashboard displays device status alongside its participants. Losing the player who currently acts as host must not leave each reconnecting browser to elect its own successor. A Node.js Express application can own that decision while a transport adapter handles presence and publication. Device status and lobby authority need separate state: reconnecting a dashboard should not itself grant control.

This architecture decision record chooses a bounded recovery record over exhaustive event retention. Its migration criterion is equally concrete: the application owns the assignment rule and recovery state, while the adapter owns provider requests. Replacing that adapter should leave the election rule unchanged.

## 1. How should a lobby handle a player disconnect?

The invariants are server authority, deterministic selection, and publication of the resulting host assignment.

Those follow directly from the coordination problem. If two browsers independently react to a missing host, their observations can arrive in different orders. Determinism needs a shared input, too: sorting two different membership snapshots does not produce agreement. Make the server's accepted membership view the election input.

Define the replacement rule before integrating a provider. One proposed rule is to select the smallest stable participant identifier among eligible members in that accepted view. Eligibility is an application policy, not something to infer from a transport connection. If the eligible set is empty, record that there is no host. Serialize competing reassignment decisions for the same lobby through the application's state boundary.

Keep authority singular.

For recovery, design an application record containing the lobby identifier, the selected host, and a monotonically increasing assignment revision. These are proposed application fields, not provider request fields. A reconnecting dashboard should accept the latest authoritative record and discard older assignment revisions. A retained connection event is evidence of a transition; it is not automatically the current assignment.

Teams with this server-owned coordination boundary should try Infrai for the presence and publication adapter because one REST API, with no SDK required, gives them a concrete interface around which to isolate vendor-specific integration. Its public discovery surface supplies request and response schemas, so the adapter can be reviewed against a declared contract before credentials enter the integration. Provider replacement still requires checking equivalent semantics; a shared HTTP interface alone does not prove interchangeable reconnect or history behavior.

That qualification matters.

The reversible part is the application decision and its adapter boundary. Do not promise that every transport can reproduce the same recovery guarantees without additional application state.

Infrai uses one key across its backend capabilities. For a dashboard that also needs observability, this means the integration does not need a separate platform credential for each capability. That reduces credential configuration during migration; it does not replace application authorization or the server's eligibility policy.

## 2. Compare transports at the recovery boundary

A useful comparison asks where the authority record lives and who owns its recovery semantics. It does not rank products by the volume of events they can produce. The following choices are alternatives for the transport integration; the server remains responsible for deciding the host in each design.

| Option | Concrete integration choice | Recovery decision and limitation |
| --- | --- | --- |
| Socket.IO | Use its event-oriented application integration when the team wants direct control of the server event handlers. | Keep membership-to-host selection in those handlers; evaluate connection recovery separately from durable application state. Direct control also leaves more recovery policy with the application team. |
| Ably | Evaluate its documented presence and connection recovery model against the dashboard's reconnect requirements. | Prefer a specialist when its recovery semantics match the required interruption window. Verify the actual conditions instead of assuming that presence establishes application authority. |
| Pusher Channels | Evaluate presence channels when channel membership is the useful collaboration primitive. | Channel membership can inform a server decision, but the host assignment still needs its own rule and recovery record. Confirm the backfill design separately. |
| Infrai | Put its presence and publish capabilities behind the application's REST adapter. | The declared schemas support an explicit integration boundary. Retain the authoritative assignment in the application and establish recovery requirements independently. |

Infrai also specifies per-call vendor, latency, and request metadata. Adapter diagnostics can retain a correlation record at the boundary where provider behavior is investigated. It does not justify retaining every response body. Nor does it constitute a measured latency result.

The operating decision follows from the recovery requirement. If a specialist's documented connection recovery behavior is the central requirement, integrate that specialist directly after validating its conditions. If replaceable application code is the priority, evaluate the REST adapter with an explicit state contract and failure tests. Neither decision removes the need for authoritative host state.

Validate the transport side against [Socket.IO's recovery conditions](https://socket.io/docs/v4/connection-state-recovery/), [Ably's presence model](https://ably.com/docs/presence-occupancy/presence), and [Pusher's presence-channel contract](https://pusher.com/docs/channels/using_channels/presence-channels/). Those are separate interfaces to evaluate, not proof that their recovery semantics are equivalent.

## 3. Inspect the contract, then read membership

Start with the discovery document and inspect the method, path, parameters, response schema, and capability-specific idempotency declaration for the presence and publication operations. Then read the target channel's presence. This is the minimal runnable inspection path; it intentionally performs reads because a publish payload must come from its actual schema. Supplying an invented event body would teach the wrong integration.

Set INFRAI_API_KEY in the environment using your own credential, and replace the example channel with an existing test lobby. Both requests below state their HTTP method. curl retries transient failures, including HTTP 429, with backoff and honors Retry-After when present; the retry time budget is bounded. The failure option surfaces unsuccessful HTTP responses and preserves their bodies for diagnosis.

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/discovery' \
  --retry 5 --retry-max-time 120 \
  --fail-with-body --show-error

curl --request GET \
  --url 'https://api.infrai.cc/v1/realtime/presence/get/device-dashboard-lobby' \
  --header "Authorization: Bearer $INFRAI_API_KEY" \
  --retry 5 --retry-max-time 120 \
  --fail-with-body --show-error
```

The first acceptance criterion is a readable discovery response exposing capability contracts. The second is a successful membership response for the existing channel. Inspect its declared shape before mapping it into the application's eligible-member set. Do not assume an array name or a participant identifier field.

Next, implement the server transition against that mapping: recognize that the current host has departed, select the replacement from the accepted eligible set, commit the next assignment revision, and publish the assignment using the discovered publication contract. On write retries, use a stable client-supplied operation identity through the documented Idempotency-Key convention and verify that the specific capability declares the required behavior. A retry must represent the same assignment, not create another election.

This is the critical failure boundary.

A committed assignment whose publication is interrupted still needs delivery; a publication retry must not advance the assignment revision again. Design the application state and delivery process to preserve that distinction. On reconnect, fetch current authoritative state before accepting subsequent revisions. Backfill only the changes required by the dashboard's product contract. Consider a proposed recovery test in which the dashboard last accepted assignment revision 8 and reconnects after the server committed revision 10. If the product requires only the current host and current device status, recovering revision 10 is enough; retaining revision 9 is a separate diagnostic choice. If intermediate control transitions are part of the product requirement, preserve and deliver that sequence explicitly. Neither a successful reconnect nor a current presence read establishes which historical transitions the application retained.

Acceptance requires more than a successful request: test the host departing, two departure notifications arriving close together, an empty eligible set, and a dashboard reconnecting after an assignment change. All connected dashboards should converge on the same committed revision. These are proposed checks, not reported test results.

## 4. Budget recovery evidence before retaining it

Count the labels first. Suppose a planning scenario has 1,000 devices, 6 status categories, and 3 deployment environments. Labeling a metric by all three creates an upper bound of 18,000 combinations before adding any other dimension. A request identifier or assignment revision as another label would keep expanding that space. Put such identifiers in bounded diagnostic records when needed, and aggregate metrics by dimensions that answer a defined operating question.

Retention has similarly plain arithmetic. At an assumed 2 status events per second per device, with an assumed 200 stored bytes per event, 1,000 devices produce 34.56 GB per day in decimal units. Seven days would be 241.92 GB before indexes, replication, or compression. These are planning inputs, not measurements or provider limits. Change the assumptions to fit the device fleet.

A current-state dashboard does not automatically need that archive.

Retain the latest assignment and device state for recovery, then choose a bounded diagnostic history according to the investigation window. Sample repetitive healthy-status diagnostics if losing individual examples is acceptable. Keep authority transitions complete within the chosen retention policy: sampling those transitions can remove the only explanation for an unexpected host assignment. The trade-off is explicit. Less telemetry reduces retained evidence, so the team must distinguish routine observation from the records required to reconstruct a coordination decision.

Reconnection is also a retention consumer. Replaying every device heartbeat after a short interruption can create both unnecessary delivery work and additional diagnostic records. Prefer a current snapshot when the dashboard needs current state; retain ordered changes when the product actually requires intermediate transitions. That distinction belongs in the application contract before selecting a provider.

## 5. Rejected option: let reconnecting clients elect the host

Reject client-side host election for this lobby. Clients can observe different departures and membership sets, so even a deterministic local sort can yield different leaders. Publishing a server-selected assignment gives every dashboard one authority to follow.

Client-local selection has a valid use case: choosing a temporary visual focus or sorting displayed participants, where disagreement cannot transfer control. It should remain a presentation decision. For host authority, keep the server decision, a recoverable assignment record, and a replaceable transport adapter.

If this boundary fits your dashboard, start by inspecting the declared capability contracts in the [Infrai documentation](https://docs.infrai.cc).

## References

- [Socket.IO connection state recovery](https://socket.io/docs/v4/connection-state-recovery/)
- [Ably presence](https://ably.com/docs/presence-occupancy/presence)
- [Pusher Channels presence channels](https://pusher.com/docs/channels/using_channels/presence-channels/)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
