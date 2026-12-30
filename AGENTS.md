# PrinceSleepless: agent instructions

Everything in this repository is public: code, docs, commit messages, issues and pull requests.

- **Nothing personal or employer-specific.** No machine names, host names, account IDs or
  organisation names, in code, tests, fixtures, docs or commits. Use placeholders.
- **The design is the authority:** `docs/superpowers/specs/2026-11-24-princesleepless-design.md`.
  A change that makes it untrue updates it in the same commit.
- **Privacy is a product feature.** No telemetry, analytics, crash reporting or SDK that collects
  any of them. Logs go through `os.Logger` with the subsystem `com.princelundgren.princesleepless`
  only. Neither the app nor the helper has entitlements.
- **Nothing runs through a shell string.** Run `pmset` and every other tool as an executable plus an
  argument list.
- **Never install or run a build on a Mac whose sleep is disabled on purpose.** The helper clears the
  flag at every boot.
- **Changes land through a pull request**, with signed commits.
- **macOS jobs run on the maintainer's self-hosted pools**, a fresh macOS VM per job with no
  secrets on CI jobs and no local network: CI on `prince-sleepless-macos` (Xcode 27.3), CodeQL's
  Swift scan on `prince-sleepless-codeql` (Xcode 26.5). A fork's pull request gets no macOS run: the
  pools refuse its job. No macOS job goes to a GitHub-hosted runner, and none is moved back. Every
  action is
  pinned by full commit SHA, except the AI review (`.github/workflows/ai-review.yml`): it calls
  `princelundgren/prince-ai-review-workflow/.github/workflows/ai-review.yml` at its
  moving `v1` tag, since only that repository's maintainer can move its `v*` tags. It reviews the
  maintainer's events on a ready pull request and skips anyone else's, and the called
  workflow reads its secret from AWS Systems Manager over GitHub OIDC, so this repository holds a
  `CI_SECRETS_AWS_ACCOUNT` secret, not a token.
- **CodeQL scans Swift and the workflows** (`.github/workflows/codeql.yml`). Its Swift scan stays on
  Xcode 26, since CodeQL can't trace a build with Xcode 27.
- **Build and test** from the repository root:
  - `swift test --package-path PrinceSleeplessCore`
  - `scripts/install-xcodegen.sh`, then in `PrinceSleepless/`:
    `../build/tools/xcodegen/bin/xcodegen generate` and
    `xcodebuild -scheme PrinceSleepless -configuration Debug -derivedDataPath ../build/DerivedData CODE_SIGNING_ALLOWED=NO build`.
    The `.xcodeproj` is generated from `PrinceSleepless/project.yml` and not committed.
- **Dependencies:** Dependabot covers GitHub Actions and the core package. XcodeGen, pinned with its
  checksum in `scripts/install-xcodegen.sh`, and Sparkle, pinned by commit in
  `PrinceSleepless/project.yml`, are checked against their latest releases, with the release notes
  read, before each release.
