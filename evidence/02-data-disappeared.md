# Stage 2: "My data has disappeared"

Run in the app and the SQL editor on 30 December 2026, signed in as the second account. The change under test was one removed access rule: `Users can view their own cases`.

## What the customer saw

- The list was empty and said "No cases yet". There was no error.
- Adding a case called `Test after the change` failed with:

```text
new row violates row-level security policy for table "cases"
```

## What the database showed

Cases per account, while the rule was missing:

| Account | Cases |
|---|---|
| First | 3 |
| Second | 3 |

Rules on the table, while the rule was missing:

| Action | Rule |
|---|---|
| INSERT | Users can add their own cases |
| DELETE | Users can delete their own cases |
| UPDATE | Users can update their own cases |

## Cause

The rule that lets people view their own cases was missing. It caused both symptoms.

- **The empty list.** When no rule lets someone read a row, the database leaves the row out and gives no error. The page got zero rows back and said "No cases yet". The SQL editor still counted every case because it connects as the table's owner, and the rules don't apply to the owner.
- **The failed save.** The page saves a case and reads it back in one request. The rule for adding cases allowed the save, but reading the row back needs the view rule. The database cancelled the whole request, so nothing was saved. The error names the new row, which makes the add rule look guilty when it was fine.

## Fix and check

The rule was put back with the same definition as in the project's migration file. Adding the case then worked. Checked in the database afterwards:

- All four rules are there again, with the same conditions as in stage 1.
- The table holds 7 cases: the original 6 and one `Test after the change`. The failed attempt saved nothing.
- The first account can see its 3 cases and the second its 4. Neither can see the other's.

## A second symptom after the fix

With the rule back, the page still showed only the new case. The other three were missing from the list, although the account could see all 4 in the database.

The page loads the list once, when it opens. When someone adds a case, it puts that case on top of the list already on screen and doesn't load the list again. This list had been loaded while the rule was missing, so it was still empty underneath.

After a refresh, all 4 cases were there, including `Test after the change`.
