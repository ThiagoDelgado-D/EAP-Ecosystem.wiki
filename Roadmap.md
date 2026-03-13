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

## 📅 v0.3.0 - PostgreSQL
**Goal**: Replace JSON storage with a real database.

- PostgreSQL schema design
- Repository implementations (replacing JSON repos)
- Data migration from JSON files
- TypeORM or Prisma integration

---

## 📅 v0.4.0 - Angular Frontend
**Goal**: First usable UI — manage resources from the browser.

- Angular project setup with Clean Architecture
- Learning resource CRUD views
- Filter and search interface
- Basic responsive layout

---

## 📅 v0.5.0 - User Module
**Goal**: Multi-user support foundation.

- User domain and application layer
- User repository (PostgreSQL)
- Associate resources to users
- Basic profile management

---

## 📅 v0.6.0 - Authentication
**Goal**: Robust auth system.

- JWT strategy
- Refresh token rotation
- Auth guards and decorators
- Role-Based Access Control (RBAC)
- Session management

---

## 📅 v0.7.0 - Recommendations
**Goal**: Core value proposition — suggest what to study.

- Recommendation domain and use cases
- Filter-based recommendations (energy + time + status)
- Recommendation UI in frontend
- Feedback loop (mark as useful/not useful)

---

## 📅 v1.0.0 - MVP
**Goal**: Stable, complete, and in daily use.

- End-to-end polished experience
- Performance and reliability improvements
- API documentation (Swagger)
- Docker setup for local development
- CI/CD pipeline

---

> **Note**: Scope and order may evolve as the product is used and 
> new needs are discovered. Each version is intentionally scoped to 
> deliver one major capability at a time.