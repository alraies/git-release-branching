# RELEASE_BRANCHING_STRATEGY.md

> **Scope:** Monorepo with **.NET (ABP) backend**, **Vue** frontend, **Flutter** mobile. Product is a **SaaS ERP**.  
> **Goal:** Keep API ↔ Web ↔ Mobile in lockstep, enable parallel trains, and de‑risk releases.

---

## 1) Branches & Environments

### Branches
- **`main`** – production; always releasable.
- **`release/RXX`** – stabilization branch for a specific release train (e.g., `release/R01`, `release/R02`).
- **`pre-RXX`** – integration sandbox for unfinished features targeting that release (shared dev API/UI).
- **`feature/*`** – short‑lived branches (1–3 days) per vertical slice.
- **`hotfix/*`** – emergency changes branched from `main`.

### Environments (one pair per train)
- **Preview (ephemeral, per feature):** `api-preview-<feat>-<sha>`, `web-preview-<feat>-<sha>`
- **Pre (stable sandbox per train):** `api-pre-r01`, `web-pre-r01`
- **Release (UAT per train):** `api-r01`, `web-r01`
- **Prod:** from `main` tag

---

## 2) Versioning & Tagging

- **Root tag per production drop:** `vYYYY.MM.P` (e.g., `v2025.11.0`, `v2025.11.1`).
- **SDK versions (contracts-as-artifacts):**
  - Pre‑release train: `2025.11.0-pre.r01.<build>`
  - Release train: `2025.11.0-R01`
- **`version.json`** at repo root propagates to API assemblies, Web “About”, and Mobile.

---

## 3) Contracts as Artifacts (Source of Truth)

- Backend exports **OpenAPI** on every change.
- CI generates and **publishes**:
  - **TypeScript** SDK for Vue
  - **Dart** SDK for Flutter
- Clients **must import only generated SDKs** (no hand‑rolled DTOs).
- CI runs **openapi-diff**:
  - Fails on breaking changes unless Front/Mobile updates are included in the PR.

---

## 4) CI/CD Gates (path-aware)

- Build/test only what changed:
  - `backend/**` → dotnet build + unit/integration + OpenAPI export + migrations check
  - `frontend/**` → typecheck + lint + unit + bundle/a11y budgets + build
  - `mobile/**` → analyze + tests; store builds only on release tags
- **Preview deployers**:
  - Feature branches → ephemeral API/Web preview
  - `pre-RXX` → deploy `api-pre-rXX` / `web-pre-rXX`
  - `release/RXX` → deploy `api-rXX` / `web-rXX`
- Caches: `~/.nuget`, `~/.pnpm-store`, `~/.pub-cache`

---

## 5) Database Migration Policy (SaaS-safe)

- **Expand/Contract** pattern with **N=1 compatibility**:
  - **Expand:** add tables/columns; code reads/writes old+new.
  - **Contract:** remove old schema in the next train after all tenants are migrated.
- Migrations are **forward-only** and **idempotent**; validated against a masked snapshot before deploy.
- Code must tolerate both pre‑ and post‑migration states during rollout.

---

## 6) Daily Development Flow

1. **Create feature branches** per vertical (e.g., `feature/pos-api`, `feature/pos-web`, `feature/pos-mobile`).  
2. Backend generates OpenAPI → publishes **pre‑release SDK** → deploys **preview API**.  
3. Front/Mobile install the pre SDK and point to preview API; build **preview Web**.  
4. When functional (behind a **feature flag**), merge into **`pre-RXX`**.  
5. `pre-RXX` auto‑deploys **api-pre-rXX / web-pre-rXX** for integrated testing.  
6. When stable, cherry‑pick or PR **from `pre-RXX` to `release/RXX`**.  
7. `release/RXX` is UAT‑only: fixes merge here first, then back‑merge to `main`.

---

## 7) Promotion to Production

- Merge `release/RXX` → `main`.  
- Tag root `vYYYY.MM.P`.  
- Deploy API/Web (and Mobile if included).  
- Back‑merge tag or fixes as needed to any open `release/*` trains.

---

## 8) Using `pre-RXX` (integration sandbox)

**Purpose:** allow Front/Mobile to link UI to **real API** before the feature is ready for `release/RXX`.

**Rules**
- Merge into `pre-RXX` **only behind feature flags**.
- `pre-RXX` has its **own DB** and seeded tenants (no prod data).
- Required checks: unit/integration, **openapi-diff vs. last `pre-RXX`**, Playwright smoke against `api-pre-rXX`.
- Sync **`main → pre-RXX` daily**.  
- Close `pre-RXX` when `release/RXX` ships; open `pre-R(XX+1)`.

---

## 9) Standard Cases & Playbooks

### A) Pull Requests (PR) — When & How
**When to open a PR**
- Feature slice ready for integration to `pre-RXX` **behind a flag**.  
- Feature complete and stable → PR to `release/RXX`.  
- Any change to **contracts** (`shared/contracts` or OpenAPI) → same PR must update Web/Mobile or keep change additive.

**PR requirements**
- Small, vertical scope (API+Web+Mobile together if needed).  
- Screenshots/GIFs for UI changes.  
- Tests updated (unit/integration/e2e smoke).  
- **openapi-diff** clean (no incompatible changes) or include consumer updates.  
- CODEOWNERS approvals for touched paths.  
- Link to ClickUp/Jira task.

**PR targets**
- `feature/*` → `pre-RXX` (flagged work).  
- `pre-RXX` → `release/RXX` (selected ready work).  
- `release/RXX` → `main` (ship).

---

### B) Bug Fix (non‑urgent)
**When**
- Found during UAT or on `pre-RXX`; not a production incident.

**How**
- Branch from the relevant branch (`release/RXX` if in UAT, `pre-RXX` if in pre).  
- Implement fix; add tests; screenshots for UI.  
- PR back into the same branch.  
- **Back‑merge** to `main` after `release/RXX` ships (or immediately if the fix is generally useful).

**Versioning**
- If it lands in `release/RXX` and later ships, it will be part of the next production tag for that train.

---

### C) Hotfix (urgent production issue)
**When**
- Production outage, security patch, or critical regression impacting tenants.

**How**
- Branch `hotfix/<short-desc>` from **`main`**.  
- Implement fix with minimal diff, add smoke tests if feasible.  
- PR → `main`, tag **immediately** (e.g., `v2025.11.1`) and deploy.  
- **Cherry‑pick** into any open `release/RXX` and `pre-RXX` branches to keep trains aligned.

**Rules**
- Keep hotfixes surgical; avoid schema changes unless unavoidable.  
- Document post‑mortem and add “never break again” tests in follow‑up PRs.

---

### D) Long R01 + Urgent R02 in Parallel
- Cut `release/R02` from `main`; create `pre-R02`.  
- Keep trains isolated; SDKs & environments are per‑train.  
- Hotfixes land on `main` first, then cherry‑pick to both trains.

---

### E) Ship R02 Before R01
- Preconditions: additive migrations, flags default OFF, clean **openapi-diff**.  
- Merge `release/R02` → `main`, tag & deploy.  
- Immediately **sync `release/R01` onto new `main`**, resolve conflicts, re‑run UAT.  
- Merge R01 later; tag next patch/minor.

---

### F) Frontend‑only Fix
- Branch from `main` or `release/RXX`.  
- Fix in `frontend/**`; run Web CI (typecheck, lint, unit, e2e smoke, budgets).  
- Bump **root patch** tag when deploying to prod even if only Web changed.

---

## 10) Branch Protection & Governance

- Protected: **`main`**, **`release/*`**, **`pre-*`** (PR‑only; no direct pushes).  
- **CODEOWNERS** by path (Backend Modules, Front apps, Mobile, `shared/contracts`).  
- Required checks: path‑aware CI green; **openapi-diff**; tests; SAST; dependency audit; SBOM; Lighthouse budgets on Web; visual regression on critical pages.  
- PR size warnings (>800 LOC unless generated).  
- Feature flags for incomplete work.

---

## 11) Environment & Secrets

- Separate secrets per env (`preview`, `pre`, `release`, `prod`).  
- Short‑lived tokens; no secrets in repo.  
- CORS limited to expected origins.  
- Preview envs auto‑expire (TTL 5–7 days or when PR closes).

---

## 12) Mobile Flavors

- **`dev`** → local/preview endpoints  
- **`preview`** → `api-pre-rXX`  
- **`release`** → `api-rXX`  
- Store builds only on release tags.

---

## 13) Decision Matrix (quick reference)

| Situation | Action | Notes |
|---|---|---|
| Need API before merge | Publish **pre SDK** + **preview API** | Feature branch CI handles it |
| Integrate multiple unfinished features | Merge behind flags into **`pre-RXX`** | Deploy `api-pre-rXX`/`web-pre-rXX` |
| Long R01 + urgent R02 | Open **R02 from `main`** + `pre-R02` | Keep trains isolated |
| Ship R02 before R01 | Merge R02 → `main`, then **sync R01** to `main` | Expand/contract, flags required |
| Frontend-only bug | Patch from target branch, bump **root patch tag** | Deploy Web only |
| Security fix | `hotfix/*` → `main` → cherry-pick to open releases | Tag immediately |
| Breaking change | Add new surface; migrate clients; remove next train | Enforced by openapi-diff |
| Partial `pre-RXX` graduation | **Cherry-pick** specific commits to `release/RXX` | Avoid dragging WIP |

---

## 14) Naming Conventions

- Branches:  
  - `feature/<area>-<short-desc>`  
  - `release/R01`, `pre-R01`, `hotfix/<short-desc>`
- Envs/URLs:  
  - `api-preview-<feat>-<sha>`, `web-preview-<feat>-<sha>`  
  - `api-pre-r01`, `web-pre-r01`  
  - `api-r01`, `web-r01`
- SDKs:  
  - `2025.11.0-pre.r01.<build>` → pre train  
  - `2025.11.0-R01` → release train

---

## 15) Minimal Command Snippets (illustrative)

**Export OpenAPI (Backend CI)**
```bash
dotnet build
# generate swagger/openapi.json via Swashbuckle at runtime or NSwag at build
cp ./src/HttpApi/swagger/v1/swagger.json ./shared/contracts/openapi.json
```

**Generate TS SDK (CI)**
```bash
npx openapi-typescript ./shared/contracts/openapi.json -o ./shared/contracts/ts/erp-sdk.ts
pnpm publish --filter @acme/erp-sdk --tag pre.r01
```

**Generate Dart SDK (CI)**
```bash
openapi-generator-cli generate -g dart-dio -i ./shared/contracts/openapi.json -o ./shared/contracts/dart
dart pub publish --dry-run
# use pre-release version on pre trains
```

**OpenAPI break detection (CI)**
```bash
openapi-diff --fail-on-incompatible old.json new.json
```
