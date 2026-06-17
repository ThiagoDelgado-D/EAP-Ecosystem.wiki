# v0.8.7 — Appearance Preferences Persistence

**Released:** 2026-06-17 · **Tag:** v0.8.7 · [Release Notes](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.7)

---

## What was built

The Settings > Appearance panel now persists every user preference to the backend.
Timezone, date format, time format, language, and density are stored in the `users`
table via a new `UserAppearancePreferences` value object, retrieved and updated
through `GET/PATCH /preferences/appearance` endpoints.

A standalone `SearchableSelectComponent` powers the timezone selector — filter-as-you-type
across the full IANA timezone list with full keyboard and screen-reader support.

The Dashboard Widgets section was redesigned with Active/Inactive grouping,
per-widget accent toggles, and accessible ↑/↓ reorder controls. Feature and
widget config toggles now use a fire-and-forget optimistic update pattern, eliminating
a double re-render bug.

ADR-0021 was shipped in this release, defining the Learning Paths domain model
that will be implemented in v0.9.0.

## Key decisions

- `DEFAULT_APPEARANCE` extracted as a shared constant (not inline object) — prevents
  reference mutation across parallel user-creation paths
- Fire-and-forget optimistic update for feature/widget toggles — avoids two sequential
  signal writes that caused the UI to flash the old value before settling
- Timezone stored and sent as IANA ID (e.g. `America/Argentina/Buenos_Aires`), not
  display label — avoids round-trip mapping issues
- `null` values rejected at DTO level (not domain) — faster validation, clearer errors

## Files changed (key areas)

**Backend:**
- `apps/api/src/modules/user/domain/user.entity.ts` — `UserAppearancePreferences`, `DEFAULT_APPEARANCE`
- `apps/api/src/modules/user/application/` — `get-appearance.ts`, `update-appearance.ts`, tests
- `apps/api/src/modules/user/infrastructure/entities/user.entity.ts` — TypeORM columns
- `apps/api/src/modules/user/infrastructure/controllers/preferences.controller.ts` — new endpoints
- `apps/api/src/modules/user/infrastructure/migrations/` — appearance columns migration

**Frontend:**
- `apps/web/src/app/shared/components/searchable-select/` — new `SearchableSelectComponent`
- `apps/web/src/app/features/settings/preferences/` — appearance UI, repository, service
- `apps/web/src/app/features/settings/preferences/dashboard-widgets/` — redesigned widgets panel

**Docs:**
- `docs/adr/0021-learning-paths.md` — ADR-0021

## Related

- ADR-0021: Learning Paths — domain model, modes, stub nodes, ngx-graph, roadmap.sh import
- v0.9.0: Learning Paths implementation