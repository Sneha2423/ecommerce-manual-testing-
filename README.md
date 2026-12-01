# E-Commerce Web Application — Manual Testing Portfolio Project

A structured, end-to-end **Manual QA Testing Project** executed against a live e-commerce web application (**Automation Exercise** — `https://automationexercise.com`).  
This repository demonstrates industry-standard QA documentation, test design techniques, requirements traceability, real defect reporting with evidence, and release sign-off reporting.

---

## 🎯 Project Objective
Validate the functional correctness, usability, boundary behavior, responsiveness, and end-to-end user journeys of an e-commerce platform—from account registration and product discovery to cart management, checkout, and secondary user flows.

---

## 🌐 System Under Test (SUT)
- **Application:** Automation Exercise (Mock E-Commerce Store)
- **URL:** `https://automationexercise.com`
- **Testing Scope:** Functional Testing, UI/UX Testing, Boundary Value Analysis (BVA), Equivalence Partitioning, Positive/Negative Testing, Responsive Testing (`375×812`), and Exploratory Testing.

---

## 📁 Repository Structure

```text
ecommerce-manual-testing-qa/
├── README.md
├── .gitignore
├── 01-Test-Plan/
│   └── Test_Plan.md
├── 02-Requirements-Traceability-Matrix/
│   └── RTM.md
├── 03-Test-Cases/
│   ├── Test_Cases.csv          # Importable into Excel, Google Sheets, Jira, or TestRail
│   └── Test_Cases.md           # GitHub-friendly Markdown view
├── 04-Bug-Reports/
│   ├── Bug_Report_Template.md
│   └── Bug_Report_Log.md       # 6 real defects logged with reproduction steps & evidence
├── 05-Test-Summary-Report/
│   └── Test_Summary_Report.md  # Executive release sign-off report
└── 06-Evidence/
    ├── README.md
    ├── TC-PROD-06_brand_filter_hm.png
    ├── TC-CHK-04_payment_page.png
    └── BUG-05_BUG-06_mobile_cart_overflow_and_nav.png
```

---

## 🧪 Modules Covered (35 Test Cases)
| Module | Coverage Highlights | Test Case IDs |
| :--- | :--- | :--- |
| **Authentication & Account** | Registration, duplicate email check, login/logout, invalid credentials, account deletion | `TC-AUTH-01` – `TC-AUTH-07` |
| **Product Discovery & Search** | Product list/detail view, keyword search, empty/special-char search, category & brand filters | `TC-PROD-01` – `TC-PROD-06` |
| **Shopping Cart** | Add single/multiple items, quantity updates, boundary (`0`/`-2`), item removal, total calculation | `TC-CART-01` – `TC-CART-07` |
| **Checkout & Payment** | Guest redirect, logged-in checkout, address verification, dummy payment validation, invoice download | `TC-CHK-01` – `TC-CHK-07` |
| **Reviews, Contact & UI** | Product reviews, Contact Us form, newsletter subscription, scroll-up & mobile responsiveness | `TC-MISC-01` – `TC-MISC-08` |

---

## 📊 Execution Summary (Executed: 2026-12-01)
- **Total Test Cases:** 35
- **Completed (Pass + Fail):** 31
- **Passed:** 25 (`80.6%` of completed / `71.4%` of total)
- **Failed:** 6
- **Blocked:** 4 (`TC-CHK-05`–`07` blocked at `/payment` due to automated payment policy; `TC-PROD-04` Part 2 DOM check blocked by browser policy after network truncation capture)
- **Defects Logged:** 6 (`BUG-01` – `BUG-06`, including 3 High-severity cart defects)

---

## 🐞 Key Defects Discovered
1. **`BUG-02` (High):** Guest cart deletion (`GET /delete_cart/<id>`) removes items from the DOM only; deleted items reappear after page reload/navigation.
2. **`BUG-03` (High):** Product detail `Add to cart` accepts `0` and negative quantities (`-2`), decrementing existing cart quantity (`13 → 11`).
3. **`BUG-04` (High):** Submitting an empty quantity (`?quantity=`) after non-numeric input returns **`HTTP 500 Internal Server Error`**.
4. **`BUG-01` (Medium):** Search input fails to URL-encode `#` in `!@#$%^&*`, truncating the query string to `?search=!@`.
5. **`BUG-05` & `BUG-06` (Medium):** On `375×812` mobile viewports, the navbar lacks a hamburger toggle (wrapping into 4 cramped rows) and `#cart_info_table` overflows horizontally, clipping `Total` and hiding `Delete` buttons.

See [`04-Bug-Reports/Bug_Report_Log.md`](04-Bug-Reports/Bug_Report_Log.md) and [`05-Test-Summary-Report/Test_Summary_Report.md`](05-Test-Summary-Report/Test_Summary_Report.md) for full details and screenshots.
