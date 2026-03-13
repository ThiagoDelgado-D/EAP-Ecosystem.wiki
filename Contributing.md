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

1. All planned work for the version is merged to `main`
2. Update `CHANGELOG.md` with the new version entry
3. Update `README.md` status table if needed
4. Create and push the version tag:
```bash
git tag v0.X.0
git push origin v0.X.0
```
5. Create GitHub Release with release notes
6. Update the corresponding Wiki version page

---

## Versioning

This project follows [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.x.x) — breaking changes or MVP milestone
- **MINOR** (x.1.x) — new features, new version
- **PATCH** (x.x.1) — bug fixes and small adjustments