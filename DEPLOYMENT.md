# DEPLOYMENT.md

Production deployment reference for Disable AMP userscript artifacts.

## Table Of Contents

- [Deployment Model](#deployment-model)
- [Release Contents Preview](#release-contents-preview)
- [Release Channels](#release-channels)
- [Deployment Artifacts](#deployment-artifacts)
- [Environment Variables](#environment-variables)
- [Infrastructure Dependencies](#infrastructure-dependencies)
- [External Integrations](#external-integrations)
- [Error Reporting](#error-reporting)
- [Logging](#logging)
- [Health Checks](#health-checks)
- [Security Notes](#security-notes)
- [Related Documentation](#related-documentation)

## Deployment Model

Disable AMP has no long-running production server. Production consists of static
userscript files published to `userscripts.adtidy.org` and executed by userscript
hosts or AdGuard for Android.

Deployment is handled by GitHub Actions (`publish-release.yml`). The tag
name entered in `prepare-release.yml` determines which channels receive the
build:

- **Beta tags** (e.g. `v1.0.75-beta.1`) — deploy only to the beta channel
  and create private and public GitHub Releases marked as **prereleases**.
- **Stable tags** (e.g. `v1.0.75`) — deploy only to the release channel
  and create full private and public GitHub Releases.

A manual run of Prepare release shows the requested tag in the Actions run
list, for example `Prepare release v1.0.75-beta.1`.

| Job | Beta tag | Stable tag |
| --- | --- | --- |
| `deploy-static` | module = `disable-amp-beta`, env = `beta-static` | module = `disable-amp-release`, env = `production-static` |
| `gh-release` | private release, prerelease = `true` | private release, prerelease = `false` |
| `mirror-and-release` | public release, prerelease = `true` | public release, prerelease = `false` |

The `deploy-static` job uploads to `userscripts.adtidy.org` via the
`deploy-to-static.yml` reusable workflow; the Deployer module and environment
are selected dynamically from the tag.

GitHub Releases are created in both repositories:

- `gh-release` creates the release of record in this private repository with
  the same tag, notes, and userscript artifact. It waits for `deploy-static`,
  so the release never appears for a version that did not reach the static
  host.
- `mirror-and-release` mirrors the repo (including the tag) to the public
  mirror (`AdguardTeam/DisableAMP`) and creates the matching public release.
  It keeps its existing independent gate: it is created after the build even
  if the static deploy failed.

Both are forward-only: versions published before the private job existed are
not backfilled.

CI/CD pipeline details live in `.github/workflows/`; this document only
records the production deployment configuration and runtime dependencies.

## Release Contents Preview

Before the `deploy-static` approval gate, the `build` job calls the shared
`show-release-contents` composite action in
`AdGuardSoftwareLimited/ext-shared-actions/.github/actions/`
(`show-release-contents@master`). The step runs after the release or beta
artifacts are built and before the artifact upload.

The action emits `Release contents`, `Release notes` and `Changelog`
annotations and a `### Release contents` job summary. It lists the version
from the tag job, the tag, the channel, the approval environment and both
published userscript files. The notes come from the `tag-from-changelog`
output; the action never reads `CHANGELOG.md` itself. The changelog link uses
the tag, which exists before the build job starts.

For an empty changelog section the action drops the `Release notes`
annotation, prints a warning, and states in the summary that there are no
changelog entries for this version; the step still passes.

The step fails closed: a preview error stops the build job, so
`deploy-static`, `gh-release` and `mirror-and-release` never run and only
the tag pushed by the `tag` job remains. `mirror-and-release` has no
environment gate and `gh-release` has no environment of its own but waits
for `deploy-static`; both need the build that failed. To retry after a fix,
dispatch from the branch that carries the fix (once the workflow fix is
merged, for example on master) and keep the release tag in the workflow's
`ref` input; the workflow file comes from the dispatch's git ref, not from
the `ref` input, so a dispatch from the tag replays the pre-fix workflow.
Re-running the failed run reuses its original workflow file and does not
pick up a fix to this workflow.

## Release Channels

- **Beta**:
    - Published URL:
      `https://userscripts.adtidy.org/beta/disable-amp/1.0/disable-amp.user.js`
    - Metadata URL:
      `https://userscripts.adtidy.org/beta/disable-amp/1.0/disable-amp.meta.js`
- **Release**:
    - Published URL:
      `https://userscripts.adtidy.org/release/disable-amp/1.0/disable-amp.user.js`
    - Metadata URL:
      `https://userscripts.adtidy.org/release/disable-amp/1.0/disable-amp.meta.js`

The release channel is only updated for stable tags. The beta channel is only
updated for beta tags. The two channels are mutually exclusive.

The URLs are configured in `meta.settings.js` and rendered into userscript
metadata through `meta.template.js`.

## Deployment Artifacts

Each production deployment publishes these required artifacts:

- `disable-amp.user.js`: userscript metadata plus bundled runtime code.
- `disable-amp.meta.js`: userscript metadata for update checks.

The release version is parsed from `CHANGELOG.md` by `tag-from-changelog.yml`
and injected into `package.json` at build time. The compiled userscript
metadata carries the release tag version.

## Environment Variables

- `NODE_ENV`
    - Required: yes for builds.
    - Used by: `webpack.config.js`.
    - Purpose: selects build channel. `BETA` and `RELEASE` produce minified
      production artifacts; any other value falls back to `dev`.
    - Example: `RELEASE`.
- `LOCALES`
    - Required: only for locale sync.
    - Used by: `locales.js`.
    - Purpose: selects translation sync mode. Not used by deployed runtime.
    - Example: `DOWNLOAD`.
- `PNPM_HOME`
    - Required: no.
    - Used by: `Dockerfile`.
  - Purpose: sets pnpm executable path inside the build image.
  - Example: `/pnpm`.
No runtime environment variables are required after artifacts are published. The
userscript runs entirely in the browser page context.

## Infrastructure Dependencies

- **Static artifact hosting**: `userscripts.adtidy.org` serves beta and release
  userscript files.
- **Deployer service**: The `deploy-to-static.yml` workflow uploads artifacts
  to `${DEPLOYER_BASE_URL}/disable-amp-beta` and
  `${DEPLOYER_BASE_URL}/disable-amp-release` (org variable
  `DEPLOYER_BASE_URL`).
- **Build container**: Docker stages use `adguard/node-ssh:22.23--1` and emit
  artifacts from scratch output stages.

There are no production databases, caches, queues, object storage clients, or
server processes in this repository.

## External Integrations

- **Twosky/Crowdin translation API**: `locales.js` uses
  `https://twosky.int.agrd.dev/api/v1` for translation download and upload.
  Project, base locale, languages, and localizable files are configured in
  `.twosky.json`.
- **Userscript update mechanism**: Userscript hosts read `@downloadURL` and
  `@updateURL` from generated metadata. These values come from
  `meta.settings.js`.

No OAuth provider, webhook receiver, payment provider, email provider, or other
runtime third-party service is configured.

## Error Reporting

No Sentry, Bugsnag, Rollbar, or equivalent error reporting integration is
configured. The deployed userscript does not report browser runtime errors to an
external service.

## Logging

- Runtime userscript code does not intentionally emit production logs.
- Build and deployment scripts write plain text logs to GitHub Actions
  stdout/stderr. Docker build steps use `--progress plain` for readable logs.
- `locales.js` writes translation sync success and error messages with
  `console.log` when `LOCALES` is set.

There is no configurable log level and no structured JSON logging.

## Health Checks

There are no `/health`, `/ready`, or `/live` endpoints because this project does
not run a server in production. Production validation is artifact availability at
the beta and release URLs.

## Security Notes

- Do not commit secrets. Credentials for Twosky/Crowdin must be managed
  outside this repository. The Deployer service uses the org variable
  `DEPLOYER_BASE_URL` — no secrets are required for static deploys.
- Keep `@include` and `@exclude` metadata patterns as narrow as possible because
  they control where the userscript executes.
- Do not publish artifacts that were not generated from the expected beta or
  release channel configuration.

## Related Documentation

- [User manual](README.md)
- [Development](DEVELOPMENT.md)
- [LLM agent rules](AGENTS.md)
- [Changelog](CHANGELOG.md)
