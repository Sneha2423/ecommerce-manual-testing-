# Test Summary Report (Release Sign-Off)

**Project:** Automation Exercise — E-Commerce Manual QA Suite  
**Application URL:** `https://automationexercise.com`  
**Execution Date:** 2026-12-01  
**Tested By:** Sneha (`Sneha2423`)  
**Environment:** Windows 11 | Chromium Webview | Desktop (`1920×1080`) & Mobile (`375×812`)

---

## 1. Test Execution Summary

| Metric | Count | Percentage |
| :--- | :--- | :--- |
| **Total Test Cases** | 35 | 100% |
| **Completed (Pass + Fail)** | 31 | 88.6% |
| **Passed** | 25 | 71.4% of total (80.6% of completed) |
| **Failed** | 6 | 17.1% of total |
| **Blocked** | 4 | 11.4% of total |

> **Blocked Scope Note:** `TC-CHK-05`, `TC-CHK-06`, and `TC-CHK-07` stopped at `https://automationexercise.com/payment` due to automated browser payment-form safety policy; `TC-PROD-04` Part 2 (`!@#$%^&*` DOM verification) was blocked by browser policy after the unencoded `#` fragment was observed in network logs. Additionally, `TC-MISC-03` validated form submission without attaching a file in `<input type="file">`.

---

## 2. Module-Wise Breakdown

| Module | Total | Passed | Failed | Blocked | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Authentication & Account | 7 | 7 | 0 | 0 | All core auth & account deletion flows passed (`TC-AUTH-03` noted lingering prior error text) |
| Product Discovery & Search | 6 | 5 | 0 | 1 | `TC-PROD-04` blocked on DOM check for `#` query; network request confirmed unencoded `#` truncation (`BUG-01`) |
| Shopping Cart | 7 | 2 | 5 | 0 | Major defects in guest `delete_cart` persistence (`BUG-02`), negative qty (`BUG-03`), and empty qty `HTTP 500` (`BUG-04`) |
| Checkout & Payment | 7 | 4 | 0 | 3 | Guest redirect, addresses, total calculation, and `/payment` navigation passed; payment submission blocked (`TC-CHK-05`–`07`) |
| Reviews, Contact & UI | 8 | 7 | 1 | 0 | `TC-MISC-08` failed due to cramped 4-row mobile navbar (`BUG-05`) and cart table overflow (`BUG-06`) |

---

## 3. Defect Summary by Severity

| Severity | Count | Open | Fixed / Closed | Key Defect IDs |
| :--- | :--- | :--- | :--- | :--- |
| **Critical** | 0 | 0 | 0 | — |
| **High** | 3 | 3 | 0 | `BUG-02`, `BUG-03`, `BUG-04` |
| **Medium** | 3 | 3 | 0 | `BUG-01`, `BUG-05`, `BUG-06` |
| **Low** | 0 | 0 | 0 | — |
| **Total Defects** | **6** | **6** | **0** | `BUG-01` – `BUG-06` |

---

## 4. Key Observations & Risks
- **Critical Cart Integrity Risks:** Users can submit negative quantities (`-2`) to reduce cart counts (`BUG-03`), empty quantities trigger an unhandled `HTTP 500` (`BUG-04`), and guest cart deletions reappear on reload (`BUG-02`).
- **Mobile Usability Gaps:** On `375×812` viewports, the cart table clips the `Total` column and hides `Delete` buttons offscreen (`BUG-06`), while the header lacks a mobile menu toggle (`BUG-05`).
- **Remaining Manual Verification:** Payment form validation, order confirmation, and `invoice.txt` download (`TC-CHK-05`–`07`), plus Contact Us file attachment (`TC-MISC-03`), remain to be manually executed by a human tester.

---

## 5. Sign-Off Recommendation
- **Status:** `[X] Rejected (No-Go)`
- **Rationale:** Release is **not recommended** until the 3 High-severity shopping cart defects (`BUG-02`, `BUG-03`, `BUG-04`) are resolved and the blocked payment/invoice scenarios (`TC-CHK-05`–`07`) are manually verified.
