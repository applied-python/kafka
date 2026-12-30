# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.2.0] - 2026-12-29

- Updated instructions to Java 25.
- Extracted one-time Kafka setup instructions into
  [Professional Analytics Set Up Kafka](https://professional-analytics.github.io/kafka-setup/).
- Retained Kafka operating workflows in this repository.

---

## [0.1.0] - 2026-12-06

Initial release.
Replaces the Kafka pages in pro-analytics-02.

### Added

- Established Professional Analytics Kafka as a shared, task-based guide
  for streaming data projects.
- Preserved the Kafka instructions from pro-analytics-02.
- Same look and features as Professional Analytics Setup
  (appearance options, operating system picker, copy buttons).
- Task pages grouped by when they are needed:
  once per computer (Windows WSL, Install Kafka),
  each work session (Manage Terminals, Start Kafka, Stop Kafka),
  and once per project (Create a Topic, Manage Topics).
- Four-terminal approach: kafka, topics, producer, and consumer.
- Windows guidance: WSL terminals for Kafka and topics,
  PowerShell terminals for the project,
  and the IPv6 setting in **.env**.
- Verification checklists and "If Something Goes Wrong" sections.

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible
  - **PATCH** - fixes, documentation, tooling
- Versions are driven by git tags. Tag `vX.Y.Z` to release.
- Docs are deployed per version tag and aliased to **latest**.

## One-Time Repository Configuration

- Configure GitHub Pages to deploy using GitHub Actions.
- Configure Google Analytics following
  [SET-UP-GOOGLE-ANALYTICS.md](https://github.com/professional-analytics/.github/blob/main/SET-UP-GOOGLE-ANALYTICS.md).
- Verify all deployment workflows succeed before tagging.

## Release Procedure (Required)

Follow these steps exactly when creating a new release.

### Task 1. Update release metadata (manual edits)

1.1. `CITATION.cff` - update `version` and `date-released`
1.2. `pyproject.toml` - update `fallback-version`
1.3. CHANGELOG.md: add section, move unreleased entries, update links

### Task 2. Set Up & Validate

Recommended on Windows. Keep tools updated and check Markdown (requires extra tooling).

```shell
git update-git-for-windows
uv self update

$env:GITHUB_TOKEN = gh auth token
uvx pup-clean@latest
uvx pup-clean@latest --delete
npx markdownlint-cli2 --fix

# check complexity; no output is good C or below is good
uvx radon cc src -s -a -n C
uvx radon cc src -s -a
uvx radon mi src -s
```

Required. Update GitHub Actions and
pin all action references to specific vx.y.z SHAs.
Then audit the resulting GitHub configuration
for security findings.
Informational/ignored and some suppressed are fine.

```shell
uvx pup-up@latest --write
uvx gha-tools@latest autoupdate --pin=all -s specific --write .github/workflows
uvx zizmor@latest .github/
```

Always last. Get situated for release.
If Mac/linux, use `bash sit.sh`.

```shell
./sit.ps1
uvx cffconvert --validate
uvx --with packaging validate-pyproject pyproject.toml
uvx repo-census@latest
```

Recommended. Check docs. CTRL+c to quit.

```shell
uv run python -m zensical serve
```

### Task 3. Commit, push, tag

```shell
git add .
git commit -m "Prepare X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success:

```shell
git tag vX.Y.Z -m "X.Y.Z"
git push origin vX.Y.Z
```

## Only As Needed (delete a tag)

```shell
git tag -d vX.Z.Y
git push origin :refs/tags/vX.Z.Y
```

## Links

[Unreleased]: https://github.com/professional-analytics/kafka/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/professional-analytics/kafka/releases/tag/v0.2.0
[0.1.0]: https://github.com/professional-analytics/kafka/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
