# Portrait Design

Designer's working directory at Portrait. Owner: Guilherme Paixão (guilherme@portraitspa.com).

## Company
**Portrait** (Portrait SPA / "portraitderm") — a dermatology + MedSpa platform built around an Electronic Health Records (EHR) system with an integrated Marketplace.
- Atlassian site: https://portraitderm.atlassian.net
- CEO: Praveen ("Prav"). Co-founder: Patrick Blake.
- Distributed team: Brazil, Uruguay, Pakistan. Tech lead: Mateus Athaydes Martins (Brazil).
- Per the Granola onboarding call ("Onboarding call - Business concept + EHR overview", 2026-05-06): Guilherme is a **designer** in the Product team, working alongside Vicenzo (also designer). Other onboarding attendees: Izza, Mustafa (product marketing, Pakistan), Marcelo, Mica (support).

## Products
Portrait runs two EHR products in parallel:
- **Legacy EHR** — older codebase, still serving existing providers.
- **New EHR Experience ("new-ehr")** — current revamp; Next.js frontend with a dedicated design system. This is where most active design work happens.

Major modules: Marketplace (Specials, Inventory Ordering), GFE (Good Faith Exam) flow, Document Signing ("Project Phoenix"), Sign-Up / Onboarding flows, Tiering & Rewards / BeautiBank, Notifications, Resources tab.

## User roles & themes
Roles to keep in mind when designing: Patient, Business Admin, Medical Director, Clearing Provider, MedSpa Admin, Provider, Portrait Admin (internal), SAM (internal).
Provider models: Legacy, MedSpa (tiers: **Flex**, **Luxe**, **Lite**).
Theme conventions noted in PRDs: dark theme = Portrait Admin (internal), orange theme = Business EHR.

## Design system
- Figma source of truth: **🆕 Portrait Revamp – Design System** — https://www.figma.com/design/AhdJM8tYss1m2XALUhw9j4/
- Components are mirrored in Storybook on the new EHR frontend; PRDs reference stories like `Components/Screens/PRD1_AdminSpecials`.
- Don't duplicate base components (Button, Input, etc.) — extend or compose from the design system.
- Use the standard Portrait modal, not one-off styling, when implementing flows.

## Confluence spaces worth knowing
| Key | Name | What's there |
|-----|------|---|
| `NEP` | New EHR – Product | PRDs, product requirements for the new EHR (Specials, Marketplace Onboarding, Project Phoenix, etc.) |
| `NE` | New EHR | Engineering/product reference for the new EHR |
| `LE` | Legacy EHR | Docs for the legacy product (Resources tab, Pricing, Features, MedSpa CRUD) |
| `SD` | Software Development | Frontend guides, Development Best Practices, QA team docs, Data Architecture |
| `PSD` | Portrait SW Dev | Software dev space |
| `PH` | Posthog Analytics | Analytics/tracking docs |
| `DE` / `DE1` | Data Engineering | Data platform docs |

Useful starting pages:
- Frontend Development Guide for Next.js EHR Project (`SD/753665`) — links to design system & icon list.
- Development Best Practices (`SD/1048582`).
- Resources Tab (`LE/19529731`) — covers the in-EHR Resources hub including a "Branding & Design" category.

## Compliance
HIPAA / PHI is foundational. Never put real PHI, credentials, or sensitive patient data into prompts, screenshots, or shared docs.

## Working preferences
- When a Portrait data response includes a table, render it with matplotlib. (The user's global CLAUDE.md still references a `valid-brand` skill from a previous workspace — interpret it as Portrait branding here; don't reuse Valid styling.)
- For UI/EHR bug investigations, prefer the `anthropic-skills:portrait-debugger` skill.
- For Figma → code work, prefer `figma-implement-design`; for canvas writes, `figma-use`.

## Workspace layout
- `design/` — git repo, currently a stub (single-line README). Add design source, exports, or component code here.
- This directory is *not* itself a git repo — confirm before running root-level git commands.
