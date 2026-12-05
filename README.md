# resume-writer

A [Claude Code](https://claude.com/claude-code) skill that writes and tailors resumes and cover letters in LaTeX. It works from a durable master resume and generates job-specific, ATS-aware tailored versions without fabricating experience.

## What it does

- Builds a `master-resume.tex` from your background (interviews you for anything missing, or reads from an existing `achievements.md`)
- Tailors a copy of your resume to a specific job posting (paste text or a URL), reordering/trimming/rephrasing real bullets to match — never inventing experience, skills, or accomplishments
- Offers to draft a matching cover letter (asks first; doesn't write one automatically)
- Compiles both to PDF via `latexmk`/`pdflatex`
- Renders each PDF to images and checks it for errors and formatting issues (page count, overflow, broken characters, spacing), fixing and recompiling as needed

See [`skills/resume-writer/SKILL.md`](skills/resume-writer/SKILL.md) for the full skill definition and workflow rules.

## Install

Copy the skill into your Claude Code skills directory:

```
mkdir -p ~/.claude/skills/resume-writer
cp skills/resume-writer/SKILL.md ~/.claude/skills/resume-writer/SKILL.md
```

Claude Code picks it up in new sessions and uses it automatically when you ask for a resume or cover letter, e.g. "create a resume for this job position" or "tailor my resume to this job posting." You can also run it directly with `/resume-writer`.

**Upgrading from the subagent version:** delete the old agent file so the two don't compete:

```
rm ~/.claude/agents/resume-writer.md
```

### Choosing your resume folder

By default the skill reads and writes `~/Resume/`. To use a different folder, set `RESUME_DIR` in `~/.claude/settings.json`:

```json
{
  "env": {
    "RESUME_DIR": "/absolute/path/to/your/Resume"
  }
}
```

Merge the `env` key into your existing settings, and start a new session for it to take effect.

### Requirements

- A LaTeX distribution with `pdflatex`/`latexmk` on your `PATH` (e.g. [BasicTeX](https://tug.org/mactex/morepackages.html) or [MacTeX](https://tug.org/mactex/) on macOS, TeX Live on Linux)
- `pdftoppm` and `pdftotext` from [Poppler](https://poppler.freedesktop.org/) for the render check (`brew install poppler` on macOS); without them the skill falls back to reading the PDF directly

## Contributing

Issues and PRs welcome — especially around:

- Improving the LaTeX templates
- Better ATS keyword handling
- Support for different resume directory layouts / non-LaTeX output

Please keep the "never fabricate experience" rule intact in any workflow changes — it's the core safety property of this skill.

## License

MIT
