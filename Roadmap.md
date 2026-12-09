# Roadmap

This roadmap reflects the current plan for EAP-Ecosystem. The priority is
delivering a usable product incrementally — each version should be functional
and useful on its own before moving to the next.

The core philosophy is the **Lego principle**: every significant feature is
opt-in. The resource library is the always-on foundation; everything else —
Learning Paths, Knowledge Graph, Pomodoro, Spaced Repetition — can be
activated or deactivated per user. See ADR-0012.

---

## ✅ v0.1.0 - Foundation
**Released**: January 22, 2026

Core architecture and business logic. Domain + Application layers complete
with comprehensive testing.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.1.0-Foundation)

---

## ✅ v0.2.0 - API Foundation
**Released**: March 13, 2026

NestJS REST API with JSON-based storage, global error handling, and
integration tests.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.2.0-API-Foundation)

---

## ✅ v0.3.0 - PostgreSQL
**Released**: March 2026

Replaced JSON storage with PostgreSQL. TypeORM integration, migrations,
real repository implementations, and seed data.

---

## ✅ v0.4.0 - Angular Frontend
**Released**: March 2026

First usable UI. Angular 21 with Clean Architecture, standalone components,
Signals, and Tailwind CSS v4. Learning resource CRUD, filters, guided form
wizard, dark mode, and toast notifications.

---

## ✅ v0.5.0 - Resource Library Enhanced + Dashboard
**Released**: April 2026

Resource Library with thumbnail cards, mental state filter, ALL / SAVED /
RECENT tabs, search bar, and Architect's Pulse widget. Dashboard with shell
layout, System Check, Ideal Match, Focus Pulse, and Pending Tasks. Backend
support for `mentalState` and `imageUrl` on `LearningResource`.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.5.0)

---

## ✅ v0.5.1 - User Module Foundation
**Released**: April 2026

Backend-only. Structural setup for the `user` module following Clean
Architecture. Domain entities, repository contracts, registration use case,
email verification workflow, and mock infrastructure for testing.

> Not yet wired to the frontend or authentication system.

---

## ✅ v0.6.0 - URL Import
**Released**: April 10, 2026

Backend metadata extraction via oEmbed + Open Graph + graceful fallback.
Angular UI with four-state preview flow. Supported: YouTube, Vimeo, GitHub,
Medium, Dev.to, any Open Graph site.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.6.0)

---

## ✅ v0.7.0 - Voice & File Import
**Released**: April 14, 2026

Voice capture via Web Speech API with transcript review and field mapping.
CSV / JSON bulk import with drag & drop, inline validation, and batch import.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.0) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.0-Voice-and-File-Import)

---

## ✅ v0.7.1 - Resource Detail View
**Released**: April 15, 2026

Dedicated page at `/resources/:id` with all resource fields, hero image,
markdown notes, and card navigation with recent-resource tracking.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.1) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.1-Resource-Detail-View)

---

## ✅ v0.7.2 - Delete Resource
**Released**: April 15, 2026

Delete action with confirmation dialog and clean redirect. `ConfirmDialogService`
introduced as a reusable pattern for destructive actions.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.2) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.2-Delete-Resource)

---

## ✅ v0.7.3 - Edit Resource
**Released**: April 16, 2026

`EditResourceComponent` with partial PATCH. Also ships `LoggingInterceptor`
replacing scattered `console.log` calls across the API.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.3) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.3-Edit-Resource)

---

## ✅ v0.7.4 - Quick Toggles
**Released**: April 17, 2026

`EnumBadgeComponent` — Notion-style inline dropdown. Difficulty, energy, and
status toggleable directly from resource cards with optimistic UI.


[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.4) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.4-Quick-Toggles)

---

## ✅ v0.7.5 - Mental State Toggle
**Released**: April 17, 2026

`mentalState` wired end-to-end. `EnumBadgeComponent` extended with null support
and "Set..." interactive placeholder in the resource detail view.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.5) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.5-Mental-State-Toggle)

---

## ✅ v0.8.0 - Docker + User Entity Foundation

Follows the same minor-release pattern as v0.7.x — each sub-version delivers
a self-contained increment.

> Full-stack Docker Compose ships in v0.8.0 for personal daily use.
> See ADR-0012 (modular system), ADR-0013 (real-time deferred), ADR-0015 (Docker).

### ✅ v0.8.0 - Docker + User Entity Foundation
- Full-stack `docker-compose.yml` (PostgreSQL + NestJS API + nginx/Angular)
- `User` entity with `featureConfig[]` and `widgetConfig[]` from day one
- `apps/api/Dockerfile` and `apps/web/Dockerfile` (multi-stage builds)
- Updated `.env.example` with all required variables documented

---

## ✅ v0.8.1 - Magic Link Authentication & Onboarding
**Released**: May 1, 2026

Full authentication loop end-to-end. Magic link sign-in (request + OTP verify),
JWT access token + httpOnly refresh token cookie, real `authGuard` in Angular.
Two-step onboarding flow: name input + module activation (`featureConfig` persisted
to DB and restored on every login). `EnvironmentService` as typed gateway to env vars.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.8.1---Authentication-&-Onboarding)

---

## ✅ v0.8.2 - Google OAuth + Email Templates
**Released**: May 2026

Google Sign-In via server-side OAuth redirect. Account linking — same email
across providers resolves to one user via the `Identity` entity. Extendable
provider pattern for future additions. Handlebars email templates replacing
raw strings, with Ethereal fallback for local development.

---

## ✅ v0.8.3 - Settings UI
**Released**: May 2026

Full settings panel accessible from `/settings`. Nine sections covering account,
workspace, security, and data management. Feature modules toggle with persistence
to `featureConfig`. Active sessions list with device/IP info and individual revoke.
Danger zone stubs (reset preferences, delete sessions, delete account). Preferences
page (appearance, language, timezone). Session entity extended with `userAgent`
and `ipAddress`.

See ADR-0020 (Magic Link, Identity, Session architecture).

---
## ✅ v0.8.4 - Settings Enhancement & Module Catalog
**Released**: May 13, 2026

`FeatureModuleCatalog` introduced as the single source of truth for module metadata (key, label, description, accent color). Modules settings page rewritten as a three-column card grid with per-module accent toggles; always-on modules render without a toggle. `StatusBadgeComponent` and `ModuleLabelPipe` extracted as standalone reusables. Interactive `EnumBadge` restored in resource detail view. `ThemeService` and dark mode toggle removed from the shell layout.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.4) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.8.4-Settings-Enhancement-&-Module-Catalog)

---

## ✅ v0.8.5 - Danger Zone
**Released**: May 13, 2026

Danger Zone panel added to Settings. `resetPreferences` use case + `POST /preferences/reset` endpoint let users restore all preferences to defaults without direct DB access. "Revoke all other sessions" wired to the existing `DELETE /auth/sessions` endpoint. Full unit-test coverage for all preferences use cases including concurrent-write branch paths.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.5) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.8.5-Danger-Zone)

---

## ✅ v0.8.6 - Pagination, Filtering & Soft-match Search
**Released**: June 15, 2026

`GET /learning-resources` unified with server-side filtering (type, topic, status, difficulty, energy level) and offset-based pagination. `findWithFiltersAndCount` implemented via TypeORM QueryBuilder with a stable `createdAt DESC, id ASC` sort. Angular client rewritten around a query-key cache; `PaginatorComponent` added; full filter and page state persisted to `sessionStorage` for back-navigation. `pg_trgm` extension + GIN index on `learning_resources.title` enable fuzzy search — empty-result searches surface similar resources via `GET /learning-resources/suggestions`.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.6) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.8.6-Pagination-Filtering-&-Soft-match-Search)

---

## ✅ v0.8.7 - Appearance Preferences Persistence
**Released**: June 17, 2026

`UserAppearancePreferences` added to the `User` domain entity — timezone (IANA), date format, time format, language, and density. TypeORM migration, `getAppearance` / `updateAppearance` use cases with full unit-test coverage, and `GET/PATCH /preferences/appearance` endpoints. Frontend wires the Preferences → Appearance panel end-to-end with loading states, optimistic save, and a `SearchableSelectComponent` powering the timezone picker. Dashboard Widgets section redesigned with Active / Inactive split, per-widget accent toggles, and ↑/↓ accessible reorder controls. ADR-0021 added defining the Learning Paths domain model for v0.9.0.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.7) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.8.7-Appearance-Preferences-Persistence)

---

## ✅ v0.9.0 - Learning Paths + Knowledge Graph
**Released**: September 2, 2026
*(trimmed scope — see note below)*

`LearningPath` entity in sequential or graph mode, with nodes that link to an
existing `LearningResource` or stand alone as a lightweight stub, each with
independent progress (pending / in progress / done) and a position for graph
layout. Directed `LearningPathEdge`s connect nodes. Sequential mode is a
drag-to-reorder rail with status chips; graph mode is an interactive canvas —
`d3-force` auto-layout, pan/zoom, drag-to-reposition, and creating/deleting
edges directly on the canvas. Create wizard, path list (progress/done/linked/stub
counts), detail view, and a node detail / promote-stub panel round it out.

> Cut from the original plan below: typed edges (`PREREQUISITE`/`BUILDS_ON`/etc. —
> edges are untyped), a Kanban view, full-text search (`tsvector`), a working
> roadmap.sh import (the source is tracked on the entity but nothing fetches or
> parses a roadmap.sh JSON yet), milestones/phases, and the PWA groundwork. The
> graph canvas also shipped on raw `d3-force`/`d3-zoom` instead of the
> `@swimlane/ngx-graph` (Dagre) ADR-0021 documents — that ADR is now stale.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.9.0-Learning-Paths-and-Knowledge-Graph)

---

## ✅ v0.9.5 - Pomodoro Focus Sessions & Weekly Summary
**Released**: September 24, 2026
*(scope grew well past the plan below — see note)*

A server-authoritative Pomodoro system: `Session` + `Segment` entities so
switching material mid-session never stops the clock, `Break` as a
first-class persisted entity (extend/end independently of the session),
full/mini/zen view parity, a cross-context suggestion engine reading
Learning Path progress, a Today panel with a same-day timeline, and a
weekly summary with a day-by-day log computed at read time.

> The plan below was the original, much smaller scope: a simple centered
> timer, a `LearningSession` record per completed Pomodoro, and a session
> history view. All of that shipped and then grew substantially — see
> [Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.9.5-Pomodoro-Focus-Sessions-and-Weekly-Summary)
> for the full story, including two lifecycle-honesty revisions and the
> Start screen defaulting to free focus instead of a suggestion hero. Deep
> Work full-screen-as-a-distinct-mode, streak tracking, and cross-device
> sync stay split out to Post-MVP as originally planned.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.9.5-Pomodoro-Focus-Sessions-and-Weekly-Summary) · [→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.9.5)

---

## ✅ v0.10.0 - Recommendation Engine & Product UX Rebuild
**Released**: October 7, 2026
*(scope grew past the plan below, and two items moved out — see note)*

A rule-based Recommendation Engine that ranks resources and active Learning
Path nodes against a persisted calibration (energy, available minutes,
mental state) shared across the dashboard, the header and Pomodoro's Start.
"Focus now" opens Start with the item attached, and "Not today" sets a
candidate aside until midnight. Around it, the frontend was rebuilt onto
one warm token system with light and dark themes, a global capture sheet
and a Ctrl/⌘K command palette.

> The original plan was the scoring engine, `GET /recommendations` with 2-3
> choices, and Ideal Match on real data. All of that shipped. Two items
> moved out instead: **session history** as a recommendation signal (only
> Pomodoro's own suggestion reads it), and **chaining sessions with
> auto-advance**, which belongs with ADR-0024 in Post-MVP. Where the
> suggestion re-enters Start was resolved: a recommendation pre-fills Start
> rather than replacing its free-focus default.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.10.0-Recommendation-Engine-and-Product-UX-Rebuild) · [→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.10.0)

---

## ✅ v0.11.0 - Cauce, Capabilities & Desktop Groundwork
**Released**: December 9, 2026
*(not a planned version — cut once v1.0.0 became the desktop app; see note)*

The product became Cauce, with EAP kept as the technical name. Topics
became each learner's own, modules resolve into capabilities that decide
what every screen shows, and onboarding composes a first setup from what
the learner wants. Errors became one contract from the API to the web
client, the API gained rate limiting, and Pomodoro's break flow got
tighter. The last part is groundwork for the desktop app: its decisions and
an encrypted SQLite engine the API can already run on.

> This work was merged toward v1.0.0. When v1.0.0 turned from a
> self-hosted release into a desktop app, what was already on `main` no
> longer fit its story, so it shipped on its own. The desktop pieces here
> are API-only; nothing is installable yet.

[→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.11.0-Cauce-Capabilities-and-Desktop-Groundwork) · [→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.11.0)

---

## 📅 v1.0.0 - Desktop App
**Goal**: Cauce as a desktop app for Windows and Linux: local encrypted
data, no account or server needed, and updates in place.
**Target**: December 31, 2026
- Encrypted SQLite engine (ADR-0034) — started in v0.11.0
- Local access mode (ADR-0020): one local profile with no sign-in, the
  database key in the OS keystore, a recovery key, and encrypted backups
  that can be restored on a new computer
- Desktop shell (ADR-0018): an Electron app that starts the API, serves the
  web client and runs pending migrations before its window opens
- Distribution: a per-user Windows installer and an AppImage, published
  from a tag to GitHub Releases, with in-place updates that roll back on a
  failed migration
- The security fixes that apply to the desktop app
- Pomodoro polish found while using it day to day

> Changed from the earlier plan: v1.0.0 used to be a self-hosted release
> (Docker images on GHCR, a production Compose file, API documentation and
> a performance audit). A hosted deployment now comes after v1.0.0.

---

## 📅 Post-MVP
Backlog — valuable, not blocking the MVP. Order is flexible and gets
prioritized by impact/complexity as it comes up, not fixed in advance.

- **Deep Work mode & session polish** — full-screen minimal timer
  (Rize-style), focus level indicator, flow velocity, streak tracking, total
  focus hours, Focus Pulse / Architect's Pulse widgets wired to real session
  data *(split from v0.9.5)*
- **Marcos (lenses)** — curated, opinionated ways to look at study data:
  objects + a rule + a limit, ending in a concrete action. The
  recommendation card is the first one; others (rotation, close what's
  open, what you keep postponing) would each answer one reading of the
  questions v0.10.0 left open: should session history push toward momentum
  or rotation, and what should repeatedly dismissing the same candidate
  mean — insist on it, or let it go? *(questions from v0.10.0)*
- **Session chaining & auto-advance** — planning a chain of sessions ahead
  and advancing through it automatically, designed with ADR-0024's cycle
  awareness *(split from v0.10.0)*
- **Cross-device session sync** — WebSocket Gateway *(split from v0.9.5;
  real-time already deferred per ADR-0013)*
- **Browser extension** — thin client calling the existing `/preview`
  endpoint; popup for quick-save with topic selection *(split from v0.9.5)*
- **Spaced Repetition (SRS)** — rule-based review intervals per resource by
  difficulty and time since completion; feedback loop marking
  recommendations useful / not useful *(split from v0.10.0)*
- **Learning Path graph depth** — typed relationship edges
  (`PREREQUISITE`/`BUILDS_ON`/`RELATED`/`ALTERNATIVE`, edges are untyped
  today), a Kanban view (Pending → In Progress → Mastered), and
  milestones/phases on a path *(split from v0.9.0)*
- **Learning Path search & import** — full-text search (`tsvector`) across
  path titles/notes, and a working roadmap.sh JSON import — `PathSource.ROADMAP_SH`
  is already tracked on the entity, but nothing fetches or parses one yet
  *(split from v0.9.0)*
- **Progressive PWA enhancement** — `@angular/pwa`, Service Worker, manifest
  *(split from v0.9.0)*
- **Ecosystem Integrations & Export** — additional roadmap import sources
  (The Odin Project, AWS Skill Builder), export as CSV/JSON/Markdown,
  shareable Learning Path URLs *(formerly v0.10.5)*
- **Advanced Auth & Profile** — profile editing (display name, avatar), MFA
  (TOTP), connected providers page, login history, full account-deletion
  cascade, refresh token reuse detection *(deferred by ADR-0020, revision
  2026-10-23)* *(formerly v0.11.x)*. Not scheduled — triggered by real need (e.g.
  multiple active users, a client/freelance requirement), done as one
  coherent pass when it happens, not piecemeal.
- **Mobile (Capacitor)** — iOS/Android build, native push notifications,
  offline SQLite mirror + sync queue *(formerly v0.12.0)*. See ADR-0016.
- **Desktop (Tauri)** — macOS/Windows/Linux build, system tray, OS-level
  notifications, offline SQLite *(formerly v0.13.0)*. See ADR-0017.

---

> **Note**: Scope and order may evolve as the product is used and new needs
> are discovered. Each version is intentionally scoped to deliver one major
> capability at a time.
>
> Architecture decisions are documented in [ADRs](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/tree/main/docs/adr).