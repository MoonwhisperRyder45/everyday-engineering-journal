# Cost-Controlled Live Sports Score Fan-Out with Scoped Viewer Trust

TL;DR: Treat a live score as a small, versioned state change, authenticate the subscription rather than every update, and fan out from regional relays instead of making every viewer poll the origin. The dominant cost is usually not the score payload itself. It is payload plus envelope, multiplied by connected viewers, update frequency, telemetry copies, and retention. Keep an authoritative event ledger for recovery, but retain sampled delivery telemetry rather than one durable success record per viewer.

A healthtech team showing who is online in a shared clinical workspace faces the same transport shape, with a stricter trust boundary: many clients watch a tiny, frequently changing state. The live sports case makes scale visible; workspace presence makes the token-scope mistake impossible to ignore. In both systems, a client may observe only channels authorized by its short-lived subscription token, and no client update is accepted as authoritative state.

## What is the bill actually made of?

Start with multiplication, not protocol preference. Suppose a match emits 20 authoritative score-state changes per minute, each encoded update is 320 bytes after its application envelope, and 250,000 viewers are connected for 120 minutes. A deliberately simple outbound estimate is `20 x 120 x 320 x 250,000 = 192,000,000,000 bytes`, or 192 GB in decimal units.

That is only application payload delivered once. It excludes transport framing, acknowledgements, reconnect replay, replication between regions, TLS overhead, and duplicate delivery. The model is useful because each omitted term can be added explicitly. A five-second polling design also creates 6,000,000 requests per minute at that viewer count, even when the score does not change. The arithmetic, rather than a fashionable transport label, is the first architecture review.

Telemetry can quietly become the larger retained dataset. If the service stores one 500-byte delivery record for every viewer and every update in the example, the raw record body alone reaches 300 GB for that match: `20 x 120 x 250,000 x 500`. Indexes and replicas are additional terms. By contrast, 500-byte records for the 2,400 authoritative changes total 1.2 MB before replication. These figures are hypothetical sizing inputs, not measured benchmarks, but the ratio exposes the decision: per-viewer durability has to earn its place.

The change that moves the dominant term is hierarchical fan-out. An ingest service validates a scoring event once, assigns a monotonically increasing sequence within the match, updates materialized match state, and publishes the compact change to relays. Each relay writes to many open connections. The origin then handles relay traffic and reconnect recovery rather than one request stream per spectator.

Fan-out is the multiplier.

Count label cardinality too. `match_id` is bounded by active matches. `region` and `transport` are small controlled sets. `viewer_id`, `connection_id`, and raw token identifiers grow with the audience and do not belong in metric labels. Put identifiers in short-lived diagnostic logs only when an investigation requires them; metrics should aggregate.

## What API approach should carry live sports score updates?

For server-to-client score updates, a one-way stream is usually the smallest contract. The browser opens an authenticated stream, receives a snapshot carrying sequence `8412`, and applies later changes only when their sequence is greater than its current value. A gap triggers snapshot recovery. Duplicate `8413` is harmless. This contract matters more than whether the stream uses server-sent events, WebSocket messages, or another persistent delivery mechanism.

Polling remains a defensible fallback for constrained clients and degraded networks. Its waste is predictable: request count scales with viewers and interval, not actual changes. Long polling reduces empty responses but retains request churn. A persistent stream shifts operational work toward connection admission, heartbeats, backpressure, deployment draining, and reconnect surges. None of those are free.

There is no universal winner.

The limitations should be explicit. Short-interval polling is unsuitable when a very large audience expects low delay, but it can be the right choice for a small audience whose infrastructure cannot operate long-lived connections. Persistent streams reduce empty requests, yet they are a poor fit when intermediaries routinely terminate long connections or the team cannot test reconnect storms. WebRTC data channels make sense beside genuine peer media or peer data; they are an expensive detour for a server-authoritative, one-way scoreboard. The trade-off is operational ownership: fewer repeated requests in exchange for connection lifecycle, backpressure, and recovery work.

WebRTC deserves a separate test. The W3C specification defines peer connections and data channels, and it is appropriate when peer media or peer data is part of the job. A score service still needs an authoritative server path, access control, state recovery, and fan-out infrastructure. Adding peer connectivity does not remove those requirements. For a one-way public scoreboard, it introduces negotiation and connectivity machinery without changing the trust model. For a clinical collaboration room already carrying interactive media, a data channel may be available, but presence and authorization still need server authority.

A minimal client-facing contract can be inspected without binding the design to a library:

```bash
curl --no-buffer \
  -H 'Authorization: Bearer <short-lived-subscription-token>' \
  -H 'Accept: text/event-stream' \
  'https://scores.example/matches/match_123/stream'
```

The token should name a narrow audience and channel scope, such as read access to `match_123`, plus an expiration. A token that grants arbitrary channel names turns a routing convenience into an authorization bypass. In the healthtech presence variant, the scope is the workspace and role, never a user-supplied list accepted on trust. The server derives permitted subscriptions from verified claims.

## Can the client be trusted with score or presence state?

No. Treat it as a renderer with a potentially stale cache. A spectator can request a subscription and report its last applied sequence, but it cannot declare that a goal occurred. Likewise, a browser in a shared clinical workspace cannot authoritatively announce another clinician's online status or extend its own lease indefinitely.

Names are not permissions.

The write side stays separate from fan-out. Trusted producers submit domain events through an authenticated ingestion boundary. The service validates event identity, match or workspace scope, ordering metadata, and idempotency before changing authoritative state. Consumers receive projections. Separating those roles prevents a read token copied from a browser from becoming a write credential.

Token scope also limits accidental data mixing. A public score channel may be readable by a broad audience, while an internal commentary, officiating, or clinical presence channel may be restricted. Do not encode authorization only in a channel name such as `private-match_123`; names are not capabilities. Evaluate verified claims at subscription time, then reevaluate on refresh or reconnect.

Shared edge caches work for public snapshots, especially when their lifetime is short and the response carries its sequence. Private presence snapshots must not leak across principals. The cache key and response policy must reflect authorization, or caching should be disabled for that response. The transport cannot repair a broken access-control boundary.

## Recovery, overload, and deployment behavior

A viewer joining mid-match needs current state before incremental updates. Serve a compact snapshot containing the score, clock state, match status, and latest sequence. Then switch to changes after that sequence. If the stream disconnects briefly, the client can present its last sequence and receive bounded replay when available; beyond that bound it receives a fresh snapshot. This avoids promising an unlimited per-viewer history.

Slow consumers need an explicit policy. Score state is usually coalescible: if a connection has not sent sequences 8413 through 8417, a fresh snapshot at 8417 can be more useful than flushing every obsolete intermediate projection. Domain events are different. Preserve them in the authoritative ledger according to recovery and audit requirements, while allowing the delivery layer to collapse replaceable state. In a clinical workspace, online presence is replaceable state, but any regulated audit event belongs in a separately governed record, not the ephemeral presence stream.

Deployments should drain relays. Stop admitting new connections, allow a short grace period, and tell remaining clients to reconnect with jitter. Jitter matters because a synchronized reconnect population transfers the fan-out problem back to authentication and snapshot endpoints. Capacity tests should include connection establishment and token verification, not just steady-state message throughput.

Test the surge.

Track active connections by region and transport; snapshot age; changes published; reconnect rate; sequence-gap recoveries; coalesced updates; and relay queue depth. Histograms for delivery delay should use controlled dimensions. A trace for every viewer delivery is difficult to justify at a large audience unless sampling is aggressive and targeted.

One useful test sends sequence 10, disconnects the client, advances the server through 13, and reconnects with 10. The assertion is not that every network frame reappears. It is that the client converges to authoritative state 13 and never moves backward. Another test expires the token while the stream is active and confirms the documented refresh or reconnect behavior without granting broader scope.

Convergence wins.

## Retain evidence, not exhaust

Retention should follow the question each dataset answers. The authoritative event ledger answers, "How did the match reach this state?" A recent replay buffer answers, "Can a briefly disconnected viewer catch up cheaply?" Aggregated metrics answer, "Is a region falling behind?" Sampled traces answer, "Where is latency accumulating?" Per-viewer access logs answer a narrower security or support question and should have a correspondingly narrow retention period.

A workable budget assigns each stream an owner, maximum label cardinality, sampling rule, and deletion deadline. Alert on unexpected growth in distinct label values. Estimate daily storage as event rate multiplied by average encoded bytes, sampling fraction, and retention days, then apply the storage system's actual replication factor. Recalculate with peak match concurrency rather than average traffic. This is capacity planning, so showing assumptions matters more than producing a neat number.

I would deliberately stop keeping routine per-viewer delivery-success records and full payload copies in general-purpose logs. I would also avoid raw viewer identifiers in metrics. Keep authoritative score events, security-relevant subscription decisions under the applicable policy, aggregate delivery counters, and a controlled sample of traces. During an unusual failure, temporarily increase sampling for a bounded match, region, or anonymous cohort rather than enabling global verbose retention.

The cost is real: after the retention window closes, an operator may be unable to reconstruct the exact network path of one viewer or prove that a particular transient update reached that device. The system can still establish the authoritative score history, the state clients should converge to, and aggregate service health. Preserve evidence tied to correctness and access control; discard exhaust whose volume scales with audience size.

Keep less, on purpose.

## Further reading

- W3C, WebRTC 1.0: Real-Time Communication Between Browsers: https://www.w3.org/TR/webrtc/
