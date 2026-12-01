# Requirements Traceability Matrix (RTM)

This matrix maps high-level functional requirements of the e-commerce application to their corresponding Test Case IDs to ensure 100% requirement coverage.

| Requirement ID | Module | Requirement Description | Mapped Test Case IDs | Coverage Status |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-01** | Authentication | Users can register a new account, receive validation on duplicate emails, log in/out, and delete their account. | `TC-AUTH-01`, `TC-AUTH-02`, `TC-AUTH-03`, `TC-AUTH-04`, `TC-AUTH-05`, `TC-AUTH-06`, `TC-AUTH-07` | Covered (7 cases) |
| **REQ-02** | Product Discovery | Users can view all products, inspect product details, search by keyword, and filter by category or brand. | `TC-PROD-01`, `TC-PROD-02`, `TC-PROD-03`, `TC-PROD-04`, `TC-PROD-05`, `TC-PROD-06` | Covered (6 cases) |
| **REQ-03** | Shopping Cart | Users can add products, set/update quantities, remove items, view accurate totals, and retain cart items after login. | `TC-CART-01`, `TC-CART-02`, `TC-CART-03`, `TC-CART-04`, `TC-CART-05`, `TC-CART-06`, `TC-CART-07` | Covered (7 cases) |
| **REQ-04** | Checkout | Guest users are prompted to register/login; logged-in users can review delivery/billing addresses and order summary. | `TC-CHK-01`, `TC-CHK-02`, `TC-CHK-03`, `TC-CHK-04` | Covered (4 cases) |
| **REQ-05** | Payment & Invoice | Users can submit dummy payment details, receive validation on empty fields, confirm order, and download invoice. | `TC-CHK-05`, `TC-CHK-06`, `TC-CHK-07` | Covered (3 cases) |
| **REQ-06** | Product Reviews | Users can submit a review with name, email, and review text on a product detail page. | `TC-MISC-01`, `TC-MISC-02` | Covered (2 cases) |
| **REQ-07** | Contact & Subscription | Users can submit the Contact Us form (with attachment) and subscribe to the newsletter from home/cart pages. | `TC-MISC-03`, `TC-MISC-04`, `TC-MISC-05`, `TC-MISC-06` | Covered (4 cases) |
| **REQ-08** | UI & Responsiveness | Navigation, scroll-to-top button, and responsive layout work cleanly across desktop and mobile viewports. | `TC-MISC-07`, `TC-MISC-08` | Covered (2 cases) |

**Total Requirements:** 8  
**Total Test Cases Mapped:** 35  
**Requirement Coverage:** 100%
