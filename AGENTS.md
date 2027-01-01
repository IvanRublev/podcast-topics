# podcast-topics

An agent skill, distributed as a skill only (no plugin manifest). The skill is `skills/podcast-topics/SKILL.md` with its prompts in `skills/podcast-topics/references/`. It contains text instructions only and names no tool: the agent picks its own for fetching, text search and editing, JSON checks, web search and asking the user. Keep it that way, so every agent that reads skills can run it.

## Development

1. Edit the skill under `skills/podcast-topics/`. Keep `SKILL.md` short; long prompt text goes in `references/`.
2. Keep the version in the `SKILL.md` frontmatter (`metadata.version`) and `CHANGELOG.md` in step.
3. Scan the skill for security issues: `skillspector scan skills/podcast-topics --no-llm` (static analysis; drop `--no-llm` and set `SKILLSPECTOR_PROVIDER=claude_cli` for the LLM scan, which sends the skill text to the model). Target: risk score 0/100 (`risk_assessment.score` in the JSON report from `--format json -o <file>`).
4. Check the skill with SkillEvaluator: `SKILLEVALUATOR_SKILLSPECTOR_PATH=$(command -v skillspector) skillevaluator validate skills/podcast-topics --harness claude-code -o "${TMPDIR:-/tmp}/skillevaluator" -r cli,json --no-llm --no-tier3`. Its secrets scan uses `gitleaks` when the tool is available. `--no-tier3` skips the live agent evaluation, which would write `evals/evals.json` into the skill folder. Target: quality grade A (`quality_summary[0].grade` in the JSON report). CI runs the same two checks (`.github/workflows/skill-scan.yml`) and fails below those targets.
5. Try it for real: link the skill into your agent's skills folder (Claude Code: `~/.claude/skills/`) (`ln -s "$PWD/skills/podcast-topics" ~/.claude/skills/podcast-topics`), start a session and run `/podcast-topics <episode name>`.
6. Run the evals (Claude Code, real API calls, about $3.60 for the three cases; `-j 3` runs them in parallel, so the wall time is that of the slowest case, about 6 minutes): `cd skills/podcast-topics && claude plugin eval . -j 3 --runs 1 --no-publish --trust-plugin --ablation none --allow-tools Bash Write Edit`. The folder acts as the plugin under test, so the cases live in `skills/podcast-topics/evals/<case>/` (`prompt.md` plus `graders/*.md`). A case has no scaffold script: the run's folder is empty, so the transcript is inline in the prompt. `evals/results/` and `evals/evals.json` are git-ignored.

## Conventions

- Positions in the topics file are paragraph refs (`P0123`), whatever the source.
- Everything specific to one source lives in `references/source-<name>.md`. `SKILL.md` and the other files stay source-neutral; a new default source is a new file.
- Every quote in the output is checked against `transcript.md` before it is written.
- The skill never downloads before the user confirms the episode.
