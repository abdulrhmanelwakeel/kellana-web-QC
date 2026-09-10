# Kellana — Web Application QA

![Type](https://img.shields.io/badge/QA-Manual%20Testing-blue)
![Test%20Cases](https://img.shields.io/badge/Test%20Cases-474-success)
![Defects](https://img.shields.io/badge/Defects%20Logged-28-critical)
![Pass%20Rate](https://img.shields.io/badge/Pass%20Rate-91%25-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Web%20(Next.js)-black)

Manual QA deliverables for the **Kellana Association web platform** — a bilingual
(primarily Arabic / RTL) website and admin dashboard for a Saudi non-profit. This
repository contains the full test-case suite, the defect log, and the requirements
specification the testing was traced against.

> **Tester:** A. Elwakeel · **Discipline:** Functional, validation, security, UI &
> boundary testing · **Deliverables:** test design, execution, defect reporting,
> retesting & regression.

---

## Project under test

Kellana is a **Next.js 16 / React 19 / MongoDB** platform with a public website and
an admin dashboard. Testing covered the client-facing journeys and the admin CMS /
request-management back office. Key modules exercised:

- **Authentication & registration** — client register/login, admin login, OTP-based
  password reset, email & field validation
- **Programs & applications** — program catalog, dynamic application forms, submission
  and admin review
- **Membership, volunteer & job applications** — forms, uploads, edit-pending, review
- **Request management & threaded messaging** — unified admin inbox, client `my-requests`
- **Content management** — homepage, about & governance, media center, health content,
  partners, newsletter
- **Notifications & email system** — admin alerts, client status alerts, Brevo email delivery

Full requirements are in [`docs/SRS-Kellana.docx`](docs/SRS-Kellana.docx).

---

## Test execution summary

| Metric | Result |
|---|---:|
| Total test cases designed | **474** |
| Executed | 465 |
| ✅ Passed | 425 |
| ❌ Failed | 35 |
| ⏸️ Blocked | 5 |
| **Pass rate (executed)** | **~91%** |
| Defects logged | **28** |

Execution was tracked across three cycles per case — **initial execution → retesting →
regression** — with tester, execution date, device and sprint recorded for each.

## Coverage by test type

| Test type | Cases |
|---|---:|
| Functional | 315 |
| Validation | 56 |
| Security | 36 |
| Non-functional | 34 |
| UI | 25 |
| Boundary | 4 |
| Negative | 2 |

## Coverage by priority

| Priority | Cases |
|---|---:|
| Critical | 166 |
| High | 208 |
| Medium | 92 |
| Low | 6 |

---

## Defect summary

28 defects were logged and reported. Breakdown by severity:

| Severity | Count |
|---|---:|
| 🔴 Critical | 3 |
| 🟠 High | 10 |
| 🟡 Medium | 10 |
| ⚪ Low | 5 |

Sources: Functional Testing (25), Client Feedback (2), Security Testing (1).

A GitHub-readable defect list — with reproduction detail for the top issues — is in
[`reports/bug-report-summary.md`](reports/bug-report-summary.md). The complete log
(all fields, evidence references) is in
[`bug-reports/Kellana_Web_Bug_Report.xlsx`](bug-reports/Kellana_Web_Bug_Report.xlsx).

**Examples of high-impact defects found:**

- **Existing user password exposed on the Edit User page** (High/High, security)
- **Password reset email not sent to registered users** (Critical) — broke account recovery
- **Admin cannot create Client/Admin users from the dashboard** (High) — blocked core admin flow
- **Age field accepts negative values** in program applications (boundary/validation gap)

---

## Repository structure

```
kellana-web-qa/
├── README.md                       ← you are here
├── test-cases/
│   └── Kellana_Web_Test_Cases.xlsx ← 474 cases: steps, expected/actual, execution, retest, regression
├── bug-reports/
│   └── Kellana_Web_Bug_Report.xlsx ← full defect log
├── reports/
│   └── bug-report-summary.md       ← defect list rendered for GitHub
└── docs/
    └── SRS-Kellana.docx            ← software requirements specification (context)
```

## How to read this repo

1. Start with the **[defect summary](reports/bug-report-summary.md)** — it renders directly here on GitHub.
2. Open **`test-cases/`** for the full test design and execution results (download to view in Excel).
3. Use **`docs/SRS-Kellana.docx`** to see the requirements each case was written against.

## Tools & environment

- **Test management:** structured Excel test-case suite (test design, execution, retesting, regression columns)
- **Defect tracking:** Excel bug log with priority, severity, stage, area and reproduction steps
- **Types performed:** functional · validation · security · UI · boundary · negative
- **Platform:** Web (Chrome), bilingual Arabic (RTL) / English

---

*This repository is a QA portfolio artifact. It documents test design and results for the
Kellana web platform and contains no application source code or credentials.*
