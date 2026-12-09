# TDA ReleaseGuard

TDA ReleaseGuard is a read-only-by-default Agent Skill for evidence-based software release-readiness audits. It reviews project structure, changes, configuration, dependencies, documentation, tests, builds, and security signals, then reports blockers, risks, evidence, and next steps. It is designed for platform-independent use and has a standard `SKILL.md` entry point compatible with Claude Code skills.

## Package contents

```text
.
├── LICENSE
├── README.md
├── SKILL.md
├── VALIDATION_CHECKLIST.md
├── examples/
│   └── usage.md
├── references/
│   └── release-readiness-checklist.md
└── tests/
    └── scenarios.md
```

`SKILL.md` contains the agent instructions. The reference checklist is used during audits; `examples/usage.md` contains example prompts; `tests/scenarios.md` describes manual acceptance scenarios. The scenarios are specifications, not evidence that these checks were run on any project.

## Use the skill

Add this skill to a compatible Agent Skills client, such as Claude Code, then ask for a pre-release audit. Example prompts:

- “Audit this repository for release readiness. Compare changes against `main`; run only checks you verify will not modify project files or external state.”
- “Review the API service before packaging. Verify dependency advisories from credible sources and mark anything you cannot verify.”
- “Audit this release candidate without changing files, deploying, publishing, or revealing secrets.”
- “Update only the release notes to correct the version number. Do not edit any other file or run checks.”

## Safety and reporting

Audits are read-only. The skill may make project-file changes only when the user explicitly requests a specific change, and only within that scope. It never deploys, publishes, releases, commits, pushes, or changes production systems. It asks before destructive or irreversible actions, never reveals secret values, and distinguishes confirmed issues from potential risks. Unrun checks are reported as `NOT RUN`, never as passed. The report uses `READY`, `NEEDS REVIEW`, or `BLOCKED` and the required sections defined in `SKILL.md`.

See the [release-readiness checklist](references/release-readiness-checklist.md), [usage examples](examples/usage.md), [manual test scenarios](tests/scenarios.md), and [package validation checklist](VALIDATION_CHECKLIST.md).

## Upload this package to the GitHub repository (Türkçe)

The ZIP is a source bundle: extract it on your computer first. **Do not upload the ZIP file itself** and do not leave an extra `tda-releaseguard-package/` folder between the repository root and these files.

1. Download the ZIP and extract it. Open the extracted folder; you should see `README.md`, `SKILL.md`, `LICENSE`, `VALIDATION_CHECKLIST.md`, `examples/`, `references/`, and `tests/` directly inside it.
2. Open the repository: [github.com/tdaresmi/tda-releaseguard](https://github.com/tdaresmi/tda-releaseguard).
3. On the repository's main page, choose **Add file → Upload files**.
4. Drag the extracted package's files and folders into the upload area (or choose the files). Keep the directory structure shown above. Upload the contents, not the ZIP archive.
5. Before committing, confirm the preview shows `SKILL.md` and `README.md` at the repository root, plus `examples/usage.md`, `references/release-readiness-checklist.md`, and `tests/scenarios.md` in their folders.
6. Enter a commit message such as `Add TDA ReleaseGuard skill package`, choose the branch option GitHub offers for this repository, and commit/propose the upload.

GitHub's [official upload instructions](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) explain the browser flow. If the default branch is protected, GitHub may require a new branch and pull request instead of a direct commit. The package itself does not make or publish any repository changes.
