# Test Case Suite (35 Test Cases)

Executed against `https://automationexercise.com` on `2026-12-01` (Synced with [`Test_Cases.csv`](Test_Cases.csv)).

---

## 1. Authentication & Account Management (`TC-AUTH`)

| ID | Title | Priority | Type | Actual Result | Status | Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-AUTH-01` | Register new user with valid details | High | Positive | Redirected to `/account_created` showing `ACCOUNT CREATED!`; Continue logged in as `Logged in as Sneha QA`. | **Pass** | — |
| `TC-AUTH-02` | Register with already existing email | High | Negative | Navigated to `/signup` and displayed red error message `Email Address already exist!`. | **Pass** | — |
| `TC-AUTH-03` | Register with invalid email format | Medium | Negative | Native HTML5 validation blocked submission with tooltip requiring `@`. *(Minor UI note: prior error text remained visible).* | **Pass** | — |
| `TC-AUTH-04` | Login with valid credentials | High | Positive | Logged in successfully and header displayed `Logged in as Sneha QA`. | **Pass** | — |
| `TC-AUTH-05` | Login with incorrect password | High | Negative | Stayed on `/login` and displayed `Your email or password is incorrect!`. | **Pass** | — |
| `TC-AUTH-06` | Logout from authenticated session | Medium | Positive | Session ended, header showed `Signup / Login`, and redirected to `/login`. | **Pass** | — |
| `TC-AUTH-07` | Delete registered user account | Medium | Positive | Navigated to `/delete_account` displaying `ACCOUNT DELETED!`; Continue returned to home logged out. | **Pass** | — |

---

## 2. Product Discovery & Search (`TC-PROD`)

| ID | Title | Priority | Type | Actual Result | Status | Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-PROD-01` | Verify All Products & Product Detail page | High | Positive | `/products` loaded 34 cards; `/product_details/1` showed `Blue Top`, `Women > Tops`, `Rs. 500`, `In Stock`, `New`, `Brand: Polo`. | **Pass** | — |
| `TC-PROD-02` | Search product using valid keyword | High | Positive | Displayed `SEARCHED PRODUCTS` with 14 cards (2 matched via category/metadata rather than title). | **Pass** | — |
| `TC-PROD-03` | Search product using non-existent keyword | Medium | Negative | Navigated to `/products?search=xyz123notfound` rendering `SEARCHED PRODUCTS` with 0 cards and no errors. | **Pass** | — |
| `TC-PROD-04` | Search with empty input or special chars | Medium | Boundary | Empty search returned all 34 cards. `!@#$%^&*` sent unencoded `GET /products?search=!@` (truncated at `#`) in network logs; DOM capture blocked by browser policy. | **Blocked** | `BUG-01` |
| `TC-PROD-05` | Filter products by Category & Sub-category | Medium | Positive | `Women > Dress` loaded 3 items (`/category_products/1`); `Men > Tshirts` loaded 6 items (`/category_products/3`). | **Pass** | — |
| `TC-PROD-06` | Filter products by Brand | Medium | Positive | `Polo` loaded 6 items (`/brand_products/Polo`); `H&M` loaded 5 items (`/brand_products/H&M`). | **Pass** | — |

---

## 3. Shopping Cart (`TC-CART`)

| ID | Title | Priority | Type | Actual Result | Status | Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CART-01` | Add multiple products to cart | High | Positive | Both `Blue Top` (`Rs. 500`, Qty `1`) and `Men Tshirt` (`Rs. 400`, Qty `1`) appeared in `/view_cart` with accurate totals. | **Pass** | — |
| `TC-CART-02` | Add product with quantity `4` from detail page | High | Positive | Added Qty `4`, but due to `BUG-02` (guest `delete_cart` items persisting), cart accumulated `Blue Top` to Qty `13` (`Rs. 6500`) instead of isolated Qty `4`. | **Fail** | `BUG-02` |
| `TC-CART-03` | Attempt to add quantity `0` or `-2` | High | Boundary | AJAX bypassed `min="1"`. `0` showed `'Added!'` modal; `-2` showed `'Added!'` and **decremented** `Blue Top` in cart from `13` to `11` (`Rs. 5500`). | **Fail** | `BUG-03` |
| `TC-CART-04` | Attempt non-numeric input in quantity | Medium | Negative | Browser blocked `'abc'` leaving `#quantity` empty; clicking Add sent `GET /add_to_cart/1?quantity=` returning **`HTTP 500`**. | **Fail** | `BUG-04` |
| `TC-CART-05` | Remove product from shopping cart | High | Positive | Row removed in DOM via `GET /delete_cart/1` (`HTTP 200`, no `Set-Cookie`), but `Blue Top` reappeared after reload/revisit. | **Fail** | `BUG-02` |
| `TC-CART-06` | Verify empty cart state | Medium | Positive | Empty cart message appeared in DOM initially, but reloading `/view_cart` restored both items. | **Fail** | `BUG-02` |
| `TC-CART-07` | Verify cart persistence after login | High | Functional | Guest cart items persisted after logging in (`Blue Top` Qty `11` `Rs. 5500` and `Men Tshirt` Qty `1` `Rs. 400`). | **Pass** | — |

---

## 4. Checkout & Payment (`TC-CHK`)

| ID | Title | Priority | Type | Actual Result | Status | Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-CHK-01` | Guest checkout prompts login/registration | High | Negative | Opened `#checkoutModal` prompting `Register / Login account to proceed on checkout.`. | **Pass** | — |
| `TC-CHK-02` | Verify delivery & billing addresses | High | Positive | Navigated to `/checkout`; both Delivery and Billing addresses matched registration details (`. Sneha QA`, `123 Test St`, `Pune MH 411001`). | **Pass** | — |
| `TC-CHK-03` | Verify order Total Amount calculation | High | Functional | Row totals `Rs. 5500` + `Rs. 400` = `Rs. 5900` matched `Total Amount` (`Rs. 5900`). | **Pass** | — |
| `TC-CHK-04` | Add order comment and proceed to Payment | Medium | Positive | Entered comment and clicked `Place Order`; navigated to `/payment`. | **Pass** | — |
| `TC-CHK-05` | Submit empty payment form | High | Negative | Stopped at `/payment` due to automated browser payment-form safety policy. | **Blocked** | — |
| `TC-CHK-06` | Complete order with dummy card details | High | Positive | Stopped at `/payment` due to automated browser payment-form safety policy. | **Blocked** | — |
| `TC-CHK-07` | Download invoice after order placement | Medium | Positive | Blocked downstream of `TC-CHK-06` payment submission. | **Blocked** | — |

---

## 5. Reviews, Contact Us, Newsletter & UI (`TC-MISC`)

| ID | Title | Priority | Type | Actual Result | Status | Bug ID |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-MISC-01` | Submit product review with valid inputs | Medium | Positive | Submitted review on `/product_details/1`; `#review-section .alert-success` displayed `Thank you for your review.`. | **Pass** | — |
| `TC-MISC-02` | Submit review with blank/invalid fields | Low | Negative | HTML5 validation blocked invalid email and blocked blank required Review textarea (`Please fill out this field.`). | **Pass** | — |
| `TC-MISC-03` | Submit Contact Us form *(no file attached)* | Medium | Positive | Submitted without optional file attachment; accepted confirm alert and observed `Success! Your details have been submitted successfully.`. | **Pass** | — |
| `TC-MISC-04` | Submit Contact Us form without Email | Low | Negative | Native HTML5 validation blocked submission, focused Email field, and showed `Please fill out this field.`. | **Pass** | — |
| `TC-MISC-05` | Subscribe to newsletter (valid email) | Low | Positive | Footer subscription succeeded displaying `You have been successfully subscribed!`. | **Pass** | — |
| `TC-MISC-06` | Subscribe to newsletter (invalid email) | Low | Negative | Native HTML5 email validation blocked submission and `#success-subscribe` remained hidden. | **Pass** | — |
| `TC-MISC-07` | Verify Scroll Up arrow button | Low | UI/UX | Clicked `#scrollUp` from footer; page smoothly scrolled back to top (`#header y=0`) and button hid. | **Pass** | — |
| `TC-MISC-08` | Mobile responsiveness check (`375×812`) | Medium | Responsive | No mobile hamburger toggle (10 nav links wrap tightly across 4 rows); on `/view_cart` `#cart_info_table` (`453.65px`) overflows, clipping `Total` and hiding `Delete` buttons. | **Fail** | `BUG-05` / `BUG-06` |
