# Resume Auto-Editor

A local command-line tool that reads:

- your base resume
- your past-experience bank
- a job description

Then it creates a tailored resume draft that emphasizes the most relevant,
truthful material. It does not invent experience; it selects and reorganizes
what you give it.

## Quick Start

Create three text or Markdown files:

```text
inputs/resume.md
inputs/experience_bank.md
inputs/job_description.md
```

Run:

```bash
python3 main \
  --resume inputs/resume.md \
  --experience inputs/experience_bank.md \
  --jd inputs/job_description.md \
  --output outputs/tailored_resume.md
```

The generated draft will be written to:

```text
outputs/tailored_resume.md
```

## How To Write Your Experience Bank

Use short bullets with facts you can defend:

```md
- Built a Python automation script that reduced manual resume formatting time by 70%.
- Led a student project with 4 teammates to design a job matching dashboard.
- Used SQL and Tableau to analyze customer churn patterns across 20,000 records.
```

The richer your experience bank is, the better the tailored output becomes.
Include tools, numbers, outcomes, project context, and leadership details.

## Current MVP Features

- Extracts important keywords from the job description.
- Scores your resume and experience bullets against the job description.
- Prioritizes bullets with relevant keywords, action verbs, and measurable impact.
- Produces a Markdown draft with targeted summary, skills, highlights, and notes.
- Runs locally with no external dependencies.

## Suggested Workflow

1. Keep `inputs/resume.md` as your clean master resume.
2. Keep adding raw achievements to `inputs/experience_bank.md`.
3. Paste each target job description into `inputs/job_description.md`.
4. Run the tool and review `outputs/tailored_resume.md`.
5. Manually polish the final version before submitting.

## Roadmap Ideas

- PDF and DOCX resume import.
- Optional LLM rewrite mode.
- One-page length optimization.
- ATS keyword coverage report.
- Export to PDF.
