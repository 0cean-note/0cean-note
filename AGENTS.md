# Repository guidance

This repository contains public shared design specifications for Muse spaces. Review documentation changes as design changes, not as application code.

## Code Review Rules

- Flag consequential contradictions, ambiguous precedence, or duplicated requirements across shared specifications when they could lead to inconsistent implementations. Keep common design principles separate from component-specific and space-specific rules; preserve intentional overrides and user-configurable values (dimensions, colors, locale, and operating settings).
- For changes to shared specifications, check affected references and dependent individual specifications in https://github.com/0cean-note/tide-pool (main branch), when accessible. Read the relevant documents in full. Report concrete incompatibilities introduced by the change, including data integrity or failure-handling regressions. If a required external reference cannot be retrieved, state the verification limitation; do not invent its contents or claim compatibility.
- Report actionable findings in Japanese, citing the changed file and relevant lines, the conflicting requirement or evidence, the practical impact, and a concise correction. Avoid cosmetic preferences, speculative requirements, and unnecessary enterprise-level complexity. Respect the repository's intended scope of personal-use design specifications. Do not change files or merge pull requests as part of review.
