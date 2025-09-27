# Logging & Traceability Standards

This MCA Methodology document defines ItemID usage, logging practices, and retention/export.

## ItemID and Logging
- Use standardized ItemID for significant activities (see project logs)
- Maintain dual-level logging: `sessions.md` and per-activity logs
- Append-only; never rewrite history

## Retention & Export Policy
- Keep only the latest calendar month of logs in-repo
- On month roll-over, export prior month logs as `logs-YYYY-MM.tar.gz`
- Attach the archive to a GitHub Release named `logs-YYYY-MM`
- Include `manifest.json` with checksums and date range

## Failure Handling
- Retry upload up to 3 times if Release upload fails
- Do not delete in-repo logs until successful export
- Record failures in `user_progress_log.md`

## Related
- [Project Lifecycle & Structure](./project-lifecycle-and-structure.md)
- [Governance Model](./governance-model.md)
- [Python Coding Standards](./python-coding-standards.md)
- [Agent Behavioral Rules](./agent-behavioral-rules.md)
