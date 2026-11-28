# Releasing wip

A release has two merge steps. The version bump starts the build. The Scoop manifest update
publishes the release and starts the distribution jobs.

## 1. Bump the version

Run the **Bump Version** workflow in GitHub Actions. Choose patch, minor, or major. The workflow
updates `Directory.Build.props` and opens a pull request. Merge that pull request to start the
release build. [Bump Version workflow](https://github.com/slidict/wip/blob/main/.github/workflows/bump-version.yml).

## 2. Build and review the Scoop update

The **Release** workflow checks the project version on pushes to `main`. For a new version, it
creates the version tag, runs the tests, and publishes the Windows x64 Native AOT build. It packages
`wip.exe` into a ZIP, records its SHA-256 digest, attests the build, and attaches the ZIP and
`SHA256SUMS` to the **Unreleased** draft.

The workflow opens a pull request updating `wip.json` with the verified digest. The draft stays
private until the Scoop update is merged.
[Release workflow](https://github.com/slidict/wip/blob/main/.github/workflows/release.yml).

## 3. Publish and submit to WinGet

Merging the Scoop update triggers the Release workflow again. It checks readiness and publishes
the GitHub release. After publishing succeeds, the WinGet and announcement jobs can run in
parallel.

The **WinGet** workflow opens a pull request in `microsoft/winget-pkgs` for `Slidict.Wip`. If the
submission token is absent, it reports that the submission was skipped. Maintainers can also run
the workflow manually with a published release tag.
[WinGet workflow](https://github.com/slidict/wip/blob/main/.github/workflows/winget.yml).
