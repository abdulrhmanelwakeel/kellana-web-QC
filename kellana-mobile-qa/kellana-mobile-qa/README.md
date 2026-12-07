# Kellana — Mobile Application QA

![Type](https://img.shields.io/badge/QA-Manual%20Testing-blue)
![Test%20Cases](https://img.shields.io/badge/Test%20Cases-166-success)
![Defects](https://img.shields.io/badge/Defects%20Logged-31-critical)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-lightgrey)
![Traceability](https://img.shields.io/badge/Traceability-Matrix%20included-informational)

Manual QA deliverables for the **Kellana Association mobile app** (Android & iOS) — the
mobile companion to the bilingual (primarily Arabic / RTL) Kellana platform. This
repository contains the mobile test-case suite with a requirements traceability matrix,
the defect log, and the requirements specification.

> **Tester:** Abdulrhman Elwakeel · **Discipline:** Functional & non-functional testing,
> cross-platform (Android/iOS), compatibility, and RTL/localization testing ·
> **Deliverables:** test design, traceability, execution, defect reporting, retesting & regression.

---

## Project under test

The Kellana mobile app delivers the association's public content and client
self-service on **Android and iOS**. Testing spanned installation/compatibility,
navigation, content, and the full client request lifecycle. Key areas exercised:

- **Installation & compatibility** — fresh install, update, offline launch, forced
  termination, screen sizes, display cutouts / safe areas (notch & Dynamic Island)
- **Authentication & password recovery** — login, OTP reset flow, resend timer, rate limiting
- **Navigation** — sidebar, native back / swipe-back gestures, deep navigation hierarchy
- **Content** — homepage carousels, about & governance, media center, programs, PDFs
- **Client requests** — program / membership / volunteer applications, `My Requests`,
  duplicate prevention, form validation
- **Localization** — Arabic RTL layout, Hijri vs Gregorian date filtering

Full requirements are in [`docs/SRS-Kellana.docx`](docs/SRS-Kellana.docx).

---

## Test execution summary

| Metric | Result |
|---|---:|
| Test cases (executed suite) | **166** |
| ✅ Passed | 118 |
| ❌ Failed | 36 |
| ⏸️ Blocked | 8 |
| ⚙️ Out of scope | 3 |
| **Pass rate (executed)** | **~73%** |
| Defects logged | **31** |

The workbook also includes a **requirements traceability matrix**, a **story map**, and
import-setup sheets — each case is tracked across **initial execution → retesting →
regression**, with device, tester and date recorded.

## Coverage by test type

| Test type | Cases |
|---|---:|
| Functional | 115 |
| Non-functional | 51 |

## Coverage by priority

| Priority | Cases |
|---|---:|
| High | 136 |
| Medium | 28 |
| Low | 2 |

---

## Defect summary

31 defects were logged across Android and iOS. Breakdown by severity:

| Severity | Count |
|---|---:|
| 🔴 Critical | 1 |
| 🟠 High | 13 |
| 🟡 Medium | 14 |
| ⚪ Low | 3 |

Status: 28 New · 3 Closed (verified fixed).

A GitHub-readable defect list — with reproduction detail for the top issues — is in
[`reports/bug-report-summary.md`](reports/bug-report-summary.md). The complete log is in
[`bug-reports/Kellana_Mobile_Bug_Report.xlsx`](bug-reports/Kellana_Mobile_Bug_Report.xlsx).

**Examples of high-impact defects found:**

- **Android login rejects a valid registered email** as invalid format (Critical) — blocked authenticated access
- **Forgot Password fails to send the recovery email** on both platforms (Critical/High)
- **OTP requests are not rate-limited** after repeated resends (High, security)
- **Forgot Password link obscured by the iPhone notch / Dynamic Island** (High, safe-area)
- **Submitted program application does not appear in My Requests** (High, data sync)

---

## Repository structure

```
kellana-mobile-qa/
├── README.md                          ← you are here
├── test-cases/
│   └── Kellana_Mobile_Test_Cases.xlsx ← test suite + traceability matrix + story map
├── bug-reports/
│   └── Kellana_Mobile_Bug_Report.xlsx ← full defect log (Android & iOS)
├── reports/
│   └── bug-report-summary.md          ← defect list rendered for GitHub
└── docs/
    └── SRS-Kellana.docx               ← software requirements specification (context)
```

## How to read this repo

1. Start with the **[defect summary](reports/bug-report-summary.md)** — it renders directly here on GitHub.
2. Open **`test-cases/`** for the test design, traceability matrix and execution results (download to view in Excel).
3. Use **`docs/SRS-Kellana.docx`** to see the requirements each case was traced against.

## Tools & environment

- **Test management:** structured Excel suite with traceability matrix, story mapping and execution tracking
- **Defect tracking:** Excel bug log with priority, severity, stage, platform labels and reproduction steps
- **Types performed:** functional · non-functional · compatibility · UI · localization (RTL/Hijri)
- **Platforms:** Android & iOS (incl. notch / Dynamic Island devices), bilingual Arabic (RTL) / English

---

*This repository is a QA portfolio artifact. It documents test design and results for the
Kellana mobile app and contains no application source code or credentials.*
