# Roadmap

This roadmap reflects the current plan for EAP-Ecosystem. The priority is
delivering a usable product incrementally — each version should be functional
and useful on its own before moving to the next.

---

## ✅ v0.1.0 - Foundation

**Released**: January 22, 2026

Core architecture and business logic. Domain + Application layers complete
with comprehensive testing.

[→ Details](v0.1.0-Foundation)

---

## ✅ v0.2.0 - API Foundation

**Released**: March 13, 2026

NestJS REST API with JSON-based storage, global error handling, and
integration tests.

[→ Details](v0.2.0-API-Foundation)

---

## ✅ v0.3.0 - PostgreSQL

**Released**: March 18, 2026

PostgreSQL migration replacing JSON storage. TypeORM entities and repositories,
Docker Compose setup, and database migrations.

[→ Details](v0.3.0-PostgreSQL)

---

## ✅ v0.4.0 - Angular Frontend

**Released**: March 29, 2026

First usable UI. Resource library with grid/list view, filters, dark mode,
and a guided resource creation wizard with method selector hub.

[→ Details](v0.4.0-Angular-Frontend)

---

## 🚧 v0.5.0 - Resource Library Enhanced

**Goal**: Elevate the resource library into a rich, visual experience.

- Resource cards with thumbnails and cover images
- Advanced filters by content type, mental state and topic
- ALL / SAVED / RECENT tabs
- Search bar in resource library
- Architect's Pulse summary widget

---

## 📅 v0.6.0 - Dashboard & Energy Check

**Goal**: Daily entry point with energy-based recommendations.

- Daily energy check-in (once per day)
- Ideal Match — recommended resource based on current energy
- Focus Pulse — weekly efficiency metrics
- Pending tasks overview

---

## 📅 v0.7.0 - URL Import

**Goal**: Add resources by pasting a URL.

- Backend metadata scraping endpoint
- Title, description and type auto-detection
- Preview before saving
- Supported sites: YouTube, Medium, Dev.to, GitHub, any Open Graph site

---

## 📅 v0.8.0 - Voice & File Import

**Goal**: Reduce friction for bulk and voice-driven resource creation.

- Voice capture with transcription and draft review
- CSV/JSON bulk import with format validation
- Drag and drop file upload

---

## 📅 v0.9.0 - User Module

**Goal**: Multi-user support foundation.

- User domain and application layer
- User repository (PostgreSQL)
- Associate resources to users
- Basic profile management

---

## 📅 v1.0.0 - Authentication & MVP

**Goal**: Stable, complete, and in daily use.

- JWT strategy with refresh token rotation
- Auth guards and decorators
- Role-Based Access Control (RBAC)
- API documentation (Swagger)
- End-to-end polished experience
- CI/CD pipeline

---

> **Note**: Scope and order may evolve as the product is used and
> new needs are discovered. Each version is intentionally scoped to
> deliver one major capability at a time.