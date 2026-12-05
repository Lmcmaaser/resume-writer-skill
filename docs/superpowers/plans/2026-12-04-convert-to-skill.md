# Convert resume-writer to a Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the resume-writer subagent with an auto-triggering skill whose resume folder is configurable.

**Architecture:** One `SKILL.md` (markdown + YAML frontmatter) in the repo, copied byte-for-byte to `~/.claude/skills/resume-writer/`. The folder comes from `RESUME_DIR` (fallback `~/Resume`), set per user via `env` in `~/.claude/settings.json`.

**Tech Stack:** Claude Code skills, YAML frontmatter, git.

**Spec:** `docs/superpowers/specs/2026-12-04-convert-to-skill-design.md`

## Global Constraints
- The skill file must not contain `Playground` or any personal path.
- Workflow rules (never fabricate, master-resume source of truth, filename rules, compile/render check) keep their meaning.
- No push to any remote.

## Review Focus
1. `RESUME_DIR` unset → the skill must use `~/Resume`, not error. (Task 1 check: the resolve command prints `$HOME/Resume` with the var unset.)
2. Frontmatter description containing quotes/colons → YAML must still parse (past bug: commit 2da93e7). (Task 1 check: YAML parse.)
3. Leftover hard-coded `~/Resume/` paths in the body would bypass the setting. (Task 1 check: grep.)
4. Old agent file still installed → two competing definitions. (Task 2 check.)
5. Overwriting existing keys in `settings.json`. (Task 2 check: other keys preserved.)

---

### Task 1: Repo skill file + README

**Files:**
- Move: `agents/resume-writer.md` → `skills/resume-writer/SKILL.md`
- Modify: `README.md`

- [ ] Step 1: `git mv`, rewrite frontmatter per spec, add "Resume folder" section as the first step, replace `~/Resume/` paths, fix subagent wording.
- [ ] Step 2: Verify:
  - `ruby -ryaml -e 'puts YAML.load(File.read(ARGV[0]).split(/^---$/)[1]).keys'` prints `name, description, allowed-tools`
  - `grep -n '~/Resume\|Playground\|subagent\|final message' skills/resume-writer/SKILL.md` matches only the fallback definition
  - `env -u RESUME_DIR bash -c 'echo "${RESUME_DIR:-$HOME/Resume}"'` prints `$HOME/Resume`
- [ ] Step 3: Update README (skill wording, install path, `RESUME_DIR` snippet, removal note); `grep -n 'agents/' README.md` matches only the removal note.
- [ ] Step 4: Commit.

### Task 2: Install locally

**Files:** `~/.claude/skills/resume-writer/SKILL.md` (create), `~/.claude/agents/resume-writer.md` (delete), `~/.claude/settings.json` (merge `env.RESUME_DIR`), `Playground/.claude/CLAUDE.md` (lines 16, 71).

- [ ] Step 1: Copy the skill file; `cmp` against the repo file passes.
- [ ] Step 2: Remove the old agent file; `ls ~/.claude/agents/resume-writer.md` fails.
- [ ] Step 3: Merge env with `jq`; `jq .env.RESUME_DIR` prints the Playground path and `jq 'keys'` still lists model, enabledPlugins, effortLevel, modelSettings, theme.
- [ ] Step 4: Update CLAUDE.md lines 16 and 71.
- [ ] Step 5: User runs the fresh-session check from the spec.
