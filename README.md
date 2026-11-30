# SauceDemo Manual Testing

Test design, execution and defect reporting for the SauceDemo (Swag Labs) e-commerce application.

**[Test documentation - Google Sheet]([GOOGLE_SHEET_LINK](https://docs.google.com/spreadsheets/d/1C6jNAXJHO4-0IR3k3D8wS6TZb0cBHPvHVMQXHIwWEpE/edit?usp=sharing))**

## At a Glance

| Test cases | Executed | Passed | Failed | Skipped | Defects | Smoke checks | Regression cases |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 130 | 129 | 109 | 20 | 1 | 20 | 17 | 66 |

Pass rate: 84.5% of executed test cases.

## Approach

- Test cases are written module by module along the user flow, from login to order completion. Each one records preconditions, steps, test data, expected result and priority, then the actual result and status after execution.
- Scenarios combine positive, negative and boundary value cases with UI/UX, usability, cross-browser and exploratory cases.
- Each account is used where it can behave differently: `standard_user` as the baseline, `locked_out_user` for login negatives, `problem_user`, `error_user` and `performance_glitch_user` for exploratory testing, and `visual_user` for UI checks.
- Smoke testing runs first. The regression suite holds all High priority cases (except cross-browser) plus every case linked to a defect.
- Every failed test case is linked to a defect, and every defect is linked back to its test case.

## Project Details

| | |
|---|---|
| **Application** | https://www.saucedemo.com |
| **Role** | QA Engineer (Manual Testing) |
| **Browsers** | Chrome 158.0.8127.37, Firefox 161.0, Edge 158.0.4370.33 |
| **Test types** | Functional, Negative, Boundary Value, UI/UX, Usability, Compatibility, Exploratory |
| **In scope** | Login, Logout and Session, Inventory, Product Details, Cart, Checkout, Order Completion, Menu, UI/UX, Cross-browser |
| **Out of scope** | Performance, security, accessibility, API testing, automation |

## Test Coverage

| Module | Test cases | Pass | Fail | Skipped |
|---|:---:|:---:|:---:|:---:|
| Login | 22 | 22 | 0 | 0 |
| Logout and Session | 6 | 6 | 0 | 0 |
| Inventory | 16 | 16 | 0 | 0 |
| Product Details | 5 | 5 | 0 | 0 |
| Cart | 9 | 8 | 1 | 0 |
| Checkout - Information | 11 | 10 | 1 | 0 |
| Checkout - Overview | 8 | 8 | 0 | 0 |
| Order Completion | 5 | 4 | 1 | 0 |
| Menu | 6 | 5 | 0 | 1 |
| UI/UX | 13 | 9 | 4 | 0 |
| Cross-Browser | 10 | 10 | 0 | 0 |
| Exploratory | 19 | 6 | 13 | 0 |
| **Total** | **130** | **109** | **20** | **1** |

**By type:** Functional 46, Negative 25, Exploratory 19, UI/UX 12, Usability 10, Compatibility 10, Boundary Value 8.

**By priority:** High 65, Medium 53, Low 12.

## Traceability Example

**Test case `TC_CRT_002`**

| | |
|---|---|
| **Module / Type / Priority** | Cart / Negative / High |
| **Scenario** | Checkout with an empty cart |
| **Preconditions** | Logged in as standard_user; Inventory page is displayed |
| **Steps** | 1. Open the cart with no items<br>2. Click 'Checkout' |
| **Expected result** | User is prevented from checking out (blocked or warned) because the cart is empty. |
| **Actual result** | No blocking; user proceeds directly to checkout. |
| **Status / Defect** | Fail / `BUG-001` |

**Defect `BUG-001`**

| | |
|---|---|
| **Summary** | Checkout is allowed with an empty cart |
| **Severity / Priority** | Major / High |
| **Test user / Browser** | standard_user / Chrome |
| **Linked test case** | `TC_CRT_002` |
| **Status** | Open |

## Defects

20 defects logged, all Open: **3 Critical, 12 Major, 4 Minor, 1 Trivial.** Each defect has numbered steps to reproduce, expected and actual results, severity, priority, test user and browser. Screenshots and screen recordings are linked in the Evidence Link column of the Bugs sheet.

Notable findings:

- `BUG-012` (Critical): `problem_user` cannot type in the Last Name field, so checkout cannot be completed.
- `BUG-016` and `BUG-015`: `error_user` can check out without a Last Name, and sorting shows "Sorting is broken!".
- `BUG-001`: checkout is allowed with an empty cart.
- `BUG-003`: an order can be submitted again with the browser Back button.
- `BUG-017`: cart state differs between two browser tabs after refresh.
- `BUG-018`: the "Swag Labs" logo is not clickable and does not return the user to the Inventory page.

## Smoke and Regression

- **Smoke:** 17 checks on the main purchase flow with `standard_user`: 16 passed, 1 failed (SM-017, "Swag Labs" logo, `BUG-018`).
- **Regression:** 66 test cases tracked over two cycles.

## Repository Structure

```
saucedemo-manual-testing/
|-- README.md
|-- test-documentation/
|   `-- SauceDemo_Manual_Testing_Workbook.xlsx
`-- evidence/
    |-- screenshots/    (named by Bug ID, e.g. BUG-001.png)
    `-- videos/         (named by Bug ID, e.g. BUG-003.mp4)
```

The workbook contains seven sheets: Project Info, Summary, Test Cases, Test Data, Bugs, Smoke Test and Regression.

## Contact

**Jarin Akther** - QA Engineer

<div>
  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/jarin-akther-analyst)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jerin060)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jarinakther.analytics@gmail.com)

</div>
