# SpendSmart – User Stories and Acceptance Criteria, Version 1.3

**Source:** [PRD v1.3](SpendSmart_PRD_v1.3.md) · **Workflows:** [v1.3](SpendSmart_Product_Workflows_v1.3.md) · **Date:** 29 December 2026

SpendSmart is a Figma prototype. All acceptance criteria describe **proposed behaviour**.

**[P]** = visibly represented in the prototype (not working) · **[R]** = proposed

## Story index

| Story | Title | Requirement | Workflow | Priority | Status |
|---|---|---|---|---|---|
| US-01 | Get started | FR-01 | WF-01 | Should | Splash [P]; setup prompt [R] |
| US-02 | Sign up | FR-02 | WF-01 | Must | Screen [P]; account creation [R] |
| US-15 | Log in | FR-02 | WF-01 | Must | Screen [P]; authentication [R] |
| US-16 | Reset password | FR-02 | WF-07 | Must | Link [P]; flow [R] |
| US-03 | See my current position | FR-03, FR-04 | WF-01, WF-04 | Must | Screen [P]; calculations [R] |
| US-06 | Record an expense | FR-06, FR-07 | WF-02 | Must | Screens [P]; saving [R] |
| US-05 | Correct an expense | FR-05 | WF-06 | Must | List [P]; edit and delete [R] |
| US-08 | Review this month | FR-08, FR-09 | WF-03 | Must; daily chart Should | Screen [P]; calculations [R] |
| US-13 | See the main spending area | FR-13 | WF-03 | Should | Card [P]; rule [R] |
| US-10 | Set a monthly budget | FR-10 | WF-04 | Must | Screen [P]; saving [R] |
| US-11 | Set category budgets | FR-11 | WF-04 | Must | Sliders [P], partial; rules [R] |
| US-12 | Be warned near a limit | FR-12 | WF-05 | Must | Screen [P]; triggers [R] |
| US-14 | Log out or delete my account | FR-14 | WF-08 | Must | Tab icon [P]; screen, behaviour and web page [R] |

US-04, US-07 and US-09 were merged into US-03, US-06 and US-08. Their IDs are not reused.

---

## Dependencies

| Stories | Depend on |
|---|---|
| US-02, US-15, US-16 | Authentication and email service; age-eligibility decision before launch |
| US-10, US-06 | US-15 and a database |
| US-01 | US-02, US-10 |
| US-03 | US-06, US-10 |
| US-05 | US-06 |
| US-08, US-13 | US-06; budget figures also need US-10 |
| US-11 | US-10 |
| US-12 | US-06, US-10; category alerts also need US-11 |
| US-14 | US-15, data-retention rules and a public web page |

## Account and onboarding

### US-01: Get started
**As a** new student, **I want** to be guided to set a budget, **so that** I know where to begin.

- **AC-01.1** Given I have just signed up, when setup opens, then I can set a budget or skip.
- **AC-01.2** Given I skip setup, when the Dashboard opens, then I see “Set budget”.
- **AC-01.3** Given I am signed in, when I reopen the app, then I reach the Dashboard.

### US-02: Sign up
**As a** new student, **I want** to create an account, **so that** my records stay private and available to me.

- **AC-02.1** Given valid details, when I submit, then one account is created.
- **AC-02.2** Given a missing field or invalid email, when I submit, then the problem is explained and no account is created.
- **AC-02.3** Given a password under 8 characters or a mismatched confirmation, when I submit, then the field to fix is identified.
- **AC-02.4** Given the email cannot be used for a new account, when I submit, then I see how to log in or reset my password.

**Open decision:** under-18 eligibility (verifiable parental consent or adults only) is undecided. See PRD section 11. Sign-up criteria will need updating once it is made.

### US-15: Log in
**As a** returning student, **I want** to log in, **so that** I can see my records.

- **AC-15.1** Given correct email and password, when I log in, then my Dashboard opens.
- **AC-15.2** Given incorrect details, when I log in, then a general error appears without saying which detail was wrong.
- **AC-15.3** Given repeated failed attempts, when I try again, then further attempts are limited and I am told what to do.
- **AC-15.4** Given my session has expired, when I open the app, then I am asked to log in.

### US-16: Reset password
**As a** student who forgot my password, **I want** to reset it, **so that** I can regain access.

- **AC-16.1** Given any email address, when I request a reset, then the same confirmation appears whether or not an account exists.
- **AC-16.2** Given a valid link, when I set a valid new password, then it replaces the old one.
- **AC-16.3** Given a used or expired link, when I open it, then I can request a new one.

## Daily use

### US-03: See my current position
**As a** student with a fixed budget, **I want** to see today’s spending and what I have used this month, **so that** I can decide what to spend.

- **AC-03.1** Given ₹8,450 spent of ₹15,000, when the Dashboard opens, then it shows 56% used.
- **AC-03.2** Given today is 19 March, when the Dashboard opens, then it shows 12 days left.
- **AC-03.3** Given spending of ₹15,500 and a ₹15,000 budget, when the Dashboard opens, then it shows “₹500 over budget”.
- **AC-03.4** Given no expenses, when the Dashboard opens, then today’s total is ₹0 and I am invited to add one.
- **AC-03.5** Given no budget, when the Dashboard opens, then “Set budget” replaces the percentage.
- **AC-03.6** Given data cannot load, when the Dashboard opens, then a retry option appears instead of zero values.

### US-06: Record an expense
**As a** busy student, **I want** to record and categorise an expense quickly, **so that** I remember where my money went.

- **AC-06.1** Given a valid amount, category and date, when I save, then one expense is created and the Dashboard updates.
- **AC-06.2** Given an empty or zero amount, when I save, then I am asked for an amount above ₹0.
- **AC-06.3** Given no category, when I save, then I am asked to choose one and my amount is kept.
- **AC-06.4** Given the category grid, when I choose a second category, then only the second stays selected.
- **AC-06.5** Given a chosen category, when I confirm it, then Add Expense shows it and keeps the amount and date.
- **AC-06.6** Given a new entry, when I open the date field, then today is selected and only current-month dates up to today are allowed.
- **AC-06.7** Given a save fails, when the error appears, then my input is kept for retry.
- **AC-06.8** Given an unsaved entry, when I cancel, then no expense is created.
- **AC-06.9** Given today is the first day of a month, when I try to enter yesterday’s expense, then that date is unavailable.

**MVP limitation:** past-month expense entry is not supported. Historical entry is a possible enhancement [F].

### US-05: Correct an expense
**As a** student who made a mistake, **I want** to edit or delete a recent expense, **so that** my totals are accurate.

Limited to the five most recent expenses. Older expenses and full history are Future scope.

- **AC-05.1** Given one of the five most recent expenses, when I tap it, then I can edit or delete it.
- **AC-05.2** Given a valid change, when I save, then totals, report and alerts update without creating a second expense.
- **AC-05.3** Given I choose Delete, when I confirm, then the expense is removed from all totals and alerts are updated.
- **AC-05.4** Given a delete confirmation, when I cancel, then nothing changes.
- **AC-05.5** Given more than five expenses, when I view the Dashboard, then only the five most recent are listed, newest first, and older ones cannot be edited or deleted.
- **AC-05.6** Given I change an expense date, when I open the date field, then only current-month dates up to today can be chosen.
- **AC-05.7** Given a listed expense dated in a previous month, when I change its amount or category and keep its date, then the change is saved.
- **AC-05.8** Given more than five expenses, when I delete a listed one, then the next most recent appears in the list and can be edited or deleted.

## Reports

### US-08: Review this month
**As a** student, **I want** to see this month’s spending by category, **so that** I can see where my money goes.

- **AC-08.1** Given expenses and a budget, when I open the report, then I see Spent, Budget and Left.
- **AC-08.2** Given spending above the budget, when I open the report, then the difference is shown as “Over by”.
- **AC-08.3** Given expenses in several categories, when I view the breakdown, then amounts and shares are listed largest first and add up to Spent.
- **AC-08.4** Given no expenses, when I open the report, then an empty state offers “Add expense”.
- **AC-08.5** Given no budget, when I open the report, then spending is shown with a prompt to set one.
- **AC-08.6** *(Should)* Given daily spending, when I view the chart, then a legend explains its colours and reference line.

### US-13: See the main spending area
**As a** student, **I want** a short spending summary, **so that** I know what to check first.

- **AC-13.1** Given expenses exist, when the report opens, then one sentence names the top category, amount and share.
- **AC-13.2** Given two categories tie for the top, when the report opens, then both are named.
- **AC-13.3** Given no expenses, when the report opens, then no insight is shown.

## Budgets and alerts

### US-10: Set a monthly budget
**As a** student, **I want** to set a monthly limit, **so that** I can control my spending.

- **AC-10.1** Given a total above ₹0, when I save, then the Dashboard uses it.
- **AC-10.2** Given a blank or zero total, when I save, then it is rejected with a message.
- **AC-10.3** Given unsaved changes, when I tap Reset, then the last saved values return and expenses are unchanged.
- **AC-10.4** Given a saved budget, when a new month starts, then the total and category budgets carry forward.

### US-11: Set category budgets
**As a** student, **I want** to divide my budget by category, **so that** I can watch areas where I may overspend.

- **AC-11.1** Given a total budget, when I allocate amounts, then any of the eight categories can have a limit.
- **AC-11.2** Given ₹12,624 allocated from ₹15,000, when I view allocations, then ₹2,376 is unallocated.
- **AC-11.3** Given allocations exceed the total, when I save, then saving is blocked and the excess is shown.
- **AC-11.4** Given a category is left at ₹0, when spending is recorded in it, then no category alert is raised.

### US-12: Be warned near a limit
**As a** student, **I want** a warning near or over a budget, **so that** I can adjust my spending.

Applies to the total budget and to categories with an allocation above ₹0.

- **AC-12.1** Given ₹2,958 spent of a ₹3,600 Food budget, when alerts are checked, then Food shows Near limit, 82% used and ₹642 remaining.
- **AC-12.2** Given total spending from 80% to 100% of the total budget, when alerts are checked, then a total-budget Near limit alert exists.
- **AC-12.3** Given spending above 100%, when alerts are checked, then Exceeded and the excess amount are shown.
- **AC-12.4** Given a save moves a budget to a higher level, when it completes, then a banner appears.
- **AC-12.5** Given an edit or deletion lowers usage, when it completes, then the alert changes level, or is removed below 80%.
- **AC-12.6** Given no active alerts, when I tap the bell, then “No alerts” appears.
- **AC-12.7** Given an active alert, when I open it, then I can close the screen or view the full report.

## Account control

### US-14: Log out or delete my account
**As a** student who values privacy, **I want** to log out or delete my account, **so that** I control my data.

- **AC-14.1** Given I am signed in, when I log out, then Login opens and account data is no longer visible.
- **AC-14.2** Given I choose Delete account, when I enter my password and confirm, then my account and associated data are deleted, subject to lawful retention, and I am told the request was received.
- **AC-14.3** Given the deletion screen, when I cancel or enter a wrong password, then nothing is deleted.
- **AC-14.4** Given no network, when I request deletion, then success is not reported.
- **AC-14.5** Given I am signed in, when I open Profile, then I can easily find Delete account.
- **AC-14.6** Given the deletion screen, when I review it before confirming, then it explains what is deleted, what may be retained and why, and the expected timing.
- **AC-14.7** Given I do not have the app, when I use the external web page and verify my identity, then I can request account and data deletion.
- **AC-14.8** Given a deletion request, when processing completes, then I am notified.
