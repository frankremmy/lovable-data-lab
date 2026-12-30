# Stage 3: The fault nobody reports

Run in the app and the SQL editor on 30 December 2026. The app wasn't published. The change under test was one extra rule that lets anyone signed in view every case:

```sql
create policy "Signed-in users can view cases" on public.cases for select to authenticated using (true);
```

The rule was in place for about two minutes, then removed.

## What the second account could read

A query with no user filter, run as the second account with the rules applied:

| When | Its own cases | The first account's cases |
|---|---|---|
| Before | 4 | 0 |
| With the extra rule | 4 | **3** |
| After removing it | 4 | 0 |

## What the app showed

Nothing different. After a refresh, the second account's list still had only its own 4 cases, because the page also filters by user. The filter hides the problem on screen, but it doesn't protect the data: the same signed-in account could ask the database for every case without using the page.

## What Lovable showed

- **No warning when the rule was added.** Removing it did bring up a "Confirm destructive operation" warning.
- **The Security page still said "No issues found"** and "Automatic and advanced checks are up to date". The results were 22 hours old, from before the change.
- **Run checks was greyed out**, with the note "Checks are up to date", so the check couldn't be run on the new rule.

This doesn't show that the check would miss the rule. It shows that a change made in the SQL editor didn't make the old results out of date, so "No issues found" described the earlier rules.

## Cause

The original rule, "Users can view their own cases", was still there and still correct. When a table has two view rules, a row can be read if **either** one allows it. The open rule allowed every row, so the careful rule no longer mattered.

## What to check in a real case

- Don't rely on how the app looks. List the rules and look for `true` as the condition.
- Test as a second user, without the page's filter.
- Check when the security results were produced, and whether the rules have changed since.
