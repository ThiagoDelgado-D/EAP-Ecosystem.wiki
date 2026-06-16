# v0.8.4 — Settings Enhancement & Module Catalog

**Released:** 2026-05-16 · **Tag:** [v0.8.4](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/releases/tag/v0.8.4) · **PRs:** [#81](https://github.com/ThiagoDelgado-D/EAP-Ecosystem/pull/81)

---

## What was built

### FeatureModuleCatalog

A typed array of module descriptors introduced as the single source of truth for all module-related UI. Each entry carries `key`, `label`, `description`, and `accentColor`. Previously this metadata was scattered across component templates.

### Modules settings page (rewrite)

Replaced a flat list with a three-column card grid. Each card displays the module name, description, and an accent-coloured toggle. Always-on modules (non-configurable by the user) render without a toggle to make the distinction explicit.

### StatusBadgeComponent

New standalone component for rendering `ResourceStatusType` as a styled chip. Replaces ad-hoc inline badge markup that was duplicated across views.

### ModuleLabelPipe

Standalone pure pipe. Maps a `FeatureKey` to its human-readable label using the catalog. Used in both the modules grid and the account summary section.

### Interactive EnumBadge restored

The resource detail view had regressed to display-only badges. Clicking a badge now correctly cycles the value through the enum options.

### Shell cleanup

Removed `ThemeService` and the dark mode toggle button from the navigation header. Dark mode was non-functional and added noise to the nav. Appearance control will be managed from Settings.

---

## Key decisions

**Catalog as single source of truth** — module metadata (label, description, accent color) now lives in one place rather than being repeated in template strings. Any future module addition only requires a new catalog entry.

**Always-on vs configurable distinction** — surfaced explicitly in the UI. Previously all modules rendered with toggles, which was misleading for modules the user cannot actually disable.

---

## Files changed (highlights)

- `apps/web/src/app/features/settings/modules/` — rewritten page
- `apps/web/src/app/core/feature-module-catalog.ts` — new catalog
- `apps/web/src/app/shared/pipes/module-label.pipe.ts` — new pipe
- `apps/web/src/app/shared/components/status-badge/` — new component
- `apps/web/src/app/core/layout/shell/` — ThemeService removed