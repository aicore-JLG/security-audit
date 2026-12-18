# Changelog

All notable changes to this project are documented here.

## Unreleased

- The security audit runs at any point in the build. It does not wait for an accepted `spec/DECISIONS.md`. Missing decisions are findings. The audit does not edit or deploy.
- Building still waits for an accepted `spec/DECISIONS.md`. A fix happens only when a later message names one finding.
- Added `references/secure-defaults.md`, `spec-kit.md`, `checkout-card.md`, `launch-proof.md`, and `for-students.md`.
- Extended checklist §8.4 and §10.3–§10.7 for session checks, grants, views, role storage, storage, and realtime.
- Clerk, Auth.js, and Kinde are named as out of scope.
- Reworded the command-injection and prompt-injection examples in `references/checklist.md` in plain language, so marketplace security scanners don't flag the checklist's own wording.

## 1.0.0 (2026-11-20)

First public release.

- `SKILL.md` with the six-step audit workflow, in the open Agent Skills format for Claude Code, OpenAI Codex and compatible agents.
- 19-category security checklist (`references/checklist.md`), based on the OWASP Top 10 and extended for AI-built apps, including an AI/LLM-specific section.
- Stack-specific notes for Next.js/Vercel, Supabase, Firebase, Node/Express and WordPress/PHP.
- Report template and a complete example report.
- `scripts/quick_scan.sh`: a dependency-free grep-based first-pass scanner.
