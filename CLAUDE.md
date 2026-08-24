# RFC repository — instructions for Claude

When asked to write a design doc or RFC in this repository:

1. Read `rfc-template.md` (startup) or `templates/rfc-template-enterprise.md` (enterprise) and follow its headings exactly.
2. Look for prior art in `rfcs/` before proposing anything; cite RFC numbers.
3. Always produce two or three approaches with a trade-off table, then a recommendation.
4. Flag every claim you are not confident about with `<!-- VERIFY: ... -->`.
5. Leave sections that need human judgement (business context, stakeholder decisions) as clearly marked TODOs rather than inventing content.
6. Save drafts to `rfcs/NNNN-kebab-title/README.md`, numbered after the highest existing RFC.
