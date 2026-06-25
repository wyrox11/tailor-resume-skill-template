# Tailor Resume Skill Template

A public-safe Codex skill template for tailoring truthful, ATS-friendly resumes from a
private local candidate profile and role-positioning notes.

This repository intentionally contains only sample data. Do not commit real phone numbers,
email addresses, resumes, personal profiles, job-search notes, generated PDFs, or private
candidate databases.

## What This Skill Does

- Reads a private candidate profile and optional master resume.
- Analyzes a target job description.
- Selects a role-positioning strategy.
- Produces a truthful ATS-friendly resume draft.
- Flags claims the candidate must be ready to explain in interviews.
- Optionally uses a LaTeX template for a clean one-column resume.

## Repository Structure

```text
tailor-resume-skill-template/
  SKILL.md
  README.md
  .gitignore
  agents/
    openai.yaml
  assets/
    resume-template.tex
  examples/
    job-description.sample.md
    master-resume.sample.md
  references/
    candidate-profile.sample.md
    role-profiles.sample.md
```

## Private Files

Create these files locally when using the skill:

```bash
cp references/candidate-profile.sample.md references/candidate-profile.md
cp references/role-profiles.sample.md references/role-profiles.md
```

Then edit:

```text
references/candidate-profile.md
references/role-profiles.md
```

These files are excluded by `.gitignore`.

## Installation

Copy or clone this repository into your Codex skills directory, then customize the private
reference files locally.

Example:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/YOUR_USERNAME/tailor-resume-skill-template.git \
  ~/.codex/skills/tailor-resume
cd ~/.codex/skills/tailor-resume
cp references/candidate-profile.sample.md references/candidate-profile.md
cp references/role-profiles.sample.md references/role-profiles.md
```

## Usage

After filling the private profile, ask Codex:

```text
Use $tailor-resume to tailor my resume for this job description.
```

Then paste the target job description.

## Privacy Rules

- Keep real candidate facts in `references/candidate-profile.md`.
- Keep role-specific private evidence in `references/role-profiles.md`.
- Keep generated resumes under `output/`.
- Do not commit private files or generated PDFs.
- Review every tailored bullet before using it in applications.

## Truth Rules

- Do not invent employers, degrees, awards, languages, certifications, or tools.
- Do not overclaim seniority, production ownership, finance expertise, or domain expertise.
- Use cautious wording for developing skills, such as "basic exposure to" or
  "AI-assisted project development".
- Treat the output as a resume draft, not a source of truth.

## Customization Ideas

- Add role profiles for your target industries.
- Add a local private master resume.
- Replace `assets/resume-template.tex` with your preferred ATS-friendly template.
- Keep a private branch or separate private repository for real personal data.

