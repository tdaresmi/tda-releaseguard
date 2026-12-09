# Release-readiness checklist

Use this checklist as a coverage aid during an audit. Apply only items relevant to the project's documented release policy and architecture. For every applicable item, record evidence and whether it was inspected, executed, skipped, or outside scope. A checkbox is not proof that a check passed.

## 1. Scope and change set

- [ ] Project/component, intended release target, revision, and comparison base are identified where available.
- [ ] Working-tree changes and the requested release range are understood; unrelated local changes are left untouched.
- [ ] Limitations are recorded if the base revision, history, or relevant component cannot be inspected.
- [ ] Monorepo packages or independently released services are scoped separately where needed.

## 2. Project map and configuration

- [ ] Relevant manifests, lockfiles, CI workflows, build/test configuration, framework settings, and deployment descriptors are reviewed.
- [ ] Required configuration is documented by variable or setting name only; secret values are never printed.
- [ ] Development and production settings, debug behavior, permissions, and environment separation are reviewed.
- [ ] Release gates, migration/rollback expectations, compatibility requirements, and deployment assumptions are checked where applicable.

## 3. Changes and release documentation

- [ ] Relevant code, tests, configuration, migrations, and release files are reviewed for incomplete changes, likely regressions, and compatibility risks.
- [ ] README and applicable changelog/release notes describe the release adequately.
- [ ] Versions and package metadata are consistent across relevant files.
- [ ] Missing documentation is reported only when applicable to project conventions or release policy.

## 4. Dependencies and security

- [ ] Dependency manifests and resolved versions in lockfiles are reviewed.
- [ ] Vulnerability claims are supported by an exact package/version match to a credible advisory and a cited source/identifier.
- [ ] Unavailable or unverified advisory checks are reported as unverified; package age alone is not treated as proof of vulnerability.
- [ ] Secret-like values, unsafe defaults, exposed debug/admin paths, broad permissions, transport/storage risks, and risky build/deploy patterns are considered.
- [ ] Secret values and raw scanner matches are omitted from notes and output; a pattern match is not described as proof of a valid credential.
- [ ] No source is uploaded to an external service unless the user explicitly authorized it.

## 5. Tests and builds

- [ ] Candidate commands are found in project scripts, CI, or documentation rather than guessed.
- [ ] Relevant scripts/setup are inspected for file writes, external calls, database or infrastructure changes, and other side effects before execution.
- [ ] Only authorized checks with verified-safe execution are run; no dependency installation/update is performed.
- [ ] For each executed check, the exact command, exit status, and concise result are recorded.
- [ ] Unsafe, unavailable, blocked, or unrequested checks are marked `NOT RUN` with a reason.
- [ ] A local test/build result is not represented as deployment, production-health, or end-to-end verification.

## 6. Final report and integrity

- [ ] Overall status is one of `READY`, `NEEDS REVIEW`, or `BLOCKED` and follows the criteria in `SKILL.md`.
- [ ] Every finding has severity (`Critical`, `Important`, or `Informational`) and confidence (`Confirmed` or `Potential`), with concise evidence, impact, and next step.
- [ ] Confirmed evidence is separated from hypotheses and limitations; no checks or results are invented.
- [ ] All required report sections are present and use “None found in reviewed scope” where appropriate.
- [ ] If practical, repository status before and after checks is compared; inability to verify a clean audit footprint is disclosed.
- [ ] No project file was modified unless the user explicitly requested a specific change; any authorized change is itemized and kept in scope.
- [ ] No deployment, publication, release, commit, push, or production-system change was performed.
