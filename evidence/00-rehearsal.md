# Rehearsal (spoilers for stages 2 and 3)

Read this after you've made your own predictions.

Run in the SQL editor on 29 December 2026 with made-up user IDs: three cases for Ada, two for Ben. The rules for the missing-rule and open-rule cases were tested on throwaway copies of the table. The whole test ended in a deliberate error, so the database undid it. A check afterwards showed 0 rows, one table and four rules.

| Test | Result |
|---|---|
| SQL editor counts all cases | 5 |
| Ada counts cases | 3 |
| Ben counts cases | 2 |
| Ben counts cases, no SELECT rule | 0, with no error |
| Ben adds a case, no SELECT rule | works |
| Ben adds a case and reads it back, no SELECT rule | `new row violates row-level security policy` |
| Ben counts cases, SELECT rule set to `true` | 5 |

Raw output:

```text
REHEARSAL editor=5 ada=3 ben=2 ben_no_rule=0 add=[ok] add_and_read_back=[new row violates row-level security policy for table "t_norule"] ben_open_rule=5
```

## What the app's code adds

From reading `src/components/case-notes-app.tsx`. Stages 2 and 3 later confirmed the first two points in the app. The third hasn't been tested.

- The page adds a case and reads it back in one request. Without the SELECT rule, adding should fail with an error that blames the new row, although the INSERT rule is fine.
- The page also filters by the signed-in user. With a rule that's too open, the list should still look right.
- The page removes a case from the list whenever the delete returns no error. Without the DELETE rule, a case should vanish, then come back after a refresh.
