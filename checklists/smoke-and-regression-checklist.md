# Sauce Demo: smoke and regression checklists

These are the lists I run in order. The smoke list is short on purpose: it answers one question, is this build worth testing properly? If any smoke item fails, I stop and report before going deeper. The regression list is the wider pass I run once smoke is green.

Application: https://www.saucedemo.com/. Accounts and the shared password are published on the login page.

## Smoke checklist (about 10 minutes)

Run on `standard_user` unless the item says otherwise. Tick an item only when the expected result is visible.

- [ ] Login page loads and the username, password and Login controls are usable.
- [ ] Valid login opens the product listing at /inventory.html.
- [ ] The listing shows six products, each with a name, a description, a price and a photo.
- [ ] Add to cart on one card changes the badge to 1 and the button to Remove.
- [ ] The cart page lists that product with quantity 1.
- [ ] Checkout with an empty form is blocked by a clear error.
- [ ] Checkout with valid details opens the overview showing item total, tax and total.
- [ ] The overview total equals item total plus tax.
- [ ] Finish opens the order confirmation page.
- [ ] Logout from the menu returns to the login page.
- [ ] /inventory.html opened after logout redirects to the login page.
- [ ] Logging in as `problem_user` shows the listing without a blank page or an error.
- [ ] Logging in as `locked_out_user` is refused with a readable message.

Smoke is failed if any of these is broken. Record the failing item with the account and the exact message shown.

## Regression checklist

Ordered by the damage a regression would do. Run the P1 items on every build, P2 when the release touches that area, P3 when there is time.

### P1: money and orders

- [ ] Adding a product keeps the listing price and the cart price the same.
- [ ] Item total on the overview equals the sum of the cart line prices.
- [ ] Tax is 8% of the item total, rounded to two decimals.
- [ ] Total equals item total plus tax.
- [ ] The order can be completed and the confirmation page appears.
- [ ] Finishing an order twice does not place it twice.

### P1: login and session

- [ ] Valid credentials open the listing.
- [ ] Empty username is refused with an error naming the missing field.
- [ ] Empty password is refused with an error naming the missing field.
- [ ] Wrong password is refused and the message does not reveal which part was wrong.
- [ ] A locked account is refused and gets no access.
- [ ] Logout ends the session.
- [ ] A protected URL opened after logout redirects to login.

### P2: product listing

- [ ] Six products render with name, description, price and their own photo.
- [ ] Each photo matches its product.
- [ ] Sort by name ascending works.
- [ ] Sort by name descending works.
- [ ] Sort by price low to high works.
- [ ] Sort by price high to low works.
- [ ] The chosen sort option stays selected after the list redraws.
- [ ] The product detail page opens for the clicked product and shows the same name and price as the card.

### P2: cart

- [ ] Add from the listing updates badge and button.
- [ ] Add the same product twice does not create a second line.
- [ ] Badge count matches the number of distinct products.
- [ ] Remove from the listing card removes the product.
- [ ] Remove from the cart page removes the product.
- [ ] Cart contents survive navigation between listing, cart and checkout.
- [ ] Continue shopping returns to the listing with the cart intact.

### P2: checkout form

- [ ] First Name, Last Name and Zip each keep the text typed into them.
- [ ] Each empty field produces its own error naming that field.
- [ ] The form accepts a normal name and a five digit postal code.
- [ ] Cancel returns to the cart without placing the order.

### P3: cross-cutting

- [ ] Every error message is written for a shopper, with no internal prefixes or code names.
- [ ] Login and page transitions feel comparable across the demo accounts.
- [ ] The layout holds at 375 px wide: no horizontal scrolling, no overlapping header controls.
- [ ] The checkout can be completed with the keyboard only.
- [ ] Tab order follows the visual order of the form.
- [ ] Focus is visible on every interactive control.
- [ ] Buttons and links have text a screen reader can announce.
- [ ] The same flows behave the same way in a second browser.

## How I record results

For each run I keep the build date, the browser, the account used, and for every failure the item, the exact message shown, and a link to a defect report. A checklist item without evidence is not a result, so a tick means I saw the expected result on that run.
