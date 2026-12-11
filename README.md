# QA Practice Portfolio


Manual software testing practice by **Farouk Adel**, a computer science graduate specializing in software testing (QA).


This is a training portfolio, not client work. Everything here was produced while practising manual testing on [Sauce Demo](https://www.saucedemo.com/), the public demo shop that Sauce Labs publishes for testing practice. The defects described are in that demo application, on the demo accounts the site itself publishes: `standard_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user` and `locked_out_user`.


I am at the start of my QA career, so nothing in this repository claims professional experience, a client, or a production system.


## Contents


| Path | What it is |
| --- | --- |
| [`test-cases/saucedemo-test-cases.md`](test-cases/saucedemo-test-cases.md) | 27 manual test cases for login, product listing, sorting, cart and checkout, with steps, expected results and execution status. |
| [`test-cases/saucedemo-test-cases.csv`](test-cases/saucedemo-test-cases.csv) | The same suite as CSV, for importing into a test management tool. |
| [`bug-reports/saucedemo-bug-reports.md`](bug-reports/saucedemo-bug-reports.md) | 7 defect reports from the sessions, with reproduction steps, expected vs actual, severity and evidence. |
| [`checklists/smoke-and-regression-checklist.md`](checklists/smoke-and-regression-checklist.md) | Smoke and regression checklists for deciding whether a build deserves deeper testing. |


## How the sessions were run


- Date: 11 December 2026.
- Browser: Chrome, desktop viewport 1265 x 720.
- Each area was run on `standard_user` first to establish the expected behaviour, then repeated on the other demo accounts.
- Response times were measured from the click on "Login" until the product list rendered, on the same browser and connection.
- The status column records what I observed, including failures. Cases I did not execute are marked Not run instead of being assumed to pass.


## What I would do next


- Turn the login and cart cases into a Playwright suite. It is not in this repository yet, so nothing here is presented as automated.
- Add an accessibility pass: keyboard-only checkout, form labels, focus order, contrast.
- Repeat the smoke checklist on a mobile viewport.


Feedback and corrections are welcome through GitHub issues.
