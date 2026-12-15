# Observability and operations

## Node runtime

The repository uses Node `24.19.0` everywhere: local NVM selection,
GitHub Actions, the Fly API image, and EAS native builds. `.nvmrc` is the
local source of truth; `package.json` plus `.npmrc` reject other Node majors,
and the CI policy test prevents workflow-local overrides. Upgrade these pins
together in one reviewed change so local tools, OTA publication, builds, and
the deployed API exercise the same runtime. The required `lint-typecheck`
context runs the Node policy even when a pull request changes only `.nvmrc` or
`.npmrc`; the heavier lint and typecheck steps remain path-gated.

Homebrew-installed tools may carry their own Node dependency. That installation
does not define this repository's runtime; `nvm use` does.

## Hosting

- **API**: Fly.io:
  - `harpa-pro-api` (prod) at `https://api.harpapro.com` — deployed on
    push to `main` by `.github/workflows/api-prod.yml`. Temporarily
    sleeps when idle (`min_machines_running = 0`) until production
    traffic needs the warm HA floor again.
  - `harpa-pro-api-dev` (dev) at `https://harpa-pro-api-dev.fly.dev` —
    deployed on push to `dev` by `.github/workflows/api-dev.yml`.
    Sleeps when idle (`min_machines_running = 0`) to save cost.
  - `harpa-pro-api-pr-<n>` (per-PR preview) at
    `https://harpa-pro-api-pr-<n>.fly.dev` — created by
    `.github/workflows/pr-preview.yml` (job `fly-preview`) when the PR
    changes API inputs, the admin browser app, or the office dashboard,
    destroyed on PR
    close (job `fly-destroy`). Config:
    [`infra/fly/fly.preview.toml`](../../infra/fly/fly.preview.toml).
    Single shared-cpu-1x machine, `min_machines_running = 0`,
    `auto_stop_machines = "stop"`. Forks skipped (no `FLY_API_TOKEN`).
    The preview's `DATABASE_URL` points at the matching Neon `pr-<n>`
    branch. Admin and dashboard previews use the matching Fly app so browser
    auth and live journeys never mutate the shared dev database. Mobile
    dev/preview builds can flip to a preview URL via `setApiBaseUrlOverride`.
- **Databases**: two independent Neon projects:
  - the application project uses long-lived `main` (production) and `dev`
    branches plus per-PR `pr-<n>` branches; and
  - `harpa-pro-admin` uses database `harpa_admin`, with matching `main`,
    long-lived `dev`, and matching per-PR `pr-<n>` branches for API, admin,
    and dashboard previews.
    The separate projects give application and admin credentials independent
    restore timelines. See [arch-database.md](arch-database.md).
- **Storage**: Cloudflare R2. Separate buckets per env
  (`harpa-pro` / `harpa-pro-dev`). See [arch-storage.md](arch-storage.md).
- **Public site**: Astro app `apps/site` on Cloudflare Pages project
  `harpa-pro`. One static deployment serves marketing, roadmap, legal, and
  procurement at `/`, the reporting app at `/reports`, and app guides at
  `https://harpapro.com/reports/docs`. Legacy URLs redirect permanently; see
  [product URL organization](design-site-product-url-organization.md).
  - Production branch `main` → `https://harpapro.com` (and
    `harpa-pro.pages.dev`).
  - Dev branch `dev` → `https://dev.harpa-pro.pages.dev`.
  - The public artifact contains no admin route or admin-auth client.
  - App documentation lives at `/reports/docs` in this same deployment; no
    separate docs hostname is required. See
    [the Cloudflare Pages runbook](../marketing/deploy-cloudflare-pages.md).
- **Admin site**: Astro app `apps/admin` on the independent Cloudflare Pages
  project `harpa-pro-admin`.
  - Production branch `main` → `https://admin.harpapro.com` (and
    `harpa-pro-admin.pages.dev`).
  - Dev branch `dev` → `https://dev.harpa-pro-admin.pages.dev`.
  - PR branch `pr-<n>` →
    `https://pr-<n>.harpa-pro-admin.pages.dev`, built against the matching
    `harpa-pro-api-pr-<n>` Fly app.
  - `/` renders the activity console. `/operations` renders read-only Harpa
    readiness, service links, a no-token public GitHub branch/PR snapshot,
    bounded Neon inventory and Free-plan usage, bounded R2 capacity, aggregate
    Sentry issue-group and mobile-session evidence, and storage lifecycle
    database evidence. The draft stack adds bounded Fly inventory and
    Harpa-recorded AI usage summaries. A separate manual report generation live
    canary is explicitly disclosed as a synthetic mutation. Unknown browser
    paths return a static 404. `/admin/activity` and `/admin/operations/*`
    remain API resource paths. Data and live-canary requests require the
    dedicated API admin session. See
    [Separate admin site](design-separate-admin-site.md),
    [Admin Neon inventory](design-admin-neon-inventory.md),
    [Admin provider quota percentages](design-admin-provider-quota-percentages.md),
    [Admin R2 capacity](design-admin-r2-capacity.md),
    [Admin Sentry observer](design-admin-sentry-observer.md),
    [Admin storage lifecycle observer](design-admin-storage-lifecycle-observer.md),
    and [Admin live report-generation canary](design-admin-report-live-canary.md).
    The unmerged additions are specified in
    [Admin Fly inventory](design-admin-fly-inventory.md) and
    [Admin AI usage ledger](design-admin-ai-usage.md).
- **Static web runtime**: `apps/site` and `apps/admin` use Astro 7 with Vite 8
  and retain a Node 22.12.0 compatibility floor in their workspace manifests.
  The current reviewed patches are Astro 7.3.6 and Vite 8.3.3; dependency
  refreshes must update the site and admin smoke-test version assertions
  alongside the manifests and shared lockfile.
  Repository builds use the shared Node 24.19.0 runtime.
- **Office dashboard**: React SPA `apps/dashboard` on the separate Cloudflare
  Pages project `harpa-pro-dashboard`.
  - React 19 builds with Vite 8 and Tailwind CSS 4. Vite 8 shares the static
    web runtime's Node 22.12.0 minimum.
  - Target production branch `main` → `harpa-pro-dashboard.pages.dev` against
    the production API. `app.harpapro.com` is not yet attached.
  - Dev branch `dev` → `dev.harpa-pro-dashboard.pages.dev` against the dev API.
  - Pull request branch `pr-<n>` → the stable
    `pr-<n>.harpa-pro-dashboard.pages.dev` alias against its matching isolated
    Fly/Neon preview.
  - GitHub verifies the alias serves the pull request head SHA before SPA and
    live browser checks.
  - On 2026-08-05, Cloudflare connected the existing Direct Upload project to
    `patrickchin/harpa-pro` in place and preserved all seven preview
    deployments. Automatic production deployments remain disabled. No custom
    domain is attached. See
    [the dashboard Pages runbook](ops-dashboard-cloudflare-pages.md).
- **Pages pull request feedback**: The native Cloudflare Git integration owns
  the preview deployment comment for the public site, admin console, and office
  dashboard. GitHub Actions verifies each stable alias and reports its result as
  a check, but does not post a second Pages link or request pull-request write
  permission. The Fly API preview keeps its separate comment because it covers
  readiness, isolated databases, and mobile override details that Cloudflare
  does not provide.
- **Mobile**: Fastlane + EAS. Fastlane owns checked-in App Store /
  Play Store metadata, guarded screenshot/privacy lanes, and local
  release orchestration; EAS owns Expo native builds, signing, binary
  submission, and OTA updates. Internal QA uses the preview/dev
  bundle/package (`com.harpa.pro.dev`) against the dev backend. The
  production bundle/package (`com.harpa.pro`) points at production and is
  reserved for App Review, final smoke checks, and public rollout. The
  build profiles are defined in `apps/mobile/eas.json`:
  - `production` — App Store / Play. `com.harpa.pro` →
    `https://api.harpapro.com`.
  - `production-apk` — signed Android APK for direct installation, using the
    production package, backend, and update channel. From `apps/mobile`, run
    `pnpm exec eas build --platform android --profile production-apk`. Use
    this profile to produce the website download. Play builds and the direct
    download use different signing keys, so users update through the same
    channel they installed from.
  - `preview` — internal dev QA. `com.harpa.pro.dev` →
    `https://harpa-pro-api-dev.fly.dev`. Installable side-by-side
    with prod so QA can carry both apps.
  - `development` — Metro dev-client. `com.harpa.pro.dev` →
    `http://localhost:8787`.
    Non-prod variants expose a runtime API base-URL override
    (`setApiBaseUrlOverride` in `lib/api/base-url.ts`) so QA can flip
    between dev / a PR-preview Fly app without a rebuild. Override is
    hard-disabled in production builds.
    Release operators run Fastlane from the repo root:

  ```sh
  gem install bundler -v 2.6.9 --no-document
  bundle _2.6.9_ config set --local path vendor/bundle
  bundle _2.6.9_ install
  bundle exec fastlane doctor
  bundle exec fastlane screenshots_preview       # only after assets exist
  bundle exec fastlane app_privacy_preview       # only after review
  bundle exec fastlane beta                      # internal QA on dev backend
  bundle exec fastlane screenshots_production    # only after assets exist
  bundle exec fastlane app_privacy_production    # only after review
  bundle exec fastlane beta_production           # final smoke on production backend
  bundle exec fastlane release
  ```

  `doctor` is safe: it validates Bundler/Fastlane, `pnpm`, EAS config,
  and metadata files, then prints the EAS commands without uploading
  metadata, screenshots, privacy answers, starting a build, or
  submitting a binary. `beta` pushes preview/internal store metadata,
  then starts the `preview` EAS build with
  `--auto-submit-with-profile preview` so EAS submits the dev-backend
  binaries produced by that build. `beta_production` pushes production
  metadata, builds the `production` profile, and auto-submits the
  resulting `com.harpa.pro` binaries to TestFlight and the Play internal
  track through the `production-internal` EAS submit profile for final
  smoke only. `release` builds and submits production binaries to the
  public store release targets.
  Store, Expo, Apple, and Google credentials stay outside git and come
  from authenticated local tools or environment variables. The first
  Play metadata upload may require an existing release on the target
  track; if `supply` reports an empty track, run the EAS submit lane
  once for that track and re-run the metadata lane. Local release tooling
  follows [`.ruby-version`](../../.ruby-version) (`3.4.10` today) and
  Bundler `2.6.9`; the Gemfile stays compatible with the Ruby 3.2 runtime
  on Expo's SDK 55 builders.

## Mobile store launch workflow

Store launch is a two-layer workflow:

- **Repo-owned and reviewable:** textual metadata, iOS category, optional
  iOS age-rating JSON, optional App Store privacy JSON, and screenshot
  upload lanes.
- **Console-owned and owner-reviewed:** App Store Connect app records,
  Play Console app records, app availability/pricing, TestFlight groups,
  Play tester lists, Play content rating, Play data safety, target
  audience, and final submit/release buttons.

The repo intentionally does not contain store credentials. Local
operators use existing EAS auth, App Store Connect auth, and Google Play
auth. Private key files belong outside the repo or under the gitignored
`fastlane/credentials/` path.

### Store records

Create and keep these store records aligned with
`apps/mobile/eas.json`:

| Target     | iOS bundle id / ASC app id         | Android package     | Store role                                           |
| ---------- | ---------------------------------- | ------------------- | ---------------------------------------------------- |
| Preview    | `com.harpa.pro.dev` / `6776967689` | `com.harpa.pro.dev` | TestFlight + Play internal QA on dev backend         |
| Production | `com.harpa.pro` / `6776759817`     | `com.harpa.pro`     | App Review, final smoke, App Store + Play production |

This is intentionally a two-environment split for now. A future staging
environment should add a third store/backend target for production-like QA
without touching production data.

iOS metadata lanes set the primary category to `Business` and secondary
category to `Productivity`. Operators still verify category display in
App Store Connect before review submission. Play Console category remains
manual and should be set to `Business` unless product positioning changes.

### Compliance setup

Use the shipping app and the hosted privacy policy at
`https://harpapro.com/privacy` as the source of truth. As of this setup,
the app has account/auth data, project/report/note content, uploaded
photos/documents, voice/audio recordings, Sentry diagnostics, and usage
counters for app functionality and reliability. The app does not wire
ads, IDFA/ATT tracking, contacts, health, fitness, precise location, or
media-location extraction. The mobile app exposes the same hosted policy from
Profile -> Privacy Policy; keep that in-app link, App Store Connect, Play
Console, and `apps/mobile/fastlane/metadata/ios/en-US/privacy_url.txt`
aligned.

App Store:

- Keep the app marketing URL at `https://harpapro.com/reports` and support
  URL at `https://harpapro.com/reports/docs`. The checked-in Fastlane metadata
  uses those product destinations; privacy remains shared at `/privacy`.
- Answer App Privacy in App Store Connect once with an Apple ID that has
  owner/admin rights. Fastlane's App Store privacy action cannot use an
  App Store Connect API key.
- Save the reviewed JSON to
  `apps/mobile/fastlane/app_store/app_privacy_details.json`, then run
  `bundle exec fastlane app_privacy_preview` or
  `bundle exec fastlane app_privacy_production`.
- If the account owner chooses to automate age rating, copy Fastlane's
  `app_rating_config_path` template to
  `apps/mobile/fastlane/app_store/age_rating.json`. When that file
  exists, `metadata_preview` / `metadata_production` validate and upload
  it with the rest of iOS metadata.

Play Store:

- Complete Content rating, Target audience and content, Ads, App access,
  and Data safety in Play Console. Fastlane `supply` uploads metadata,
  images, screenshots, and binaries, but these questionnaire flows remain
  console-owned.
- Keep the Play privacy-policy URL set to `https://harpapro.com/privacy`.
- Keep the Play Data safety account-deletion URL set to
  `https://harpapro.com/reports/account-deletion`.
- Enable Play App Signing before the first production release.
- Inspect the signed Android bundle's manifest before uploading a release.
  Gallery attachment uses Android's system picker and the bundle must omit
  `READ_MEDIA_IMAGES` and `READ_MEDIA_VIDEO`. When correcting a Play
  permission rejection, replace affected bundles across production and
  active test tracks. See
  [Google Play's photo and video permissions policy](https://support.google.com/googleplay/android-developer/answer/14115180).

### Screenshot setup

Store screenshots are captured from real v4 builds with production-like
sample data. Do not use fixture-only strings, private customer content,
real emails, phone numbers, secrets, or test-only banners.

Required repo layout is documented in
`apps/mobile/fastlane/metadata/README.md`. iOS screenshots live under
`apps/mobile/fastlane/screenshots/en-US/`; Play screenshots live
under `apps/mobile/fastlane/metadata/android/en-US/images/` using the
Fastlane `supply` screenshot folders.

iOS is intentionally phone-only for the initial review build
(`ios.supportsTablet = false`) because the checked-in screenshot set covers the
6.9-inch iPhone family only. Re-enable iPad support only after reviewed iPad
screenshots exist for every submitted locale.

After assets are reviewed:

```sh
bundle exec fastlane screenshots_preview
bundle exec fastlane screenshots_production
```

These lanes replace screenshots on the target stores. Run them only when
the local screenshot set is complete for the locale/device family being
updated.

### Internal testing

Internal QA uses the dev app identifiers and dev backend. Use this path
for repeated tester churn, fixture-heavy flows, screenshots, and any test
that might create noisy or disposable data.

Internal QA flow:

```sh
gem install bundler -v 2.6.9 --no-document
bundle _2.6.9_ config set --local path vendor/bundle
bundle _2.6.9_ install
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane doctor
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane metadata_preview
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane beta
```

`metadata_preview` pushes checked-in text metadata to the
`com.harpa.pro.dev` store records. `beta` repeats metadata upload, starts
the EAS `preview` build for both platforms, and auto-submits the created
binaries with the EAS `preview` submit profile: App Store
Connect/TestFlight app `6776967689` and Play internal track for package
`com.harpa.pro.dev`.

TestFlight operator notes:

- Confirm the build processes in App Store Connect and lands on the
  internal TestFlight app for `com.harpa.pro.dev`.
- Add the five internal testers/group for P5.1. Do not invite external
  testers until the beta-widening checkpoint.
- Smoke-test sign-in, project creation, voice note, photo note, report
  generation, PDF export/share, Sentry-free startup, API URL override to
  the dev backend or a PR preview, and universal links for the dev app.

Play internal operator notes:

- Confirm the `com.harpa.pro.dev` build lands on the Play internal track.
- Add the same internal tester list or Google Group used for P5.1.
- If Play blocks metadata upload because the track has no release yet,
  run `bundle exec fastlane submit_preview` once after an EAS preview
  build exists, then re-run `metadata_preview` or `beta`.
- Verify Android install/update, sign-in, voice recording codec, photo
  upload, report generation, PDF export/share, and links.

### Production smoke

After internal QA sign-off, run a narrow production smoke with the real
app identifiers and production backend. Keep this to seeded/demo accounts
and non-destructive checks; do not use production as the everyday QA
database.

```sh
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane doctor
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane metadata_production
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane beta_production
```

`beta_production` builds the EAS `production` profile and auto-submits
the created `com.harpa.pro` binaries with the EAS `production-internal`
submit profile: production App Store Connect/TestFlight app `6776759817`
and Play internal track for package `com.harpa.pro`.

### App Review demo account

App Store Connect reviewer credentials use a demo account through the
normal email entry screen and then a password on the second screen:

1. Set `DEMO_ACCOUNT_EMAILS` on the production API to one or more demo
   addresses: `demo@harpapro.com`, `demo2@harpapro.com`, or
   `demo3@harpapro.com`.
2. Generate a strong demo password and store it as the server-only
   production API secret `DEMO_ACCOUNT_PASSWORD`. Do not expose it through
   mobile env or client code.
3. Prepare demo data for that account before submission. The repo does
   seed the demo credential account, but does not currently have a
   production demo-data seed. Use the app/API under the chosen demo
   account, or add a dedicated seed script before relying on automated
   setup.
4. In App Store Connect, enter the reviewer note in this shape:

   ```text
   Sign in with email:
   demo@harpapro.com

   On the next screen, enter this password:
   <demo password>

   This uses the normal app sign-in flow. No email OTP is required for
   the demo account.
   ```

Do not commit the demo password. Rotate it by changing `DEMO_ACCOUNT_PASSWORD`
and updating the App Store Connect review note for the next submission.

### Account deletion review note

Production builds expose account deletion from Profile -> Account
Details -> Delete account. The flow uses an in-app `AppDialogSheet`,
loads `GET /me/deletion-preview`, requires the user to type their
account email, calls `DELETE /me`, clears local caches, and signs out.

Deletion removes the user's auth account, sessions, settings, usage
events, personal file rows, owned R2 objects, safe-prefix R2 orphans,
and solo projects. Shared project records remain available to remaining
members; if the deleted account was the only owner, ownership transfers
to the oldest remaining member. Mention this shared-record retention in
App Review notes or privacy-policy updates if reviewers ask how
collaborative data is handled.

The database transaction creates durable immediate and delayed R2 jobs.
The route attempts immediate cleanup; the storage worker retries failures
and runs the final exact-key pass after every signed PUT has expired.
Inspect `app.storage_delete_jobs` for `attempt_count` / `last_error`;
worker failures also reach structured logs and Sentry. PR preview apps
return `503` for account deletion because they intentionally have no
always-on worker.

### Production release

Production release is manual after production smoke sign-off. Prefer
promoting the same internally tested build in App Store Connect and Play
Console when possible. Use the Fastlane production release lane only when
you intentionally want a fresh production build/submission:

```sh
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane doctor
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane metadata_production
FASTLANE_SKIP_UPDATE_CHECK=1 bundle exec fastlane release
```

Run `screenshots_production` and `app_privacy_production` before this
only when the reviewed local assets/JSON changed. After `release`
finishes, operators complete the final App Store review submission and
Play production rollout in the store consoles. Use a phased rollout for
GA (1% -> 10% -> 50% -> 100%) and watch Sentry crash-free sessions,
API 5xx rate, auth success, and AI provider errors before each step.

For the existing Android closed Alpha test, use the production Android
bundle and the `production-alpha` submit profile. Run from `apps/mobile`.

```sh
APP_VARIANT=production pnpm exec eas submit --platform android \
  --profile production-alpha --id <build-id>
```

With manual submission, select **Closed testing – Alpha** in Play Console.
Confirm which build the track is serving using the test's opt-in link.

## Secrets

Application runtime secrets live in
[Doppler](https://dashboard.doppler.com/workplace/6ef00a4d1fa271746160/projects/harpa-pro)
under project `harpa-pro`. The branch-specific `ADMIN_DATABASE_URL` is the
one runtime exception: deployment workflows resolve it from Neon and stage it
directly on Fly. CI control-plane credentials such as `NEON_API_KEY` and
`FLY_API_TOKEN` remain GitHub Actions secrets. Doppler configs:

| Doppler config | Used for                                | Mirrors local file |
| -------------- | --------------------------------------- | ------------------ |
| `dev`          | dev Fly app + dev CI deploys            | `.env.dev`         |
| `prd`          | prod Fly app + prod CI deploys          | `.env.prod`        |
| `dev_personal` | per-developer overrides on top of `dev` | `.env.local`       |

`.env.example` lists application variables and common deployment variables.
Workspace-specific examples list additional test and tool values. The three
live variants (`.env.local`, `.env.dev`, and `.env.prod`) are gitignored.
Deployment-resolved values, such as `ADMIN_DATABASE_URL`, do not mirror
Doppler.

### Provider observer transport boundary

Neon inventory and usage, Cloudflare R2, Sentry, and Fly share one internal
`packages/api/src/lib/provider-observer-http.ts` helper for their observation-wide
10-second deadline and low-level JSON HTTP mechanics. The helper rejects
redirects, makes one attempt, normalizes transport and parse failures, and
supports the bounded byte reader used only by Sentry. Each observer still owns
its fixed URLs and request plan, provider-specific status and priority mapping,
schema validation, pagination decisions, and redacted response contract.

### Neon inventory observer

`ADMIN_NEON_VIEWER_API_KEY` and `ADMIN_NEON_ORG_ID` are an optional paired
runtime configuration. The normal Doppler-to-Fly import supplies them to the
intended environment. They are not browser or Cloudflare Pages variables. The
API accepts both variables or neither and rejects a partial pair at boot.

The key belongs to one fixed, dedicated Neon observer. Give that user
organization role `Viewer`, or role `Collaborator` with explicit project-level
`Viewer` grants. The API requires every visible project to belong to the
configured organization and report effective permission `VIEWER`. It fails
closed before branch calls if Neon omits this proof or shows a higher role.
Never use the GitHub Actions `NEON_API_KEY`, which can manage preview branches
and connection URIs.

Provision and prove the observer in this order:

1. Create the dedicated Neon user and apply only the required Viewer grants.
2. Verify the organization and effective project permissions in Neon.
3. Create a personal key for that user and record only non-secret creation
   metadata.
4. Add both observer variables to the intended Doppler config.
5. Dispatch the protected API deployment for that environment.
6. Verify that Fly lists both secret names and that `/healthz.gitCommit` equals
   the expected full Git SHA.
7. Verify the admin Pages `/_cf-pages-deployment.json` marker at that SHA. Then
   call `GET /admin/operations/neon` with a dedicated admin session and confirm
   the `private, no-store` response reports `VIEWER` for every returned
   project.

A merge, a Pages marker, or `/readyz` alone does not prove live inventory. If
the pair is absent, the UI shows `Unknown` and the API makes no Neon request.
The route lists at most 20 projects and at most 100 active branch details per
project, with no retries. The count endpoint has no deleted-branch selector,
while the active-detail request explicitly excludes deleted branches. Neon has
no documented remaining-credit API, so the console remains the billing source.

### Neon Free usage observer

`GET /admin/operations/neon-usage` reuses the existing optional
`ADMIN_NEON_VIEWER_API_KEY` and `ADMIN_NEON_ORG_ID` pair. It adds no Neon
credential and does not reuse the CI `NEON_API_KEY`. The route uses the shared
trusted-Fly-IP gate, dedicated admin session, and a separate
12-request-per-minute identity and session budget. Every response sets
`Cache-Control: private, no-store`.

One observation makes at most 22 fixed Neon `GET` requests under one shared
10-second deadline. It reads the configured organization, at most 20 projects,
and one detail response per verified project. It does not retry, follow a
project cursor, or use a provider write method. The organization must report
the exact `free` plan. Every discovered project must report effective
permission `VIEWER` before any project-detail request.

The UI derives one-decimal used and remaining percentages from provider values
and fixed published references. Per-project compute uses 360,000 CU-seconds.
Per-project storage uses 500,000,000 bytes. Organization public transfer uses
5,000,000,000 bytes only when project coverage is complete and all periods
match. Otherwise, organization transfer is `Unknown`. Percentage text can
exceed 100.0%, while the painted meter stops at 100%.

The existing R2 card shows estimated Class A and Class B percentages against
the published 1,000,000-operation and 10,000,000-operation references. It does
not derive a storage percentage from a point-in-time snapshot. The public
GitHub card shows the primary REST request-budget percentage for the current
browser and IP from existing response headers. It makes no extra request.
Unsupported money, token, invoice, and provider credit balances stay
`Unknown`.

The browser calls each read route once after session confirmation and again
only on manual **Refresh**. A successful full-stack load makes 16 fixed GET
reads. One successful Refresh makes another 16, for 32 total. The page does not
poll. The report generation live canary remains a separate manual POST and does
not run in either read cycle.

Enablement uses the existing Neon inventory provisioning and exact-SHA proof.
After deployment, call both Neon routes with the dedicated admin session.
Confirm `VIEWER` evidence for all returned projects, no more than 22 provider
reads for one usage observation, and no credential or raw provider response in
the API response or logs.

### Storage lifecycle database observer

`GET /admin/operations/storage-lifecycle` uses the shared trusted-Fly-IP gate,
the dedicated admin session, and a separate 12-request-per-minute identity and
session budget. Every response sets `Cache-Control: private, no-store`.

One observation runs exactly one fixed application-database statement under a
five-second deadline. The statement reads the singleton rollout row, calls the
lease-enforcement function, and aggregates `app.storage_delete_jobs`. The route
has no body, query, retry, pagination, mutation, or provider call.

The UI shows the rollout marker, the exact account-deletion gate, and bounded
durable queue counts. It does not return queue payloads, user IDs, object keys,
raw errors, or Fly machine identifiers. The browser calls this route only on
page load and shared **Refresh**.

This card is database evidence. It does not prove current worker liveness or
future queue execution. Continue to use exact Fly worker inventory,
process, release, memory, and rollout-marker checks for executor proof. See
[Admin storage lifecycle observer](design-admin-storage-lifecycle-observer.md).

### Cloudflare R2 capacity observer

`ADMIN_CLOUDFLARE_ACCOUNT_ID` and
`ADMIN_CLOUDFLARE_R2_OBSERVER_API_TOKEN` are an optional paired runtime
configuration. The normal Doppler-to-Fly import supplies them only to the
intended environment. They are not browser or Cloudflare Pages variables. A
partial pair fails API boot. An absent pair returns `Unknown` without a
Cloudflare request.

Create one dedicated, account-scoped token with only these permissions:

- `Workers R2 Storage Read`.
- `Account Analytics: Read`.

The analytics permission has a broader read scope than R2. Give the token a
bounded lifetime and record its rotation date. Use Client IP filtering when
the environment has stable egress. If stable egress is unavailable, record
that exception and the residual risk before enablement.

Do not reuse R2 S3 credentials, a Pages token, the CI
`CLOUDFLARE_API_TOKEN`, or any write token. The observer makes at most three
fixed read requests under one 10-second timeout. It does not retry or follow
bucket pagination. The API never returns the token, account ID, raw provider
errors, object keys, or provider envelopes.

The storage metrics are current snapshots without a provider timestamp. They
are not exact remaining GB-month capacity. The Standard free-tier reference
does not apply to Infrequent Access storage. Month-to-date Class A and Class B
used and remaining percentages are conservative estimates against published
operation references. They are not a provider balance or invoice.

The card shows **Published stored now** as one human-readable IEC value and an
exact byte count. The browser adds published payload and metadata bytes for
Standard and Infrequent Access storage. It excludes pending uploads.

Ingress and egress volume stay `Unknown`. The documented R2 metrics do not
expose transferred bytes. Cloudflare lists direct R2 egress as free, but
the observer cannot measure bytes served. Harpa uploads and downloads use
signed R2 URLs, so the application API does not carry the object bytes.

This presentation adds no API route, response schema field, credential, or
provider request. The three-request R2 ceiling stays unchanged. The browser
reads the R2 route once after session confirmation and again only on manual
**Refresh**. The full page still makes 16 fixed GET reads after session
confirmation. One Refresh adds 16 reads, for 32 total. The page does not poll.

Enable and prove the observer in this order:

1. Merge and deploy the code with both values absent.
2. Confirm that the card shows `Not configured` and makes no provider request.
3. Create the dedicated token for the intended account and environment.
4. Review its two permissions, account scope, lifetime, rotation date, and IP
   filter or recorded exception.
5. Add both values to the intended Doppler config and deploy the API.
6. Verify the Fly release SHA and `/healthz.gitCommit` at the expected full
   Git SHA.
7. Verify the admin Pages deployment marker at the matching source head.
8. Sign in through the dedicated admin site and press **Refresh** once.
9. Confirm three or fewer fixed provider requests, a redacted response, and no
   secret or raw provider content in logs.
10. Compare the displayed snapshot with the Cloudflare R2 dashboard while the
    estimation caveats remain visible.

Development approval does not authorize production enablement. Repeat the
token review and deployment proof before enabling production. See
[Admin R2 capacity](design-admin-r2-capacity.md) for the full contract.

### Sentry aggregate observer

The Sentry stack remains an unmerged draft. It does not provision a live
observer token. The API accepts this optional server-only set:

- `ADMIN_SENTRY_ORG_SLUG`.
- `ADMIN_SENTRY_READ_TOKEN`.
- `ADMIN_SENTRY_PROJECT_SLUGS`.
- `ADMIN_SENTRY_MOBILE_PROJECT_SLUG`.
- `ADMIN_SENTRY_ENVIRONMENT`.
- optional `ADMIN_SENTRY_REGION`.

The first five values must be absent or present together. A partial
configuration fails API boot. `ADMIN_SENTRY_PROJECT_SLUGS` contains one to
three unique reviewed projects, and the mobile project must be one of them.
`ADMIN_SENTRY_ENVIRONMENT` is exactly `production`, `preview`, or
`development`. `ADMIN_SENTRY_REGION` selects only the fixed `global`, `us`, or
`de` Sentry API origin.

Provision one dedicated Sentry organization integration token with only
`event:read` and `org:read`. Do not reuse a DSN, the source-map upload
`SENTRY_AUTH_TOKEN`, a personal token, or a token with write or admin
permission. The token never reaches the browser, logs, response contract, or
fixtures.

One configured observation makes exactly two fixed `GET` requests under one
shared 10-second deadline. The requests run in parallel, use
`redirect: 'error'`, never retry, and never follow pagination. One request
counts unresolved error issue groups for the configured projects and
environment. The other request reads the last 24 hours of mobile-session health
for one configured mobile project.

The response returns only aggregate counts, reviewed caveats, and bounded
unknown reasons. It excludes project names, issue titles, event data, people,
provider diagnostics, and raw pagination data. A zero issue-group count is not
proof that every Harpa path is healthy. Mobile-session health covers only the
configured mobile project and does not cover the API or browser apps. Missing
or zero session data stays `Unknown`.

The browser reads this route once after session confirmation and once on manual
**Refresh**. The full page makes 16 fixed GET reads after session confirmation.
One Refresh makes another 16, for 32 total. The page does not poll or trigger
the report generation live canary. See
[Admin Sentry observer](design-admin-sentry-observer.md) for the full
contract.

### Fly inventory observer

The Fly inventory stack remains an unmerged draft. It does not provision an
observer token or enable live inventory. The API accepts this optional runtime
triplet:

- `ADMIN_FLY_ORG_SLUG`.
- `ADMIN_FLY_READ_ONLY_API_TOKEN`.
- `ADMIN_FLY_APP_NAMES`.

All three values must be absent or present together. Partial, blank, malformed,
duplicate, or over-limit values fail API boot. An absent triplet returns
`Unknown` without contacting Fly.

`ADMIN_FLY_APP_NAMES` contains one to ten unique, exact app names. The
organization slug and each app name use a conservative lowercase DNS-label
shape. The API returns no metadata or counts for an app outside this allowlist.

Create a dedicated organization token with the narrowest documented command:

```sh
fly tokens create readonly --org <org> --name <name> --expiry <duration>
```

Review the token's organization and read-only scope before use. Do not reuse a
deploy token, `fly auth login` token, `FLY_API_TOKEN`, or another write-capable
credential. The API cannot infer token policy from successful `GET` requests.

The observer uses only fixed `GET` requests to
`https://api.machines.dev`. It uses one 10-second deadline,
`redirect: 'error'`, and no retry. It lists the organization once. It then
reads app detail, Machines, and Volumes for each verified app. Apps run
serially, while the three fixed reads for one app may overlap. Ten configured
apps produce at most 31 provider calls. The observer has no write path.

The response returns at most ten apps, 50 Machines per app, and 50 Volumes per
app. It truncates longer provider arrays and marks the observation partial. A
1,000-row input bound protects each provider app, Machine, and Volume array.
Payloads above any input bound fail closed as invalid. The observer does not
follow pagination or use Fly's internal GraphQL API.

The response allowlist excludes private IPs, raw Machine configuration, image
details, services, checks, events, unreviewed metadata, and Volume internals.
It also removes provider headers, error text, and raw payloads. The nullable
process group comes only from the reviewed Machine metadata field.

Machine state and process group do not prove Harpa readiness or worker
liveness. Volume `size_gb` is allocation, not current use, free space, or
remaining plan capacity. Fly does not document a stable remaining-credit REST
field, so the dashboard remains the billing source.

The browser requests the route once after session confirmation and once on
manual **Refresh**. A successful full-stack load makes 16 fixed GET reads. One
successful Refresh makes another 16, for 32 total. The page does not poll or
trigger the report generation live canary.

Do not add the triplet until the operator reviews this draft. After approval,
enable and prove the observer in this order:

1. Merge and deploy the code with all three values absent.
2. Confirm that the card shows `Not configured` without a provider request.
3. Create the dedicated read-only token for the intended organization.
4. Review its organization, scope, expiry, and rotation record.
5. Add the exact app allowlist and all three values to the intended Doppler
   config.
6. Deploy the API and verify `/healthz.gitCommit` at the expected full SHA.
7. Verify the admin Pages marker at the matching source head.
8. Sign in through the dedicated admin site and press **Refresh** once.
9. Confirm the fixed call plan, bounds, redaction, and absence of secret logs.
10. Compare the inventory with the Fly dashboard while Fly credit stays
    `Unknown`.

Development approval does not authorize production enablement. Review and
approve the production triplet separately. See
[Admin Fly inventory](design-admin-fly-inventory.md) for the full contract.

### Harpa-recorded AI usage observer

The AI usage stack remains an unmerged draft. It uses no provider observer or
administrator credential. `GET /admin/operations/ai-usage` authenticates with
the dedicated admin session, passes the shared trusted-Fly-IP budget and its
own 12-request-per-minute identity/session budget, and then runs one bounded
aggregate against `app.llm_usage_events`.

One captured `observedAt` defines the current UTC month-to-date and previous
24-hour windows. The query groups only normalized provider category,
operation, fixture mode, and status. It returns at most 72 aggregate rows.
The response then exposes at most four provider categories per window:
`openai`, `groq`, `kimi`, and `other`.

`live` and `record` rows represent provider-attributable calls. Replay stays
separate. Tokens and transcription seconds include only successful
provider-attributable events. Unknown vendor labels and historical
transcription rows without duration remain aggregate warnings. The response
never contains user, project, report, model, prompt, transcript, raw vendor,
provider response, or database error details.

Migration `0029_llm_usage_events_created_at.notx.sql` adds
`llm_usage_events_created_at_idx` with `CREATE INDEX CONCURRENTLY` and no
`IF NOT EXISTS`. This gives the global time-window aggregate a leading
`created_at DESC` index without a table rewrite. The non-transactional runner
records the filename only after the index build succeeds. The required-head
parser accepts the exact optional `.notx.sql` suffix. Migrations 0030 and 0031
later reconcile one development-only legacy table/ledger shape. Migration
0032 expanded Better Auth account identity for the 1.7.2 rollout. Migration
0033 relaxes that issuer contract for Better Auth 1.7.5, so the current
application head is `0033_relax_better_auth_account_issuer.sql`.

An interrupted build can leave a same-name invalid index. A rerun fails closed
instead of recording the migration. Verify `pg_index.indisvalid = false`, drop
that exact index concurrently, and rerun the migration. Verify
`pg_index.indisvalid = true` after the rerun.

Harpa records usage on a best-effort basis, and account deletion removes the
associated rows. The summary is therefore neither provider billing nor an
immutable audit record. It makes no OpenAI, Groq, or Kimi request. Provider
balance, rate-limit headroom, free-tier capacity, and remaining credit all
stay `Unknown`; use the linked provider dashboards for those facts.

The browser reads this route once after session confirmation and once per
manual **Refresh**. It does not poll. A successful full-stack load makes 16
fixed GET reads. One successful Refresh makes another 16, for 32 total. The
manual report generation live canary remains a separate POST and never runs in
those cycles.

If this draft is approved, prove it in this order:

1. Deploy the stack without adding a provider administrator credential.
2. Verify that `/readyz.head` is exactly
   `0033_relax_better_auth_account_issuer.sql` and that
   `/healthz.gitCommit` is the expected full SHA.
3. Verify the administrator Pages marker at the matching source head.
4. Sign in through the dedicated admin site, record the load observation, and
   press **Refresh** once.
5. Confirm one aggregate query per read, the strict redacted response, the
   stated ledger caveats, and the absence of provider requests or content in
   logs.

See [Admin AI usage ledger](design-admin-ai-usage.md) for the full accounting,
privacy, migration, and rollout contract.

### Report generation live canary

The live canary uses these runtime values:

- `ADMIN_REPORT_LIVE_CANARY_ENABLED`.
- `ADMIN_REPORT_DIAGNOSTIC_EMAIL`.
- `ADMIN_REPORT_DIAGNOSTIC_PROJECT_ID`.
- `ADMIN_REPORT_DIAGNOSTIC_REPORT_NUMBER`.

The enablement flag defaults to `0`. The three target values must be absent or
present together. The email must be an exact member of `TEST_ACCOUNT_EMAILS`.
The runner uses the existing server-only `TEST_ACCOUNT_PASSWORD`. Do not add a
browser password, a second canary password, or a customer-selected target.

The API accepts `ADMIN_REPORT_LIVE_CANARY_ENABLED=1` only when all of these
conditions are true:

- `NODE_ENV=production`.
- `BETTER_AUTH_URL=https://harpa-pro-api-dev.fly.dev`.
- `ADMIN_CORS_ORIGINS=https://dev.harpa-pro-admin.pages.dev`.
- `HARPAPRO_PR_BUILD=0`.
- `AI_LIVE=1`.
- `AI_FIXTURE_MODE=live`.
- all three target values are valid.

The parser fails API boot when an enabled configuration does not match this
exact development deployment. Pull-request previews and production cannot
enable the canary. A disabled configured route returns `unknown/not_enabled`
without an application request or application-database query. An absent target
returns `unknown/not_configured`.

Provision one dedicated test identity, one synthetic project, one fixed draft
report, and short synthetic notes. Credential seeding does not create the
application rows. Deploy and prove the disabled path before any enablement.

A separate authorized development rollout uses this sequence:

1. Add the canary email to `TEST_ACCOUNT_EMAILS` and deploy its credential.
2. Add the three target values to the development Doppler config.
3. Keep `ADMIN_REPORT_LIVE_CANARY_ENABLED=0` and deploy the API.
4. Confirm `unknown/not_enabled` and zero application calls or queries.
5. Set the flag to `1` in development and deploy the API.
6. Verify `/healthz.gitCommit` at the expected full SHA.
7. Verify the admin Pages marker at the expected source head.
8. Sign in to the development admin site and click **Run live canary** once.
9. Confirm live mode, one fresh usage row, and the bounded synthetic preview.
10. Confirm the exact temporary Bearer session now returns a null session.
11. Confirm that logs contain no secret, prompt, report sample, or raw error.

Each click replaces the fixed synthetic report body and spends real AI tokens.
The fixed account keeps the normal report and AI usage limits. The admin route
also permits only three runs per identity and session in 15 minutes.

Page load, shared **Refresh**, timers, and background work never run or clear
the canary. The browser keeps the result only in component memory. To stop new
runs, set the flag to `0` and redeploy development. Production enablement needs
a separate design and explicit approval. See
[Admin live report-generation canary](design-admin-report-live-canary.md).

An administrator's login password is not a deployment secret. The
`admin:set-password --password-stdin` command hashes it into the independent
admin database, and the operator stores the original in a password manager.
Before hashing or writing, the command rejects a matching application
endpoint and a connected target containing `app._migrations`.
The one-off command also selects IPv4 first and disables Node's network-family
autoselection before importing the pool. On dual-stack DNS networks without a
working IPv6 route, Node 22 and 24 can otherwise spend the entire five-second
pool timeout racing an unreachable address. These settings are scoped to the
provisioning process and do not change the deployed API pool.

### API production boot contract

The Fly prod and dev apps both run with `NODE_ENV=production` and
`HARPAPRO_PR_BUILD=0`. The API fails at boot unless all of the following
are true:

- `DATABASE_URL` and `ADMIN_DATABASE_URL` are both present and do not resolve
  to the same host and port. Neon's direct and `-pooler` forms count as one
  endpoint. `ADMIN_DATABASE_URL` is a direct connection to the environment's
  branch in `harpa-pro-admin`.
- `MIGRATIONS_REQUIRED_HEAD` and `ADMIN_MIGRATIONS_REQUIRED_HEAD` are baked
  into the image.
- `BETTER_AUTH_SECRET` is explicitly set to at least 32 characters and
  is not the checked-in development fallback.
- `ADMIN_NEON_VIEWER_API_KEY` and `ADMIN_NEON_ORG_ID` are both absent or both
  present. They remain optional because unconfigured inventory and Free usage
  are typed `Unknown` states.
- `ADMIN_CLOUDFLARE_ACCOUNT_ID` and
  `ADMIN_CLOUDFLARE_R2_OBSERVER_API_TOKEN` are both absent or both present.
  They remain optional because an unconfigured R2 observation is a typed
  `Unknown` state.
- `ADMIN_FLY_ORG_SLUG`, `ADMIN_FLY_READ_ONLY_API_TOKEN`, and
  `ADMIN_FLY_APP_NAMES` are all absent or form one valid triplet. They remain
  optional because an unconfigured Fly inventory is a typed `Unknown` state.
- The three `ADMIN_REPORT_DIAGNOSTIC_*` target values are all absent or form a
  complete target whose email belongs to `TEST_ACCOUNT_EMAILS`. They remain
  optional because an unconfigured canary is a typed `Unknown` state.
- `ADMIN_REPORT_LIVE_CANARY_ENABLED` is `0` or `1` and defaults to `0`. A value
  of `1` is valid only for the exact non-preview development deployment with
  live AI mode and a complete target. Production and pull-request previews
  fail boot when the value is `1`.
- AI is live (`AI_LIVE=1`, `AI_FIXTURE_MODE=live`) with OpenAI and Groq
  keys.
- R2 is live with an account ID or explicit endpoint plus both access
  credentials.
- Turnstile and Resend are live with their respective secret/API key.
- `EMAIL_OTP_LIVE=1` and `RATE_LIMIT_BACKEND=postgres`.

Per-PR Fly previews set `HARPAPRO_PR_BUILD=1`, so they may use fixture
services and the memory rate limiter. They still require separate application
and admin database URLs and an explicit production-grade Better Auth secret
because preview sessions are signed the same way as other production-mode
sessions.

### Day-to-day

```sh
# Run a command with Doppler-injected env (no .env file needed):
doppler run -- pnpm --filter @harpa/api dev

# Sync local files ⇄ Doppler:
pnpm secrets:pull:dev    # Doppler dev   → .env.dev
pnpm secrets:pull:prod   # Doppler prd   → .env.prod
pnpm secrets:push:dev    # .env.dev      → Doppler dev   (after editing)
pnpm secrets:push:prod   # .env.prod     → Doppler prd

# Fly secret sync is deployment-workflow-owned; see below.
```

The repo is linked with `doppler setup --project harpa-pro --config dev`
(stored in `~/.doppler/.doppler.yaml`). New developers run this once
after cloning + `doppler login`.

Do not use the legacy `pnpm secrets:fly:dev` or
`pnpm secrets:fly:prod` shortcuts after the admin database split. They import
the raw Doppler stream and cannot resolve the correct admin Neon branch or
preserve Fly-TOML-owned CORS configuration. The environment deployment
workflow is authoritative.

### CI

The `api-dev` and `api-prod` workflows sync Doppler → Fly secrets
**inside the deploy job** before `flyctl deploy`. Pattern:

```yaml
- uses: dopplerhq/cli-action@v4
- name: Sync Fly secrets from Doppler
  env:
    DOPPLER_TOKEN: ${{ secrets.DOPPLER_TOKEN_DEV }} # or _PRD
    FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
  run: |
    {
      doppler secrets download --no-file --format env \
        | grep -vE '^(DOPPLER_|NEON_|FLY_|CLOUDFLARE_|PUBLIC_|EXPO_PUBLIC_|PAGES_PROJECT|PORT|NODE_ENV|ADMIN_EMAIL|ADMIN_DATABASE_URL=|ADMIN_CORS_ORIGINS=|BETTER_AUTH_URL=)'
      echo "ADMIN_DATABASE_URL=$ADMIN_DATABASE_URL"
      echo "BETTER_AUTH_URL=<canonical-environment-api-url>"
    } | flyctl secrets import --stage --app <app>
- name: Deploy
  run: flyctl deploy ...
```

Deployment workflows use action releases that run on Node 24. Cloudflare Pages
publishes Git-connected browser applications through its GitHub App. GitHub
Actions retains tests and exact-SHA HTTP verification but holds no Cloudflare
credential.

The shared Pages marker verifier allows 7,200 seconds for Cloudflare's native
build queue. The public site, admin site, and dashboard `dev` verification and
pull-request deployment jobs each have a 150-minute outer limit. They still
require the exact expected commit and branch before any route or browser check
can pass. The budget covers an observed account-wide stack in which four
earlier site/admin/dashboard waves kept the next exact site deployment
incomplete after 75 minutes. All three exact aliases settled after about
93 minutes, leaving about 27 minutes of measured margin inside the two-hour
wait and another 30 minutes before the affected job limit. Production callers
inherit the shared inner default, but their unchanged 20-minute job limits
remain the effective maximum. This waiting budget does not change production
deployment settings or activate a build.

`--stage` defers activation. The subsequent `flyctl deploy` activates the
secrets. To rotate a secret, edit Doppler and dispatch the matching API
workflow. A normal code change follows the protected `dev` and `main` flow.

The `DOPPLER_TOKEN_{DEV,PRD}` service tokens are created with
`doppler configs tokens create ci-github --project harpa-pro --config <env>`
and stored as GitHub Actions repo secrets.

Before that import, the workflow resolves the environment's direct
`harpa_admin` URI from Neon's API:

- GitHub repository variable `NEON_ADMIN_PROJECT_ID` identifies
  `harpa-pro-admin`;
- GitHub secret `NEON_API_KEY` authorizes branch and URI operations;
- database and owner names are the non-secret constants `harpa_admin` and
  `harpa_admin_owner`; and
- the resolved URI is masked and staged as `ADMIN_DATABASE_URL`.

The Doppler filter deliberately excludes `ADMIN_DATABASE_URL`,
`ADMIN_CORS_ORIGINS`, and `BETTER_AUTH_URL`. This prevents stale Doppler
values from overriding the exact Neon branch URI, the non-secret exact-origin
setting in Fly TOML, or the API's public auth base URL. The workflows append
the canonical `BETTER_AUTH_URL` themselves:

- dev: `https://harpa-pro-api-dev.fly.dev`;
- production: `https://api.harpapro.com`.

The API fails boot when a non-preview deployment uses any other auth base URL.
The optional `ADMIN_NEON_VIEWER_API_KEY` and `ADMIN_NEON_ORG_ID` pair survives
the normal Doppler import because it is API runtime configuration for both
observer routes. The three optional `ADMIN_REPORT_DIAGNOSTIC_*` values also
survive that import. `ADMIN_REPORT_LIVE_CANARY_ENABLED` also survives as API
runtime configuration and defaults to `0`. These values are not browser build
variables. The CI `NEON_API_KEY` stays excluded and never reaches Fly.
The optional Cloudflare observer pair also survives the normal import. The
filter excludes Doppler metadata, Neon control-plane values, CI Cloudflare
tokens, build-time `PUBLIC_*` / `EXPO_PUBLIC_*`, and other CI-only flags.
The optional Fly observer triplet also survives the normal import because each
name starts with `ADMIN_FLY_`, not the excluded CI-only `FLY_` prefix.
Before importing, the workflow removes any legacy
`ADMIN_CORS_ORIGINS` Fly secret so the checked-in Fly TOML value cannot remain
shadowed.

- `.env.example` lists every mobile `EXPO_PUBLIC_*` variable parsed by
  `apps/mobile/lib/config/env.ts`.

## Observability

- **Sentry** for crashes in mobile, dashboard, and API. Runtime/build vars:
  - API: `SENTRY_DSN`, optional `SENTRY_ENVIRONMENT`, and
    `SENTRY_TRACES_SAMPLE_RATE`.
  - Mobile: `EXPO_PUBLIC_SENTRY_DSN` at Metro/EAS build or OTA-update
    time.
  - Dashboard: optional public `VITE_SENTRY_DSN` Cloudflare build variable.
    The Pages build wrapper derives `VITE_SENTRY_ENVIRONMENT` from the branch
    and `VITE_SENTRY_RELEASE` from `CF_PAGES_COMMIT_SHA`. When the DSN is
    absent, the dashboard does not initialize telemetry.
  - Source maps/native build integration: `SENTRY_ORG`,
    `SENTRY_PROJECT`, optional `SENTRY_URL`, and `SENTRY_AUTH_TOKEN`
    with `project:write`.
    Mobile Sentry values live in EAS project environment variables:
    `development`, `preview`, and `production`. `apps/mobile/eas.json`
    pins each build profile to its matching EAS environment, and the
    OTA workflows pass `eas update --environment <env>` so update
    bundles receive the same values.
    The Expo plugin disables auto-upload when `SENTRY_AUTH_TOKEN` is not
    present so local prebuilds do not fail.
- **Fly metrics** provide provider-side Machine and HTTP telemetry.
- **Fly logs** capture application stdout and stderr. The repository has no
  Better Stack drain or shipping configuration. Verify any external drain in
  Fly before relying on it.
- **Request ID** middleware returns `X-Request-Id` on every API response.
  Error paths add it to console output and Sentry context. The API has no
  global structured request-log middleware. `REQUEST_LOG` is parsed but has no
  runtime consumer.

## Deploy flow

> Detailed pipeline, migration apply, and rollback playbook in
> [arch-cicd-and-migrations.md](arch-cicd-and-migrations.md). The flow
> below is the high-level summary.

Feature pull requests target `dev`. Production promotions use a `dev` to
`main` pull request. Do not merge a feature branch directly to `main`.

The Fly release command applies migrations in this fixed order:

1. `db:migrate` against `DATABASE_URL`;
2. `db:migrate:admin` against `ADMIN_DATABASE_URL`; and
3. the existing Better Auth test/demo account seed, where applicable.

The image carries both `MIGRATIONS_REQUIRED_HEAD` and
`ADMIN_MIGRATIONS_REQUIRED_HEAD`. Fly's machine health check remains the
application-only `/readyz`, so an admin database incident does not remove the
otherwise healthy mobile/product API from service. Deployment workflows
verify `/admin/readyz` separately after deploy; it checks the admin
connection and `admin._migrations` head and fails the deployment workflow
without coupling Fly routing to admin availability.

The administrator operations page displays `/healthz` build identity, both
readiness heads, and three independent Pages markers as read-only evidence.
The marker cards identify the public site, administrator site, and office
dashboard. A separate Sentry card displays only aggregate unresolved issue
groups and mobile-session health. The page does not infer one Pages identity
from another.

The admin build sets `PUBLIC_SITE_BASE_URL` and `PUBLIC_DASHBOARD_URL` to fixed
public origins for the current `main`, `dev`, or `pr-<n>` branch. The browser
accepts no marker origin from input or a response. The two cross-origin marker
GETs omit credentials. The administrator marker GET uses same-origin
credentials. All requests disable caching, and the page does not poll.

The UI does not compare API and Pages SHAs or label a difference as drift. Fly
and Pages pull-request previews both report the immutable pull-request head,
but workflow verification remains the authority for that identity. A
successful full-stack load makes 16 fixed GET reads. One successful manual
**Refresh** makes another 16, for 32 total.

The `/healthz` browser CORS policy accepts only the exact configured
administrator origins and does not allow credentials. `/readyz` and
`/admin/readyz` retain their credentialed administrator-origin policy. Public
marker files allow public cross-origin reads and contain only the reviewed
commit and branch fields.

These observations do not replace the workflow checks below. Protected CI and
release workflows remain responsible for exact deployment proof. See
[Admin deployment identity](design-admin-deployment-identity.md).

```
PR open / push
  ↳ Credential-free tests, builds, path checks, and migration guards
  ↳ Human-owned same-repository PRs only:
    ↳ exact Git ref pr-<n> mirrors the immutable PR head
    ↳ Backend preview (API, admin-site, or dashboard changes):
      ↳ Application Neon branch pr-<n> (pr-preview.yml: neon-create)
      ↳ Admin Neon branch pr-<n> from admin dev
      ↳ Fly app harpa-pro-api-pr-<n> created/deployed (pr-preview.yml: fly-preview)
        ↳ release_command applies app migrations, admin migrations, then
          seeds configured test/demo password accounts
        ↳ /readyz verified
        ↳ /admin/readyz verified separately
        ↳ sticky PR comment with preview URL
    ↳ Cloudflare Git builds public/admin/dashboard previews from pr-<n>
      ↳ GitHub verifies the stable aliases serve the exact PR head SHA
      ↳ dashboard-preview.yml verifies SPA routing and runs its deployed live
         browser journey against the matching isolated API
    ↳ EAS Update → `development` channel (mobile-ota-pr.yml)
      ↳ bundle's API override is `harpa-pro-api-pr-<n>.fly.dev`
        when the PR changes API inputs
      ↳ otherwise bundle's API override is `harpa-pro-api-dev.fly.dev`
      ↳ branch is last-write-wins; engineers select older PR bundles
        via the dev-client launcher (Updates → development → pick)
  ↳ EAS preview build (manual trigger — planned)

Human-owned same-repository PR close
  ↳ generated Git ref pr-<n> deleted
  ↳ Fly app harpa-pro-api-pr-<n> destroyed (pr-preview.yml: fly-destroy)
  ↳ Application and admin Neon branches pr-<n> deleted

Push to dev
  ↳ Application and admin Neon `dev` branches ensured
  ↳ app migrations applied to application `dev`
  ↳ admin migrations applied to admin `dev`
  ↳ Fly deploy → harpa-pro-api-dev (api-dev.yml)
    ↳ /readyz and /admin/readyz verified independently
  ↳ Cloudflare Git deploys public/admin/dashboard `dev` branches
    ↳ site-dev.yml, admin-dev.yml, and dashboard-dev.yml verify exact SHA
    ↳ dashboard-dev.yml also verifies SPA routing
  ↳ EAS Update → `preview` channel (mobile-ota-dev.yml)
    ↳ mobile-only change: publish directly
    ↳ API-dependent change: api-dev calls OTA after deploy + journeys pass
    ↳ appVersion change: skip until the matching native build exists
  ↳ Fastlane `beta` (manual): metadata -> EAS preview build --auto-submit

PR to main (production gate)
  ↳ checkout the PR head SHA, not GitHub's synthetic merge ref
  ↳ require harpa-pro-api-dev /healthz.gitCommit to equal that full 40-character SHA
  ↳ run stress/core/extended journeys against that exact dev deploy

Push to main (production)
  ↳ blocking recovery branches of application and admin Neon `main` branches
  ↳ Fly deploy → harpa-pro-api
    ↳ release_command applies app migrations, then admin migrations
    ↳ /readyz and /admin/readyz verified independently
  ↳ Cloudflare Git deploys approved production branches
    ↳ site-prod.yml and admin-prod.yml verify exact SHA + custom domains
    ↳ dashboard-prod.yml stays dormant until the repository variable
       DASHBOARD_PRODUCTION_ENABLED is true, then verifies the Pages hostname
       and any approved custom domain after dashboard production activation
  ↳ EAS Update → `production` channel (mobile-ota-prod.yml)
    ↳ mobile-only change: publish directly
    ↳ API-dependent change: api-prod calls OTA after deploy + journeys pass
    ↳ appVersion change: skip until the matching native build exists
  ↳ Fastlane `release` (manual approve): metadata -> EAS production build --auto-submit
```

Use the protected GitHub workflows for normal deployment. The local
`infra/fly/deploy.sh` helper always targets production through
`infra/fly/fly.toml`; it does not read `FLY_APP`. It labels the image from
local `HEAD` but does not prove that the checkout is clean or pushed. Before
an approved emergency use, compare `git status --short`, the local SHA, and
the remote branch SHA, then record the deployed image digest.

### Mobile OTA and native runtime ordering

`apps/mobile/app.config.ts` uses Expo's `appVersion` runtime policy, so the
root `package.json` version is also the native runtime identifier. Keep that
version stable for ordinary JS, API, and documentation merges. This lets an
OTA update target the preview or production binary that is already installed.
There is no automatic per-merge version bump.

Every OTA also requires an annotated readiness tag for its environment and
version:

- Preview: `mobile-preview-runtime-v<appVersion>`
- Production: `mobile-production-runtime-v<appVersion>`

The tag points at the commit used for the native build, and its annotation
records the EAS build ID or store build reference. It is created only by the
manual post-build registration job. A version bump alone is not readiness.
The policy also refuses an existing tag when native-sensitive files changed
after its tagged commit without another version bump. Conservatively, this
includes changes to the repository lockfile (`pnpm-lock.yaml`) and native
package patches (`patches/**`), because either can alter the installed binary.

After that native gate, the OTA workflows have two automatic paths:

1. A mobile-only push publishes its exact push SHA directly.
2. A push that also changes API inputs does not publish from the push
   workflow. The matching API workflow calls the reusable OTA workflow only
   after its deploy, `/readyz` check, and journey tests succeed.

Before either path reaches EAS, `scripts/ci/verify-api-release.sh` checks the
deployed API SHA from `/healthz` and re-checks `/readyz`. An older deployed SHA
is accepted only when it is an ancestor of the OTA commit and every commit
after it is free of API, contract, deployment, and lockfile changes. Otherwise
the API must report the exact OTA SHA. This full-history check prevents a later
mobile-only push from publishing after an earlier API-and-mobile deploy failed.

Native changes must include an intentional root `package.json` version bump.
This includes Expo config/plugin changes and native dependency changes. That
version change makes automatic OTA publication stop; do not work around the
gate by reverting the bump. Release in this order:

1. Merge the native change and version bump.
2. Build, install, and smoke-test the matching binary with Fastlane `beta`
   (preview) or `beta_production` / `release` (production).
3. Manually dispatch `mobile-ota-dev` or `mobile-ota-prod` on the same ref,
   supplying the commit when necessary, confirming `native_runtime_ready`,
   and recording the EAS/store reference in `native_artifact`.

That dispatch creates the environment/version readiness tag before the OTA
job evaluates its policy. If publication fails afterward, leave the tag in
place—it still correctly attests the native artifact—and retry the dispatch.
Only a direct dispatch of the mobile OTA workflow performs this registration.
A manually dispatched API deployment may call the reusable OTA workflow after
its gates pass, but it remains an automatic policy evaluation and does not
consume the native registration inputs.
Normal rotation is a new app version, native artifact, and new tag. Never
force-move a readiness tag to a different native commit. If a tag was created
for the wrong artifact or commit, stop releases and bump the app version to
produce a corrected artifact/tag; treat deleting the exact bad remote tag as
an exceptional recovery action requiring owner approval.

Use the same checked-in app version when promoting an already-tested native
release from `dev` to `main`; do not create a second production-only bump.
The production artifact gets its own production readiness tag before the
manual OTA publication. On first adoption, register the already-distributed
binary for the current version in each environment before expecting automatic
OTA publication.

## Dev environment bootstrap (one-time)

```bash
# 1. Create the Fly app
flyctl apps create harpa-pro-api-dev

# 2. Create the application Neon `dev` branch
APP_URI=$(pnpm db:branch:ensure dev)

# 3. Create admin Neon `dev` from `main` and capture its direct URI
ADMIN_URI=$(
  NEON_PROJECT_ID="$NEON_ADMIN_PROJECT_ID" \
  NEON_DATABASE_NAME=harpa_admin \
  NEON_ROLE_NAME=harpa_admin_owner \
  pnpm --silent db:branch:ensure dev main
)

# 4. Set Fly secrets (mirror prod, with dev-specific values)
flyctl secrets set --app harpa-pro-api-dev \
  DATABASE_URL="$APP_URI" \
  ADMIN_DATABASE_URL="$ADMIN_URI" \
  BETTER_AUTH_SECRET=... \
  EMAIL_OTP_LIVE=1 \
  RESEND_LIVE=1 RESEND_API_KEY=... \
  TURNSTILE_LIVE=1 TURNSTILE_SECRET_KEY=... \
  RATE_LIMIT_BACKEND=postgres \
  WAITLIST_CORS_ORIGINS="https://dev.harpa-pro.pages.dev" \
  R2_FIXTURE_MODE=live \
  R2_ACCOUNT_ID=... R2_ACCESS_KEY_ID=... R2_SECRET_ACCESS_KEY=... \
  R2_BUCKET=harpa-pro-dev \
  AI_FIXTURE_MODE=live AI_LIVE=1 \
  OPENAI_API_KEY=sk-... GROQ_API_KEY=gsk-... # AI providers
```

`ADMIN_CORS_ORIGINS=https://dev.harpa-pro-admin.pages.dev` is non-secret Fly
configuration in `infra/fly/fly.dev.toml`, not a Doppler value.

After bootstrap, every push to `dev` reuses both Neon `dev` branches and the
same Fly app. The workflow resolves and stages the current admin URI, applies
both migration streams, and ships new code.

No real administrator is auto-seeded. After the admin migration succeeds,
an operator sets `ADMIN_DATABASE_URL` to the intended branch and runs the
stdin-only `admin:set-password` procedure in
[arch-auth-and-rls.md](arch-auth-and-rls.md#identity-and-password-boundary).

App versions change only in intentional native-release commits, as described
above. Normal merges to `dev` retain the current version and runtime so the
installed preview binary remains eligible for OTA updates.

## Scaling

The API is currently tuned to **sleep when idle** and **absorb spikes**
without operator intervention. Tuning lives in
[`infra/fly/fly.toml`](../../infra/fly/fly.toml). Restore the prod warm
floor described below when main should stay hot again.

### Cold starts

| Lever                              | Prod                     | Dev                      |
| ---------------------------------- | ------------------------ | ------------------------ |
| `auto_stop_machines`               | `"suspend"`              | `"suspend"`              |
| `min_machines_running`             | `0`                      | `0`                      |
| Effect on first request after idle | cold-resume (~300-500ms) | cold-resume (~300-500ms) |

`"suspend"` keeps the machine's memory snapshot on disk so resume is
sub-second; `"stop"` would re-boot the container (~3-5s) and re-run
the readiness probe (+1-2s extra latency until first request).

Prod currently allows full idle sleep while main does not need warm HA.
The trade-off is that the first request after idle pays resume latency,
and there is no always-warm standby during deploys or restarts. When
prod should stay hot again, restore `min_machines_running = 2`: one
machine absorbs traffic if the other is restarting or being replaced by
a deploy, avoiding the v3 single-machine restart failure mode. Cost
delta: ~$3.80/mo for the extra `shared-cpu-1x` machine.

### Storage lifecycle worker

Production and dev each run one `storage-worker` process group in
addition to the HTTP `app` group:

- `app`: `shared-cpu-1x`, 512 MB, attached to `http_service`, allowed
  to suspend at zero;
- `storage-worker`: `shared-cpu-1x`, 512 MB, no service attachment,
  with its active Machine and stopped standby owned by Fly deploys.

The active worker is not eligible for HTTP auto-stop, so both dev and
production carry one continuously billed worker Machine. Fly also preserves a
stopped standby for deploys and restarts. This cost is required for delayed
cleanup to run while the API is idle. PR previews do not provision workers;
their account-deletion gate stays closed.

The worker process launches Node with the `tsx` loader directly instead of
keeping `pnpm` and the `tsx` CLI supervisor resident. The 512 MB allocation is
intentional headroom: the former 256 MB Machine exposed only about 207 MiB to
the guest and reached roughly 9 MiB available while its durable queue was
empty, followed by four daily OOM/exit-137 restarts. A structured
`storage_delete_worker_memory` log records process uptime, Node RSS/heap, and
guest total/free memory at startup and hourly. Fly's built-in Machine memory
metric remains the source for whole-VM saturation and should be checked after
each rollout. Memory sampling has its own local timer and does not query Neon
or shorten the worker's database sleep.

The worker does not continuously pin Neon with frequent polling. In the
current low-traffic mode, it sleeps until the next known job is due, capped at
24 hours to discover jobs inserted after the sleep was calculated, and prunes
expired upload leases on startup and once per 24 hours while running. A restart
reconciles sooner because it has already woken the database. The route remains
the immediate-delete fast path. If that fast path fails just after a sleep
starts, delayed cleanup and lease/orphan cleanup may lag by up to one day. This
trade-off is intentional while Harpa has no external users: it allows an idle
Neon compute to remain suspended instead of repeatedly paying its idle billing
tail. It does not reduce the continuously billed Fly worker cost.

The application rate-limit, admin rate-limit, and idempotency garbage
collectors also use a 24-hour default in low-traffic mode. They run only while
an HTTP `app` Machine is awake and do not keep its event loop alive by
themselves.

After the exact production release passes the worker proof below, an
authorized operator arms a one-time 330-second compatibility grace. During
the grace, new presigns are leased, lease-less registrations from replaced
machines remain compatible, and account deletion returns `503`. Arming uses
`COALESCE(enforce_after, ...)`, so subsequent deploys cannot reopen the
grace. `R2_PRESIGN_TTL_SEC` is capped at 300 seconds; the remaining 30
seconds is the late-PUT safety window.

`infra/fly/deploy.sh` owns the production order: deploy, narrowly repair the
known exact singleton states, verify at least one Machine has state
`started` and metadata process group `storage-worker`, then stop. Deployment
does not arm storage lifecycle or enable account deletion.

Worker proof is a separate observation gate. Require the exact production API
SHA, the expected active/standby topology, the direct Node worker command, 512
MB on both worker Machines, a startup memory sample and at least one hourly
`storage_delete_worker_memory` sample, and no intervening OOM restart or drain
failure. Re-check the rollout row and durable queue before arming. A short
post-deploy healthy window is not this proof.

After that proof passes, run the monotonic rollout helper explicitly:

```sh
bash scripts/ci/arm-storage-lifecycle-rollout.sh harpa-pro-api
```

The helper uses Fly Machine exec, whose per-attempt timeout is 120 seconds, for
at most three attempts. A failed attempt is retried only after a fresh
inventory proves the same worker id is still the sole started worker. This is
safe when transport fails after the SQL commit because the database update
uses `COALESCE` and boolean `OR`, so later attempts cannot reopen the grace or
disable deletion. Success also requires the arming script's confirmation
marker, not only a zero provider exit code.

The command inherits the app's staged Fly secrets, so neither CI nor manual
callers need the production `DATABASE_URL`. The GitHub deploy step has a
30-minute outer timeout in case another provider operation ignores its own
deadline. The shell policy test stubs external commands, executes this
sequence, verifies the bounded retry budget, and forbids explicit
`storage-worker` scale commands.

The shared repair is a no-op only for an exact healthy pair: one
current-release active worker and one current-release stopped, service-less
standby whose sole `config.standbys` entry is that active Machine's id. A
singleton current-release active worker is freshly re-listed and must remain
the same sole started/no-standby id before it gets exactly one standby clone. A
singleton current-release stopped standby first has its standby configuration
cleared. A fresh inventory must then prove that the same id remains the sole
current-release, service-less worker with no standby configuration. If stopped,
repair runs `flyctl machine start ID --app APP`; if already started, it skips
the redundant start. It polls at most ten fresh inventories three seconds apart,
allowing only that same candidate in `stopped`, `starting`, or `started` state,
and clones only after exact `started` proof. Both mutating paths list Machines
again and succeed only after observing the exact healthy pair.

Every app and worker Machine used by the decision must match one complete,
unambiguous identity: nonempty `fly_release_id`, `fly_release_version`, and a
valid full tagged `config.image`. Fly may return the same tag with an optional
`@sha256:<64 lowercase hex>` suffix, so repair strips only that validated suffix
before comparison; repository, tag, release id, and release version remain
exact. Tag-only Machines may coexist with one observed explicit digest, but more
than one distinct non-null digest across the app and worker Machines fails
closed. Untagged, digest-only, malformed, stale, or mixed identities fail before
mutation. If standby clearing succeeds but later work fails, an exact singleton
stopped/no-standby retry starts then verifies the candidate, while an exact
singleton started/no-standby retry clones it. Id, identity, service, standby, or
topology drift during any pre-clone re-list or polling fails before cloning.

The verifier remains diagnostic-only. Deployment calls it after repair. This
proves that a running executor exists, but it does not satisfy the observation
gate or prove that lifecycle arming finished. After the separate arming action,
rely on the command's confirmation marker and the rollout table below. If the
action stalls before that marker is reported, treat the rollout state as
unknown and inspect it before retrying.

The admin storage lifecycle card reads the rollout row and aggregate queue
state. It does not replace this Fly worker verification. A recorded rollout or
empty queue is not worker-liveness proof.

Inspect the rollout row with this query:

```sql
SELECT armed_at, enforce_after, account_delete_enabled, updated_at
FROM app.storage_lifecycle_rollout
WHERE singleton = TRUE;
```

Fly can create a stopped standby for the service-less process group. An
explicit `storage-worker=1` command therefore collapses the pair without
preferring the active Machine. After #210 added `--yes`, Fly destroyed the
active worker and retained the stopped standby. The earlier confirmation prompt
was a safety signal, not a reason to auto-confirm the scale-down; dev and
production never use broad process-count repair. The narrow recovery above
exists only for singleton current-release active, stopped/no-standby, or
standby states. Fly later confirmed in its deploy log that updating a
previously non-started Machine can leave the new version stopped, which is why
repair uses an explicit start and does not treat update success as running
proof. Fly also rendered a cloned standby's image as the same full deployment
tag with an attached digest, so repair removes only a validated digest suffix
for tag comparison, keeps the repository, tag, release id, and release version
exact, and rejects conflicting explicit digests.

Operational query:

```sql
SELECT user_id, job_kind, run_after, attempt_count, locked_at, last_error
FROM app.storage_delete_jobs
ORDER BY run_after;
```

### Burst scaling

[`[http_service.concurrency]`](../../infra/fly/fly.toml) tells Fly's proxy when
an existing Machine is too busy to receive more work:

- `soft_limit = 25` — once a machine has 25 in-flight requests, Fly routes
  new connections to another available Machine.
- `hard_limit = 50` — Fly stops sending to a machine entirely until
  it drains below the soft limit.

Concurrency settings do not create a maximum Machine count or add Machines.
Capacity changes are explicit operations. Before changing the app process
count, record the current process groups and worker topology:

```bash
flyctl scale show --app harpa-pro-api
flyctl machine list --app harpa-pro-api
```

With owner approval, set only the HTTP process group to an exact count:

```bash
flyctl scale count <count> --process-group app --app harpa-pro-api
```

Do not omit `--process-group`. A broad scale command can also change the
service-less `storage-worker` group. After a count change, rerun the Machine
inventory and confirm the worker pair is unchanged. `--max-per-region` controls
distribution of the requested count; it is not an autoscaling ceiling.

### Multi-region (future)

`primary_region = "fra"` today. Multi-region placement is not configured.
It requires an explicit Machine topology, database-latency design, failure
policy, and verification plan. Do not treat it as a one-command change.

### Neon connection pooling

Spike traffic × active machine count × `pg.Pool.max` can quickly exceed
Neon's per-compute connection limit. Two safety nets:

1. **Application `DATABASE_URL` must point at Neon's pooler endpoint** —
   hostname
   contains `-pooler` (e.g. `ep-foo-bar-pooler.eu-central-1.aws.neon.tech`).
   The pooler multiplexes thousands of client connections onto the
   compute's actual limit. Verify with:
   ```bash
   fly secrets list -a harpa-pro-api | grep DATABASE_URL  # shows digest only
   doppler secrets get DATABASE_URL --plain | grep -o '[^@]*$'  # full host
   ```
2. **`pg.Pool.max = 10`** per application Machine. Total possible client
   connections grow with the active Machine count. Verify the current Neon
   plan and endpoint limits before increasing Fly capacity.

If the pooler hostname is missing, the API still works but Neon's
compute will saturate well before Fly does and you'll see
`too many connections for role` errors under load. The pooled
hostname is a one-time secret swap, not a code change.

`ADMIN_DATABASE_URL` is intentionally different: it is the direct,
unpooled URI for the selected `harpa-pro-admin` branch. The admin migration
loader holds a session advisory lock, which transaction pooling cannot
guarantee. Admin runtime traffic uses that direct URI through a distinct pool
capped at five connections per Fly machine. Connection establishment, queued
checkout, and statements each have a five-second deadline. Do not replace it
with a pooled URI unless migrations receive a separate direct connection
variable.

### Verifying scale in prod

```bash
flyctl status --app harpa-pro-api
flyctl scale show --app harpa-pro-api
flyctl machine list --app harpa-pro-api
flyctl logs --app harpa-pro-api
```

## Alerts

The repository configures Sentry capture, Fly health checks, and deployment
smokes. It does not configure PagerDuty, Slack alert routes, or percentage
thresholds. Treat those integrations as unknown until they are verified in
the provider consoles. Record the destination, threshold, owner, and a test
event when an external alert is enabled.

## Budget guards

- AI: per-user monthly token budget enforced server-side; usage
  visible on the in-app `usage` screen.
- R2: application jobs remove expired uploads and account-owned objects. No
  bucket-native R2 lifecycle policy is configured in this repository; see
  [arch-storage.md](arch-storage.md).
- Neon: application and admin PR branches auto-delete on PR close. CI also
  prunes stale branches and pre-deploy recovery branches in both projects.
