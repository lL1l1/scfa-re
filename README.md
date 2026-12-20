# FAF's release branch of scfa-re

This repository is FAF's mirror of [Draiget/scfa-re](https://github.com/Draiget/scfa-re), the rebuilt Forged Alliance engine. Its `master` and its tags only follow upstream: changes go to Draiget/scfa-re as pull requests and arrive here with the next sync. Upstream's own workflows skip in this repository.

This branch, `faf-release`, holds only FAF's workflow:

- **[Release to FAF](.github/workflows/faf-release.yml)** (run by hand): takes an upstream release tag and a featured mod (`fafdevelop` or `fafbeta`), checks that the tag is the commit its `release.json` names, builds the 64-bit engine with the toolchain pinned upstream, and uploads it to `https://api.faforever.com/exe/upload` as `ForgedAlliance.exe`. With **Upload to FAF** off it builds and checks only. Rolling back is running it again with the previous tag.

The upload needs the secret `apiKey` in this repository's `deploy` environment, the same key FA-Binary-Patches' release workflow uses. The exe is never kept as a build artifact or attached to a release here; each upload is recorded as a release of this branch with the upstream release's player notes and the exe's SHA-256.
