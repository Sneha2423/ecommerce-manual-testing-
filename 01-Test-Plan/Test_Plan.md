# Test Plan — E-Commerce Web Application

**Project Name:** Automation Exercise — Manual QA Suite  
**System Under Test (SUT):** `https://automationexercise.com`  
**Document Version:** 1.0  
**Prepared By:** Sneha (`Sneha2423`)  
**Date:** 2026-12-01

---

## 1. Objective
Verify that all core and secondary user flows of the e-commerce web application function accurately according to expected user behavior, handle invalid inputs gracefully, calculate cart and checkout totals accurately, and render cleanly across desktop and mobile viewports.

---

## 2. Scope

### 2.1 In-Scope Features
- **Authentication & Account Management:** Sign-up, duplicate email validation, login, logout, invalid login handling, and account deletion.
- **Product Catalog & Discovery:** Home/Products page browsing, Product Details view, keyword search, Category filtering, and Brand filtering.
- **Shopping Cart:** Add to cart (from catalog and detail page), quantity updates, price × quantity line totals, item removal, and cart persistence across login.
- **Checkout & Dummy Payment:** Guest checkout prompt, registered user checkout, address verification, order comment, card payment form validation, order confirmation, and invoice download.
- **Secondary Modules:** Product reviews, Contact Us form (with file upload), Newsletter subscription, and UI/responsive navigation.

### 2.2 Out-of-Scope Features
- Real payment gateway settlement (application uses dummy payment inputs).
- Automated performance/load testing (e.g., JMeter) and security penetration testing.
- Backend database schema verification and API contract testing (covered separately if needed).

---

## 3. Test Strategy & Techniques
- **Functional Testing:** End-to-end validation of positive happy paths and negative error-handling paths.
- **Equivalence Partitioning & Boundary Value Analysis (BVA):** Testing quantities (`0`, `-1`, `1`, large integers), empty/whitespace inputs, and invalid email/card formats.
- **Exploratory Testing:** Unscripted sessions focusing on session timeouts, rapid multi-clicks on "Add to Cart", browser Back button during checkout, and layout overflow on mobile.
- **Cross-Browser & Responsive Testing:** Verifying layout and functionality across major browsers and screen sizes.

---

## 4. Test Environment Matrix

| Component | Target Configuration |
| :--- | :--- |
| **Operating System** | Windows 11 / macOS / Android or iOS (via DevTools or physical device) |
| **Browsers** | Google Chrome (Latest), Microsoft Edge / Mozilla Firefox (Latest) |
| **Viewports** | Desktop (`1920×1080`), Tablet (`768×1024`), Mobile (`375×812`) |
| **Network** | Standard Broadband + Throttled 3G (Chrome DevTools) for slow-load checks |

---

## 5. Entry & Exit Criteria

### 5.1 Entry Criteria
- Test URL (`https://automationexercise.com`) is reachable and stable.
- Test Plan, RTM, and Test Cases (`TC-AUTH-01` through `TC-MISC-08`) are reviewed and finalized.
- Disposable test email accounts and dummy payment data are prepared.

### 5.2 Exit Criteria
- 100% of planned test cases (`35/35`) are executed.
- All Critical and High-severity defects are documented with reproduction steps and visual evidence.
- Test Summary Report is completed with a clear Go/No-Go sign-off recommendation.

---

## 6. Risks & Mitigation

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Third-party ads/popups on demo site intercept clicks | Medium | Document ad-overlay behavior if it blocks UI elements; refresh/dismiss overlays and note environment impact. |
| Test account collision if reusing static emails | Low | Use unique timestamped emails (e.g., `qa.user+20261201@example.com`) and clean up via Delete Account. |
| Network latency causing false failures | Low | Re-verify slow responses once before logging as a performance/functional defect. |

---

## 7. Deliverables
1. Test Plan (`01-Test-Plan/Test_Plan.md`)
2. Requirements Traceability Matrix (`02-Requirements-Traceability-Matrix/RTM.md`)
3. Test Case Suite (`03-Test-Cases/Test_Cases.csv` and `Test_Cases.md`)
4. Defect Log & Bug Reports (`04-Bug-Reports/Bug_Report_Log.md`)
5. Test Execution Evidence (`06-Evidence/`)
6. Test Summary Report (`05-Test-Summary-Report/Test_Summary_Report.md`)
