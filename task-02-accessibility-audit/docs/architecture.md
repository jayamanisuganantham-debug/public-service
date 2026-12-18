# Architecture Notes

## Product direction

This foundation evolves into **Service Finder**: an accessible web application that helps a visitor discover official public services by category.

## Repository boundaries

| Folder | Responsibility | Must not contain |
|---|---|---|
| `client/` | Semantic HTML, styles, browser JavaScript, and user-facing accessibility behaviour | Server secrets or database credentials |
| `server/` | Future API routes, validation, and service integrations | Browser-only layout code |
| `docs/` | Audit findings, decisions, evidence, and setup instructions | Production secrets |
| `tests/` | Unit, integration, accessibility, and manual test notes | Production application code |

## Project tree

```text
task-02-accessibility-audit/
├── client/
│   └── index.html
├── server/
│   └── README.md
├── docs/
│   ├── accessibility-audit.md
│   ├── architecture.md
│   ├── audit-worksheet.csv
│   ├── evidence/
│   │   ├── audit-session.md
│   │   └── README.md
│   └── screenshots/
│       └── README.md
├── tests/
│   └── README.md
└── README.md
```

## First vertical feature slice

**User goal:** “I want to choose a service category and discover an official service link.”

1. The client shows a labelled category selector.
2. The user chooses a category and activates Search.
3. The client requests matching service records from a future server endpoint.
4. The client renders accessible result cards and announces the number of results.
5. A result opens the official service source in a clearly labelled link.

## Future interface contract

```text
GET /api/services?category=health

200 OK
[
  {
    "id": "health-001",
    "name": "Example health service",
    "summary": "Short plain-language description.",
    "url": "https://example.gov.in/service"
  }
]
```

## Local setup

Task 02 uses plain HTML and needs no installation. Open `client/index.html` in a browser or with VS Code Live Server. Later tasks can introduce a development server and test runner without changing these folder boundaries.
