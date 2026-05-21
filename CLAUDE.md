# CLAUDE.md — english-lesson-app

This file gives AI assistants the context needed to work effectively in this repository.

---

## Project Overview

**english-lesson-app** is a Node.js web application for delivering English lessons. It is in its early/bootstrap stage — the application source code has not yet been committed; the current repository contains only the CI/CD pipeline configuration.

- **Runtime:** Node.js 20.x
- **Deployment target:** Azure App Service (Web Apps)
- **Repository:** `vvieira010x-cyber/english-lesson-app`
- **Default branch:** `main`

---

## Repository Layout

```
english-lesson-app/
├── .github/
│   └── workflows/
│       └── azure-webapps-node.yml   # CI/CD pipeline (build + deploy to Azure)
└── CLAUDE.md                        # This file
```

> The application source tree (e.g. `src/`, `package.json`, test files) does not exist yet and must be created as part of ongoing development.

---

## CI/CD Pipeline

### File: `.github/workflows/azure-webapps-node.yml`

**Trigger:** Push to `main` branch, or manual `workflow_dispatch`.

**Two-job pipeline:**

| Job | What it does |
|-----|-------------|
| `build` | Checks out code, sets up Node 20.x with npm cache, runs `npm install`, `npm run build` (if present), `npm run test` (if present), then uploads artifact |
| `deploy` | Downloads the artifact and deploys to Azure Web App using `azure/webapps-deploy@v2` |

**Required secrets/config before the pipeline is usable:**
- `AZURE_WEBAPP_PUBLISH_PROFILE` — repository secret containing the Azure publish profile
- `AZURE_WEBAPP_NAME` env var in the workflow (currently set to the placeholder `your-app-name`) must be updated to the real Azure App Service name

**Deployment environment:** `Development` (maps to an Azure App Service environment named `Development`).

---

## Development Workflow

### Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready code; triggers Azure deployment on push |
| `claude/<slug>` | AI-assistant feature branches (e.g. `claude/add-claude-documentation-WpnWk`) |

- All development work goes on feature branches; merge to `main` via pull request.
- Never push directly to `main`.

### Typical Workflow

```bash
# 1. Work on a feature branch
git checkout -b claude/<feature-slug>

# 2. Make changes, commit with clear messages
git add <files>
git commit -m "feat: <description>"

# 3. Push to remote
git push -u origin claude/<feature-slug>

# 4. Open a PR against main (only when explicitly requested)
```

### Commit Message Convention

Use conventional commits:

```
feat: add lesson quiz component
fix: correct answer validation logic
chore: update Node version in workflow
docs: update CLAUDE.md with API notes
```

---

## Expected Tech Stack (to be built)

Based on the pipeline config and project name, the app is expected to follow a standard Node.js web app structure. When adding source code, prefer:

- **Framework:** Express.js or a modern alternative (confirm with the user)
- **Package manager:** npm (the pipeline uses `npm install`)
- **Node version:** 20.x (LTS) — match this in any `.nvmrc` or `engines` field in `package.json`
- **Build step:** Optional; if a `build` script exists it will run in CI
- **Tests:** Optional at project start; if a `test` script exists it will run in CI

### Recommended `package.json` scripts shape

```json
{
  "scripts": {
    "start": "node src/index.js",
    "build": "...",
    "test": "...",
    "dev": "nodemon src/index.js"
  },
  "engines": {
    "node": ">=20.0.0"
  }
}
```

---

## Key Conventions for AI Assistants

1. **Never push to `main` directly.** All changes go to a feature branch and are merged via PR.
2. **Check `AZURE_WEBAPP_NAME`** before treating the deployment pipeline as production-ready — the placeholder value must be replaced.
3. **npm only** — the CI pipeline uses `npm install`; do not introduce yarn or pnpm without updating the workflow.
4. **Node 20.x** — keep the runtime version consistent across `azure-webapps-node.yml`, `.nvmrc`, and `package.json` `engines`.
5. **No secrets in code** — Azure credentials live in GitHub repository secrets (`AZURE_WEBAPP_PUBLISH_PROFILE`), never in committed files.
6. **Test before merging** — even though `npm run test` is guarded by `--if-present`, add a `test` script and ensure it passes before opening a PR.
7. **Update this file** when adding significant new directories, dependencies, environment variables, or workflow changes.

---

## Setup Checklist (for a new contributor or AI session)

- [ ] Node 20.x installed (`node --version`)
- [ ] `npm install` runs cleanly after `package.json` is added
- [ ] Replace `your-app-name` in `azure-webapps-node.yml` with the real Azure App Service name
- [ ] Add `AZURE_WEBAPP_PUBLISH_PROFILE` secret to the GitHub repository settings
- [ ] Application starts locally with `npm start` or `npm run dev`
- [ ] All tests pass with `npm test`
