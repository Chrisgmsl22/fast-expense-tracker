# Example PR body

This historical example reformats [PR #108](https://github.com/Chrisgmsl22/fast-expense-tracker/pull/108)
and reuses its screenshots. It demonstrates evidence and explicitly records
missing gates. It is not a completed example of the current verification policy.

## Summary

- Update the README to describe the shipped app and the local Docker setup.
- Add screenshots of the dashboard, expenses list, and shared-expense form so readers can see the app with demo data.

## Scope (in)

- Document authentication configuration, the database variable, and migration and seed order.
- Add three screenshots from the running app and document how to refresh them.

## Scope (out)

- Product behavior and database schema changes.

## Risk and review

Routine: documentation of existing screens, no product behavior change.
An independent review of the documentation and QA evidence would be required
under today's policy; the source record does not establish that review.

## Test plan

### Browser scenarios

Used the English app at `5a3d773`, with invented October 2026 data in a local Demo account. Captured the desktop browser at 1512 px wide. [Screenshot provenance](../screenshots/README.md)

1. **Dashboard.** Open the populated month and check that the dashboard fits the window. The dashboard rendered with no horizontal overflow.

    ![Desktop dashboard showing the populated demo month](https://raw.githubusercontent.com/Chrisgmsl22/fast-expense-tracker/cc2badb4eb28c1531f3e72fe9a26b4bea70d1e65/docs/screenshots/dashboard.png)

2. **Expenses list.** Open the list for the same month and check that the demo rows render without horizontal overflow. The rows rendered and the page fit the window.

    ![Desktop expenses list with invented October entries](https://raw.githubusercontent.com/Chrisgmsl22/fast-expense-tracker/cc2badb4eb28c1531f3e72fe9a26b4bea70d1e65/docs/screenshots/expenses.png)

3. **Shared-expense preview.** Open Add expense and enter MXN 1,250 with sharing enabled. The expected share at 68% was MXN 850. The form displayed MXN 850 before saving.

    ![Add expense form showing MXN 850 as the user's share of MXN 1,250](https://raw.githubusercontent.com/Chrisgmsl22/fast-expense-tracker/cc2badb4eb28c1531f3e72fe9a26b4bea70d1e65/docs/screenshots/add-expense.png)

### QA matrix (historical evidence)

| Scenario             | Setup and action                | Expected                         | Observed / status            | Evidence     |
| -------------------- | ------------------------------- | -------------------------------- | ---------------------------- | ------------ |
| Dashboard desktop    | Demo user, populated month      | Fits window                      | Pass, no horizontal overflow | Screenshot 1 |
| Expense list desktop | Same month                      | Rows fit window                  | Pass                         | Screenshot 2 |
| Split preview        | MXN 1,250, 68%                  | MXN 850                          | Pass                         | Screenshot 3 |
| Mobile visuals       | Repeat at about 390×844         | No layout or control regressions | Blocked: not recorded        | None         |
| Docker setup         | Fresh install, migrate and seed | App starts                       | Blocked: not recorded        | None         |

A new PR with required evidence gaps like these remains blocked until verified.

### Automated checks

- `pnpm test:coverage` passed with 2,306 tests across 158 files. The existing Vitest coverage-version warning remained.
- TypeScript, Prettier, Git diff, local link, and image path checks passed.
- The recorded browser checks cover desktop. The PR did not record mobile verification or a fresh Docker setup run.

## Deployment configuration

N/A: documentation only.

## Notes

The diagram shows how the README screenshots were verified.

```mermaid
flowchart TD
    A["Sign in to the local Demo account"] --> B["Select the populated October month"]
    B --> C["Dashboard: check horizontal overflow"]
    B --> D["Expenses: check rows and horizontal overflow"]
    D --> E["Add expense: enter MXN 1,250 and enable sharing"]
    E --> F["Verify the MXN 850 preview at 68%"]
```
