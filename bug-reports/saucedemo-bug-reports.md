# Sauce Demo: defect reports

Seven defects found while testing https://www.saucedemo.com/ on 11 December 2026 in Chrome on a desktop viewport (1265 x 720).

Sauce Demo is a public demo shop published by Sauce Labs for testing practice, and it deliberately ships demo accounts that behave badly. Every report below names the demo account it reproduces on. Each was reproduced by hand in a normal browser session, and the actual results are the values I read back from the page.

Severity scale used here:

- **Critical**: the main business flow cannot be completed.
- **High**: a feature is unusable or the user is shown wrong information.
- **Medium**: the feature works but the result is misleading or degraded.
- **Low**: cosmetic or wording.

---

## BUG-01: All product photos show the same 404 placeholder image

- **Severity:** Medium
- **Priority:** Medium
- **Account:** problem_user
- **Environment:** Chrome, desktop 1265 x 720, /inventory.html

**Preconditions:** logged in as problem_user.

**Steps to reproduce:**

1. Log in with problem_user and the password published on the login page.
2. Look at the six product cards on the listing.

**Expected result:** each product card shows that product's own photo, as it does for standard_user.

**Actual result:** all six cards show the same placeholder image, a "404 not found" graphic. Product names, descriptions and prices are correct.

**Evidence:** the image source on all six cards is the same file, /assets/sl-404-Cq1a9k9X.jpg.

**Impact:** shoppers cannot tell the products apart visually and the shop looks broken.

**Not reproduced on:** standard_user, error_user, visual_user (visual_user has a different image defect, see BUG-06).

---

## BUG-02: Sort control has no effect on the product order

- **Severity:** High
- **Priority:** High
- **Account:** problem_user
- **Environment:** Chrome, desktop 1265 x 720, /inventory.html

**Preconditions:** logged in as problem_user.

**Steps to reproduce:**

1. Log in as problem_user.
2. Open the "Sort products" dropdown and choose "Name (Z to A)".
3. Read the dropdown value and the order of the product cards.

**Expected result:** the list reorders Z to A and the dropdown keeps the chosen option.

**Actual result:** the dropdown snaps back to "Name (A to Z)" and the order does not change: Backpack, Bike Light, Bolt T-Shirt, Fleece Jacket, Onesie, Test.allTheThings() T-Shirt (Red).

**Evidence:** after choosing "Name (Z to A)" the select element still reports the value "az" instead of "za".

**Impact:** sorting is completely unavailable for this account, so a shopper cannot find an item by price or name.

**Not reproduced on:** standard_user, where both name sorting and price sorting reorder the list correctly.

---

## BUG-03: Last Name field on checkout writes into First Name and blocks the order

- **Severity:** Critical
- **Priority:** High
- **Account:** problem_user
- **Environment:** Chrome, desktop 1265 x 720, /checkout-step-one.html

**Preconditions:** logged in as problem_user with at least one product in the cart.

**Steps to reproduce:**

1. Log in as problem_user and add any product to the cart.
2. Open the cart and click Checkout.
3. Click into First Name and type AAA.
4. Click into Last Name and type BBB.
5. Read both fields, then click Continue.

**Expected result:** First Name holds AAA, Last Name holds BBB, and Continue opens the order overview.

**Actual result:** Last Name stays empty. Each keystroke typed there replaces the content of First Name, which ends as a single character. Clicking Continue shows "Error: Last Name is required" and the checkout cannot proceed.

**Evidence:** after typing, the field values read back as First Name = "B", Last Name = "".

**Impact:** the purchase flow is impossible for this account. This is the most serious defect found in the session.

**Not reproduced on:** standard_user, where all three fields keep their own text and checkout completes.

---

## BUG-04: Remove button on the product listing does nothing

- **Severity:** High
- **Priority:** High
- **Account:** error_user
- **Environment:** Chrome, desktop 1265 x 720, /inventory.html

**Preconditions:** logged in as error_user with products in the cart.

**Steps to reproduce:**

1. Log in as error_user.
2. Add products until the cart badge shows 2.
3. On a card whose button reads "Remove", click Remove.
4. Read the cart badge and the button label.

**Expected result:** the product leaves the cart, the badge drops to 1 and the button changes back to "Add to cart".

**Actual result:** nothing happens. The badge stays at 2, the button still reads "Remove" and the product stays in the cart.

**Evidence:** badge read 2 before and after the click; the card buttons still read Remove, Remove, Add to cart, Add to cart, Add to cart, Add to cart.

**Impact:** a shopper who adds an item by mistake cannot remove it from the listing.

**Note:** removing the same item from the cart page worked on problem_user during TC-14, so this is specific to the listing button on error_user.

---

## BUG-05: Finish button on the checkout overview does nothing

- **Severity:** Critical
- **Priority:** High
- **Account:** error_user
- **Environment:** Chrome, desktop 1265 x 720, /checkout-step-two.html

**Preconditions:** logged in as error_user with products in the cart.

**Steps to reproduce:**

1. Log in as error_user and add two products.
2. Open the cart and click Checkout.
3. Fill the delivery form and click Continue to reach the overview.
4. Click Finish.

**Expected result:** the order confirmation page opens with "Thank you for your order!".

**Actual result:** the page stays on /checkout-step-two.html. No error message appears, no loading state, and no confirmation page. The order is never placed.

**Evidence:** the click registered on the Finish button; the URL and page content were unchanged afterwards and no error element was rendered. The overview showed item total $39.98 and tax $3.20.

**Impact:** an order can never be completed on this account, and the user gets no feedback at all about why.

**Separate observation:** on this account the Last Name field on step one also read back empty after typing, yet Continue still advanced to the overview. I did not isolate whether the text was dropped by the field or accepted by the form state, so this needs its own investigation before being reported as a defect.

---

## BUG-06: Listing shows prices that do not match the catalogue, and one product photo is wrong

- **Severity:** High
- **Priority:** High
- **Account:** visual_user
- **Environment:** Chrome, desktop 1265 x 720, /inventory.html

**Preconditions:** logged in as visual_user.

**Steps to reproduce:**

1. Log in as visual_user.
2. Compare each card price with the price shown for the same product on standard_user.
3. Look at the photo on the Sauce Labs Backpack card.

**Expected result:** prices match the catalogue and each card shows the right photo.

**Actual result:** four of the six prices are different from the catalogue values, and the Backpack card shows a photo of a dog.

| Product | Catalogue price (standard_user) | Shown on visual_user |
| --- | --- | --- |
| Sauce Labs Backpack | 29.99 | 74.91 |
| Sauce Labs Bike Light | 9.99 | 3.10 |
| Sauce Labs Bolt T-Shirt | 15.99 | 9.14 |
| Sauce Labs Fleece Jacket | 49.99 | 7.62 |

**Impact:** the price a shopper sees is not the price of the product. Wrong prices are the kind of defect that ends in a refund or a complaint, so I would raise this above a pure visual glitch.

**Note:** the same session also showed the cart badge overlapping the cart icon and the sort dropdown icon misaligned. I am reporting the price and photo mismatch as the defect and treating the rest as cosmetic.

---

## BUG-07: Login is about ten times slower than on other accounts

- **Severity:** Medium
- **Priority:** Medium
- **Account:** performance_glitch_user
- **Environment:** Chrome, desktop 1265 x 720, same browser and connection for both measurements

**Steps to reproduce:**

1. Log out and open the login page.
2. Enter the account and password.
3. Start a timer, click Login, and stop it when the product list is rendered.

**Expected result:** login time in the same range as other accounts, roughly half a second in this environment.

**Actual result:**

| Account | Login to product list |
| --- | --- |
| standard_user | 475 ms |
| performance_glitch_user | 5411 ms |

**Evidence:** moving from the product listing to the cart on the same performance_glitch_user session took 380 ms, so the delay is concentrated in the login step rather than in the whole session.

**Impact:** a ten second wait at sign-in feels like a broken page, and users retry or abandon.

**Caveat:** one measurement per account, taken on a shared connection. Before this went into a real backlog I would repeat it five times per account and report a median.

---

## Minor observation (no separate report)

Every error message on the login page is prefixed with the string "Epic sadface: ", for example "Epic sadface: Username is required". It reads like an internal demo artifact rather than something written for a shopper, and it makes the message longer without adding meaning. Low severity, wording only.
