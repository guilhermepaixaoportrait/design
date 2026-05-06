# Portrait — Design Working File

Companion to [CLAUDE.md](CLAUDE.md). This file captures the **active design work**: current project, tools, conventions, and how decisions are tracked. Update it as work evolves.

---

## Current project

**Patient Booking & Dashboard Revamp — Patient Portal experience**
Jira: [PBV2-339](https://portraitderm.atlassian.net/browse/PBV2-339) (status: *Parking lot* — pre-scoping working pass)

- **Pairing:** Guilherme (design) + Claudio Castro (engineering).
- **Goal:** A working pass to spot quick wins, improve flow, and map what should change next — *not* a fully scoped project yet.
- **Deliverables:** Fixes/proposals + a **decisions log in Confluence** (NEP space, page TBD when the Product Team Management space is live).
- **Out of scope:** EHR / staff-facing surfaces.

### 12 patient journeys in scope
1. Authentication
2. Sign Up & Onboarding
3. Dashboard / Home
4. **Booking** *(densest — 13 gaps)*
5. **Manage Existing Appointments** — cancel / reschedule / care instructions *(11 gaps)*
6. Waitlist (join / respond to offer / pay deposit / manage entries)
7. Medical Profile
8. Profile & Account Settings
9. Payment Methods
10. Subscriptions (browse / view active / cancel)
11. Photo Upload (token URL + signup-embedded)
12. Communications Preferences (unsubscribe)

Current gap inventory: **92 issues** total — 7×P0, 60×P1, 23×P2, 2×P3 + 9 cross-cutting. Booking, Manage Existing Appointments, and Auth/Dashboard/Waitlist/Profile-Settings are the densest.

### Priority framework
- **P0** Blocker — patient gets stuck or loses data
- **P1** High friction — works but adds confusion / lost trust
- **P2** Polish / inconsistency
- **P3** Cosmetic

---

## Patient Portal tech stack
Different from the EHR — keep this distinction in mind:

- **Next.js 15** (App Router)
- **shadcn/ui** (new-york style) + **Radix UI** + **Tailwind v4**
- **Formik + Yup** for forms/validation
- **TanStack Query** for data fetching
- **Framer Motion** for transitions
- **Lucide** icons

Repo entry points referenced in PBV2-339 (paths under `src/views/`):
`Login`, `ResetPassword`, `ForgotPassword`, `MagicLogin`, `SignUp/SignUpForm`, `Home`, `Appointments`, `Booking`, `Care`, `Appointments/Waitlist`, `MedicalProfile`, `Profile`, `Subscriptions`, `PatientPhotoUpload`, `Unsubscribe`.

## EHR (separate product) tech stack
For when EHR work comes up — Guilherme's day-to-day is mostly Patient Portal, but expect crossover:

- **Next.js** + **Tailwind CSS** + **React Query** (TanStack)
- **Storybook** required for any common UI component
- Repo: `ehr-frontend` on Vercel — dev env: `newehr-dev.portraitcare.com`
- Backend: **Rails** (uses `discard` gem for soft-deletion; never `dependent: :destroy`)
- Component generation flow: Figma → *Figma to Code* plugin → Cursor/ChatGPT → React component → Storybook story.

---

## Design system
- **Figma source of truth:** [🆕 Portrait Revamp – Design System](https://www.figma.com/design/AhdJM8tYss1m2XALUhw9j4/) — base components, icons list (`node-id=3463-407484`).
- **Secondary file** (product/feature work): [Portrait-Revamp](https://www.figma.com/design/drJPr5WjCirYEOXGRKsk7e/Portrait-Revamp) — referenced from feature tickets like Marketing Hub 2.0.
- **Theme conventions in PRDs:**
  - **Dark theme** = Portrait Admin (internal staff)
  - **Orange theme** = Business EHR
  - Patient Portal uses its own palette (the EHR Skin Profile component is reused for patients with only colors swapped).
- **Don't** duplicate base components (Button, Input, Modal, etc.) — extend or compose. Use the **standard Portrait modal**, not one-off styling.
- Storybook required for any new common UI component.

---

## Cross-cutting design concerns (Patient Portal)
Patterns that recur across journeys — fix once, apply everywhere:

- **Toasts:** establish a single global pattern. Today `useToast()` is imported from two paths; success confirmations are missing on reschedule, cancel, and profile-saved.
- **Loading states:** unify on `Skeleton` (already used in ~46 places). Plain `"Loading..."` text persists in Login, Appointments, CareInstructions, Subscriptions — replace.
- **Form validation:** standardize on Formik + Yup with `ErrorMessage`. Consistent required-field markers and inline validation across all forms.
- **Mobile responsiveness:** drop hardcoded `max-w-[400px]` / `max-w-[600px]`; make sure `hidden md:flex` always has an `sm:` fallback. AppointmentCard grid breaks at tablet widths.
- **Accessibility:** label all icon-only buttons; replace `:hover`-only tooltips with keyboard-accessible Radix tooltips; never rely on color alone for status.
- **Destructive confirmations:** Cancel Subscription, Remove from Waitlist, mid-booking abandonment, mid-signup abandonment — all need explicit confirmation.
- **Empty / error states:** always include a retry CTA or next-step action — never text-only.
- **Deep-link robustness:** validate URL params (Profile aliases, Booking params, Care Instructions hashids); 404 fallback for invalid sections.
- **Theme tokens:** avoid hardcoded color classes (e.g., `bg-purple-100`) — they bypass design tokens and break dark mode / theming.

---

## Working preferences for design work
- **Document decisions** in Confluence as you go — that's the deliverable, not a side effect.
- **One PRD = one Figma area.** Don't restyle modals or shared components inside a PRD — push fixes back into the design system file.
- **Specs reference code paths.** When inventorying gaps, cite `src/views/...:lineRange` so engineering can locate context fast (PBV2-339 sets the precedent).
- **HIPAA/PHI:** never put real patient data in mockups, screenshots, or shared docs.
- For UI/EHR bug investigations: `anthropic-skills:portrait-debugger`.
- For Figma → code: `figma-implement-design`. For canvas writes: `figma-use`.

---

## People
- **Praveen** — CEO. **Patrick Blake** — co-founder.
- **Mateus Athaydes Martins** — Tech lead (Brazil).
- **Vicenzo** — fellow designer (Product team).
- **Claudio Castro** — engineer pairing on the Patient Portal revamp (PBV2-339); author of the Frontend Development Guide.
- **Marcelo Durán**, **Izza**, **Mustafa**, **Mica**, **Sara Abbasi**, **Evelyn Barcos** — broader product/support team.
- **Bruno Tagliani** — PM (authored Marketplace Onboarding PRD).

---

## Reference index
- Roadmap card: [PBV2-339 — Patient Booking and Dashboard Revamp](https://portraitderm.atlassian.net/browse/PBV2-339)
- [Frontend Development Guide for Next.js EHR Project](https://portraitderm.atlassian.net/wiki/spaces/SD/pages/753665) — `SD/753665`
- [Development Best Practices](https://portraitderm.atlassian.net/wiki/spaces/SD/pages/1048582) — `SD/1048582`
- [Resources Tab — Branding & Design category](https://portraitderm.atlassian.net/wiki/spaces/LE/pages/19529731) — `LE/19529731`
- PRD examples to study: [Marketplace Onboarding Flow](https://portraitderm.atlassian.net/wiki/spaces/NEP/pages/173015068), [Project Phoenix — Document Signing](https://portraitderm.atlassian.net/wiki/spaces/NEP/pages/164724737), [Specials Module PRDs](https://portraitderm.atlassian.net/wiki/spaces/NEP/pages/159285259)
- Confluence spaces: `NEP` (New EHR Product), `NE` (New EHR), `LE` (Legacy EHR), `SD` (Software Development), `PSD` (Portrait SW Dev), `PH` (Posthog Analytics), `DE` (Data Engineering)
