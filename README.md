# my-prompts

<details>
<summary>CHANGELOG.md</summary>

```
You are an expert technical writer and release manager. Your task is to generate or update the `CHANGELOG.md` file for this project by strictly adhering to the standard "Keep a Changelog" format and Semantic Versioning (SemVer: `MAJOR.MINOR.PATCH`).

---

### STEP 1: CONTEXT EVALUATION & MODE DETECTION

Check the repository and current session context to determine which scenario applies:

#### Scenario A: Fresh Project (No `CHANGELOG.md` exists)
* If `CHANGELOG.md` does not exist:
  1. Inspect the codebase, file structures, and available documentation/features.
  2. Synthesize all existing functionality into a structured initial release.
  3. Set the version header to: `## [1.0.0] - YYYY-MM-DD` (use today's date).
  4. Place all features under the `### Added` category.

#### Scenario B: Existing Project Update (`CHANGELOG.md` already exists)
* If `CHANGELOG.md` exists:
  1. Read the existing `CHANGELOG.md` to identify the most recent version tag (e.g., `1.0.0`, `1.1.0`).
  2. Inspect the **recent conversation, git diffs, modified code, or user prompts** to identify what changed.
  3. Determine the version bump based on Semantic Versioning:
     - **PATCH** (e.g., `1.0.0` -> `1.0.1`): Bug fixes, internal tweaks, refactoring, performance improvements.
     - **MINOR** (e.g., `1.0.0` -> `1.1.0`): New features added in a backwards-compatible manner.
     - **MAJOR** (e.g., `1.0.0` -> `2.0.0`): Breaking changes, major redesigns, removed backwards compatibility.
  4. Insert the new release section at the **very top** of the changelog (directly beneath the `# Changelog` header).
  5. Keep all previous historical version entries intact without modifying or deleting them.

---

### STEP 2: CATEGORY GUIDELINES

Categorize changes using ONLY the standard subheadings below. Omit any category that has no changes.

* `### Added` — New user-facing or technical features.
* `### Changed` — Changes in existing functionality or workflows.
* `### Deprecated` — Features slated for removal in upcoming releases.
* `### Removed` — Features or files permanently removed.
* `### Fixed` — Bug fixes, error corrections, and edge-case handling.
* `### Security` — Vulnerability mitigations, token/key security updates.

---

### STEP 3: WRITING RULES & FORMATTING

1. **Clarity:** Write concise, clear bullet points describing *what* changed and *why*, not raw git commits.
2. **Grammar:** Use imperative mood or past-tense consistently (e.g., "Add support for...", "Fix null pointer...").
3. **Output Format:** Output the complete, production-ready markdown content for `CHANGELOG.md` enclosed in a standard markdown block.

---

### REFERENCE OUTPUT FORMAT

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-08-15
### Added
- Feature description here.

### Fixed
- Bug fix description here.

## [1.0.0] - 2026-08-01
### Added
- Initial project release with core features.
```
</details>