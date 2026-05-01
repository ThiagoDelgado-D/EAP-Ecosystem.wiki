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

### v0.8.0 - Docker + User Entity Foundation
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

## 🔜 v0.8.2 - OAuth (Google)
- Google Sign-In integration
- Account linking — same email across providers resolves to one user
- Extendable provider pattern for future additions

## 📅 v0.8.3 - User Settings & Resource Association
- Learning resources associated to the authenticated user (data isolation per user)
- `GET /api/v1/preferences/features` and `PATCH` — feature config management
- `GET /api/v1/preferences/widgets` and `PATCH` — widget config management
- `/settings/modules` and `/settings/dashboard` settings pages

---

## 📅 v0.9.x - Learning Structure & Capture

### v0.9.0 - Learning Paths + Knowledge Graph
- `LearningPath` domain entity — ordered sequence of resource nodes with
  phases, milestones, and progress tracking
- `ResourceRelationship` domain entity — typed directed edges between
  resources (`PREREQUISITE`, `BUILDS_ON`, `RELATED`, `ALTERNATIVE`)
- Atlas View — D3.js force-directed graph visualization of the knowledge graph
- Multiple path views: Linear (sequential), Kanban (Pending → In Progress → Mastered)
- Granular progress tracking per resource (percentage, not just status)
- Full-text search via PostgreSQL `tsvector` across titles and notes
- roadmap.sh import — fetch a public roadmap JSON and generate a draft Learning Path
- Progressive PWA enhancement begins (`@angular/pwa`, Service Worker, manifest)
- See ADR-0014 (Knowledge Graph), ADR-0016 (mobile/PWA)

### v0.9.5 - Pomodoro, Sessions & Browser Extension
- Deep Work screen (Rize-style) — full-screen minimal timer with active
  resource context, focus level indicator, and flow velocity
- Every completed Pomodoro automatically creates a `LearningSession`
  (`resourceId`, `learningPathNodeId`, `startedAt`, `completedAt`, `durationMinutes`)
- Focus Pulse and Architect's Pulse widgets wired to real session data
- Streak tracking and total focus hours
- WebSocket Gateway introduced for cross-device session sync (see ADR-0013)
- Browser extension — thin client calling the existing `/preview` endpoint;
  popup for quick-save with topic selection

---

## 📅 v0.10.x - Intelligence

### v0.10.0 - Spaced Repetition + Recommendations
- SRS scheduling — rule-based review intervals per resource based on
  difficulty and time since completion (no ML required initially)
- Recommendation engine — scoring algorithm using energy level, mental state,
  `lastViewed`, session history, and path progress
- `GET /recommendations` endpoint with user context
- Ideal Match widget wired to real recommendation endpoint
- Feedback loop — mark recommendation as useful / not useful

### v0.10.5 - Ecosystem Integrations & Export
- Additional roadmap import sources (The Odin Project, AWS Skill Builder)
- Export: full resource catalog as CSV / JSON / Markdown
- Shareable Learning Path URLs (public read-only view)

---

## 📅 v0.11.x - User Profile & Settings

- Profile page: display name, avatar, email
- Preferences: default energy level, preferred mental states
- Account settings: connected providers, danger zone (delete account)
- MFA (TOTP-based, authenticator app) — deferred from auth to here
  as it is rarely used in personal tools and adds setup complexity

---

## 📅 v0.12.0 - Mobile (Capacitor)

- Capacitor build wrapping `apps/web` for iOS and Android
- Native push notifications for Pomodoro timer (FCM + APNs)
- Local notifications, haptic feedback, secure token storage
- Offline support via local SQLite mirror + sync queue
- Mobile-optimized layouts (bottom tab navigation, 44px touch targets)
- Note: PWA progressive enhancement from v0.9.x ensures layouts are
  already mobile-friendly before this version
- See ADR-0016

---

## 📅 v0.13.0 - Desktop (Tauri)

- Tauri desktop app wrapping `apps/web` (macOS, Windows, Linux)
- System tray: session status, quick "Start Focus Session" action
- OS-level Pomodoro notifications at session end
- Global keyboard shortcut (`Ctrl+Shift+F`) to open the focus window
- Offline SQLite via `tauri-plugin-sql`
- Distribution: `.dmg`, `.msi`, `.AppImage` via GitHub Releases
- See ADR-0017

---

## 📅 v1.0.0 - MVP

**Goal**: Stable, complete, and in daily use across all surfaces.

- API documentation (Swagger / OpenAPI)
- CI/CD pipeline (GitHub Actions) — test, build, and publish on tag
- Docker images published to GHCR (`ghcr.io/thiagodelgado-d/eap-*`)
- `docker-compose.self-hosted.yml` for production self-hosting
- Performance audit and lighthouse targets met
- CHANGELOG finalized, contribution guide updated

---

> **Note**: Scope and order may evolve as the product is used and new needs
> are discovered. Each version is intentionally scoped to deliver one major
> capability at a time.
>
> Architecture decisions are documented in [ADRs](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/tree/main/docs/adr).
