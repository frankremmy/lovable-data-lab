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

In stage 2 a rule was missing, and the customer noticed at once. Now you'll add a rule that's too open. Use made-up cases only, and don't publish the app while this rule is in place.

**1. Predict.** The new rule lets anyone signed in view every case. Write down:

- a) Will the second account's list in the app change?
- b) Could the second account read the first account's cases from the database?
- c) Will Lovable's security check find it?

**2. Run the check below first**, before you change anything, so you have a "before" result. It asks the database what the second account can see. It ends in an error on purpose: the error text is the answer, and nothing is changed.

```sql
do $$
declare
  b uuid;
  own int;
  others int;
begin
  select id into b from auth.users order by created_at offset 1 limit 1;
  perform set_config('role', 'authenticated', true);
  perform set_config('request.jwt.claims', json_build_object('sub', b, 'role', 'authenticated')::text, true);
  select count(*) filter (where user_id = b), count(*) filter (where user_id <> b)
    into own, others from public.cases;
  raise exception 'second account sees: own=% others=%', own, others;
end $$;
```

**3. Add the rule that's too open.**

```sql
create policy "Signed-in users can view cases" on public.cases for select to authenticated using (true);
```

**4. Look at the app** as the second account. Refresh first. Does anything look different?

**5. Run the check from step 2 again.** Compare the two results.

**6. Run Lovable's security check.** Go to **More**, then **Security**. If **Run checks** is greyed out, write down what the page says and how old the results are. That's a finding too.

**7. Remove the extra rule.** Do this even if you stop halfway.

```sql
drop policy "Signed-in users can view cases" on public.cases;
```

**8. Run the check from step 2 once more.** `others` should be 0 again.

**9. Send me** your predictions, what the app showed, the three check results and what the Security page said.

## Stage 4: Answer the customer

Three short pieces of writing about the stage 2 fault. Imagine this message (it's made up):

> Hi, all my cases have disappeared! The page just says "No cases yet". I had three this morning. When I try to add a new one I get "new row violates row-level security policy for table "cases"". Did you delete my data??

**1. The reply to the customer**, in `docs/customer-reply.md`. Up to 150 words. Answer the real worry first: is the data safe? Then say what happened, what you did and what they should do now. Leave out terms they won't know.

**2. A help article**, in `docs/help-article.md`. Up to 400 words, for someone who built an app with Lovable and sees an empty list. Cover:

- how to check whether the data is still there
- how to see which access rules exist
- how to put a missing view rule back
- why they need to refresh the page afterwards

**3. A bug report for the product team**, in `docs/bug-report.md`. Use the stage 3 finding: rules changed in the SQL editor, but the Security page still said its checks were up to date. Give the steps, what you expected, what happened and why it matters. Say what you didn't test.

The facts for all three are in [`evidence/02-data-disappeared.md`](evidence/02-data-disappeared.md) and [`evidence/03-too-open.md`](evidence/03-too-open.md).
