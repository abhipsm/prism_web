# PRISM — AI-Powered Product Verification

**Trust every scan. Secure every product.**

**Team Code Blooded · Vishwanova 2.0 · MIT-WPU · Fintech**

> **Project status: Concept & system design.** This repository documents the proposed solution. Application development, AI integration, testing and deployment have not started. All workflows and diagrams describe the intended system, not an operational product.

[Presentation](presentation/PRISM_Presentation.pdf) · [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md) · [Demo walkthrough](demo/DEMO.md) · [Development roadmap](docs/ROADMAP.md)

## The problem

Sellers alter expiry dates to resell expired products, and consumers have no reliable way to verify the original date or authenticity.

For example, a pack originally marked **15 November 2026** could be relabelled **15 February 2027**. A shopper sees a seemingly valid date, but cannot independently compare it with the manufacturer's original record.

## Our proposed solution

PRISM links each packaged product unit to a manufacturer-controlled record through a unique, digitally signed QR identity. Consumers scan the QR code and capture the printed expiry date. The system is designed to compare the visible date with the original record, display verification results, and enable participating retailers to stop expired products at checkout.

| Core feature | Proposed capability |
| --- | --- |
| Unique QR identity | Register every unit with a serial number and signed identity. |
| AI expiry detection | Extract printed expiry dates using OCR and flag inconsistencies. |
| Automatic billing block | Reject expired or retired products in an integrated POS system. |
| Product lifecycle tracking | Record custody events from manufacturer to distributor to retailer. |
| Fraud intelligence | Surface repeated mismatches and unusual scan patterns for investigation. |
| Anti-clone protection | Combine scan history, tamper-evident packaging and optional hidden codes. |

## How verification would work

```mermaid
flowchart TD
    M["Manufacturer registers product and original expiry"] --> Q["Unique signed QR applied to pack"]
    Q --> S["Consumer or retailer scans QR"]
    S --> V{"Signature and record valid?"}
    V -->|No| X["Invalid identity / cannot verify"]
    V -->|Yes| E{"Original expiry passed or product retired?"}
    E -->|Yes| B["Expired / retired — block POS"]
    E -->|No| O["Capture printed expiry using camera"]
    O --> C{"OCR date comparison"}
    C -->|Match| A["Record and printed date match"]
    C -->|Mismatch| F["Suspected date manipulation"]
    C -->|Unclear| R["Rescan or manual review"]
```

A valid signature and matching printed date are evidence of a consistent digital record, not absolute proof that the physical item is genuine or safe. Suspected cloning remains an independent warning.

## Proposed architecture

```mermaid
flowchart LR
    M["Manufacturer"] --> W["Next.js web app"]
    D["Distributor"] --> W
    P["Retail POS simulator"] --> W
    C["Consumer scanner"] --> W
    W --> A["Express API"]
    A --> S["Verification and signing"]
    A --> O["Python OCR service"]
    A --> F["Fraud and lifecycle logic"]
    S --> DB[("PostgreSQL")]
    F --> DB
```

The initial MVP would focus on one end-to-end verification workflow. Optional components are deliberately deferred until the core flow is validated.

| Layer | Proposed MVP stack |
| --- | --- |
| Web interface | Next.js, React, Tailwind CSS |
| API | Node.js, Express |
| OCR | Python, OpenCV, an existing OCR engine |
| Data | PostgreSQL via Supabase |
| QR integrity | Ed25519 digital signatures; HTTPS |
| Development and deployment | GitHub, Docker (optional), Vercel frontend |

The presentation also lists Solidity, a custom LLM architecture, additional cloud services, maps and notifications; these are possible later integrations, not existing implementations or mandatory MVP dependencies.

## Business perspective

PRISM proposes a B2B2C model connecting manufacturers, distributors, retailers and consumers. Potential revenue comes from manufacturer subscriptions, bulk QR generation, retailer premium plans and fraud analytics. The proposed pilot begins with selected packaged-food manufacturers and retail stores in Pune, before expansion to other cities and product categories. No customer commitments, financial outcomes or adoption metrics have been validated.

## Accessibility

The design includes multilingual verification, readable text alongside status colours, text-to-speech for expiry information and optional tactile QR-locating markers. Accessibility and packaging feasibility will require testing.

## Repository guide

| Document | What it covers |
| --- | --- |
| [Problem statement](docs/PROBLEM_STATEMENT.md) | User needs and verification gap |
| [Technical architecture](docs/TECHNICAL_ARCHITECTURE.md) | Proposed services, decisions and POS flow |
| [Architecture diagrams](architecture/SYSTEM_DESIGN.md) | Data flow and custody lifecycle |
| [Security model](docs/SECURITY_MODEL.md) | Threats, safeguards and limitations |
| [Database design](docs/DATABASE_DESIGN.md) | Proposed ER model, fields and constraints |
| [API design](docs/API_DESIGN.md) | Draft endpoint contracts and example payloads |
| [Business model](docs/BUSINESS_MODEL.md) | Target customers, revenue and pilot |
| [Demo walkthrough](demo/DEMO.md) | Illustrative scenarios and presentation script |
| [Roadmap](docs/ROADMAP.md) | MVP milestones and acceptance criteria |
| [Hackathon presentation](presentation/PRISM_Presentation.pdf) | Original ten-slide concept presentation |

## Team

- **Team name:** Code Blooded
- **Team leader:** Ruturaj Anil Machiwal
- **College:** TSSM's Bhivarabai Sawant College of Engineering and Research
- **Domain:** Fintech
- **Event:** Vishwanova 2.0 — MIT-WPU

## Running the project

There is no runnable application in this repository at present. Review the architecture and demo walkthrough to understand the intended behaviour. Installation and deployment instructions will be added once an implementation exists.
