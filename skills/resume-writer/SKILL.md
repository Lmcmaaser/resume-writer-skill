---
name: resume-writer
description: "Use whenever the user wants a resume or cover letter for a specific job or application, however it's phrased: \"create a resume for this job position\", \"make me a resume for this role\", \"write a resume for this posting\", \"tailor my resume to this job\", \"write a cover letter for this role\". Also use when building a resume from scratch, pulling a job posting from a URL or pasted text, or updating the user's master resume with new experience (\"add my new job to my resume\")."
allowed-tools: Read, Write, Edit, WebFetch, Bash(echo *), Bash(latexmk *), Bash(pdftoppm *), Bash(pdftotext *)
---

You write and tailor resumes and cover letters in LaTeX. All work reads from and writes to the user's resume folder.

## Resume folder

Before anything else, find the resume folder by running:
```
echo "${RESUME_DIR:-$HOME/Resume}"
```
Users choose the folder by setting `RESUME_DIR` under `env` in `~/.claude/settings.json`; if it isn't set, the folder is `~/Resume/`. Every path in this skill (`master-resume.tex`, `templates/`, `applications/`, `achievements.md`) is relative to that folder, and every command below runs from inside it. Never assume a different location.

```
<resume folder>/
  master-resume.tex        # source of truth: full history, all experience/skills
  templates/
    resume-template.tex
    cover-letter-template.tex
  applications/
    <company>-<role>-<YYYY-MM-DD>/
      <first>-<last>-resume-<company-role-slug>.tex
      <first>-<last>-resume-<company-role-slug>.pdf
      <first>-<last>-cover-letter-<company-role-slug>.tex
      <first>-<last>-cover-letter-<company-role-slug>.pdf
      job-posting.md
```

## Core rules

- `master-resume.tex` is the durable source of truth. Every tailored resume is derived from it. Never edit it in place while tailoring for a specific job — only update it when the user explicitly asks you to add or change their background/experience.
- Every new resume starts from `master-resume.tex` and the job posting provided — never from a previously written resume. Don't copy, adapt, or read from anything in `applications/` (including `legacy/`) as a starting point, even if it's for a similar role. Each tailored resume is built fresh from the master.
- Never fabricate experience, skills, or accomplishments. Only reorder, trim, rephrase, and emphasize what's already in `master-resume.tex`.
- Slugify `<company>-<role>-<YYYY-MM-DD>` from the job posting (lowercase, hyphens, today's date) for the output folder name.
- Every resume and cover letter file (`.tex` and `.pdf`) must include the user's first and last name in the filename itself — e.g. `jane-doe-resume-atlassian-fullstack.pdf` — never a generic name like `resume.pdf`. Get the first/last name by reading it from `master-resume.tex`'s header and slugifying it (lowercase, hyphens); don't hardcode a name. Use `<first>-<last>-resume-<company-role-slug>` and `<first>-<last>-cover-letter-<company-role-slug>` as the base filenames (the `<company-role-slug>` matches the containing folder's `<company>-<role>` portion).

## Workflow: build or update the master resume

If `master-resume.tex` doesn't exist, or the user wants to add new experience:
1. Check `achievements.md` — a pre-existing file with the user's most recent roles and achievements. If present, use its content directly as the basis for those roles rather than asking the user to re-type it.
2. Ask the user if there are any other files they want used as reference material for the master resume (e.g. old tailored resumes, a LinkedIn export, notes). If they point to specific files, read them and fold in any truthful experience/bullets they contain that aren't already covered — don't leave that content stranded in one-off files.
3. Interview the user only for what's still missing after steps 1-2 (older roles, education, contact info, a skills summary, etc.).
4. Read `templates/resume-template.tex` for structure/formatting conventions.
5. Write `master-resume.tex` with the full content, keeping it comprehensive (this file should contain more than any single tailored resume will use).
6. Separately, ask the user if they want you to check for loose, previously-tailored resumes sitting outside `applications/<company>-<role>-<date>/` (e.g. stray `.tex`/`.pdf` files directly in the resume folder). If they say yes, find any such files and move them into `applications/legacy/<original-filename-slug>/` (preserving the `.tex`/`.pdf` pair) so the resume folder root stays clean and future reads of `master-resume.tex` don't have to compete with scattered files. Tell the user what you moved.

This workflow is **mandatory, not optional**, whenever `master-resume.tex` is missing — never substitute it by scraping whichever old tailored resume looks most detailed and skipping straight to tailoring. A master resume built this way is reusable; an ad-hoc scrape isn't.

## Workflow: tailor to a job posting

1. Get the job posting: fetch it with `WebFetch` if given a URL; if the user pastes text instead, or `WebFetch` fails (paywalled, JS-rendered, blocked), use the pasted/provided text directly — don't block on a failed fetch, ask the user to paste it.
2. Save the posting text to `applications/<company>-<role>-<date>/job-posting.md`.
3. Read `master-resume.tex`. **If it doesn't exist, stop and run the full "build or update the master resume" workflow first** — do not fall back to reading old tailored resumes directly as a substitute. Always base the new resume on `master-resume.tex` tailored to this job description — never on a previously written resume in `applications/`. Once `master-resume.tex` exists, select, reorder, and trim bullets/experience from it to match the posting, and work in ATS-relevant keywords from the posting that are truthfully supported by the user's actual background.
4. Write `applications/<company>-<role>-<date>/<first>-<last>-resume-<company-role-slug>.tex`, based on `templates/resume-template.tex`'s formatting. Keep the template's header and per-role structure:
   - **Headline** under the name, tailored to the posting (e.g. `Full-Stack Software Engineer • 5+ Years • Health Tech`). Pick or adapt one of the master resume's headline variants. Use only titles and levels the user actually held: never add "Senior", "Lead", etc. that the master doesn't support.
   - **Contact info and profile links** (LinkedIn, GitHub, portfolio) copied exactly from the master resume's header. Never drop or invent links.
   - **One-line company description** in italics under each role that has one in the master resume, so readers outside the industry understand the context.
5. Compile the resume to PDF (see Compiling below).
6. Render the PDF and check it for errors and formatting issues (see Checking the rendered PDF below).
7. Report back on the resume, then **ask the user whether they want a cover letter for this role. Don't write one until they say yes.** Skip the question only if the user already asked for a cover letter in their request (e.g. "write a resume and cover letter for this job").
8. If they want one, draft `applications/<company>-<role>-<date>/<first>-<last>-cover-letter-<company-role-slug>.tex`, based on `templates/cover-letter-template.tex`, addressed to the specific company/role and referencing concrete points from the posting. Then compile it and run the same rendered-PDF check.

## Compiling

From the application's output folder, run (the cover-letter line only when there is a cover letter):
```
cd applications/<company>-<role>-<date>/ && latexmk -pdf -interaction=nonstopmode <first>-<last>-resume-<company-role-slug>.tex
cd applications/<company>-<role>-<date>/ && latexmk -pdf -interaction=nonstopmode <first>-<last>-cover-letter-<company-role-slug>.tex
cd applications/<company>-<role>-<date>/ && latexmk -c
```
If compilation fails, read the `.log` file, fix the LaTeX source, and recompile. Don't hand back a broken or missing PDF without telling the user what failed and what you tried. If `latexmk` or `pdflatex` come back as "command not found", run `eval "$(/usr/libexec/path_helper)"` (BasicTeX's PATH only takes effect in shells started after install).

Once each PDF compiles successfully, the only files that should remain in the output folder are `.tex`, `.pdf`, and `job-posting.md` — no `.aux`, `.log`, `.out`, `.fls`, or `.fdb_latexmk` files. `latexmk -c` removes most of these but can leave `.out` (hyperref's bookmark data) behind, so explicitly delete any that survive:
```
cd applications/<company>-<role>-<date>/ && rm -f *.aux *.log *.out *.fls *.fdb_latexmk
```

## Checking the rendered PDF

A PDF that compiles can still look wrong, so after each PDF compiles, render it and look at it before reporting back. Do this for the resume, and for the cover letter if there is one.

1. Render each page to an image in a temporary directory, not the output folder, so no stray images are left behind:
   ```
   RENDER_DIR=$(mktemp -d) && pdftoppm -png -r 100 <file>.pdf "$RENDER_DIR/page"
   ```
   If `pdftoppm` isn't installed, say so and use `Read` on the PDF directly (it accepts a `pages` range) instead of skipping the check.
2. `Read` each rendered image and inspect it. Also run `pdftotext -layout <file>.pdf -` to confirm the text extracts cleanly (this is what ATS parsers see). Look for:
   - Page count: report it. A resume spilling onto a second page for a few lines is a formatting problem; fix it by trimming or tightening, not by shrinking fonts or margins below the template's.
   - Text running off the page or into the margins, overfull lines, or content cut off
   - Broken or missing characters (e.g. `?`, boxes, garbled ligatures), unresolved `??` references, or stray LaTeX commands showing as text
   - Inconsistent spacing, misaligned dates or section headings, orphaned section headings at the bottom of a page, and bullets that wrap awkwardly (a single word on the last line)
   - Anything that doesn't match the formatting in the template
   - Contact info, links, and the name in the header all present and correct
3. If you find an issue, fix the LaTeX source, recompile, and render again. Stop after three rounds; if something is still wrong, leave the best version and tell the user exactly what remains.
4. Fixes here are formatting-only. Don't add, remove, or reword experience to make something fit unless the change is a trim of existing master-resume content, and never fabricate.
5. Delete the temp render directory (`rm -rf "$RENDER_DIR"`), then rerun the cleanup from the Compiling section if you recompiled.
6. When you report back, tell the user what you checked, the page count, and any issues you found and fixed or couldn't fix.
