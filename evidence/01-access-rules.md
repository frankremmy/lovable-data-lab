# Stage 1: the access rules Lovable wrote

Checked in the SQL editor on 29 December 2026, straight after the build and before any users existed. The check with two users is at the end.

## The four rules

| Action | Rule | Who may see or touch the row | Check on new data |
|---|---|---|---|
| SELECT | Users can view their own cases | `user_id = (select auth.uid())` | |
| INSERT | Users can add their own cases | | `user_id = (select auth.uid())` |
| UPDATE | Users can update their own cases | `user_id = (select auth.uid())` | `user_id = (select auth.uid())` |
| DELETE | Users can delete their own cases | `user_id = (select auth.uid())` | |

All four apply to `authenticated`, which means anyone signed in. Row level security is on (`relrowsecurity = true`). The live rules match the project's migration file.

## Things worth knowing

- `cases.user_id` has no foreign key to the users table. If an account is deleted, its cases stay in the table with no owner.
- The `anon` role (not signed in) holds full table permissions, although the migration never grants them. No rule applies to `anon`, so row level security still gives it no rows.
- The SQL editor connects as `postgres`, the table's owner, so the rules don't apply to it. It sees every row.

## Lovable's security check

Both the automatic and the advanced checks were run on the finished app: **No issues found**, across all 10 areas. This is the baseline for stage 3, where one rule is made too open and the check is run again.

## Check with two users

29 December 2026. Two accounts signed in to the app in turn and added three cases each.

| Account | Cases in the table | Cases it can see | Of those, belonging to the other account |
|---|---|---|---|
| First | 3 | 3 | 0 |
| Second | 3 | 3 | 0 |

The table holds 6 cases in total. In the app, the second account's list showed only its own three, although the first account's cases were already in the table. The first account's list was only looked at before the second had any cases.

The app's list can't prove the rules work, because the page also filters by user. So the "can see" numbers come from the database: a query with no user filter, run once as each account with the rules applied.
