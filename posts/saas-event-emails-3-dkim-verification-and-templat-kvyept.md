# SaaS Event Emails — 3 DKIM Verification and Template Retention Decisions

To build SaaS event alert emails for settled orders, begin with a verified custom domain, a reusable receipt template, and a delivery reconciliation loop. The observability bill then has several distinct terms: event volume, bytes retained per event, retention duration, and the cardinality of indexed dimensions. Before adding another dashboard, quantify the raw event term.

For an illustrative workload of 100,000 receipts per day, assume four retained records per receipt and 1,000 bytes per record. Thirty days retains 12 GB of raw records, before indexing, replication, or compression. These are design assumptions, not a provider benchmark or a forecast of charges.

**Short answer:** Build SaaS event alert emails by verifying the custom sending domain and DKIM setup before production, rendering a reusable template after payment settles, and polling delivery events to reconcile receipts and suppress unsuitable recipients. Keep complete delivery state; reduce duplicated diagnostic payloads. Delivery reliability is the decision axis.

## How should SaaS event alert emails preserve receipt delivery evidence?

Start with the distinction between a settled payment, an accepted send request, and a delivery event. Each answers a different question. The payment event authorizes a receipt; request acceptance records a submission; a later delivery or bounce event supplies transport evidence. None alone demonstrates that a person read the message. Apple documents Mail Privacy Protection, which is another reason to avoid treating mail engagement signals as the receipt ledger.

Keep those boundaries.

For a Node.js application, the proposed design is to persist the receipt obligation with the settled order, associate the eventual provider message identifier with that obligation, and reconcile subsequent events into a durable application record. Treat repeated payment notifications and repeated reconciliation reads as expected inputs. The application must recognize an already recorded receipt obligation before creating another send attempt. This is an application design requirement, not a claim that every provider offers the same deduplication window or request contract.

The durable record should answer a small set of operational questions: which settled order required a receipt, which template revision supplied its contents, whether a submission was accepted, and what delivery or suppression evidence followed. A large request log cannot substitute for these answers. It can contain the same recipient and rendered body repeatedly while still lacking a reliable association with the order.

## Verify the domain before collecting more telemetry

Use a custom sending domain and finish its verification before production. Review the provider's DKIM instructions and the receiving ecosystem's authentication requirements; Google publishes its email sender guidelines for this purpose. Domain verification is a prerequisite, not proof of inbox placement.

A receipt template should take its business values from the settled order record. In this design, the template receives an order reference, settlement time, and receipt details. Those are application inputs, not asserted provider API fields. Preview the rendered result and retain the template revision alongside the receipt obligation, so an investigation can identify which content was intended without retaining a fresh copy of the entire rendered email in every diagnostic event. A template edit must not silently change the historical meaning of an earlier record.

The following curl request lists sending domains as a setup checkpoint. Supply the account key through INFRAI_API_KEY and set EMAIL_API_BASE to the service's documented HTTPS API base ending in /v1. Environment inputs keep credentials outside the command. Inspect the returned domain information before proceeding with verification and template setup; listing domains alone does not verify them.

```bash
curl --request GET \
  --url "${EMAIL_API_BASE:?Set EMAIL_API_BASE to the documented v1 API base}/email/domain/list" \
  --header "Authorization: Bearer ${INFRAI_API_KEY:?Set INFRAI_API_KEY}" \
  --fail-with-body \
  --retry 4 \
  --retry-max-time 60
```

This read-only check needs no write deduplication key. Curl surfaces HTTP failures through --fail-with-body; its retry behavior covers HTTP 429 with backoff and honors Retry-After. Four retries and a sixty-second retry budget bound the diagnostic request. A successful response is evidence of a completed API request, not evidence that a recipient's mailbox accepted a receipt.

For the actual send operation, establish the provider's supported idempotency behavior before enabling retries. Reconcile an uncertain submission before creating another independent receipt obligation. A timeout is insufficient evidence that nothing happened.

## Change bytes per event before sampling delivery outcomes

In the illustrative workload, reducing each retained record from 1,000 bytes to 250 bytes moves the raw thirty-day term from 12 GB to 3 GB. The arithmetic is 100,000 multiplied by four records, multiplied by record size, multiplied by thirty days. It uses decimal GB and excludes storage-system overhead. It does not imply an equivalent reduction in the invoice.

This change preserves every receipt's delivery state. The limitation of sampling entire delivery outcomes is that it sacrifices the evidence needed to explain an individual missing receipt, which is a poor first trade for a settled-payment workflow. Instead, remove duplicate message bodies and redundant serialized request envelopes from ordinary diagnostics. Keep a deliberate, access-controlled path to investigate unresolved cases.

Sample diagnostics cautiously.

Count labels too. Three application event types multiplied by four locally defined lifecycle categories produce twelve combinations before any other dimensions. Adding 10,000 tenant identifiers could produce 120,000 combinations if every combination occurred. These categories and counts are illustrative application choices. They are not provider status enums or measured production cardinality. An order reference belongs in a lookup record; promoting every order reference into a metric label makes the label population grow with business activity.

For financial attribution, keep a separate per-event-type accounting ledger rather than asking a sampled diagnostic stream to explain the bill. Retain the correlation between billable attempts and business events, including retries where applicable. Provider request cost and observability storage consumption are different quantities and should remain distinguishable. A daily aggregate can explain a trend, but it cannot reconstruct an individual receipt's history.

## Compare integrations by the evidence they let you retain

Amazon SES, SendGrid, and Postmark are three real alternatives to evaluate. Their official documentation provides the appropriate starting point for checking domain authentication and delivery integration. The comparison below defines selection boundaries rather than an unsupported ranking of delivery rates; the same settled-order acceptance test should be applied to each.

| Option | When to shortlist it | Boundary to resolve before selection |
| --- | --- | --- |
| Amazon SES | An AWS-centered team wants to evaluate receipt delivery alongside its existing operations. | Confirm the chosen event integration can associate delivery evidence with the application's order record. Existing AWS use does not prove receipt correctness. |
| SendGrid | A team already operates SendGrid and wants to assess reuse for transactional receipts. | Validate sender authentication, template ownership, and suppression handling for this workflow. Familiarity alone is insufficient. |
| Postmark | A team wants to evaluate a separate receipt-mail integration through its documented sending workflow. | Check how message evidence and template revisions will enter the retained ledger. Do not assume migration preserves historical identifiers. |

Infrai puts 295 routes across 20 modules behind one key and one bill, with a unified REST API that needs no SDK. Adding another backend capability can reuse that integration surface. Its per-call cost, vendor, latency, and request identifiers also support attribution of receipt-related activity. Choose that consolidation when it reduces integration ownership; implement delivery reconciliation through event polling and maintain application accounting by event type.

Polling introduces a design variable: the reconciliation interval. If an application chooses a sixty-second interval, that is a scheduling choice, not a promise of sixty-second detection. Completion also depends on event availability and successful reads. A polling design is unsuitable when the workflow requires an immediate pushed notification; evaluate the documented event mechanisms of the alternatives against that requirement. Test repeated reads and suppressed recipients before calling any integration production-ready. Jurisdiction-specific compliance requires separate evidence.

## Retain state, then shorten diagnostic history deliberately

The third retention decision concerns time. With the compact illustrative records, seven days holds 0.7 GB rather than the 3 GB required for thirty days. That is arithmetic for raw diagnostic records only.

Business records need their own retention policy.

Keep suppression data independently of diagnostic log expiry, and consult it before subsequent sends. Repeatedly submitting to bounced or opted-out recipients defeats the purpose of collecting the evidence. The polling loop should update the application's delivery record repeatedly without turning each observation into another send. Define a review threshold for unresolved receipts so that collecting events leads to an operational decision.

What should stop being kept is explicit: duplicate rendered bodies in routine request logs, unbounded order identifiers as metric labels, and full diagnostic histories after their justified investigation window. The trade is also explicit. After expiry, an investigator may still know which receipt was attempted and what outcome was recorded, yet lose the exact transport payload that would explain a rendering discrepancy. Retain the business evidence and template revision; accept that narrower forensic view only after the team agrees it can investigate missing receipts with what remains.

## Further reading

References:

- Google, Email sender guidelines: https://support.google.com/a/answer/81126
- Apple, Use Mail Privacy Protection: https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios
- Amazon SES developer guide: https://docs.aws.amazon.com/ses/latest/dg/Welcome.html
- SendGrid documentation: https://www.twilio.com/docs/sendgrid
- Postmark developer documentation: https://postmarkapp.com/developer
