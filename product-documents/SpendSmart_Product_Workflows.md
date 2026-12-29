# SpendSmart – Product Workflows, Version 1.3

**Sources:** [PRD v1.3](SpendSmart_PRD_v1.3.md) · [User Stories v1.3](SpendSmart_User_Stories_v1.3.md) · **Date:** 29 December 2026

**[P]** = visible screen or demonstrated path · **[R]** = proposed. In diagrams, **solid arrows are [P]** and **dotted arrows are [R]**. A [P] path does not save or calculate anything.

| ID | Workflow | Requirements | Stories |
|---|---|---|---|
| WF-01 | User onboarding | FR-01 to FR-04 | US-01, US-02, US-03, US-15 |
| WF-02 | Adding an expense | FR-06, FR-07 | US-06 |
| WF-03 | Viewing monthly reports | FR-08, FR-09, FR-13 | US-08, US-13 |
| WF-04 | Managing the monthly budget | FR-04, FR-10, FR-11 | US-03, US-10, US-11 |
| WF-05 | Budget alerts | FR-12 | US-12 |
| WF-06 | Editing or deleting an expense [R] | FR-05 | US-05 |
| WF-07 | Password reset [R] | FR-02 | US-16 |
| WF-08 | Logout and account deletion [R] | FR-14 | US-14 |

---

## WF-01: User onboarding

**Purpose:** bring a student to a useful Dashboard. **Start:** app opens. **Outcome:** signed-in user on the Dashboard.

1. Splash appears [P]; the app checks for a session [R]. A signed-in user goes to the Dashboard.
2. Otherwise the user logs in, or switches to Signup [P].
3. After sign-up, the user sets a budget or skips [R].
4. The Dashboard shows the current position, or “Set budget” [R].

**Open decision:** under-18 eligibility is undecided (PRD section 11); it may add a parental-consent step or an adults-only check.

**Exceptions [R]:** invalid details, unavailable email, repeated failed logins, no network. Forgotten password goes to WF-07.

```mermaid
flowchart TD
    S["Splash"] --> L["Login"]
    S -.->|Signed in| D["Dashboard"]
    L <--> U["Signup"]
    L -->|Log In| D
    U -.->|Account created| B["Budget setup"]
    B -.->|Save or skip| D
```

## WF-02: Adding an expense

**Purpose:** record spending quickly. **Start:** Dashboard. **Outcome:** one saved expense and updated totals [R].

1. Tap + to open Add Expense [P].
2. Enter the amount and keep today’s date or choose an earlier date in the current month [R].
3. Choose one category and confirm [P].
4. Tap Save [P]; the app validates, saves, updates totals and checks alerts [R].

**Exceptions [R]:** invalid amount, missing category or failed save keeps the input. Cancel saves nothing.

**MVP limitation:** past-month entry is not supported, so yesterday’s expense cannot be entered on the first day of a month. Historical entry is a possible enhancement [F].

```mermaid
flowchart TD
    D["Dashboard"] -->|Add button| A["Add Expense"]
    A -->|Category| C["Select Category"]
    C -->|Confirm| A
    A -->|Save| D
    A -.->|Invalid or failed save| A
    A -.->|Cancel| D
```

## WF-03: Viewing monthly reports

**Purpose:** understand this month’s spending. **Start:** Dashboard. **Outcome:** totals and categories reviewed.

1. Open the Report tab [P].
2. Read Spent, Budget, Left and the daily chart [P layout; R calculations].
3. Read the category breakdown and Smart Insight [P layout; R calculations].

**Exceptions [R]:** no expenses shows “Add expense”; no budget shows spending and a setup prompt; loading failure offers retry. Month arrows are visible [P], but past-month reporting is Future [F].

```mermaid
flowchart TD
    D["Dashboard"] -->|Report tab| R["Monthly Report"]
    R -.->|No expenses| A["Add Expense"]
```

## WF-04: Managing the monthly budget

**Purpose:** set spending limits. **Start:** Budget tab, or first-time setup [R]. **Outcome:** saved budget used across the app [R].

1. Open Budget Management [P].
2. Enter a total above ₹0 [R].
3. Optionally allocate amounts by category [R].
4. Save [P]; the app validates, saves and rechecks alerts [R].

**Exceptions [R]:** blank total or over-allocation blocks saving; Reset restores saved values; a failed save keeps the input. Budgets carry into the next month.

```mermaid
flowchart TD
    D["Dashboard"] -->|Report tab| R["Monthly Report"]
    R -->|Budget tab| B["Budget Management"]
    B -->|Save Budget| D
    B -.->|Invalid values| B
```

## WF-05: Budget alerts

**Purpose:** warn the student near or over a limit. **Start:** an expense or budget changes [R]. **Outcome:** current alerts are available.

1. The app checks the total budget and each category with an allocation above ₹0 [R].
2. Usage of 80–100% is Near limit; above 100% is Exceeded [R].
3. A move to a higher level shows a banner [R].
4. The bell opens Budget Alert [P]; View Full Report opens the report [P].

**Exceptions [R]:** no budget means no alerts; a category without an allocation is covered by the total budget only; edits and deletions update or remove alerts; an empty list shows “No alerts”.

```mermaid
flowchart TD
    C["Expense or budget changes"] -.-> E{"Usage"}
    E -.->|Below 80%| N["No alert"]
    E -.->|80 to 100%| W["Near limit"]
    E -.->|Above 100%| X["Exceeded"]
    D["Dashboard"] -->|Bell| A["Budget Alert"]
    W -.-> A
    X -.-> A
    A -->|View Full Report| R["Monthly Report"]
    A -.->|Close| D
```

## WF-06: Editing or deleting an expense [R]

**Proposed journey; not in Figma.** **Purpose:** correct mistakes. **Start:** one of the five most recent expenses on the Dashboard, listed newest first. **Outcome:** totals are accurate.

1. Tap the expense.
2. Edit and save, or choose Delete and confirm.
3. The app updates totals, report and alerts.

Older expenses cannot be edited or deleted; that and full history are Future [F]. A changed date must be in the current month, up to today; a previous-month expense can keep its original date. After a deletion, the next most recent expense joins the list.

**Exceptions:** cancel changes nothing; invalid or failed changes are not applied. No edit screen is designed; it could reuse the Add Expense layout.

```mermaid
flowchart TD
    D["Dashboard: five most recent"] -.->|Tap expense| E["Edit expense"]
    E -.->|Save valid change| D
    E -.->|Delete| C{"Confirm?"}
    C -.->|Yes| D
    C -.->|Cancel| E
    E -.->|Cancel| D
```

## WF-07: Password reset [R]

**Proposed journey; not in Figma.** **Purpose:** restore access. **Start:** Forgot password on Login (link is [P]). **Outcome:** a new password is set.

1. Enter the account email.
2. See the same confirmation whether or not the account exists.
3. Open the emailed link and set a new password.
4. Log in.

**Exceptions:** a used or expired link requires a new request. No reset screen is designed.

```mermaid
flowchart TD
    L["Login"] -.->|Forgot password| E["Enter email"]
    E -.-> M["Same confirmation for any email"]
    M -.->|Emailed link, if account exists| V{"Link valid?"}
    V -.->|Yes| P["Set new password"]
    V -.->|Used or expired| E
    P -.-> L
```

## WF-08: Logout and account deletion [R]

**Proposed journey; not in Figma.** **Purpose:** end access or remove data. **Start:** Profile tab (only its icon is [P]), or the external deletion web page. **Outcome:** user is signed out, or deletion is completed.

- **Logout:** choose Log out; return to Login.
- **In-app deletion:** choose Delete account, read what is deleted, what may be retained and the timing, enter the password and confirm. The app acknowledges the request, ends the session and notifies the user on completion.
- **Web deletion:** open the external web page, verify identity and confirm the request. The same deletion process follows.

**Exceptions:** cancel, a wrong password or no network deletes nothing. Associated data is deleted subject to lawful retention. No Profile, deletion screen or web page exists yet. The external web resource is required by Google Play.

```mermaid
flowchart TD
    P["Profile"] -.->|Log out| L["Login"]
    P -.->|Delete account| I["Deletion details"]
    I -.->|Cancel| P
    I -.->|Password and confirm| R["Request received"]
    H["External web page"] -.-> V["Verify identity and confirm"]
    V -.-> R
    R -.-> X["Delete data, subject to lawful retention"]
    X -.-> N["Notify user"]
```
