# Email to BizOpp

[Documentation home](../README.md) · [Company and contact resolution](module-08-company-contact.md)

A forwarded tender may appear in several email threads. Treat the message, the conversation and the business opportunity as three separate records. A new message can belong to an existing BizOpp.

## What each identifier answers

| Identifier | Question | How Make uses it |
| --- | --- | --- |
| Message ID | Have we already processed this email? | Check the processed-message and email-link records. A reply can have a new message ID. |
| Thread ID | Have we seen this conversation? | Use the Outlook conversation ID to find candidate links. Check them against the CRM and the tender reference. |
| BizOpp ID | Which opportunity owns the correspondence? | Keep the same opportunity across forwards, replies and changes of thread. |
| Lead ID | Has the opportunity been converted? | Verify the Lead in AppSheet. The naming convention alone cannot confirm conversion. |

## Processing stages

The diagram shows decisions made during intake. The last step is the proposed handoff between two separately tested Make scenarios.

```mermaid
flowchart TD
    A["Incoming email"] --> B{"Message already recorded?"}
    B -->|Yes| C["Skip duplicate"]
    B -->|No| D["Classify and match the case"]
    D -->|Unrelated| E["Skip"]
    D -->|Files required| F["Hold for documents"]
    D -->|Existing Lead| G["Hold for Lead handling"]
    D -->|Existing BizOpp| H{"Tender change?"}
    H -->|Yes| I["Review the proposed change"]
    H -->|No| J["Identify the existing BizOpp"]
    D -->|Unclear| K["Manual review"]
    D -->|New inquiry| L["Preview a pending BizOpp"]
    L -.-> M["Module 8 company and contact checks"]
```

| Module | Responsibility | Current scope |
| --- | --- | --- |
| 1–4 | Watch Microsoft 365 mail, check duplicates, classify and route the message. | Mailbox intake remained off during preview tests. |
| 5 | Match the thread, tender reference and customer against AppSheet records. | A match can identify an existing BizOpp or Lead. Conflicting evidence requires review. |
| 6 | Read and store attachments. | Deferred. The email-only preview holds messages that need documents. |
| 7 | Extract the inquiry, call the matcher and prepare the proposed BizOpp fields. | On-demand preview. Service line and business unit suggestions are provisional. |
| 8 | Resolve the customer and named contact for a new opportunity. | On-demand preview with read-only AppSheet lookups and conditional public research. |

## How to use the Module 7 result

| Action | Next step |
| --- | --- |
| `PREVIEW_NEW` | Check the proposed name, scope, issuer, reference, deadline and qualification. Use [Module 8](module-08-company-contact.md) to check company and contact references. |
| `LINK_EXISTING` | Use the matched BizOpp as the proposed destination. The preview does not save the link. |
| `REVIEW_CHANGE` | Compare the changed terms with the existing BizOpp. A deadline extension should retain the same case. |
| `REVIEW` | Check missing references, conflicting matches or ambiguous tender details. Never infer a new opportunity from an unmatched update. |
| `HOLD_LEAD` | Keep the message out of new BizOpp registration. |
| `HOLD_DOCUMENTS` | Obtain the missing document evidence before processing. |
| `SKIP_DUPLICATE` or `SKIP_UNRELATED` | End processing for this message. |

The preview requires a reliable tender reference for a new inquiry. It checks closing dates against wording in the message. A message body longer than 12,000 characters requires review. Check the original inquiry date when an employee forwards a request.

## After conversion

The conversion bot uses the convention `Lead_<BizOpp ID>`. A separate hourly Make process checks the actual Lead records and fills missing Lead IDs on stored email links for the same BizOpp, including links on other threads. It preserves populated IDs. It covers only emails already in the link store.

## Test coverage and remaining work

On 19 December 2026, six Module 7 samples passed in Make. They covered a new forwarded RFQ, existing correspondence, a deadline extension, an unmatched change, a missing reference and an unrelated newsletter. [Module 8 has its own nine-case test](module-08-company-contact.md#run-the-sample-tests).

Before live registration, connect the previews, validate service lines and ownership against the approved knowledge base, and implement duplicate-safe record creation and email linking. Test retries and partial failures before enabling mailbox intake.
