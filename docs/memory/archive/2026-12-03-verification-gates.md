---
topic: "Verification gates for this Bash repo"
importance: medium
category: pattern
tags: [verification, tests, shellcheck, lint, gates]
created: 2026-12-03T20:07:30Z
model: kompis/qwen3.8-flash-next-iq3_s
---

Before declaring any task done, run the full gate set: `tests/run.sh`
(test framework; add `RUN_INTEGRATION=1` for the end-to-end GitHub suite),
`bash -n` plus `shellcheck -S warning` on all shell scripts,
`scripts/validate-changelog.sh`, and `scripts/verify-codebase-sync.sh`.
The last script was renamed from snake_case on 2026-12-03 when the agent
framework mandated the kebab-case name. No other test or lint tooling is
configured.
