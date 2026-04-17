# Roadmap

This roadmap reflects the current plan for EAP-Ecosystem. The priority is
delivering a usable product incrementally — each version should be functional
and useful on its own before moving to the next.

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
Angular UI with four-state preview flow (idle → loading → error → success).
Supported: YouTube, Vimeo, GitHub, Medium, Dev.to, any Open Graph site.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.6.0)

---

## ✅ v0.7.0 - Voice & File Import
**Released**: April 14, 2026

Voice capture via Web Speech API with transcript review and field mapping.
CSV / JSON bulk import with drag & drop, inline validation per row, per-row
topic selection, and batch import with progress tracking.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.0) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.0-Voice-and-File-Import)

---

## ✅ v0.7.1 - Resource Detail View
**Released**: April 15, 2026

Dedicated page at `/resources/:id` showing all resource fields — title, URL,
image, difficulty, energy, status, duration, mental state, topics, and markdown
notes. Card navigation from the resource library with recent-resource tracking.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.1) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.1-Resource-Detail-View)

---

## ✅ v0.7.2 - Delete Resource
**Released**: April 15, 2026

Delete action wired end-to-end with a confirmation dialog and clean redirect.
`ConfirmDialogService` introduced as a reusable pattern for future destructive
actions.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.2) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.2-Delete-Resource)

---

## ✅ v0.7.3 - Edit Resource
**Released**: April 16, 2026

`EditResourceComponent` at `/resources/:id/edit` — pre-fills all existing
fields and sends a partial `PATCH` on save. Also ships a `LoggingInterceptor`
replacing ad-hoc `console.log` calls across the API.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.3) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.3-Edit-Resource)

---

## ✅ v0.7.4 - Quick Toggles
**Released**: April 17, 2026

`EnumBadgeComponent` — Notion-style inline dropdown for any enum field.
Difficulty, energy level, and status are now toggleable directly from the
resource card in the library view with optimistic UI and rollback on error.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.4) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.4-Quick-Toggles)

---

## ✅ v0.7.5 - Mental State Toggle
**Released**: April 17, 2026

`mentalState` wired end-to-end: `toggleMentalState` use case, `PATCH /:id/mental-state`
endpoint, and interactive labeled badge in the resource detail view.
`EnumBadgeComponent` extended to support null values with an interactive
"Set..." placeholder.

[→ Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.7.5) · [→ Details](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/wiki/v0.7.5-Mental-State-Toggle)

---

## 🔜 v0.8.0 - Authentication
**Goal**: Secure, frictionless login inspired by Notion's auth flow.

### v0.8.1 - Magic Link
- Email input → magic link with one-time code delivered via email
- Code entry screen → session opened on valid code
- Backend: `AuthSession` entity, token generation, expiry and validation
- Frontend: login page (email step + code step), redirect to dashboard on success

### v0.8.2 - OAuth Providers
- Google Sign-In integration
- Extendable provider pattern for future additions (GitHub, Apple, etc.)
- Account linking — same email across providers resolves to one user

### v0.8.3 - Multi-Factor Authentication
- TOTP-based MFA (authenticator app)
- MFA enrollment flow in user settings
- MFA challenge on login after primary auth succeeds
- Backup codes generation and storage

### v0.8.4 - Session & Authorization
- JWT access token + refresh token rotation
- Auth guards and decorators in NestJS
- Permission-based authorization (no roles for now — single-user focus)
- Associate learning resources to authenticated user
- Protected routes in Angular with auth guard

---

## 📅 v0.9.0 - User Profile & Settings
**Goal**: Basic profile management, Notion-style — clean and minimal.

- Profile page: display name, avatar, email (read-only after OAuth)
- Preferences: default energy level, preferred mental states
- Account settings: change email, manage connected providers, MFA status
- Danger zone: delete account and all associated data

---

## 📅 v0.10.0 - Session Tracking
**Goal**: Capture real learning activity to power data-driven features.

- `LearningSession` domain entity — `startedAt`, `completedAt`,
  `durationMinutes`, `resourceId`, `userId`
- Session start / complete use cases and repository
- `GET /users/:id/stats` — aggregated stats endpoint
- Wire Focus Pulse widget to real data
- Wire Architect's Pulse to real stats endpoint

---

## 📅 v0.11.0 - Recommendations Engine
**Goal**: Core value proposition — suggest the right resource at the right moment.

- Recommendation domain and use cases
- Scoring algorithm considering energy level, mental state, `lastViewed`,
  session history, and completion rate
- `GET /recommendations` endpoint with user context
- Wire Ideal Match card to real recommendation endpoint
- Feedback loop — mark recommendation as useful / not useful

---

## 📅 v1.0.0 - MVP
**Goal**: Stable, complete, and in daily use.

- End-to-end polished experience
- API documentation (Swagger / OpenAPI)
- Docker setup for local development
- CI/CD pipeline (GitHub Actions)
- Performance and reliability improvements
- CHANGELOG finalized

---

> **Note**: Scope and order may evolve as the product is used and new needs
> are discovered. Each version is intentionally scoped to deliver one major
> capability at a time.
