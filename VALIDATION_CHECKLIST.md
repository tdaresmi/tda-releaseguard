# Package validation checklist

Use this checklist when preparing or revising the TDA ReleaseGuard source package. It checks the skill bundle itself; it is not a release audit of another project.

## Skill and documentation

- [ ] The root folder/package name matches the `name` in `SKILL.md` frontmatter (`tda-releaseguard`).
- [ ] `SKILL.md` begins with valid YAML frontmatter containing non-empty `name` and `description` fields.
- [ ] The description says what the skill does and when to use it.
- [ ] Instructions are focused, reusable, and compatible with a standard Claude Code `SKILL.md` entry point.
- [ ] Instructions preserve read-only-by-default audits and allow file changes only when specifically requested.
- [ ] Instructions prohibit deployment/publication/release actions and protect against destructive or irreversible actions.
- [ ] Tests/builds are run only after side effects have been checked; unrun checks cannot be reported as passing.
- [ ] Secret values are not disclosed; findings distinguish confirmed issues from potential risks.
- [ ] Required report headings and all three status values are defined.
- [ ] Example prompts, the release-readiness reference, and manual test scenarios are included.
- [ ] All local Markdown links resolve to files in the package; no initializer placeholders or unrelated generated files remain.

## Archive and handoff

- [ ] The ZIP contains the expected root files and nested directories without an extra enclosing directory.
- [ ] The ZIP opens successfully and passes an archive-integrity check.
- [ ] The archive contents match the package tree and include the existing `LICENSE`.
- [ ] Report exactly which structural/link/archive checks were performed; do not claim runtime or external validation unless it was actually performed.
