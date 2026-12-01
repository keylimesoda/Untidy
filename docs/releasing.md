# APK publication and authorization

The signed APK publishing workflow at `.github/workflows/release-apk.yml` remains
active. A `v*` tag triggers version and required-secret checks, a signed release
build, signature verification, and GitHub Release publication. This PR does not
disable or replace that workflow. A successful build does not establish provider
authorization for credentials used by the app.

## Authorization and credential handling

The device-code login uses an obfuscated TIDAL first-party credential that is
not registered to this project; the maintainer has reported no TIDAL sign-off.
The source comment in `core/auth/.../TidalAuthRepository.kt` describes its
origin. No credential values are reproduced here. Obfuscation is not
confidentiality, and any credential compiled into an APK can be recovered.

This PR leaves authentication behavior and the publishing workflow unchanged.
Before creating a release tag, the release owner should make and document the
provider-authorization decision. Build/signing checks and manual QA do not
answer that policy question.

## Build configuration audit

The publishing workflow consumes `TIDAL_CLIENT_ID`, `TIDAL_CLIENT_SECRET` and
`TIDAL_REDIRECT_URI` and writes them to `.dev-secrets/tidal-app.properties` for
the build. `app/build.gradle.kts` and `core/auth/build.gradle.kts` compile those
properties into BuildConfig fields, which `TidalAuthRepository` reads. A
repository-wide Kotlin call-site scan found the `client_credentials` helper
implementation in core auth but no production caller outside that repository;
that does not establish whether the grant is active at runtime. User device
login uses the separate first-party fallback.

The workflow also uses the repository's signing secrets. Actions secrets
protect storage and log handling in CI, but cannot keep values confidential once
compiled into a distributed APK. No secret values were inspected or decoded.

## Release procedure and owner checks

The existing workflow is configured for version tags. Before tagging:

1. Decide whether the selected app version and distribution channel are ready.
2. Confirm the signing and TIDAL Actions secrets are present and authorized for
   this project; do not paste their values into tickets, logs or documentation.
3. Confirm the tag matches `versionName` in `app/build.gradle.kts`.
4. Review the Actions run and published artifact; do not rerun an old workflow
   against a different tag without reviewing its commit and version first.

Do not modify, withdraw or delete existing releases as part of this PR.

## Validation and scope

This PR retains `.github/workflows/release-apk.yml` from the current `main`
branch; it does not disable or replace the publishing workflow. The changes here
are documentation-only. No tag, workflow dispatch, build, upload or release was
performed as part of this update. The authorization caveat is separate from the
workflow's signing and publication checks.