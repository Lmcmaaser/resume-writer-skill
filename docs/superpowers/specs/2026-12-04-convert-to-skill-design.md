# Design: convert resume-writer from a subagent to a skill

**Why:** Prompts like "create a resume for this job position…" should trigger it automatically. Subagents only start when the user asks for one or names it; skills auto-trigger from their description.

## Approaches
- **Skill running in the main conversation (chosen):** it can ask the user questions mid-run (interview, reference files, legacy cleanup) and the user can iterate on the result right away.
- Skill with `context: fork`: rejected, since it can't ask questions mid-run and runs in the background by default.
- Keep the agent and add a CLAUDE.md rule naming it: rejected, since whether it fires depends on how that rule is read.

## Decisions
- Repo: `git mv agents/resume-writer.md skills/resume-writer/SKILL.md`.
- Frontmatter: `name`, broader `description` (covers "create/make/write a resume for this job"), `allowed-tools: Read, Write, Edit, WebFetch, Bash(echo *), Bash(latexmk *), Bash(pdftoppm *), Bash(pdftotext *)`. Drop `model` and `tools`.
- Resume folder is configurable: `${RESUME_DIR:-$HOME/Resume}`, resolved by the skill's first step. Users set `RESUME_DIR` under `env` in `~/.claude/settings.json`. The skill file never names a personal path.
- Body: workflow rules unchanged; hard-coded paths become "the resume folder"; subagent wording ("In your final message") adjusted.
- README: skill install path, `RESUME_DIR` docs, note on removing the old agent file.
- Installed copy at `~/.claude/skills/resume-writer/SKILL.md` is byte-identical to the repo file; `~/.claude/agents/resume-writer.md` is removed.
- Owner's machine: `RESUME_DIR` pointed at their own resume folder in `~/.claude/settings.json` (merged, not overwritten).
- `Playground/.claude/CLAUDE.md`: "subagent" → "skill", path updated.
- Commit in `resume-writer-agent`; no push.

## Non-goals
No changes to the workflow rules, templates, or `Resume/` files.

## Verification
In a fresh session, "create a resume for this job position" + a sample posting loads the skill, and its first step prints the configured folder.
