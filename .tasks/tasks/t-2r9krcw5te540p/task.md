---
version: 1
id: t-2r9krcw5te540p
title: Set up npm trusted publishing so a version tag publishes cairns
status: open
created: 2026-12-07
updated: 2026-12-07
---

<!-- cairns:done-when:begin -->
## Done when
- [ ] npmjs.com → cairns → Settings → Trusted Publisher lists GitHub Actions, org `buzzwordmojo`, repo `cairns`, workflow `publish.yml` (Bob, one browser step)
- [ ] The next release goes out by `git tag vX.Y.Z && git push origin vX.Y.Z` alone, and the publish run is green
- [ ] `npm view cairns version` shows the new version, installed into an empty directory and `cairn --version` matches
<!-- cairns:done-when:end -->

<!-- cairns:context:begin -->
## Context
`.github/workflows/publish.yml` (committed 2026-12-07) publishes on `v*` tags via OIDC with provenance, and checks that the tag matches package.json. No npm token is stored anywhere. Background: publishing 0.0.4 needed a hand-minted short-lived token because the ~/.npmrc token was rejected and emailed OTPs are login-only (t-2g47ydhq4d0k9e).
<!-- cairns:context:end -->
