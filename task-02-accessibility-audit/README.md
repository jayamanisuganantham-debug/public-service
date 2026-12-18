# Task 02 — Accessibility Baseline & Repository Architecture Audit

**Student:** suganantham J  
**Internship:** Full Stack Web Development  
**Audit target:** [National Portal of India](https://www.india.gov.in/)  
**Audit date:** 18 December 2026

## What is in this repository

- `docs/accessibility-audit.md` — five accessibility findings, evidence, priority, and fixes.
- `docs/audit-worksheet.csv` — the same findings in worksheet form.
- `docs/architecture.md` — system boundaries, project tree, setup, and the first feature slice.
- `client/`, `server/`, `docs/`, and `tests/` — a monorepo-style project skeleton.
- `docs/evidence/` — session notes and the final evidence checklist.

## Important evidence note

The audit findings in this repository are based on a live inspection of the target page. The portal was showing a maintenance notice during the inspection, so the audit is limited to the accessible public home page visible at that time.

Before submitting, add these two honest screenshots to `docs/screenshots/`:

1. `lighthouse-accessibility.png` — Chrome Lighthouse Accessibility report for the target URL.
2. `keyboard-focus.png` — a visible keyboard-focus state after pressing `Tab` on the target page.

Do not invent a Lighthouse score. This is the only remaining evidence capture; the repository content and skeleton are ready.

## Project structure

```text
task-02-accessibility-audit/
├── client/                  # browser interface foundation
│   └── index.html
├── server/                  # future API boundary
│   └── README.md
├── docs/                    # research and decisions
│   ├── accessibility-audit.md
│   ├── architecture.md
│   ├── audit-worksheet.csv
│   ├── evidence/
│   └── screenshots/
├── tests/                   # future automated and manual tests
│   └── README.md
└── README.md
```

## Local setup

No installation is needed for this Task 02 starter.

1. Download or clone the repository.
2. Open the folder in VS Code.
3. Open `client/index.html` in a browser, or use the Live Server extension.
4. Read the audit and architecture documents in `docs/`.

## First vertical feature slice

The next project step is an accessible **Service Finder**. A visitor selects a public-service category, sees matching service cards, and can open an official service link. This gives a small end-to-end path that later Tasks 3–6 can expand with semantic HTML, responsive CSS, JavaScript, API data, tests, and deployment.

## Submission

Create a **public** GitHub repository, upload this folder, add the two screenshots above, and submit the repository URL in RabTech Task 02.
