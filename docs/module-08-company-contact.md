# Module 8 · Company and contact resolution

[Documentation home](../README.md) · [Email to BizOpp](email-to-bizopp.md)

Module 8 answers two questions for a new BizOpp. Which company issued the inquiry? Which person at that company sent it?

**Current mode — `PREVIEW_ONLY`.** The Make scenario returns existing keys, proposed records or a review reason. It performs two AppSheet `Find` calls and has no create, edit, email or mailbox trigger. A review result does not open a task or notify a user.

## What the reviewer receives

| Returned action | Meaning | What to check |
| --- | --- | --- |
| `REUSE_BOTH` | The existing contact and company agree. | Reuse the returned company ID and corporate email key. |
| `DRAFT_CONTACT` | The company exists and the sender appears to be a new person. | Check the name, corporate email and company link. |
| `DRAFT_BOTH` | The company and contact both appear to be new. | Check the issuing entity, official sources and named sender. The company key stays blank. |
| `REVIEW` | The evidence is incomplete or inconsistent. | Read `reason` and `evidence`. Resolve the conflict before registering anything. |
| `SKIP` | The upstream action was different from `PREVIEW_NEW`. | Keep the original Module 7 outcome. |

**Example.** An employee forwards an RFQ signed by a named buyer. The buyer's email domain matches one company website. The corporate email is absent from Contacts. If the name and address agree, Make proposes one contact linked to the existing company. If two companies share that website, Make returns `REVIEW` and leaves both drafts empty.

## How matching works

1. **Find the original sender.** Make AI extracts the issuer, first name, last name and job title. The resolver checks those values against the message. For an internal forward or an `FW:` or `FWD:` subject, it looks for one distinct external author in the forwarded headers. Missing or conflicting authors require review.
2. **Check the email address.** Compare the trimmed corporate address without regard to case. Preserve the stored key for reuse. An address found only in the alternate `Email` field needs review. Known personal mail providers, procurement portals and automated senders also require review.
3. **Check the company.** Compare the sender domain with the hostname in `Companies[URL]` after removing a leading `www.`. Cross-check the normalized issuer name when available. A name match alone cannot establish the company. Duplicate domains, different company matches or a conflict with Module 7 stop the draft.
4. **Verify the relationship.** An existing contact must point to the same unique `CompanyID`. A missing link, a different company or a contact marked pending, under review, inactive, blocked or rejected requires review. Never silently reassign a contact.
5. **Check a missing contact.** A new contact needs a supported name consistent with the sender address. A shared mailbox such as a tender desk cannot supply a new person's identity. A known company and a clear signature can produce a contact draft without web research.

The current scenario reads the Companies and Contacts tables before the resolver checks eligibility. Filter for `PREVIEW_NEW` in the future caller to avoid unnecessary AI and AppSheet calls. Review lookup volume before enabling mailbox traffic.

## When Make searches the web

Make AI Web Search runs if a new issuer needs confirmation or a known company lacks a clear named sender. The only email-derived input to the web query is the company domain. The separate signature extraction step uses the sender, subject and message text.

- Require an HTTPS source on the exact company host or its `www.` equivalent. Compare the public name with the issuer, allowing common legal suffixes.
- If the message lacks a supported person, check for one exact email match in the returned public directory entries. The entry must have a cited official source and a consistent surname.
- Keep the source URLs and match basis in `evidence`. Review the original source before approval. A domain match alone cannot authenticate a sender.
- Missing citations, inconsistent names or insufficient evidence for a person produce `REVIEW`. The preview does not propose a company on its own.

## Make inputs and outputs

Call **MES CRM 08 - Company and contact preview** on demand. The test runner supplies simulated upstream values. The live Module 7 connection is pending.

| Input | Source |
| --- | --- |
| `action` | Module 7 result, normally `PREVIEW_NEW` |
| `sender`, `subject`, `bodyText` | Original email fields retained by the caller, including forwarded headers |
| `preview` | Module 7 JSON text with proposed BizOpp fields, including any company or contact references |
| `evidence` | Module 7 JSON text with the issuer and original email when available |

The output includes `action`, `reason`, `companyId`, `contactKey`, `companyDraft`, `contactDraft`, `research`, `evidence` and `writeMode`. Parse the drafts and evidence as JSON text. An empty draft is `{}`. Research returns `SEARCHED` or `NO_SEARCH`. Only `REUSE_BOTH` returns a populated `contactKey`. Branch on the action before using any identifiers.

## Proposed AppSheet values

| Table | Field | Value |
| --- | --- | --- |
| Companies | `Name`, `URL` | Public name and HTTPS website derived from the checked domain |
| Companies | `Type`, `Status`, `Source of Connection` | `Customer`, `00.Fresh`, `Email` respectively |
| Companies | `CompanyID` | Omitted for a new company. Obtain the actual key after creation. |
| Contacts | `First Name`, `Last Name`, `Corporate Emails` | Supported name and original corporate email. The address is the contact key. |
| Contacts | `Job Position` | Include only when supported by the message. |
| Contacts | `Company` | Existing company ID, or omitted until the new company has a key |
| Contacts | `Status` | `Under Review` |

## Future registration sequence

These steps apply only after a separate write workflow is approved and tested.

1. Recheck the corporate email and company immediately before writing. Stop on any new conflict.
2. Reuse an existing company or create it once. Capture the returned `CompanyID`.
3. Put that key in `Contacts[Company]`. Reuse or create the contact and confirm the stored `Corporate Emails` key.
4. Map the company key to `BusinessOpportunities[BizOppCompany]` and the contact key to `BusinessOpportunities[BizOppContact]`. Keep new BizOpps at `U00 - Pending`.
5. If contact creation fails, retain the confirmed company key. Recheck it on retry to avoid a second company.

## Run the sample tests

1. Keep the mailbox scenario and test schedule off. Check that the runner calls the preview and both AppSheet operations are `Find`.
2. Open **MES CRM 08 - Test sample company and contact emails** in Make. Select **Run once**. The runner uses synthetic emails, simulated Module 7 results, current CRM lookups and one public company search under the tested conditions.
3. Inspect the final verification module. Check `total`, `passed`, `allPassed`, the case summary and both draft examples. Check that every result has `writeMode = PREVIEW_ONLY`.

| Sample | Expected result |
| --- | --- |
| New company and named sender | `DRAFT_BOTH` with an official citation and no invented company key |
| Forwarded message from a new person at a known company | `DRAFT_CONTACT` with the existing company key |
| Duplicate website domain | `REVIEW` |
| Existing contact without a company link | `REVIEW` |
| New shared inbox | `REVIEW` |
| Personal email provider | `REVIEW` |
| Multiple external authors in a forward | `REVIEW` |
| Issuer and sender domain point to different companies | `REVIEW` |
| Existing BizOpp | `SKIP` |

**Recorded result on 19 December 2026** — All nine Make cases passed. Existing contact reuse was checked separately in a local test. No CRM records were created or modified. The test depends on current CRM matches and public sources. If a repeat run differs, inspect those dependencies and the review reason before changing a rule.
