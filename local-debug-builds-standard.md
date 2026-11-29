# Local Debug Builds — Fleet Standard

Decided by Andrew, Nov 29, 2026. Applies to every Android app repo in
this org. Proven first on Home Helper (apps-home-helper PRs #5 and #6),
then rolled out fleet-wide the same day.

## The two patterns

**P1 — Debug signing fallback.** The debug build type uses the app's
permanent signing config (the CI keystore, decoded from repo secrets
into env vars) ONLY when those env vars are present. When they are
absent — a fresh local clone — debug falls back to AGP's built-in
"debug" signing config, so the app builds, runs, and tests locally
with zero setup. **Release never falls back:** it stays hard-wired to
the permanent key and fails loudly without it. A release must never
be silently debug-signed (an ephemeral key once made Android reject
update installs — the reason the permanent key exists).

**P2 — Debug applicationIdSuffix ".debug".** The debug build type
carries `applicationIdSuffix = ".debug"`, so a local debug build
installs **side-by-side** on a phone as a separate app (e.g.
`com.andrewdhorowitz.homehelper.debug`) and can never clash with,
overwrite, or be mistaken for the Play-signed production app. The
debug variant also gets a distinct launcher label ("<App> Dev") via a
build-type `resValue` override of `app_name`. **Release identity is
never suffixed.**

## The google-services gate

Where an app's committed `google-services.json` registers only the
production package, an always-on suffix would fail
`processDebugGoogleServices` in CI ("No matching client found"). In
those repos P2 is **gated off by default** and enabled locally with
`localDebugSuffix=true` in `~/.gradle/gradle.properties` (or
`LOCAL_DEBUG_SUFFIX=1`). In that mode the build file also disables
the Firebase plugins' debug-variant processing tasks: the
side-by-side copy builds and runs **without Firebase** (no
Crashlytics / Remote Config), because no Firebase client is
registered for the .debug package. Never fabricate a Firebase client
entry to make the suffix work; registering a real client for a
.debug package is an owner console step, taken only if a side-by-side
copy ever needs Firebase.

Apps whose Firebase is initialized programmatically (no
google-services plugin) or that have no committed google-services.json
carry the suffix ungated.

## Compliance

| Repo | P1 | P2 | Notes |
|---|---|---|---|
| apps-home-helper | ✅ PR #5 | ✅ PR #6, **gated** | google-services.json registers only the production package |
| apps-itsme | ✅ PR #3 | ✅ PR #3 | no google-services plugin |
| apps-text-bridge | ✅ already | ✅ PR #17 | debug never used the release signing config; Firebase is programmatic (BuildConfig) |
| apps-quillsend | ✅ already (behavior) | ✅ PR #1 | signing config applied only when `QS_KEYSTORE_PATH` is present; the .debug copy's Google sign-in is not a registered OAuth client |
| apps-family-board | ✅ already (behavior) | ✅ PR #1 | signing config applied only when `FB_KEYSTORE_PATH` is present; no google-services plugin |
| apps-status-board | ✅ already (behavior) | ✅ PR #14 | signing config applied only when `SB_KEYSTORE_PATH` is present; no google-services.json in repo. TWA caveat below |
| apps-homework-clarity | ✅ already (behavior) | ✅ PR #1, **gated** | committed google-services.json registers only the production package. TWA caveat below |

"Already (behavior)" means the repo's existing conditional
application of its signing config already produces the P1 outcome —
debug builds locally with the built-in debug key, release is never
debug-signed — so no signing change was made.

**TWA caveat:** for the TWA wrappers (apps-status-board,
apps-homework-clarity), a .debug package is not in the site's
`/.well-known/assetlinks.json`, so a side-by-side copy opens as a
Custom Tab rather than a verified TWA. That is expected for a dev
copy; the patterns otherwise apply unchanged, because the wrappers
use the same Gradle signing shape as the native apps.

## Security notes

- Release signing cannot fall back: in every repo the release build
  either hard-references the permanent signing config or applies it
  only from CI-provided keystore env — a release is never produced
  with the debug key.
- The debug package cannot replace or impersonate the production
  app: it has a different package name and is signed with the
  per-machine debug key, which Play rejects for the production app
  and which Android will not install over the production build.

## Implementation notes

- `resValue` label strings are raw AAPT strings: an apostrophe in a
  label must be escaped in the Kotlin literal (`"It\\'s Me Dev"`),
  or resource merging fails. (Caught by CI on apps-itsme PR #3.)
- Five of the seven repos' build workflows trigger only on push to
  main and `workflow_dispatch` (no `pull_request` trigger); for
  those, the rollout's green evidence was a `workflow_dispatch` run
  of the build workflow on the PR branch with `publish=false`,
  before merging.
