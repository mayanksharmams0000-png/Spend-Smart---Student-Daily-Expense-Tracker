# SpendSmart – Student Daily Expense Tracker
## Product Requirements Document (PRD), Version 1.3

| Field | Detail |
|---|---|
| Platform | Mobile app (Android/iOS not yet decided) |
| Current stage | Interactive Figma prototype; no application has been developed |
| Status | Draft for review |
| Date | 29 December 2026 |
| Companion documents | [User Stories](SpendSmart_User_Stories_v1.3.md) · [Product Workflows](SpendSmart_Product_Workflows_v1.3.md) |

---

## 1. Reading this document

| Label | Meaning |
|---|---|
| **[P] Prototype** | Visibly represented in the Figma design or demo material. It does not mean the feature works. |
| **[R] Proposed** | Intended for the functional MVP but not represented or implemented in the prototype. |
| **[F] Future** | Outside the proposed MVP. |

The prototype has no backend, database, authentication, live calculations, stored records or real notifications. Requirements below describe how a future app should behave.

**Sources:** This document is based on the design overview image, demo videos and project README reviewed for earlier versions. The Figma file link was identified from the project README, but its layers and interactions were not independently verified.

---

## 2. Product overview

**Problem (assumption, not yet researched).** College students on a fixed monthly amount make many small payments. Without a simple record, they may not know how much is left or where it went until late in the month.

**Positioning.** SpendSmart is a simple expense tracker built around a student’s monthly budget: record spending, see what is left and get a warning near a limit, without linking a bank account.

**Primary persona (assumption).** *Aarav, 19, a second-year student in a hostel.* He receives a monthly allowance, pays for many small items and sometimes runs short in the last week. He needs quick entry, a clear balance and an early warning.

---

## 3. Objectives and success measures

Targets are hypotheses. No data has been collected.

| ID | Objective | Proposed target |
|---|---|---|
| O-1 | Make expense recording fast | Median entry time of 15 seconds or less in usability testing |
| O-2 | Make the remaining budget clear | At least 80% of test participants state it correctly within 5 seconds |
| O-3 | Encourage monthly budgeting | At least 60% of activated users set a budget in their first month |
| O-4 | Explain spending patterns | At least 40% of monthly active users view a report each month |
| O-5 | Build a logging habit | At least 25% of new users record an expense on days 22–28 |

- **Activated user:** records an expense within 24 hours of sign-up.
- **Monthly active user:** records an expense, saves a budget, views a report or opens an alert within 30 days.

### Analytics events [R]

Events contain no amounts, names or email addresses.

| Event | Used for |
|---|---|
| `sign_up_completed` | Activation and O-5 cohorts |
| `expense_saved` | Activation, O-5, active users |
| `budget_saved` | O-3, active users |
| `report_viewed` | O-4, active users |
| `alert_opened` | Alert usefulness, active users |

---

## 4. Current prototype [P]

### 4.1 Screens

| ID | Screen | What is represented | Not represented |
|---|---|---|---|
| S1 | Splash | Logo, tagline, loading spinner | Session check |
| S2 | Login | User name and password fields, show-password icon, Forgot password link | Validation, reset screen |
| S3 | Signup | Name, email, password, confirm password | Validation, next step |
| S4 | Dashboard | Budget card, days left, today’s total, recent expenses, add button, bell, tabs | History and Profile screens |
| S5 | Add Expense | Amount, category, date, number pad, save button | Date picker, cancel |
| S6 | Select Category | Search box, 8 category tiles, confirm button, back arrow | Working search |
| S7 | Monthly Report | Month arrows, totals, daily chart, category donut, Smart Insight | Other months, empty state |
| S8 | Budget Management | Total budget, 5 visible category sliders, Reset, Save Budget | The other 3 categories, unallocated amount |
| S9 | Budget Alert | Category usage, remaining amount, days left, View Full Report | Close control, triggers |

**Categories:** Food, Transport, Academic, Personal, Boarding, Medical, Entertainment, Other.

**Demonstrated paths:** Splash → Login ↔ Signup; Login → Dashboard; Dashboard → Add Expense ↔ Select Category → Dashboard; Dashboard → Monthly Report → Budget Management → Dashboard; Dashboard → Budget Alert → Monthly Report.

### 4.2 Design issues to resolve

| ID | Issue | Recommendation |
|---|---|---|
| DI-01 | Sample figures conflict: Boarding rent versus its report share, today’s total versus listed items, and the Food budget and usage on two screens | Use one consistent sample dataset |
| DI-02 | Transport and Academic appear to exceed their budgets without a warning | Align the data or show the exceeded state |
| DI-03 | Signup collects an email, but Login asks for a user name | Use email to log in |
| DI-04 | Two category tiles are ticked, and they differ from the category on Add Expense | Allow one selection and show it consistently |
| DI-05 | Recent expenses have custom titles, but Add Expense has no title field | Use the category name as the title in the MVP |
| DI-06 | Add Expense has no cancel control; Budget Alert has no close control | Add both |
| DI-07 | No unallocated budget figure; only 5 of 8 categories are visible | Show the unallocated amount and all categories |

---

## 5. Proposed MVP

The MVP completes one loop: **set a budget → record expenses → see what is left → get warned → review the month.**

| Priority | Scope |
|---|---|
| **Must** | Sign up, login, password reset; logout; in-app account deletion and the external deletion web resource; Dashboard; add expenses (current month only); edit and delete the five most recent expenses; category selection; total and category budgets; current-month report and breakdown; in-app alerts |
| **Should** | First-time budget prompt; daily spending chart; Smart Insight; profile name and email |
| **Future [F]** | Past-month reports; past-month (historical) expense entry; full expense history; editing or deleting older expenses; expense notes; category search; offline entry; reminders and push notifications; recurring expenses; export; bank, UPI or SMS import; receipt scanning; custom categories |

**Key dependencies**

| Capability | Depends on |
|---|---|
| Sign up, login, password reset | Authentication and email service; age-eligibility decision before launch |
| Expenses and budgets | User account and database |
| Editing and deleting | Saved expenses |
| Category budgets | A total monthly budget |
| Category alerts | Category allocations and saved expenses |
| Account deletion | Authentication, data-retention rules and a public web page |

---

## 6. Functional requirements [R]

The design status shows what the prototype represents; all behaviour is proposed. Detailed Given–When–Then criteria are in the User Stories.

**Shared rules**
- Currency is INR. A month is a calendar month in the device’s local time.
- An amount is greater than ₹0, with up to two decimal places.
- Budget usage = spent ÷ budget × 100.
- **Near limit:** 80% to 100% inclusive. **Exceeded:** above 100%.

### FR-01: Onboarding
**Should** (budget prompt) · Splash [P]; session check and prompt [R]
- A signed-in user goes from Splash to the Dashboard; others go to Login.
- After sign-up, offer budget setup once, with Skip.
- **Accepted when:** a user who skips setup reaches the Dashboard and sees “Set budget”.

### FR-02: Sign up, login and password reset
**Must** · Signup and Login screens [P]; validation, email login and reset [R]
- Sign-up requires name, a valid unused email, a password of at least 8 characters and a matching confirmation.
- Login uses email and password. Errors do not reveal which detail was wrong.
- Password reset uses a single-use, time-limited email link. No reset screen is designed.
- Limit repeated failed logins and expire inactive sessions. Exact limits are set during technical design.
- No age restriction is specified. Age eligibility is an open decision (section 11).
- **Accepted when:** a user can create an account, log in and regain access after forgetting the password.

### FR-03: Dashboard
**Must** · [P]
- Show the user’s name, budget card, today’s total, recent expenses, add button and alert bell.
- Update after any expense or budget change.
- **Accepted when:** a saved expense dated today appears in today’s total.

### FR-04: Budget overview
**Must** · Budget card [P]; calculations and over-budget state [R]
- Show spent, total budget, percentage used and days remaining after today.
- When over budget, show the excess in words. Without a budget, show “Set budget”.
- **Accepted when:** ₹8,450 spent of ₹15,000 shows 56% used.

### FR-05: Recent expenses and corrections
**Must** · List [P]; edit and delete [R]
- Show up to five most recent expenses, newest first by expense date (then by time added), titled by category.
- Tapping one opens it for editing or deletion. Deletion needs confirmation.
- Only these five can be edited or deleted. Editing older expenses and full expense history are [F].
- A changed date must be in the current month, up to today. A listed previous-month expense can keep its original date while its other details are edited.
- After a deletion, the next most recent expense joins the list and becomes editable.
- **Limitation:** a back-dated expense that falls outside the five most recent cannot be edited or deleted, even if just added.
- **Accepted when:** an edit or deletion updates totals, report and alerts.

### FR-06: Add expense
**Must** · Screen [P]; validation, saving and cancel [R]
- Require amount, category and date. Date defaults to today.
- Accept dates from the 1st of the current month up to today. Past-month and future dates are not accepted.
- **Limitation:** on the first day of a month, a user cannot enter the previous day’s expense. Historical entry is a possible enhancement [F].
- A failed save keeps the input; a repeated tap creates no duplicate.
- **Accepted when:** one valid save creates one expense.

### FR-07: Category selection
**Must** · Grid [P]; selection behaviour [R]
- Offer the eight categories and allow exactly one per expense.
- Returning to Add Expense keeps the amount and date.
- **Accepted when:** the chosen category appears on Add Expense.

### FR-08: Monthly report
**Must** (totals), **Should** (daily chart) · Screen [P]; calculations [R]
- Show current-month Spent, Budget and Left, or “Over by”.
- The daily chart has a legend for its colours and reference line.
- Past-month navigation is visible [P] but its function is [F].
- **Accepted when:** totals match the current month’s saved expenses.

### FR-09: Category breakdown
**Must** · Donut and legend [P]; calculations [R]
- List categories with spending, largest first, with amount and share.
- **Accepted when:** category amounts add up to Spent.

### FR-10: Monthly budget
**Must** · Total field, Reset and Save [P]; saving rules [R]
- The total must be greater than ₹0.
- The total and category budgets carry into each new month until changed.
- Reset restores the last saved values without deleting expenses.
- **Accepted when:** a saved budget appears on the Dashboard.

### FR-11: Category budgets
**Must** · Five sliders [P]; all eight categories and rules [R]
- Each category budget is optional for the user; ₹0 means none.
- Allocations must not exceed the total. Show the unallocated amount.
- **Accepted when:** an over-allocated budget cannot be saved.

### FR-12: Budget alerts
**Must** · Alert screen [P]; triggers, banner and list behaviour [R]
- Check the total budget, and each category that has an allocation above ₹0.
- Recalculate current-month usage after an expense is added, edited or deleted, or a budget changes.
- Category alerts require a category allocation.
- Show a banner when a save moves a budget to a higher level. Otherwise update silently.
- The bell opens all current alerts with a View Full Report action.
- State levels in text and icon, not colour alone.
- **Accepted when:** alerts always match current spending and budgets.

### FR-13: Smart Insight
**Should** · Card [P]; rule [R]
- Name the highest-spend category, its amount and share, using a fixed rule. No AI is used.
- Give no financial advice.
- **Accepted when:** the sentence matches the category breakdown.

### FR-14: Logout, profile and account deletion
**Must** (logout and deletion), **Should** (profile details) · Profile tab icon [P]; screen, behaviour and web resource [R]
- The Profile screen offers Log out and Delete account (**Must**) and shows name and email (**Should**).
- Delete account is easy to find in the app, on the Profile screen.
- Before confirmation, explain what will be deleted, what may be kept under lawful retention and why, and how long deletion takes.
- Deletion requires the password and an explicit confirmation. It removes the account and associated data, including expenses and budgets, subject to lawful retention.
- Tell the user that the request was received and when it is complete.
- Provide an external web page where users can request account and data deletion without the app, after verifying their identity.
- Deletion is in the MVP because [Apple](https://developer.apple.com/support/offering-account-deletion-in-your-app) and [Google Play](https://support.google.com/googleplay/android-developer/answer/13327111) require it for apps with account creation. Google Play also requires an external web resource for deletion requests. None of this is in the Figma prototype.
- **Accepted when:** a logged-out user cannot see account data, deletion can be requested in the app or on the web, and deleted credentials no longer work.

---

## 7. Non-functional requirements [R]

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Usability | Quick entry, readable contrast, scalable text, large touch targets, screen-reader labels |
| NFR-02 | Security and privacy | Encrypted transfer, securely hashed passwords, per-user access, minimal data, privacy notice, no sale of data |
| NFR-03 | Performance | Dashboard loads within 2 seconds; save confirms within 1 second on a typical connection and mid-range phone |
| NFR-04 | Reliability | No loss of saved data or duplicate records; failed actions can be retried |

---

## 8. Core data [R]

| Entity | Key information |
|---|---|
| User | Name, email, secure password hash |
| Deletion request | User, request time, status |
| Expense | User, amount, category, date, time added |
| Budget | User, month, total, category allocations |

Categories are a fixed list. Alerts are calculated from expenses and budgets.

---

## 9. Assumptions and risks

**Assumptions:** students will enter expenses manually; a calendar month suits their allowance; eight categories are enough; a warning may influence spending.

| Risk | Mitigation |
|---|---|
| Users stop entering expenses | Keep entry short and test it early |
| Missing entries make the budget look healthy | State that totals include recorded expenses only |
| Users do not trust the app with financial data | Collect little data and explain its use |

---

## 10. Roadmap

| Phase | Work | Exit condition |
|---|---|---|
| 1. Research | Interview 5–8 students; test the prototype | Problem and MVP scope confirmed |
| 2. Design and development | Resolve design issues, design missing states, build the MVP | Must requirements built |
| 3. Testing | Functional, security and usability testing | Must criteria pass; no critical defects |
| 4. Launch and iteration | Release, measure objectives, prioritise improvements | Ongoing review |

None of these phases’ research, development or testing is reported as done in this document.

---

## 11. Open decisions

1. Is a calendar month right, or should students choose the budget start date?
2. Should rent and other fixed costs be treated separately?
3. Is 80% the right warning level?
4. **Age eligibility (product and legal decision):** will SpendSmart support under-18 users through a compliant verifiable parental-consent process, or restrict registration to adults? India’s DPDP framework has child-data requirements, and the relevant provisions are scheduled to commence on 13 May 2027. No age rule is decided here. This is not legal advice; seek legal review before launch.
5. Android, iOS or both?
6. **Data retention and deletion timing:** which data must be lawfully retained after account deletion, why, for how long, and how quickly is deletion completed? Needs legal review; the deletion explanation depends on it.

---

## 12. Traceability

| Requirement | Stories | Workflow | Screen | Priority | Scope | Depends on | Objective / quality need |
|---|---|---|---|---|---|---|---|
| FR-01 | US-01 | WF-01 | S1; setup [R] | Should | Splash [P]; check and prompt [R] | US-02, US-10 | O-3 |
| FR-02 | US-02, US-15 | WF-01 | S2, S3 | Must | Screens [P]; behaviour [R] | Auth and email service; age decision | NFR-02 |
| FR-02 | US-16 | WF-07 | Reset [R] | Must | Link [P]; flow [R] | Auth and email service | NFR-02 |
| FR-03 | US-03 | WF-01 | S4 | Must | [P] layout; [R] behaviour | US-06, US-10 | O-2 |
| FR-04 | US-03 | WF-01, WF-04 | S4 | Must | Card [P]; calculations [R] | US-06, US-10 | O-2 |
| FR-05 | US-05 | WF-06 | S4, S5 | Must | List [P]; edit, delete [R] | US-06 | O-5 |
| FR-06 | US-06 | WF-02 | S5 | Must | Screen [P]; saving [R] | US-15, database | O-1, O-5 |
| FR-07 | US-06 | WF-02 | S6 | Must | Grid [P]; behaviour [R] | US-15, database | O-1, O-4 |
| FR-08 | US-08 | WF-03 | S7 | Must; chart Should | Screen [P]; calculations [R] | US-06, US-10 | O-4 |
| FR-09 | US-08 | WF-03 | S7 | Must | Donut [P]; calculations [R] | US-06 | O-4 |
| FR-10 | US-10 | WF-04 | S8 | Must | Screen [P]; saving [R] | US-15, database | O-3 |
| FR-11 | US-11 | WF-04 | S8 | Must | Sliders [P], partial; rules [R] | US-10 | O-3 |
| FR-12 | US-12 | WF-05 | S9 | Must | Screen [P]; triggers [R] | US-06, US-10; US-11 for category alerts | O-2, O-3 |
| FR-13 | US-13 | WF-03 | S7 | Should | Card [P]; rule [R] | US-06 | O-4 |
| FR-14 | US-14 | WF-08 | Profile [R]; web page [R] | Must; profile details Should | Tab icon [P]; rest [R] | US-15, retention rules, web page | NFR-02 |

### Confirmed product decisions

| Decision | PRD | Acceptance criteria | Workflow |
|---|---|---|---|
| Account deletion in the MVP, in app and on the web | §5, FR-14 | AC-14.2 to AC-14.8 | WF-08 |
| Age eligibility left open | FR-02, §11 | None until decided (note under US-02) | WF-01 |
| Current-month expense entry only; history is [F] | §5, FR-06 | AC-06.6, AC-06.9 | WF-02 |
| Edit and delete the five most recent only; older and full history are [F] | §5, FR-05 | AC-05.1 to AC-05.8 | WF-06 |
| Category budgets are Must and capped by the total | §5, FR-11, FR-12 | AC-11.1 to AC-11.4, AC-12.1 | WF-04, WF-05 |
| WF-06 to WF-08 restored as proposed | §6 | US-05, US-16, US-14 | WF-06 to WF-08 |

---

## 13. Version history

| Version | Summary |
|---|---|
| 1.0 | Initial PRD |
| 1.1 | Added alert rules and supporting detail |
| 1.2 | Simplified scope and documentation; aligned requirements, stories and workflows; confirmed account deletion, expense date and editing limits, category budgets and open age decision |
| 1.3 | Clarified date editing and limits of the five-expense rule; added priority, scope, dependency and decision traceability; added retention as an open decision; added diagrams for WF-06 to WF-08 |
