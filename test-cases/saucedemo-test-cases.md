# Sauce Demo: manual test cases

Application under test: https://www.saucedemo.com/ (public demo shop published by Sauce Labs).
Session date: 11 December 2026. Browser: Chrome, desktop viewport 1265 x 720.
Password for every demo account is published on the login page and is the same for all of them.

Status values: **Pass**, **Fail** (with the defect ID), **Not run**.
A Pass means the case was executed and behaved as expected on `standard_user` unless the account column says otherwise.

## 1. Login and session

| ID | Title | Steps | Expected result | Status | Account | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-01 | Log in with valid credentials | 1) Username: standard_user 2) Password: secret_sauce 3) Click Login | Product listing opens at /inventory.html with six products; cart badge is empty | Pass | standard_user | |
| TC-02 | Login with empty username | 1) Leave Username empty 2) Password: secret_sauce 3) Click Login | Login refused; inline error says the username is required; user stays on the login page | Pass | standard_user | Message shown: "Epic sadface: Username is required" |
| TC-03 | Login with wrong password | 1) Username: standard_user 2) Password: wrong_password 3) Click Login | Login refused; inline error says the credentials do not match | Pass | standard_user | Message shown: "Epic sadface: Username and password do not match any user in this service" |
| TC-04 | Login with a locked account | 1) Username: locked_out_user 2) Password: secret_sauce 3) Click Login | Login refused with a message that names the account as locked; no access to the listing | Pass | locked_out_user | Message shown: "Epic sadface: Sorry, this user has been locked out." |
| TC-05 | Log out from the menu | 1) Log in 2) Open the menu 3) Click Logout | Session ends and the login page is shown again | Pass | standard_user | |
| TC-06 | Direct URL to the listing after logout | 1) Log out 2) Open /inventory.html directly | Request redirected to the login page with an error; listing not shown | Pass | standard_user | Message shown: "Epic sadface: You can only access '/inventory.html' when you are logged in." |
| TC-27 | Login with empty password | 1) Username: standard_user 2) Leave Password empty 3) Click Login | Login refused; inline error says the password is required; user stays on the login page | Pass | standard_user | Message shown: "Epic sadface: Password is required" |

## 2. Product listing and sorting

| ID | Title | Steps | Expected result | Status | Account | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-07 | Listing shows the full catalogue | 1) Log in 2) Read the product cards | Six products; each card shows name, description, price and its own photo | Pass | standard_user | Backpack 29.99, Bike Light 9.99, Bolt T-Shirt 15.99, Fleece Jacket 49.99, Onesie 7.99, Test.allTheThings() T-Shirt (Red) 15.99 |
| TC-08 | Default sort order | 1) Log in 2) Read the order without touching the sort control | Alphabetical by name, ascending, and the control reads "Name (A to Z)" | Pass | standard_user | |
| TC-09 | Sort by name, descending | 1) Choose "Name (Z to A)" | Order reverses to Z to A and the control keeps the selection | Pass | standard_user | |
| TC-10 | Sort by price, low to high | 1) Choose "Price (low to high)" | Prices ascend: 7.99, 9.99, 15.99, 15.99, 29.99, 49.99 | Pass | standard_user | |
| TC-11 | Sort by price, high to low | 1) Choose "Price (high to low)" | Prices descend from 49.99 to 7.99 | Not run | standard_user | Not executed in this session |
| TC-12 | Add a product from the listing | 1) Click Add to cart on any card | Badge shows 1, button becomes Remove, product is in the cart | Pass | standard_user | |

## 3. Cart

| ID | Title | Steps | Expected result | Status | Account | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-13 | Cart page shows the added product | 1) Add one product 2) Open the cart | Cart lists the product once with quantity 1, its name and price | Pass | standard_user | |
| TC-14 | Remove a product from the cart page | 1) Add one product 2) Open the cart 3) Click Remove | Product leaves the cart and the badge disappears | Pass | problem_user | Remove also worked on standard_user during the add step |
| TC-15 | Add two different products | 1) Add two different products | Badge shows 2 and both products are in the cart | Pass | error_user | |
| TC-16 | Cart survives page navigation | 1) Add products 2) Move between listing and cart | Cart contents and badge stay the same | Pass | error_user | |

## 4. Checkout

| ID | Title | Steps | Expected result | Status | Account | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-17 | Checkout blocked when the form is empty | 1) Add a product 2) Open the cart 3) Click Checkout 4) Click Continue with all fields empty | Checkout stays on step one with an error naming the missing field | Pass | standard_user | Message shown: "Error: First Name is required" |
| TC-18 | Checkout with valid details | 1) Fill First Name, Last Name and Zip 2) Click Continue | Overview page opens with the item total, tax and total | Pass | standard_user | Item total $7.99, tax $0.64, total $8.63 |
| TC-19 | Order total arithmetic | 1) Compare item total, tax and total on the overview | Tax is 8% of the item total and total equals item total plus tax | Pass | standard_user | 7.99 x 0.08 = 0.6392, shown as 0.64; 7.99 + 0.64 = 8.63 |
| TC-20 | Complete the order | 1) Click Finish on the overview | Order confirmation page opens with a thank-you message | Pass | standard_user | "Thank you for your order!" |

## 5. Same flows on the other demo accounts

These cases repeat core flows on the accounts Sauce Labs provides to demonstrate defects. Each one passes on `standard_user` and fails on the account named.

| ID | Title | Steps | Expected result | Status | Account | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| TC-21 | Product photos match the products | 1) Log in 2) Compare each card photo with the product | Each product shows its own photo | Fail (BUG-01, BUG-06) | problem_user, visual_user | All photos are the same placeholder on problem_user; the Backpack card shows a dog photo on visual_user |
| TC-22 | Sort control works for every account | 1) Log in 2) Choose "Name (Z to A)" | Order reverses and the control keeps the selection | Fail (BUG-02) | problem_user | Control snaps back to A to Z and the order does not change |
| TC-23 | Last Name accepts input | 1) Add a product 2) Checkout 3) Type into First Name and then Last Name | Each field keeps its own text and Continue accepts the form | Fail (BUG-03) | problem_user | Text typed in Last Name lands in First Name; Continue reports "Error: Last Name is required" |
| TC-24 | Remove button works on every account | 1) Add a product 2) Click Remove on the listing card | Product removed, badge decremented, button back to Add to cart | Fail (BUG-04) | error_user | Nothing happens; badge and button stay unchanged |
| TC-25 | Finish completes the order on every account | 1) Reach the checkout overview 2) Click Finish | Confirmation page opens | Fail (BUG-05) | error_user | Nothing happens; no navigation and no error message |
| TC-26 | Login speed is comparable across accounts | 1) Measure the time from clicking Login until the product list renders | Comparable time on every account | Fail (BUG-07) | performance_glitch_user | 5411 ms against 475 ms on standard_user |
