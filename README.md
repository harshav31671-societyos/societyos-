@"
# SocietyOS

**Enterprise Apartment Society Management Platform**

Built with Dynamics 365 | Power Platform | Azure AI | Copilot Studio

---

## What is SocietyOS?

SocietyOS is an enterprise-grade apartment society management platform
demonstrating modern AI-first Power Platform architecture.

- Resident and unit management across multiple societies
- Maintenance billing with automated late fee calculation (C# Plugin)
- AI-powered complaint management (Azure OpenAI classification + summaries)
- Visitor management with OTP-based pre-approval workflows
- Amenity booking with conflict prevention (C# Plugin)
- AI-powered resident assistant (Copilot Studio + Teams)
- Vendor management with AI Builder invoice OCR
- Power BI analytics with collection and SLA dashboards

## Architecture

Presentation: Model-Driven App | Canvas App | Custom Pages | Teams Bot
Logic:        Plugins (C#) | Power Automate | JavaScript | Business Rules
AI:           Azure OpenAI | Azure AI Search | Copilot Studio | AI Builder
Data:         Dataverse (14 tables, row-level security, rollups)
Platform:     Power Platform | Microsoft 365 | Azure

## Technology Stack

| Technology | Purpose |
|-----------|---------|
| Dataverse | 14 tables, relationships, security |
| Power Apps | Model-driven + Canvas apps |
| Power Automate | Billing, AI classification, escalation |
| Azure OpenAI (GPT-4o) | Complaint classification, AI summaries |
| Azure AI Search | RAG knowledge retrieval |
| Copilot Studio | SocietyBot resident assistant |
| Plugins (C#/.NET 8) | Late fee calc, slot conflict prevention |
| PCF (React/Fluent UI v9) | Booking calendar, complaint timeline |
| Power BI | Collection analytics, SLA dashboards |

## Solution Architecture

SocietyOS.Core (v1.0.0)  - Tables, Security, Env Vars (no dependencies)
SocietyOS.Logic (v1.0.0) - Plugins, JS, Flows (depends on Core)
SocietyOS.UI (v1.0.0)    - Apps, PCF, Dashboards (depends on Core+Logic)

Publisher: SocietyOS | Prefix: sm_ | Option Prefix: 10000

## Project Structure

/solutions/        - Exported Dataverse solution ZIPs
/src/plugins/      - C# plugin source code
/src/pcf/          - PCF control projects (React + Fluent UI v9)
/src/webresources/ - JavaScript, HTML, CSS
/docs/adr/         - Architecture Decision Records
/docs/             - Architecture diagrams
/scripts/seed-data/- Sample data CSVs for rebuild
/tests/            - Unit tests
/demo/             - Demo recordings and screenshots

## Author

**Harsha Vamsi Bhimabattu**
Associate Consultant, Technology Consulting
Dynamics 365 | Power Platform | Azure AI

## License

MIT
"@ | Set-Content -Path "README.md" -Encoding UTF8