# Contributing

This is a personal project, but it follows professional development practices 
to build good habits and maintain a clean history.

---

## Branching Strategy

- `main` — stable, tagged releases only
- `feat/<description>` — new features
- `fix/<description>` — bug fixes
- `chore/<description>` — tooling, dependencies, config
- `docs/<description>` — documentation only changes
- `refactor/<description>` — code changes without behavior change

---

## Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/).
```
<type>(<scope>): <description>

Types: feat, fix, chore, docs, refactor, test, style
Scope: api, domain, application, infrastructure, shared, readme, changelog
```

**Examples**:
```
feat(api): add GET /learning-resources/filter endpoint
fix(api): resolve ESM path alias in start:dev
docs(changelog): add v0.2.0 release notes
chore(api): configure tsx runtime for ESM resolution
test(api): add integration tests for LearningResourceController
```

---

## Pull Request Flow

1. Branch off `main`
2. Develop with atomic commits
3. Run `yarn pre-pr` before opening PR
4. PR title follows Conventional Commits format
5. Squash merge into `main`

---

## Pre-PR Validation
```bash
yarn pre-pr
```

Runs: type-check → lint → tests → build

---

## Release Process

1. All planned work for the version is merged to `main`.
2. `CHANGELOG.md`: rename `[Unreleased]` to the version and date, open a
   new empty `[Unreleased]` above it, and write the release's opening
   paragraph. Every pull request adds its own line under `[Unreleased]`
   as it merges, so this step never rebuilds a release from scratch.
3. `apps/web/src/app/core/whats-new/release-notes.ts`: the version's notes
   for learners, a title and one to five short points in plain words. The
   desktop app shows them once after it updates to that version, and a
   version without an entry shows nothing.
4. `README.md`: the version badge, the "Current Status" heading and the
   status table.
5. Tag and publish the GitHub Release from `main`:
```bash
gh release create v0.X.0 --target <full merge commit SHA> --title "v0.X.0 — <Theme>" --notes-file notes.md
```
   The notes are the version's `CHANGELOG.md` section with each paragraph
   and each bullet joined onto one line: release pages render every
   newline as a line break.
6. Wiki:
   - a version page (`v0.X.0-<Theme>`) with What was built, Key
     decisions, Left open, Files changed and Related;
   - its line at the top of [Home](Home);
   - its `✅` section in the [Roadmap](Roadmap), and the next version's
     section brought up to date.

Each place tells the release for a different reader, so none of them is a
copy of another. The CHANGELOG lists what changed. The release notes are
that same list. The notes in the app tell learners what they can do now.
The wiki page tells how the version's thinking moved and why. The Roadmap
says what shipped against what was planned. The README says where the
product stands today.

---

## Versioning

This project follows [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.x.x) — breaking changes or MVP milestone
- **MINOR** (x.1.x) — new features, new version
- **PATCH** (x.x.1) — bug fixes and small adjustments