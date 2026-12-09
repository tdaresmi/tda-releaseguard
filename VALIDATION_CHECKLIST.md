# Skill validation checklist

Use this checklist when preparing or revising the TDA ReleaseGuard package.

- [ ] Skill folder name and frontmatter `name` match; name is lowercase, hyphenated, and within the Agent Skills limit.
- [ ] YAML frontmatter has a non-empty, focused description covering both function and activation context.
- [ ] `SKILL.md` is Markdown, under 500 lines, and uses relative links for bundled references.
- [ ] Instructions enforce read-only behavior, no deployment/publication, safe test/build execution, and secret redaction.
- [ ] Findings distinguish confirmed evidence from potential risk; unexecuted checks cannot be reported as passing.
- [ ] Required report sections and the three allowed status values are defined.
- [ ] README, release checklist, and realistic illustrative test scenarios are present.
- [ ] Initializer placeholders and unrelated/generated files have been removed.
- [ ] Run the available Agent Skill validator and package validator; record the exact commands and results.
- [ ] Check files in the final package and confirm archive integrity; disclose any validation not performed.
