# Repository Rename Mapping — andrewhorowitz-dev

**Date:** November 29, 2026
**Basis:** live enumeration of the andrewhorowitz-dev organization via the GitHub API on this date — **26 repositories** — with each repo's Actions workflows and GitHub Pages configuration read as evidence for the risk notes. Companion document: the Repository Naming Standard (`<category>-<name>`).

**Reading the table:** *Proposed* is the name under the standard. "No change" means already conforming; "Exempt" means the standard does not reach it (archived, or the org `.github` repo); "AMBIGUOUS" means the category is a genuine judgment call — both candidates are given, with a recommendation, and the repo is not renamed until the owner picks.

---

## The mapping (alphabetical by current name)

| # | Current | Proposed | Justification | Risk note |
|---|---------|----------|---------------|-----------|
| 1 | `.github` | **Exempt** | Org `.github` repo; name fixed by GitHub convention. | Public; carries the org profile and, once published, this standard. No workflows. |
| 2 | `aimf-protocol` | **`opensource-aimf-protocol`** — settled by the owner, Nov 29, 2026 | Primary artifact is the AIMF protocol specification, published openly as a reusable work; the website is its rendering. That points to `opensource-`. If the owner judges the site to be the artifact, it is `web-`. | **Public repo with a live GitHub Pages site** at the project URL (andrewhorowitz-dev.github.io/aimf-protocol/, no custom domain on the Pages config); 5 workflows (CI, Lighthouse, Links, pages-build-deployment). A rename changes the project-site URL that external readers link to. High care. |
| 3 | `andrewdhorowitz-dev` | `web-andrewhorowitz-dev` | The website repo for andrewdhorowitz.dev; domain hyphenated per the `web-` rule. | Private; **zero workflows** — mechanically the easiest rename on the list. Its Cloudflare Pages git source is already staled from the Nov 28 org transfer and awaits reconnection (a known owner step); do the rename in the same pass so the Pages project is connected once, to the final name. |
| 4 | `clarity` | **`web-clarity`** — settled by the owner's Nov 29, 2026 ruling: web applications are `web-`, never `apps-` | One codebase, three products (Homework Clarity, Load Clarity, Week Clarity). The repo holds the web apps, a Worker, Firestore config, and an `android/` wrapper folder. The products' substance is the web apps served at their domains; the Android piece is a wrapper shell. Under the owner's ruling this is `web-` without a judgment call. | Private; **zero workflows**; dormant since Nov 5, 2026. Mechanically low-risk either way; the only risk is picking the wrong category and renaming twice. |
| 5 | `demo-repository` | **LEAVE AS-IS** — owner's decision, Nov 29, 2026: demo-repository is not renamed | GitHub's stock demo repo (it exists to show GitHub features). It functions as a sample/scaffold, which is `templates-` territory — but it is not one of the owner's own templates, so leaving it unprefixed is also defensible. | Private; 3 stock workflows (Auto Assign, Proof HTML, CodeQL); no external bindings. Lowest-stakes rename on the list; do it last in its phase or not at all. |
| 6 | `durable-chat-template` | `templates-durable-chat` | A starter repo meant to be copied (Wrangler/TypeScript scaffold). The prefix replaces the trailing `-template`. | Private; 1 workflow (Dependabot only). Very low risk. |
| 7 | `family-board` | `apps-family-board` | Native Android TV shell for the Family Board — an installable app. | Private; 1 workflow (Build Android (TV)). Play-linked release path; medium risk, standard reference sweep. |
| 8 | `family-cards` | `web-family-cards` | The live Family Cards tool is a website (index, Pages functions, manifest at the root). Product-named rather than domain-named because the live tool has no public domain of its own (its public face is the demo, row 9). | Private; **5 workflows** (CI, Tests, Links, Actionlint) — live CI. The fleet publish registry and generator configs key this repo by slug; the sweep must update them in the same pass. Medium risk. |
| 9 | `family-cards-demo` | `web-demo-andrewdhorowitz-com` | The website for demo.andrewdhorowitz.com — a subdomain site is its own domain under the `web-` rule. | **Public, live site source**: GitHub Pages with custom domain demo.andrewdhorowitz.com; **10 workflows** including the Sanitize gate (which checks out fleet-kit) and pages-build-deployment. The custom domain survives a rename, but every workflow reference must be swept and CI verified green. Medium-high risk. |
| 10 | `fleet-ci` | **No change** | Already conforms (`fleet-`, pre-existing prefix). | Public; 6 workflows. It is the shared CI that other repos call by path — renaming it would break every caller, which is exactly why the standard leaves it alone. |
| 11 | `fleet-kit` | **No change** | Already conforms (`fleet-`). | Private; 19 workflows; the fleet's tooling hub. Hardcoded as a checkout path in other repos' gates (with a dedicated read-token secret) — untouchable under this pass. |
| 12 | `home-helper` | `apps-home-helper` | Android app (Home Helper), Play-published. | Private; 3 workflows (Build APK, Play listing rename, Verify internal track) — **the fleet's most active Play release pipeline**, with a version-policy trail in fleet-kit. High risk: rename only on its own verified pass, no release in flight. |
| 13 | `homework-clarity` | `apps-homework-clarity` | The repo's one workflow is "Build Android (TWA)" — its artifact is the installable TWA wrapper for Homework Clarity. (The web app itself lives in the `clarity` monorepo, row 4.) | Private; 1 workflow. Low activity since Nov 22. Medium-low risk; note the overlap with `clarity` so the pair reads coherently after both renames. |
| 14 | `infra-state` | `fleet-infra-state` | Versioned backups of fleet-wide infrastructure configuration (Cloudflare config, scripts) — fleet infrastructure, not one product's service. | Private; **zero workflows**; untouched since Nov 3. Very low risk. |
| 15 | `me-app` | `apps-itsme` — revised by the owner, Nov 29, 2026 (was `apps-me`) | "It's Me" — the owner's root-key holder app; an installable Android app. Trailing `-app` becomes the `apps-` prefix. | Private; 3 workflows including **Play release**. High risk: this app is the fleet's root of trust, and its workflows have bitten on hardcoded repo paths before (fixed Nov 28) — the sweep must re-verify them after the rename. |
| 16 | `my-family-routines-app` | **OWNER'S HANDS** — empty; owner's note Nov 29, 2026: it is empty for any purpose and he will clean it out himself. Not renamed. | Verified empty: the repo has no content (root listing 404) and no workflows. The real app transferred under its new name, `routines-and-streaks` (row 21); this is the empty shell the bulk transfer also carried over. There is nothing to categorize. | Public; GitHub Pages is switched on against an empty repo, serving nothing. **Recommendation: do not rename — archive or delete it** (owner's call, outside this mapping). No risk either way. |
| 17 | `my-family-routines-app-archive` | **Exempt** | Archived — frozen history keeps its name. | Archived Oct 2026. None. |
| 18 | `private-section` | `web-private-section` | The artifact is a website — the gated, generated private section — served by a Worker gate (`_worker.js`) with a Python generator. The site is the product; the Worker is its door. | Private; 3 workflows (CI, Firebase Admin). **Its generator is already broken by the Nov 28 transfer** (it hardcodes the old owner account and a personal-token pull path; the fix is already scoped as an existing board item). Rename this repo *inside* that fix pass, not before it — one sweep, not two. Medium risk. |
| 19 | `quillsend` | `apps-quillsend` | QuillSend — an installable Android app. | Private; 2 workflows (Build APK, Verify internal track); **7 Actions secrets** (keystore + OAuth client IDs) and a Play internal-testing pipeline. High risk: Play-linked; rename on its own verified pass. |
| 20 | `quillsend-site` | `web-quillsend-app` | The website for quillsend.app (landing, privacy, asset links). | Private; **zero workflows**. Low risk. One check at rename time: if the site is Cloudflare-Pages-sourced from this repo, the rename stales that binding and it must be reconnected to the new name (the domain itself is unaffected). |
| 21 | `routines-and-streaks` | `web-routines-andrewdhorowitz-com` | The website/web app for routines.andrewdhorowitz.com — the domain rule names it. (It also builds a TWA wrapper; the web app at the domain is the primary artifact.) | **Public, live site source**: GitHub Pages with custom domain routines.andrewdhorowitz.com; **7 workflows** including Deploy App, Build Android (TWA), and a Play listing rename. Medium-high risk: custom domain survives, but the workflow set is wide — full sweep + green CI before it counts as done. |
| 22 | `routines-and-streaks-archive` | **Exempt** | Archived — frozen history keeps its name. | Archived Oct 2026. None. |
| 23 | `sealed-token-auth` | `opensource-sealed-token-auth` — **HANDLE INDIVIDUALLY, LAST** | A published open-source npm package (v1.0.0 live) — squarely `opensource-`. | **Highest risk on the list.** Verified Nov 29: the repo now lives in this org (transferred Nov 28; the old personal-account path redirects to it). Its npm **Trusted Publisher** binding names the repository owner and repo: the owner segment is *already* stale on npmjs (still the personal account — updating it is an existing pending owner step), and a rename changes the repo segment too. A wrong sequence breaks the package's only publish path (the Publish to npm workflow uses OIDC; there is no token fallback in place). **Do this rename as one coordinated operation with the npm-side binding update, naming the final owner + repo + workflow file — or not at all until that coordination is ready.** |
| 24 | `status-board` | `services-status-board` | The Smart Focus Board backend: board Worker, web client server-side code, tools, policy docs — a hosted service. | Private; 1 workflow (CI). Medium-high risk: this is the live production board backend. Deploys are run from the repo's own tooling rather than CI, so the sweep is about paths in tooling and docs — but the service is live, and the rename pass must verify the board end-to-end afterward. |
| 25 | `status-board-app` | `apps-status-board` | The Android TWA wrapper for the board — an installable app. Trailing `-app` becomes the prefix; pairs with row 24 as its service. | Private; **6 workflows** (Build Android (TWA), Promote org draft release, tester-group management, Play package verification, Test Lab pilot). High risk: **two Play listings** (standard production + org) publish and promote from this repo. Rename on its own verified pass, no release in flight. |
| 26 | `text-bridge` | **AMBIGUOUS** — `apps-text-bridge` (recommended) vs `services-text-bridge` | This repo ships **two** artifacts: the Text Bridge Android app (its Play identity, and most of its workflows) and the hooks Worker source the fleet's webhooks run from. The boundary rule names the primary artifact — the app — hence `apps-` recommended. If the Worker is ever split into its own repo, that repo is `services-text-bridge`. | Private; 6 workflows including Promote org draft release and Verify org package state. High risk: Play-linked (dual release), and fleet-kit token-sync workflows reference this repo by name. Rename on its own verified pass, with the Worker deployment path re-verified afterward. |

**Not yet existing:** `catchment-mirror` — when created, it is created directly as **`opensource-catchment-mirror`**. It needs no rename and appears in no mapping.

---

## Category counts (proposed end state, 26 repos)

| Category | Count | Repos |
|----------|-------|-------|
| `web-` | 6 | andrewdhorowitz-dev, family-cards, family-cards-demo, private-section, quillsend-site, routines-and-streaks |
| `apps-` | 6 | family-board, home-helper, homework-clarity, me-app, quillsend, status-board-app |
| `services-` | 1 | status-board |
| `opensource-` | 1 (+1 recommended) | sealed-token-auth; aimf-protocol if the recommendation is taken |
| `templates-` | 1 | durable-chat-template |
| `fleet-` | 3 | fleet-kit (no change), fleet-ci (no change), infra-state (renamed) |
| Exempt | 3 | `.github`, my-family-routines-app-archive, routines-and-streaks-archive |
| AMBIGUOUS / undecided | 1 | text-bridge |
| No artifact (do not rename) | 1 | my-family-routines-app |

(Counts overlap where a repo is both counted under its recommended category and listed as ambiguous: aimf-protocol and text-bridge are counted by their recommendations above — aimf in `opensource-`, text-bridge's recommendation would make `apps-` 7. The table counts each repo once by its row's primary disposition; totals: 6 + 6 + 1 + 1 + 1 + 3 + 3 + 4 + 1 = 26, with aimf-protocol and text-bridge sitting in the ambiguous row-count and their recommended categories noted.)

## Proposed execution order

**Phase A — no CI, no external bindings (do first):**
1. `durable-chat-template` → `templates-durable-chat`
2. `infra-state` → `fleet-infra-state`
3. `quillsend-site` → `web-quillsend-app` (after the Pages-source check in its risk note)
4. `andrewdhorowitz-dev` → `web-andrewhorowitz-dev` (same pass as its already-owed Cloudflare Pages reconnection)
5. `clarity` → owner's category pick (zero workflows; dormant)
6. `demo-repository` → LEAVE AS-IS (owner's decision, Nov 29, 2026)

**Phase B — live CI, internal only:**
7. `status-board` → `services-status-board` (verify the live board afterward)
8. `family-cards` → `web-family-cards` (publish-registry sweep in the same pass)
9. `private-section` → `web-private-section` (**inside** its already-scoped generator-fix pass)
10. `homework-clarity` → `apps-homework-clarity`
11. `family-board` → `apps-family-board`

**Phase C — live sites and Play-linked pipelines (each on its own verified pass, no release in flight):**
12. `family-cards-demo` → `web-demo-andrewdhorowitz-com`
13. `routines-and-streaks` → `web-routines-andrewdhorowitz-com`
14. `aimf-protocol` → owner's category pick (public Pages URL changes — announce/verify links)
15. `home-helper` → `apps-home-helper`
16. `me-app` → `apps-itsme`
17. `quillsend` → `apps-quillsend`
18. `status-board-app` → `apps-status-board`
19. `text-bridge` → owner's category pick

**Phase D — individual, last:**
20. `sealed-token-auth` → `opensource-sealed-token-auth`, coordinated in one operation with the npm Trusted Publisher binding update (final owner + repo + workflow named on npmjs).

**No action:** `.github`, `fleet-kit`, `fleet-ci` (conforming/exempt); both archived repos (exempt); `my-family-routines-app` (empty — owner cleans it out himself).
