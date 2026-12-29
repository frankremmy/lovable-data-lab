# Guide

## Stage 1: Build the app

You need about 30 minutes and 1 to 3 of the free plan's 5 daily build credits. The credits reset at midnight UTC.

**1. Create a free account** at https://lovable.dev. Don't add a card; the free plan covers this lab.

**2. Start a project with this prompt.** Paste it as it is:

```text
Build a small web app called Case Notes for support engineers.

- People sign in with email and password.
- After signing in, they see a list of their own cases, newest first.
- They can add a case with a title, a status (open or solved) and notes, and they can delete a case.
- Store the cases in one database table called "cases" with these columns: id, user_id, title, status, notes, created_at.
- Use row level security so each signed-in user can only see, add, change and delete their own cases. Use a separate policy for each action.
- Read and write the table from the browser as the signed-in user. Don't use the service role.
- If the list is empty, show the text "No cases yet".
- If the database returns an error, show the error message on the page.
- Don't add sample data. Keep the design plain.
```

If it asks to enable cloud services, choose **Enable services**. That's the database and the sign-in.

**3. Add two test users.** Go to **More**, then **Users**, then **Add user**, and create each account directly instead of sending an invitation:

- `ada@example.com`
- `ben@example.com`

Choose any test password you don't use elsewhere. `example.com` is reserved for examples, so no real person gets an email.

Any two accounts work. If you use your own, read "Ada" as the first account and "Ben" as the second. Keep the cases made up, and leave real email addresses out of the evidence files.

**4. Add cases in the preview.** Sign in as Ada and add three:

- `Checkout shows a blank page`
- `Domain won't verify`
- `Password reset email missing`

Sign out, sign in as Ben, and add two:

- `Invoice shows the wrong total`
- `Images upload sideways`

**5. Check the app.** Look at Ben's list, then sign in as Ada and look at hers. Each should show only their own cases.

**6. Check the database.** Go to **More**, **Database**, **Manage**, **SQL editor**, and run:

```sql
select user_id, count(*) from public.cases group by user_id;
```

You should see two user IDs, each with the number of cases that account added. The access rules are already recorded in [`evidence/01-access-rules.md`](evidence/01-access-rules.md).

**7. Send me** what Ada and Ben each saw, and the query result. Then we commit and push stage 1.

## Stage 2: "My data has disappeared"

Don't open `evidence/00-rehearsal.md` yet. It holds the answers.

**1. Predict.** You're about to remove the rule that lets people view their own cases. Write down:

- a) Will Ben see an error, or an empty list?
- b) Are his cases still in the database?
- c) Can he still add a new case?

**2. Remove the rule** in the SQL editor. Lovable warns you that this is destructive. It removes the rule, not the cases.

```sql
drop policy "Users can view their own cases" on public.cases;
```

**3. Be the customer.** Sign in as Ben. Look at the list, then try to add a case called `Test after the change`. Copy any message exactly.

**4. Be the support engineer.** Find out why, using these in any order:

```sql
select user_id, count(*) from public.cases group by user_id;
```

```sql
select policyname, cmd from pg_policies where schemaname = 'public' and tablename = 'cases';
```

**5. Put the rule back.** This is the same rule as in the project's migration file, so the project and the database match again.

```sql
create policy "Users can view their own cases" on public.cases for select to authenticated using (user_id = (select auth.uid()));
```

**6. Check** that Ben's cases are back, and whether `Test after the change` was saved.

**7. Send me** your predictions, what Ben saw, both query results, and the cause in your own words.

## Stage 3: The fault nobody reports

The guide for this stage comes after stage 2.
