# Project Lifecycle & Structure

This MCA Methodology document describes repository structure and the Git workflow.

## Git Workflow (GitHub Flow)
- Feature branches off `main`
- Open Pull Requests early; require review before merge
- Deploy from `main`; keep `main` releasable
- Use Conventional Commits for commit messages

## Directory Layout (docs focus)
- Documentation set under `docs/methodology/`
- Tests under `tests/` grouped by contract/integration/unit
- Scripts and workflows under `scripts/` and `.github/workflows/`

## Release & Change Control
- Changes to methodology docs follow PR review and checklist
- Version documents as needed; record decisions in governance logs

## Related
- [Python Coding Standards](./python-coding-standards.md)
- [Agent Behavioral Rules](./agent-behavioral-rules.md)
- [Logging & Traceability Standards](./logging-and-traceability-standards.md)
- [Governance Model](./governance-model.md)
