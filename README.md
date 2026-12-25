# Resume Analyzer

A polished, private, single-file web app that compares a resume with a job description and produces an ATS-readiness score with practical improvement suggestions.

## Features

- Paste resume text and a job description
- Overall resume score with an animated score ring
- Technical keyword match percentage
- Matched and missing keyword chips
- Built-in dictionary covering programming languages, frontend, backend, databases, AI/ML, cloud, DevOps, testing, tools, and workplace skills
- Alias-aware matching for terms such as `Node.js`, `C++`, `C#`, `.NET`, `CI/CD`, `REST APIs`, and `React.js`
- Resume section checks for:
  - Summary
  - Skills
  - Projects
  - Experience
  - Education
  - Certifications and achievements
- Contact and profile checks for email, phone, LinkedIn, GitHub, portfolio/live work, and location
- Impact analysis for:
  - Action verbs
  - Measurable results and metrics
  - Bullet-point usage
  - Weak phrases such as “responsible for” and “worked on”
- Resume length and readability health checks
- Prioritised improvement suggestions
- Sample resume and job description button
- Copyable improvement report
- Dark modern interface
- Mobile-responsive layout
- No external dependencies
- Fully client-side and private: pasted text is never uploaded or stored

## How to use

1. Open `index.html` in a browser.
2. Paste your resume text into the first box.
3. Paste the target job description into the second box.
4. Select **Analyze resume**.
5. Review missing keywords, section checks, impact evidence, and priority improvements.
6. Optionally copy the improvement report.

Use **Try sample data** to explore the app immediately.

## Scoring

The overall score is weighted as follows:

- Technical keyword match: 45%
- Resume sections: 22%
- Impact and evidence: 21%
- Contact and profile links: 12%

The score is guidance, not a guarantee of interview selection. Add only skills and results that you can honestly demonstrate and explain.

## Tech stack

- HTML
- CSS
- Vanilla JavaScript
- No frameworks
- No build step
- No backend
- No external APIs

## Project structure

```text
resume-analyzer/
├── index.html
└── README.md
```

## Privacy

All analysis happens locally in the browser. The app does not send resume or job-description text to a server and does not persist pasted content.
