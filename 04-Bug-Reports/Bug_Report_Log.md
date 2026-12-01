# Defect / Bug Report Log

All defects listed below were observed directly during manual execution on `https://automationexercise.com` on `2026-12-01`.

---

## Defect Summary Table

| Bug ID | Module | Summary | Severity | Priority | Status | Related TC |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BUG-01` | Product Search | `#submit_search` does not URL-encode `#` in search queries, truncating query parameters | Medium | P2 | Open | `TC-PROD-04` |
| `BUG-02` | Shopping Cart | Guest cart item deletion (`GET /delete_cart/<id>`) does not persist after page reload/navigation | High | P1 | Open | `TC-CART-05`, `TC-CART-06`, `TC-CART-02` |
| `BUG-03` | Shopping Cart | Product detail `Add to cart` accepts `0` and negative quantities, decrementing existing cart quantity | High | P1 | Open | `TC-CART-03` |
| `BUG-04` | Shopping Cart | Submitting empty quantity (`?quantity=`) after non-numeric input triggers `HTTP 500 Internal Server Error` | High | P1 | Open | `TC-CART-04` |
| `BUG-05` | UI & Responsive | Mobile navbar (`375×812`) lacks a hamburger collapse toggle, wrapping 10 links across 4 cramped rows | Medium | P3 | Open | `TC-MISC-08` |
| `BUG-06` | UI & Responsive | Cart table (`#cart_info_table`) overflows mobile viewport (`453.65px > 375px`), clipping `Total` and hiding `Delete` buttons | Medium | P2 | Open | `TC-MISC-08` |

---

## Detailed Bug Reports

### BUG-01: [Product Search] Special character `#` in search query is not URL-encoded and truncates query string
- **Severity:** Medium
- **Priority:** P2 (High)
- **Status:** Open
- **Related Test Case:** `TC-PROD-04`
- **Environment:** Windows 11 | Chromium Webview | Desktop

#### Steps to Reproduce
1. Navigate to `https://automationexercise.com/products`.
2. Enter `!@#$%^&*` into the `#search_product` input field.
3. Click `#submit_search` and inspect the outgoing network request.

#### Expected Result
The search query should be URL-encoded (e.g., `?search=%21%40%23%24%25%5E%26*`) so the server receives the full search string and renders a safe empty-result or validation message.

#### Actual Result
`#submit_search` builds an unencoded URL query parameter, causing `#` to act as a client-side URL fragment and truncating the server request to `GET https://automationexercise.com/products?search=!@`.

---

### BUG-02: [Shopping Cart] Guest cart item deletion (`delete_cart`) fails to persist across reload or navigation
- **Severity:** High
- **Priority:** P1 (Urgent)
- **Status:** Open
- **Related Test Case:** `TC-CART-05`, `TC-CART-06`, `TC-CART-02`
- **Environment:** Windows 11 | Chromium Webview | Desktop

#### Steps to Reproduce
1. While logged out, add `Blue Top` and `Men Tshirt` to the cart from `/products`.
2. Open `https://automationexercise.com/view_cart`.
3. Click the `X` delete button on `Blue Top` (and then on `Men Tshirt`).
4. Reload `/view_cart` or navigate to another page and return to `/view_cart`.

#### Expected Result
Deleted items should remain removed from the cart after page reload or navigation.

#### Actual Result
Clicking `X` fires `GET /delete_cart/1` (`HTTP 200`, body `"Cart removed"`, with no `Set-Cookie` header) and removes the row from the current DOM (showing `'Cart is empty!'` when all rows are clicked). However, reloading or revisiting `/view_cart` restores the deleted items (`Blue Top` and `Men Tshirt`), causing subsequent `Add to cart` actions to accumulate onto stale quantities (`Qty 13` instead of `4` in `TC-CART-02`).

---

### BUG-03: [Shopping Cart] `Add to cart` accepts `0` and negative quantities, decrementing cart quantity
- **Severity:** High
- **Priority:** P1 (Urgent)
- **Status:** Open
- **Related Test Case:** `TC-CART-03`
- **Environment:** Windows 11 | Chromium Webview | Desktop

#### Steps to Reproduce
1. Have `Blue Top` already in the cart (e.g., Qty `13`).
2. Navigate to `https://automationexercise.com/product_details/1`.
3. Set `#quantity` to `0` and click `Add to cart`; observe modal and `/view_cart`.
4. Return to `/product_details/1`, set `#quantity` to `-2`, and click `Add to cart`; check `/view_cart`.

#### Expected Result
Both client-side validation and server-side validation should reject quantities `<= 0` with an error message and prevent modifying the cart.

#### Actual Result
Because `Add to cart` uses an AJAX call instead of native form submission, the HTML5 `min="1"` attribute on `#quantity` is bypassed. Submitting `0` displays `'Added! Your product has been added to cart.'` (leaving Qty unchanged). Submitting `-2` ALSO displays `'Added!'` and **decrements** `Blue Top` in `/view_cart` from Qty `13` (`Rs. 6500`) down to Qty `11` (`Rs. 5500`).

#### Evidence
*(Resulting Qty `11` visible in cart screenshot below)*  
![Cart showing Qty 11 after negative quantity decrement](../06-Evidence/BUG-05_BUG-06_mobile_cart_overflow_and_nav.png)

---

### BUG-04: [Shopping Cart] Submitting empty quantity (`?quantity=`) triggers HTTP 500 Internal Server Error
- **Severity:** High
- **Priority:** P1 (Urgent)
- **Status:** Open
- **Related Test Case:** `TC-CART-04`
- **Environment:** Windows 11 | Chromium Webview | Desktop

#### Steps to Reproduce
1. Navigate to `https://automationexercise.com/product_details/1`.
2. Attempt to type `'abc'` into `<input type="number" id="quantity">` (browser blocks non-numeric characters, leaving the field empty `""`).
3. Click `Add to cart` and observe the network response.

#### Expected Result
Client-side JS should detect an empty or invalid quantity before sending the request, or the backend should return `HTTP 400 Bad Request` with a clear validation message.

#### Actual Result
Clicking `Add to cart` sends `GET https://automationexercise.com/add_to_cart/1?quantity=` which fails with **`HTTP 500 Internal Server Error`**. No user-facing feedback is displayed.

---

### BUG-05: [UI & Responsive] Missing mobile hamburger menu at `375×812` causes cramped 4-row header wrapping
- **Severity:** Medium
- **Priority:** P3 (Medium)
- **Status:** Open
- **Related Test Case:** `TC-MISC-08`
- **Environment:** Windows 11 | Chromium Webview | Mobile (`375×812`)

#### Steps to Reproduce
1. Set browser viewport to `375×812` (Mobile).
2. Open `/`, `/products`, or `/view_cart` and inspect the top navigation header.

#### Expected Result
Navigation links should collapse into a responsive hamburger/toggle menu on mobile viewports so header height stays compact and links have clean spacing.

#### Actual Result
No collapse/hamburger toggle exists (`toggleCount: 0`). All 10 navigation items wrap across 4 stacked rows (`121.6px` tall), with adjacent labels and icons touching with zero spacing (e.g., `Delete Account` touching `Test Cases`, `Video Tutorials` touching `Contact us`).

#### Evidence
![Mobile header wrapping at 375x812](../06-Evidence/BUG-05_BUG-06_mobile_cart_overflow_and_nav.png)

---

### BUG-06: [UI & Responsive] Cart table (`#cart_info_table`) overflows `375×812` viewport, clipping `Total` and hiding `Delete` buttons
- **Severity:** Medium
- **Priority:** P2 (High)
- **Status:** Open
- **Related Test Case:** `TC-MISC-08`
- **Environment:** Windows 11 | Chromium Webview | Mobile (`375×812`)

#### Steps to Reproduce
1. Add at least 1 product to the cart.
2. Resize viewport to `375×812` and navigate to `https://automationexercise.com/view_cart`.

#### Expected Result
Cart line items should adapt cleanly to mobile screen width (e.g., stacked card layout or full-width visible columns) so price, total, and delete controls are immediately visible without horizontal table scrolling.

#### Actual Result
`#cart_info_table` renders at `453.65px` wide inside an overflow container, clipping the `Total` column header (`"To..."`) and line total (`"R..."`) at the right edge while pushing the `X` delete buttons completely offscreen.

#### Evidence
![Mobile cart table clipping Total and hiding Delete button](../06-Evidence/BUG-05_BUG-06_mobile_cart_overflow_and_nav.png)

---

## Minor UI & Console Observations (Non-Blocking)
- **Global Mixed Content warning:** Pages log a console error for a blocked Mixed Content insecure stylesheet.
- **Checkout CSS MIME error (`TC-CHK-03`):** `/checkout` requests `GET /static/css/cart_checkout.css` which returns `'text/html'` MIME type.
- **Registration error persistence (`TC-AUTH-03`):** Server-side `'Email Address already exist!'` message remains displayed under the email input when triggering HTML5 invalid-email tooltip.
- **Missing title prefix (`TC-CHK-02`):** Checkout address renders a leading `. ` before the customer name (`. Sneha QA`) when no title (`Mr.`/`Mrs.`) is selected during signup.
