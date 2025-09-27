# Python Coding Standards

This MCA Methodology document defines Python coding conventions for projects adopting this methodology.

## Style Guide
- PEP 8 alignment (names, whitespace, imports, max line length)
- Type hints for public functions and module-level APIs
- Google-style docstrings for modules, classes, and functions

## CLI and Argument Parsing
- Prefer `argparse` for CLI tools and scripts
- Provide `--help` with examples; validate inputs with clear errors

## Function & Module Design
- Small, single-responsibility functions; avoid side effects
- No one-letter variable names; descriptive naming
- Module organization mirrors features and test structure

## Error Handling
- Raise specific exceptions; avoid bare `except`
- Log actionable context; never swallow errors silently

## Testing Notes
- Prefer deterministic, isolated tests
- Add examples in docstrings when helpful

## Related
- [Agent Behavioral Rules](./agent-behavioral-rules.md)
- [Project Lifecycle & Structure](./project-lifecycle-and-structure.md)
- [Logging & Traceability Standards](./logging-and-traceability-standards.md)
- [Governance Model](./governance-model.md)
