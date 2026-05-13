# ADR-001: Project Structure and Solution Strategy

## Status
Accepted

## Date
2026-05-13

## Context
SocietyOS is an enterprise apartment society management platform built on
Dynamics 365 / Power Platform with Azure AI integration.

## Decision

### Solution Layering
1. **SocietyOS.Core** - Tables, columns, relationships, security roles,
   environment variables, connection references. No dependencies.
2. **SocietyOS.Logic** - Plugins (C#), JavaScript, Power Automate flows,
   business rules. Depends on Core.
3. **SocietyOS.UI** - Model-Driven App, Canvas App, Custom Pages, PCF
   controls, dashboards. Depends on Core + Logic.

### Publisher
- Name: SocietyOS | Prefix: sm | Option Value Prefix: 10000

### Azure Resources (East US region)
- Azure OpenAI: aoai-societyos-dev (GPT-4o + text-embedding-3-small)
- Azure AI Search: search-societyos-dev (Free tier)
- Key Vault: kv-societyos-dev
- Storage: stsocietyosdev

### Backup Strategy
- Managed solution exports to GitHub after every sprint
- Screenshots and demo recordings in /demo/
- Sample data CSVs in /scripts/seed-data/
- Azure resources independent of CDX tenant (90-day limit)

## Consequences
- Positive: Clean dependency management, independent versioning
- Positive: Full project recovery from GitHub in 2-3 hours
- Negative: Must be disciplined about correct solution layer
