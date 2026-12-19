# MES-CRM

MES CRM uses Make and AppSheet to process incoming business inquiries. Each new case starts as a business opportunity (BizOpp) with qualification `U00 - Pending`. The AppSheet conversion bot creates a Lead after acceptance.

## Process guides

- [Email to BizOpp](docs/email-to-bizopp.md) explains how to distinguish a duplicate message, an update to an existing case and a new inquiry.
- [Module 8 · Company and contact resolution](docs/module-08-company-contact.md) explains when to reuse a CRM record, research a missing identity or ask for review. It includes the AppSheet field mapping and test procedure.

**Preview status as of 19 December 2026**  
Modules 7 and 8 were tested separately. They return proposals without changing AppSheet. The mailbox scenario and test runners were inactive after testing. The production handoff between the two previews remains pending.

Keep mailbox data, Make exports with connection details, CRM records and execution logs out of this public repository.
