# Macaulay Mobility | Trade Intelligence & Lead Automation

**Portfolio case study · Christiana Thomas Elumelu · December 2026**

[Explore the live commercial website](https://macaulay-mobility-group.rationalcoach256.chatgpt.site) · [View the trade inquiry page](https://macaulay-mobility-group.rationalcoach256.chatgpt.site/contact)

> A live automotive trade inquiry platform that connects a public-facing business website to automated acknowledgements, a private lead register and decision-ready market analytics.

## 01 · Business challenge

An automotive sourcing and distribution business needs a structured way to capture prospective buyers' requirements, identify their target markets and services, acknowledge inquiries promptly and follow each opportunity through its lifecycle. Unstructured messages make it harder to compare demand or prioritize follow-ups.

The project turns a static website into an operational inquiry workflow. It is designed for international trade inquiries, not online purchases or binding quotations.

## 02 · Solution architecture

```mermaid
flowchart TD
    A[Public commercial website] --> B[Trade inquiry form]
    B --> C[Verified email and consent]
    C --> D[Private response register]
    C --> E[Apps Script submission trigger]
    E --> F[Branded email acknowledgement]
    D --> G[Formula-driven lead pipeline]
    H[Private lead actions and follow-up dates] --> G
    G --> I[Inquiry intelligence dashboard]
    D --> J[New response notifications]
```

| Component | Implementation | Business value |
|---|---|---|
| Website | Responsive HTML and CSS, hosted publicly | Clear information and inquiry entry point |
| Inquiry capture | Google Forms, verified email and explicit consent | Structured, repeatable data collection |
| Automated response | JavaScript / Google Apps Script on form submission | Prompt branded acknowledgement |
| Lead register | Google Sheets, linked form responses | Private, centralized inquiry records |
| Pipeline | Array formulas, ID-based lookup, status dropdowns | Track each opportunity and next action |
| Analytics | KPI formulas and demand charts | Monitor service and market interest |

## 03 · Data design and analytical logic

Each inquiry captures a timestamp, verified contact email, name, optional company, selected services, selected target markets, requirements and consent. Visitors can choose multiple services and markets and submit separate inquiries.

The analytical layer retains one row per inquiry and derives a stable inquiry identifier for joining the incoming pipeline to a separate lead-actions table. Automated imports do not overwrite manual status or follow-up notes. The raw form response register is preserved.

**Lead stages:** New → Contacted → Qualified → Quoted → Waiting follow-up → Won / Lost. Internal tests have a separate classification and are excluded from commercial metrics.

| KPI | Definition |
|---|---|
| Commercial inquiries | Count of non-test submissions |
| New leads | Commercial inquiries with status New |
| In progress | Commercial inquiries in active follow-up stages |
| Follow-ups due | Open commercial inquiries with a scheduled follow-up on or before today |
| Service demand | Number of commercial inquiries selecting each service |
| Market demand | Number of commercial inquiries selecting each target market |

Multi-select categories are counted separately: one inquiry can contribute to multiple service and market totals, so category totals may exceed the number of inquiries. These counts indicate expressed inquiry interest, not confirmed sales or market size.

### Illustrative example (synthetic only)

| Example inquiry | Selected services | Markets | Stage |
|---|---|---|---|
| EX-001 | Vehicle sourcing; fleet purchase | UAE; Poland | New |
| EX-002 | Distribution partnership | Poland | Qualified |
| EX-003 | Vehicle sourcing | Romania | Contacted |

In this fictional example, there are **3 inquiries**, **4 service selections**, and **4 market selections**. Poland appears in two inquiries; vehicle sourcing appears in two. This demonstrates the distinction between unique inquiry counts and demand-category counts. These are not real customers or live sales data.

## 04 · Validation and safeguards

- Confirmed that the public site opens and routes to the live inquiry form.
- Tested a multi-service, multi-market submission and verified that it appeared in the private register.
- Verified receipt of the automated branded acknowledgement email.
- Tested dashboard logic by reclassifying an internal test as a commercial lead, checking its KPI and category counts, then restoring its test status.
- Enabled new response notifications for the business mailbox.
- Kept customer information, admin links, credentials, and operational records restricted to authorized users. No private records or production scripts are published in this repository.

## 05 · Outcome and next steps

The delivered workflow is live, with an operational form, acknowledgement automation and private inquiry dashboard. It provides a foundation for measuring inbound demand and managing follow-up. Commercial impact, conversion rates and revenue are not claimed without actual business data.

Future enhancements could include monthly trend reporting, lead-to-quote conversion metrics, enhanced CRM segmentation and a custom branded domain and email address.

## Skills demonstrated

Data modeling · Google Sheets · Business intelligence · Dashboard design · Workflow automation · HTML/CSS · JavaScript · Data quality validation · Privacy-aware reporting · Commercial web deployment

**Project documentation:** Christiana Thomas Elumelu | AI-assisted implementation and quality assurance.

*This public case study documents the workflow and design decisions. The live inquiry register, operational data and credentials remain private.*
