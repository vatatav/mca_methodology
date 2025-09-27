# Governance Model

This MCA Methodology document defines rule hierarchy, precedence, and amendment procedures.

## Rule Hierarchy & Precedence
- Project-specific rules take precedence over global ones when conflicts arise
- Record rationale and traceability for any override

## Decision Log Format
- Use a structured entry with fields: issue link, decision, justification, precedent links, date
- Keep a dedicated section or file for governance decisions

## Amendment Process (Default)
- When new guidance conflicts with `constitution.md`, follow the issue-driven flow:
  1. Open a GitHub issue titled "Governance Amendment: <short title>" with labels `governance` and `amendment`
  2. Maintainers discuss and decide within the issue
  3. Update relevant docs via PR after decision (reference the issue)
  4. Record the decision in the decision log

## Related
- [Python Coding Standards](./python-coding-standards.md)
- [Agent Behavioral Rules](./agent-behavioral-rules.md)
- [Project Lifecycle & Structure](./project-lifecycle-and-structure.md)
- [Logging & Traceability Standards](./logging-and-traceability-standards.md)
