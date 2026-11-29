# Repository Naming Standard

**Organization:** andrewhorowitz-dev
**Adopted:** November 29, 2026
**Status:** Standing rule for every repository in the organization.

## The rule

Every repository in this organization is named:

```
<category>-<name>
```

The category is a short prefix that states the repository's **primary artifact kind** — the main thing the repository ships. The name after the prefix identifies the product, domain, or system the repository belongs to.

A repository gets exactly one prefix. If a repository seems to fit two categories, the boundary rule decides: **name the repository for the primary artifact it ships** — the thing a consumer, user, or deploy pipeline actually receives from it — not for its supporting parts. A website repo that contains a small build script is still a website repo; an app repo with a companion Worker is still an app repo (the Worker, if it is a real hosted backend, gets its own `services-` repo).

## Categories

### `web-` — websites

Repositories whose primary artifact is a website: a static site, landing page, web front end, or **web application** served at a domain and reached through the browser.

**A web application is a website for this rule.** However app-like it behaves in the browser, a web application is never `apps-`; a repository that is the website takes `web-`. (Owner's ruling, Nov 29, 2026.)

- **One repository per domain.** Exception: where one repository serves several domains of a single product family, the name after the prefix is the family's name, not one domain — `web-clarity` serves homeworkclarity.com, loadclarity.com, and weekclarity.com, and the repository description names its domains.
- The name after the prefix is **the domain itself, with its dots turned into hyphens**:
  - `web-andrewdhorowitz-com` — the site for andrewdhorowitz.com
  - `web-andrewdhorowitz-dev` — the site for andrewdhorowitz.dev
  - `web-quillsend-app` — the site for quillsend.app
- A subdomain that carries its own site is its own domain for this rule (`web-demo-andrewdhorowitz-com` for demo.andrewdhorowitz.com).

### `apps-` — installable applications

Repositories whose primary artifact is an installable application: an Android app, a TWA/app wrapper published as an app, or another package a user installs on a device. The line is the shipped artifact: a wrapper repository whose product is the installable package is `apps-`; the web application it wraps is `web-`, never `apps-`.

- This prefix **replaces the old trailing `-app` suffix.** `status-board-app` becomes `apps-status-board`.
- The name after the prefix is the product name: `apps-home-helper`, `apps-quillsend`, `apps-status-board`.
- An app and its backend are different artifacts: the app is `apps-<product>`, the backend is `services-<product>`.

### `services-` — hosted backends

Repositories whose primary artifact is a hosted, server-side service: a Cloudflare Worker, an API, a webhook endpoint, a sync or processing backend — anything that runs on a host and answers requests, rather than being installed or browsed as a site.

- `services-status-board` — the Smart Focus Board Worker and its server-side code.
- A service that exists only as a component of one app still takes this prefix if it is deployed and operated as its own backend.

### `opensource-` — published open-source packages

Repositories whose primary artifact is a package or library published for others to consume: an npm package, a public library, a public specification or protocol published as a reusable work.

- `opensource-catchment-mirror` — the published sync package.
- The prefix marks the repository as a public commitment: its name is part of its public identity, so renaming one of these is a higher-risk operation than renaming an internal repo (see Rename mechanics).

### `templates-` — templates and starters

Repositories whose primary artifact is a template: a starter or scaffold that exists to be copied into new repositories, not to be run or shipped itself.

- `templates-durable-chat` — a starter for a new chat project.
- A template repo's value is its file tree, not a deployment.

### `fleet-` — fleet infrastructure

Repositories that are infrastructure for the whole fleet: shared CI, shared tooling kits, cross-project automation.

- This prefix **pre-dates this standard and is unchanged**: `fleet-kit` and `fleet-ci` already conform and keep their names.
- New fleet-wide infrastructure takes the `fleet-` prefix; infrastructure that serves one product takes that product's category instead.

## Choosing a category — decision order

For a new repository, ask in this order and stop at the first yes:

1. Is it fleet-wide infrastructure? → `fleet-`
2. Is it a template or starter meant to be copied? → `templates-`
3. Is its primary artifact a package or library published for others? → `opensource-`
4. Is its primary artifact an installable application? → `apps-`
5. Is its primary artifact a hosted backend or API? → `services-`
6. Is its primary artifact a website or web application? → `web-`

If none fits cleanly, the primary-artifact rule decides: name it for the thing it ships first, and note the ambiguity in the repository description rather than inventing a new prefix. New prefixes are added to this standard deliberately, in a revision of this document — never improvised per repository.

## Scope and exemptions

- **This standard governs repositories in the andrewhorowitz-dev organization.**
- **Archived repositories are exempt.** An archived repo is frozen history; it keeps the name it had when it was archived.
- **The organization's `.github` repository is exempt** by GitHub convention — its name is fixed by the platform (it carries this standard and the organization profile).
- **Personal-account repositories (andrewdhorowitz) are out of scope**, with one pattern exception: if a personal domain ever gets its own website repository under the personal account, the `web-` rule still describes its name — for example, andrewdhorowitz.me stays personal by the owner's ruling, and a site repo for it would be `web-andrewdhorowitz-me` in the personal account.
- Repositories already conforming to the standard keep their names (`fleet-kit`, `fleet-ci`).

## Rename mechanics

Renames under this standard are executed under the organization's consistency standard: **a rename is never just a rename.** Each rename is done in one pass together with its reference sweep:

1. Rename the repository.
2. Sweep every surface the old name touches, in the same pass: workflow files in other repositories (hardcoded `owner/repo` paths, checkout steps, reusable-workflow `uses:` references), documentation, README badges, publish registries and generator configs, package metadata, and deploy configurations.
3. Verify CI is green on the renamed repository and on every repository whose references were swept.

What GitHub does and does not cover:

- **Covered by GitHub redirects:** web links, git clone/fetch/push URLs, and API paths for the old `owner/repo` — these redirect to the new name automatically.
- **NOT covered:** hardcoded owner/repo paths inside other repositories' workflow files and scripts (a redirect does not rewrite a string in a file), codeload tarball URLs, and any external system that registered the old path — for example, an npm Trusted Publisher binding or a Cloudflare Pages git source. Each of those must be found in the sweep and updated by hand.
- **Redirects die if a repository is ever created at the old path.** Never recreate a repository at a vacated name; doing so silently breaks every redirect that was covering the rename.

Risk order: rename internal, low-binding repositories first and public, externally bound repositories (published packages, Play-linked apps, live Pages/Cloudflare sources) last, each on its own verified pass.

## Enforcement

Today, enforcement is **this document plus process**: the standard is the rule, and every new repository and every rename is checked against it as part of the work — the same way the rename mechanics above make the reference sweep part of the rename, not an afterthought. There is no technical gate, and none is claimed.

GitHub offers one: **repository policies** (organization Settings → Policies → Repository) can restrict how repositories in an organization may be named. That feature is available only on **GitHub Enterprise Cloud**. It is therefore classified as an **add-on to this standard**: if the organization returns to an Enterprise plan, enabling a repository naming policy that encodes the category prefixes is the natural next step, and this document should be revised to say so when that happens. Until then, the policy does not exist and the standard does not pretend otherwise.

One limit is worth stating plainly: **organization owners bypass repository policies by design.** The add-on, if enabled, binds future collaborators — it stops a contributor from creating or renaming a repository outside the scheme. It does not bind the owner, whose compliance remains what it is today: deliberate, under this document.
