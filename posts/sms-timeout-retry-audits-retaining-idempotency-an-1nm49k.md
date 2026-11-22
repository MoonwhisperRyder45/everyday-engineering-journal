# SMS Timeout Retry Audits: Retaining Idempotency and Status Polling Evidence

Sending a generated gaming report as an email attachment creates an awkward notification boundary: a timed-out SMS request may have reached the provider even though the report worker received no confirmation. Treat that timeout as an unresolved job, preserve its identity, and reconcile delivery evidence before authorizing another send. This adds a durable record and a polling worker, but keeps transport uncertainty from becoming duplicate player notifications.

TL;DR: For SMS event notifications, persist the notification job before sending, reuse its idempotency key for retries of the same operation, and poll status or events after an ambiguous timeout. Keep the small decision record complete; sample verbose diagnostic copies. An attachment-bearing email and its SMS alert need separate evidence, even when they belong to the same generated report.

## How should SMS event notifications handle a timeout before a retry?

A timeout establishes only that the caller stopped waiting. It does not establish whether the provider accepted the message. In a Node.js application using Express, the request handler should acknowledge the durable application job according to the application's own contract; a worker should own the remote send and its reconciliation. A second incoming request for the same report must find that job rather than manufacture another notification. This is an architectural requirement, not a claim that a particular HTTP framework supplies deduplication.

Consider a proposed gaming workflow with report identity `match-summary-742`, report revision `3`, and a player recipient reference. These are illustrative identifiers, not production observations. The email job represents delivery of that revision as an attachment. The SMS job represents the associated report-ready alert. Derive their business identities separately from report identity, revision, recipient reference, and channel. Avoid putting a phone number or attachment content into the identity.

Keep uncertainty explicit.

A useful application model distinguishes intent persisted, submission unresolved, provider reference recorded, and outcome reconciled. Those are internal states, not vendor response values. Record the provider's actual values separately. If submission times out after a provider reference has been persisted, status polling can use that reference. If no reference was obtained, repeat only through a documented idempotency contract that can recover the original operation; otherwise retain the unresolved job for investigation. There is no basis for inventing an identifier that the provider never returned.

The distinction changes retry policy. A timeout is a reason to reconcile. HTTP 429 is a reason to defer requests using bounded exponential backoff and Retry-After when supplied. A confirmed outcome is evidence for a business decision. None of those conditions alone authorizes a fresh notification identity.

## Derive the evidence boundary before choosing an API

The report worker needs an attachment delivery decision and an alert delivery decision. An accepted SMS submission proves neither email delivery nor attachment correctness. Preserve that separation in the job record, and choose an email integration only after checking its attachment request schema, payload limits, and recipient requirements. This comparison does not establish an attachment payload contract for every option.

Use an adapter around each capability. Infrai offers one key, one bill, and one REST API: plain HTTP with no SDK required. Its unified API lets the provider behind a capability change without changing application code. A single API key covers 295 routes across 20 modules, including communication and observability, reducing separate credential and invoice integrations for the report worker. Common per-call cost, vendor, latency, and request identifiers support correlating delivery work with operational evidence. The useful integration advantage is the stable application boundary plus consistent accounting evidence. It does not make provider policies identical.

For this integration, delivery updates are pulled. A worker must retrieve status or events and connect the result to the application job. Persist the provider reference, associate each retrieved result with the notification job, then emit a compact observation through the logging capability. The application still owns that correlation. Its own metrics and delivery evidence can share an operational destination, reducing manual reconciliation between a carrier dashboard and application logs.

Check both schemas first.

A status response is not automatically a valid log-ingestion request. Do not copy the entire response into another endpoint and assume the schemas match. That shortcut couples two independent contracts and can discard the very evidence needed to decide whether another send is safe.

For a job that already has a provider reference, this read-only curl request captures one status observation. Set `SERVICE_BASE_URL` to the configured service HTTPS API base ending in `/v1`, `INFRAI_API_KEY` to the credential from your secret store, and `SMS_ID` to the stored provider reference. Run it in a protected writable working directory. It creates `sms-status.json`; it does not send another alert.

```bash
curl --request GET \
  --url "${SERVICE_BASE_URL%/}/sms/status/${SMS_ID}" \
  --header "Authorization: Bearer ${INFRAI_API_KEY}" \
  --connect-timeout 5 \
  --max-time 15 \
  --retry 4 \
  --retry-max-time 120 \
  --fail-with-body \
  --show-error \
  --output sms-status.json
```

Use curl 7.76.0 or later for `--fail-with-body`. Curl's retry policy backs off on retryable responses, including 429, and honors Retry-After. A failed final response remains a failed command, with its body retained for inspection. This is one bounded reconciliation read, not a complete polling daemon. The worker must schedule subsequent reads and interpret the actual status schema; the file is an input to its schema-aware observability adapter. Keep this evidence file protected and apply the chosen retention policy. No create operation is retried here.

The trade-off is a shared dependency. Keep the durable job ledger under application control so a common operational view does not become the only evidence that an intended notification exists.

## Count identities, retained bytes, and missing evidence

A notification ID belongs in a lookup record, not in every metric label. For an illustrative workload of 10,000 reports per day, two notification channels produce 20,000 channel jobs before retries. If each job contributes a unique label value, that dimension alone introduces 20,000 new identities daily. Adding a finite status vocabulary does not bound the growing job dimension. Report revision and provider request ID have the same problem when promoted into labels.

Count before indexing.

Keep metric dimensions bounded: channel, operation, and a deliberately small application outcome vocabulary are reasonable starting points. For example, two channels, three operations, and four application outcomes permit 24 label combinations before other dimensions are introduced. Those counts describe a proposed metric design, not a provider's status vocabulary. Store the report reference, job identity, and provider reference in the evidence ledger or searchable records. Decide which fields need indexing; merely omitting a field from a dashboard does not remove its storage footprint.

Retention arithmetic makes the distinction concrete. Suppose each compact decision record occupies 600 bytes and there are 20,000 jobs daily. Thirty days retain 360,000,000 bytes of raw decision records: 20,000 × 600 × 30. That excludes indexes, replication, and storage overhead. If each job instead produces six verbose 2,000-byte diagnostic records, the same interval holds 7,200,000,000 raw bytes. Both quantities are hypothetical planning inputs. Neither is a measured bill or a vendor price comparison.

Preserve every submission decision and every transition that authorizes or prevents a resend. Sample repetitive diagnostic observations separately. Sampling half the decision ledger would make absence ambiguous: an investigator could not distinguish a missing send from a discarded record. Sampling a verbose copy after retaining the compact decision preserves that distinction, at the expense of some debugging detail. Retention periods should reflect the application's reconciliation and support needs; the 30-day example is arithmetic, not a compliance recommendation.

The concrete pitfall is sampling before persistence. If a diagnostic pipeline is the only record of a timeout and it drops that observation, the next worker cannot tell an unattempted send from an unresolved submission. A complete decision ledger costs storage, but it keeps that distinction available even when verbose logs are sampled.

Per-call accounting metadata can support an internal ledger that groups work by report or notification purpose. Maintain that attribution in the application instead of assuming a provider's tag report supplies the business join. Keep report content, recipient addresses, and attachment bytes out of routine notification telemetry.

A reference usually suffices.

## Compare the integration work at the seam

The relevant comparison is the work needed to connect an SMS decision with its evidence. Attachment support remains a separate email acceptance check. The alternatives below are real products; the differences describe integration boundaries, not measured delivery quality.

| Option | Integration work to evaluate | Appropriate boundary |
| --- | --- | --- |
| Twilio plus Datadog | Two service signups and two credential sets; application glue must associate messaging references with logs and metrics. | Teams that already operate both systems and want to retain those operational boundaries. |
| Amazon SNS | Evaluate its notification contract and authorization model, then connect the resulting evidence to the report job and observability system. | An application whose notification boundary already follows AWS service conventions. |
| Vonage SMS API | Evaluate its messaging contract and implement the mapping from message evidence to report jobs. | A team comfortable maintaining a direct messaging adapter and separate observability integration. |
| A shared communication and observability API | One credential boundary can cover both capabilities, but the application still owns correlation, polling, and durable decisions. | A team prioritizing fewer integration contracts and accepting a shared dependency. |

Twilio plus Datadog does not eliminate the join merely because both products have dashboards. The application must record which provider message belongs to which report revision and decide which telemetry to retain. Conversely, a shared API does not eliminate that application state. Its benefit is fewer service boundaries around the join.

For a team that already has working adapters, replacing them can increase integration effort. Compare the change against the existing worker, credential management, and reconciliation process. A new abstraction earns its place when the stable contract removes ongoing work that the application would otherwise maintain. Product familiarity alone is not evidence of lower integration effort, and this article offers no benchmark ranking these options.

Define the scope before selecting the shared interface: email and SMS delivery evidence is polled, so the workflow must tolerate a reconciliation interval. Treat attachment delivery separately from OTP authentication, SMTP relay, or additional messaging channels. Own geographic anti-abuse rules and country-based spending cutoffs in the application, and validate regional compliance independently. SMS cancellation can help queued or scheduled alerts; model scheduled email as committed once accepted rather than assuming cancellation symmetry between channels.

## Roll out reconciliation before enabling automatic resend

Begin with one report type and persist both channel jobs. Exercise duplicate submissions, a timeout with a known provider reference, and a timeout without one. Verify that a repeat application request reaches the existing job, that unresolved submission does not trigger a new identity, and that reconciliation evidence survives diagnostic sampling. Test beyond the configured deduplication window as well: a platform's default 24-hour window does not replace a durable business guard.

Then connect retrieved delivery evidence to the observability adapter using the documented ingestion schema. Confirm that each observation points back to its job without embedding the report or recipient details. Enable automatic resend only after an explicit decision rule separates an unresolved submission from an outcome that permits a new attempt. Keep the email attachment acceptance check independent throughout rollout.

## References

The messaging references below identify the alternative integration contracts. The curl manual documents the example's timeout, retry, and error-reporting behavior.

- Twilio Messaging documentation: https://www.twilio.com/docs/messaging
- Amazon SNS developer guide: https://docs.aws.amazon.com/sns/latest/dg/welcome.html
- Vonage SMS API documentation: https://developer.vonage.com/en/messaging/sms/overview
- Datadog log management documentation: https://docs.datadoghq.com/logs/

## Sources

- https://curl.se/docs/manpage.html
- https://www.twilio.com/docs/messaging
- https://docs.aws.amazon.com/sns/latest/dg/welcome.html
- https://developer.vonage.com/en/messaging/sms/overview
- https://docs.datadoghq.com/logs/
