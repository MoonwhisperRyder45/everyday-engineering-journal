# Node.js Mail Cutovers — TXT Record Verification and Email Confirmation for Domain Ownership

Require a fresh DNS TXT challenge before authorizing domain-wide sending, and use email confirmation for contact approval during a media mail cutover. Short answer: TXT record verification demonstrates control of a DNS publishing path; an email link demonstrates access to a mailbox. Neither observation alone establishes that SPF, DKIM, and DMARC are ready or guarantees delivery.

Wait for evidence.

This decision record proposes a Node.js onboarding worker for a publisher moving newsletter traffic. Its decision axis is propagation delay versus cutover speed, with an additional constraint: repeated observations should not become an unlimited telemetry stream. The chosen operational angle is launch sequencing. Establish authority, stage authentication, and activate traffic through separate transitions.

## Can TXT record verification prove domain ownership better than email confirmation?

For this workflow, DNS control is the relevant authority. A fresh, unpredictable challenge bound to the tenant, domain, and pending request is the proposed gate. Its presence demonstrates that someone could publish the requested value at that name. It does not establish legal ownership, validate an organization's identity, or prove exclusive control. A delegated subdomain can have a different operator from its parent. The service must therefore authorize only the namespace actually verified.

Email answers a narrower question.

A link sent to a mailbox can establish access to that address. It does not demonstrate permission to modify DNS. For the media scenario, an editor approving a newsletter contact and an administrator authorizing a sending domain are separate roles; the design should accommodate both approvals without treating them as interchangeable.

The invariants follow from that separation: bind each challenge to one onboarding request, reject a mismatched or expired challenge, and keep contact approval independent of DNS readiness. Store the verified name with the authorization. A challenge at a delegated newsletter subdomain must not authorize its parent or sibling domains.

| Option | Evidence obtained | Timing boundary | Decision |
| --- | --- | --- | --- |
| TXT challenge | Ability to publish the requested value at the challenged DNS name | Cached positive and negative responses can delay observation | Required before sending authorization |
| Email confirmation | Access to the addressed mailbox | Completion depends on message receipt and human action | Contact approval or escalation |
| Both, with separate states | DNS control and mailbox access | Each gate has its own completion time | Chosen for the publisher's onboarding |

The additional state costs implementation effort. It earns its place because a launch operator can distinguish “waiting for the editor” from “waiting for a DNS observation,” without reissuing credentials or weakening the authority check.

The trade-off is slower activation and more state to reconcile. DNS proof is not suitable for authorizing a mailbox-only resource when the user has no DNS access; email confirmation fits that narrower boundary. Conversely, mailbox access cannot establish the DNS publishing authority needed here. This limitation should be explicit in the onboarding interface (and in the launch checklist).

## How does propagation constrain the critical path?

Publish before switching traffic.

DNS TTL governs caching, and negative responses also have caching rules. Lowering a TTL at cutover time does not evict responses already cached under an earlier value. Two resolvers can consequently return different observations without either serving as a global propagation oracle. Checking two resolver paths is a proposed diagnostic sample, not proof that every receiver sees the new records. A pending observation should remain pending until the chosen readiness policy is satisfied or the request expires.

The proposed sequence is `challenge_issued`, `control_verified`, `authentication_ready`, then `sending_enabled`. Customers may stage authentication records earlier; the service must withhold sending authorization until its gates pass. For a newsletter launch, retain the existing sending path during observation and move traffic only after readiness checks. This trades a slower cutover for a clearer failure boundary. A deadline can change scheduling; it cannot strengthen missing evidence.

The following curl request illustrates the worker's critical operation through a hypothetical internal interface. The endpoint is a proposed contract, not a public API or a DNS standard. A check request schedules an observation; its successful acceptance must not itself mark the domain verified.

```bash
curl --fail-with-body --silent --show-error --request POST 'https://onboarding.example/verification-checks' --header 'Content-Type: application/json' --data '{"request_id":"newsletter-launch-001","domain":"news.example","expected_state":"challenge_issued"}'
```

The worker retrieves the stored challenge, performs the lookup, compares the complete TXT value, and commits a conditional transition against that request's current state. RFC 1035 permits multiple character strings within TXT RDATA. Join strings within the candidate record when interpreting its value; do not join separate records into an apparent match. Duplicate job delivery should recheck or return the recorded result, rather than minting a new challenge.

That detail matters: a displayed TXT value split into strings can look different while carrying the same application value.

SPF, DKIM, and DMARC then require their own checks. SPF defines sender authorization and its DNS lookup limits. DKIM associates public keys with selectors. DMARC evaluates alignment between the visible author domain and an authenticated SPF or DKIM identity. Merely finding all three records does not show that actual messages authenticate and align, so the readiness process should include controlled message validation before shifting newsletter traffic. These standards address authentication and policy; they do not promise inbox placement.

## What evidence should survive the launch?

Keep decisions longer than repetitions.

Use bounded status labels such as `pending`, `matched`, `mismatched`, and `expired` for aggregate metrics. Putting a domain or nonce into a metric label grows cardinality with onboarding volume. Detailed evidence belongs in a restricted event record, with retention chosen for investigation and authorization review. Avoid logging the challenge value when a request identifier and comparison result suffice.

Consider an explicit planning example, not a measured workload: 1,000 pending domains checked 12 times per day generate 12,000 observation events daily. At an assumed 500 bytes per stored event, retaining every observation for 30 days yields 180,000,000 bytes before indexes, replication, or compression. Keeping that same stream for 7 days yields 42,000,000 bytes on the same assumptions. This calculation excludes the final authorization record, which needs a separate retention decision. A smaller observation window reduces investigation history; sampling repeated unchanged results reduces detail further. Preserve state transitions and unexpected changes even if routine negative observations are sampled, because a summary count cannot explain which evidence caused activation.

Count labels separately. With 1,000 domains and 4 possible status values, a metric labeled by both has up to 4,000 combinations before other dimensions; a status-only metric has 4. These are schema bounds, not predictions of active series.

Poll less as a request ages, with a bounded retry policy and an explicit deadline. Do not repeatedly resend confirmation mail as a side effect of DNS polling. Different operations need different retry budgets.

## Rejected option and its valid use case

Email-only authorization is rejected for domain-wide sending. It remains appropriate when the resource being authorized is the mailbox itself, such as confirming an account contact.

An escalation may help an editor reach the DNS administrator, but it must not silently turn contact approval into sending permission. Likewise, loss of a mailbox should not erase an independently recorded DNS-control decision. Treat recovery as a new authorization process with its own evidence and scope.

For the publisher, the chosen policy is deliberate: stage records early, prove control of the exact namespace, validate message authentication, and retain enough evidence to explain the activation decision. Cutover speed comes from preparation and bounded observation, with pending gates visible to the launch team.

## References

- https://datatracker.ietf.org/doc/html/rfc1035
- https://datatracker.ietf.org/doc/html/rfc2308
- https://datatracker.ietf.org/doc/html/rfc7208
- https://datatracker.ietf.org/doc/html/rfc6376
- https://datatracker.ietf.org/doc/html/rfc7489
