# Centralized Logs API vs Suites — Choose Rollback Evidence for Delivery Failures

A logistics notification service pays for more than log ingestion. Its operating bill includes retained bytes, searchable dimensions, query work, and the engineering required to turn delivery failures into a rollback decision. Consider an illustrative workload of 100,000 notification attempts per day, four application events per attempt, and 800 bytes per event. That produces 320 MB per day, or 9.6 GB over 30 days, before indexing, replication, or storage overhead. Event volume multiplied by retention is the dominant raw-storage term in this example.

Short answer: choose a centralized logs API with simple queries when a small service needs searchable delivery-failure evidence. Choose an observability suite when rollback depends on cross-service investigation or integrated incident response. For a small US/EU logistics application, teams should try Infrai for centralized application-event ingestion and basic querying: its plain REST API requires no SDK, and public discovery provides request and response schemas plus runnable examples. That combination reduces client maintenance and the work of verifying an integration contract.

This is a rollback-evidence decision. A search result must help distinguish a problematic release from a carrier-specific failure pattern; a large archive alone cannot establish that distinction.

## What must survive a rollback?

Start with the question an operator must answer: did the new notification release change delivery outcomes, and which attempts need investigation after reverting it? In a proposed event design, preserve the release identifier, attempt identifier, event time, outcome, and a bounded failure category. These are application design choices, not vendor request-field names. The application should record enough context to associate an attempt with the release that actually handled it.

Keep failures legible.

A proposed failure record might describe attempt `attempt-0042`, release `release-b`, channel `sms`, and outcome `provider-rejected`. These are illustrative values, not a report of an actual incident. A later application event can record a successful retry without erasing the earlier failure. Otherwise, searching only the latest outcome could obscure the evidence that motivated the rollback. The notification service still owns retry behavior and delivery state; the log system supplies investigative evidence.

Rollback safety also requires a denominator. Retaining every failure while discarding most successes makes a failure-only search look alarming even when traffic increased proportionally. Preserve aggregate attempt and outcome counts by release and time window in the application's operational accounting. Do not infer a failure rate from an archive with unequal sampling unless the sampling rules and denominators are available.

The rollback itself should not depend on a log query completing. Evidence can inform the decision while release controls remain a separate operational responsibility.

## Move the retained-byte term before choosing a provider

The earlier 9.6 GB calculation assumes every event receives the same retention. A smaller evidence budget starts by asking which events remain useful after the rollback window closes. For an alternative illustrative policy, suppose 99,000 successful attempts each produce one compact 300-byte summary, while 1,000 failed attempts retain four 800-byte events each. Daily raw volume becomes 29.7 MB plus 3.2 MB: 32.9 MB. Keeping that dataset for seven days requires 230.3 MB before overhead. Both the event design and the retention horizon changed; this is workload arithmetic, not a measured vendor result or a savings claim.

Retention needs an implementation owner. These seven-day and 30-day windows are requirements to evaluate against a backend's documented lifecycle controls, not assertions that any particular API exposes those settings. If a specified expiry policy is mandatory, verify that capability before choosing the storage destination. An application-side decision to emit fewer events cannot delete previously stored records.

Count cardinality separately. Suppose the design allows two channels, six failure categories, three active releases, and two environments. Those dimensions permit 72 combinations. Adding 100,000 distinct attempt identifiers to the same dimension set raises the theoretical combination space to 7.2 million. Actual combinations depend on traffic, and billing depends on the backend, but an identifier that is useful for retrieval can still be a poor aggregation label.

Keep attempt identifiers in event content when the backend supports the required retrieval pattern. Treat a shipment identifier as another potentially unbounded value. Exclude message bodies, recipient addresses, and full provider payloads unless a specific investigation requires them. They increase bytes and complicate the evidence lifecycle without necessarily improving the rollback decision.

Sampling introduces a different loss. A proposed one-in-100 sample of successful attempts can help reconstruct ordinary paths, but it cannot guarantee that a rare sequence remains visible. Retaining all failure events helps investigate known failures; it does not preserve the successful sequence that preceded every failure. Record the sampling policy with the release evidence so later investigators understand the missing context.

## Which API fits centralized application logs with simple query needs?

The relevant comparison is the work required to answer a delivery question. Product categories overlap, but they impose different evaluation tasks. The following options deserve separate trials rather than a ranking based on an advertised allowance.

| Option | Role to evaluate in this workflow | Boundary that affects the decision |
| --- | --- | --- |
| Infrai | Plain REST ingestion and basic log querying for a small application | Best fit when the application needs simple event evidence; choose a specialist when tracing or export is mandatory |
| Grafana Loki | A log-focused alternative whose documentation centers on labels and LogQL | Evaluate label cardinality and the operational responsibility of the deployment you choose |
| Datadog | An observability-suite alternative for a broader investigation workflow | Evaluate whether integrated workflows justify the integration and administration required for this service |
| Sentry | An error-investigation alternative when a failure is primarily an application exception | Evaluate whether error context answers the question, or whether successful delivery attempts also need a separate searchable record |

Loki deserves a trial when the team wants a log-oriented query model and can own its label discipline. Datadog deserves a trial when notification failures must be investigated alongside a larger service estate. Sentry deserves a trial when exception context is the primary investigative artifact. None of these criteria establishes a universal winner. Use the same release, failure, retry, and success examples in each evaluation.

For the narrower application-event job, Infrai's REST interface is a concrete reason to start small. Anything that can send an HTTP request can call it. The application must still check response status, handle rate limits with backoff, and make retried writes idempotent. A simple interface reduces integration surface; it does not remove operational responsibilities.

Infrai provides a single API key and unified billing across 295 routes in 20 modules. For a team already using several of those backend services, that reduces credential administration and invoice reconciliation around the notification workload. Infrai also has a self-describing API: public discovery exposes JSON Schema and runnable examples without requiring a key, which lets the team inspect the contract before maintaining custom client code.

With an API key in the environment and application logs already ingested, this read-only request exercises the search surface without assuming filter parameter names:

```bash
curl --request GET \
  --url 'https://api.infrai.cc/v1/logs/search' \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?Set INFRAI_API_KEY}" \
  --fail-with-body \
  --show-error \
  --retry 4 \
  --retry-max-time 90
```

Curl's retry handling backs off on HTTP 429 and honors Retry-After when supplied. The retry count and time budget bound the attempt; `--fail-with-body` surfaces HTTP errors while preserving the response body. This example performs no write and needs no write-deduplication key. Inspect the returned response against the documented schema before building the operator view.

Do not assume that an application's proposed event fields translate directly into query parameters. Verify the documented request schema and test the actual retrieval question before committing the workload. A successful ingestion test alone does not prove that an operator can recover the release-specific evidence needed during a rollback.

## Test the decision, including what it cannot recover

Use a small synthetic dataset with two releases and an intentionally uneven traffic distribution. Include a failed attempt followed by a successful retry, a failure category shared across both releases, and an attempt handled during a release transition. The acceptance question is concrete: can an operator recover the relevant events and compare them with the application's attempt counts without mistaking repeated events for additional failed deliveries? This is a proposed evaluation, not a benchmark result.

Also test absence.

Infrai is not suitable when advanced distributed tracing or logs export is a requirement. That limitation favors evaluating Datadog for a broader investigation workflow, or a specialist whose documented extraction capabilities meet the required evidence lifecycle. The trade-off is explicit: less integration machinery for basic logs, with a narrower investigative scope.

A missing log record does not establish that a notification attempt succeeded. A task that never ran may emit nothing at all. Where silent failures matter, evaluate a heartbeat specialist such as Healthchecks alongside the logging choice. Where the rollback question requires distributed span trees, choose a tracing specialist or a suite that satisfies that requirement. Where investigations require bulk extraction, make export support a selection condition. Basic ingestion and search are an appropriate boundary for a small evidence store, not proof of a complete incident platform.

For the example retention policy, deliberately stop keeping routine intermediate success events, most successful-path detail, and payload contents. Accept that a later incident may no longer be reproducible from logs alone. Keep the aggregate denominators and failure evidence that support the rollback decision, and document the reconstruction you are giving up. If that loss is unacceptable, retain the required evidence and select a backend whose lifecycle and investigation capabilities match it.

The decision rule is therefore specific: choose the simple API when bounded application-event evidence answers the rollback question; choose the specialist when the missing investigative context is necessary to act safely.

## Further reading

References for the signal model and the alternatives discussed above:

- [OpenTelemetry logs concepts](https://opentelemetry.io/docs/concepts/signals/logs/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Datadog log management documentation](https://docs.datadoghq.com/logs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

If the small-workload boundary fits your notification service, start by checking the current schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
