---
name: tailor-resume
description: Tailor a truthful ATS-friendly resume for a specific job description using a private candidate profile, role positioning notes, and an optional LaTeX template.
---

# Tailor Resume

This skill helps create truthful, ATS-friendly resume drafts for specific job descriptions.
It is designed to work with a private local candidate database. Do not commit real personal
information to a public repository.

## Configuration

Use these defaults unless the user provides different files:

```text
MASTER_RESUME: ask for the latest master resume if not provided
CANDIDATE_PROFILE: references/candidate-profile.md
ROLE_PROFILES: references/role-profiles.md
TEMPLATE: assets/resume-template.tex
OUTPUT_DIR: output/resumes
LATEX_BUILD_COMMAND: latexmk -xelatex -interaction=nonstopmode -halt-on-error
```

For a public template repository, provide only sample files:

```text
references/candidate-profile.sample.md
references/role-profiles.sample.md
examples/master-resume.sample.md
examples/job-description.sample.md
```

## Workflow

1. Read the master resume and candidate profile. Extract only verifiable facts:
   education, internships, projects, skills, languages, awards, and publications.
2. Analyze the job description. Identify:
   - target role family
   - required skills
   - preferred skills
   - graduate or years-of-experience eligibility
   - domain keywords
   - evidence the candidate can truthfully show
3. Select a positioning from `references/role-profiles.md`.
4. Tailor content without inventing experience:
   - rewrite the summary for the target role
   - move the most relevant education, internship, and project bullets upward
   - translate technical projects into business, data, system, or client-facing impact
   - use job-description language where it truthfully matches the candidate's experience
   - mark missing skills as learning focus only when helpful
5. Keep the candidate's level accurate. Do not overclaim seniority, professional ownership,
   domain expertise, or production responsibility.
6. Generate an ATS-friendly resume:
   - plain single-column layout
   - no photo, icon, DOB, full residential address, or complex table layout
   - consistent dates and role titles
   - action/result bullets, not duty lists
   - one page preferred; two pages only when requested or genuinely necessary
7. If creating a PDF, generate `.tex` from `assets/resume-template.tex`, compile with
   `LATEX_BUILD_COMMAND <file>.tex` when available, and review extracted text or
   rendered output. If compilation is unavailable, provide the `.tex` or Markdown draft
   and explain the missing tool.

## LaTeX/PDF Output Rule

For any LaTeX-format resume output, use TeX Live with `latexmk` as the final build path:

```bash
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

Prefer `xelatex` because resume artifacts may include Unicode, Chinese names, or modern
system fonts. Rely on `latexmk` for reruns and auxiliary-file handling. Do not fall back
to `pdflatex` unless the user explicitly asks for it or `xelatex` is unavailable and the
source is ASCII-only.

## Truth Rules

- Preserve facts from the master resume and candidate profile.
- Never invent employers, degrees, awards, publications, certifications, languages, tools,
  production ownership, or domain experience.
- Use cautious wording for weak or developing skills:
  - `basic exposure to ...`
  - `AI-assisted project development`
  - `currently building ... skills`
  - `familiar with ... through coursework or personal projects`
- Prefer "exposure to", "basic understanding of", or "interest in" when the candidate has
  not performed the work professionally.

## Output

For each job description, produce:

1. A brief match analysis:
   - best-fit role family
   - top matched keywords
   - missing or weak requirements
   - recommended resume angle
2. A tailored resume draft.
3. A short list of interview risks: claims the candidate must be ready to explain.
4. Optional: a LaTeX/PDF artifact in `OUTPUT_DIR` when requested.

## References

- Copy `references/candidate-profile.sample.md` to `references/candidate-profile.md`
  and fill it locally.
- Copy `references/role-profiles.sample.md` to `references/role-profiles.md`
  and customize it locally.
- Keep real private files out of Git. The provided `.gitignore` already excludes them.
