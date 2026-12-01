# Migrating a Lovable or Bolt prototype to a production Next.js + Supabase stack

Lovable and Bolt are good at one thing: turning a description into a working screen. The gap between "working screen" and "working system" is where most of my paid work comes from.

I have spent the last few years building on Next.js, TypeScript and Supabase. Much of my recent work is taking prototypes founders are proud of and making them safe to put in front of paying users. The same handful of problems show up every time. Here they are, how to decide whether to patch or rebuild, and the order I fix them in.

## Why AI-generated prototypes break in production

None of these are exotic bugs. They are the defaults you get when a model optimises for "the page renders".

### Row Level Security is off

This is the one that ends companies. Supabase ships with RLS disabled on new tables. If you create a table through the dashboard, you get a warning; if you create it through the SQL that a generator writes, you often get nothing at all. The anon key is public by design, so any table without RLS is readable and writable by anyone who opens the browser console and copies it out of the bundle. I have found customer lists, invoices and internal notes this way, on sites that looked finished.

### The service-role key is in the client

It gets added to a file called something like `lib/supabase.ts`, imported by a client component, and prefixed `NEXT_PUBLIC_` so that "it works". That key bypasses RLS entirely. If you ship it, rotate it and read the logs; most people do not have logs detailed enough to audit the damage.

### Secrets in the bundle, generally

The same mistake happens with Stripe secret keys, OpenAI keys, Resend keys and database URLs. Anything imported into a file that ends up in the client bundle is public, whether or not you meant it. `NEXT_PUBLIC_` is a promise to the world, not a configuration convenience.

### No error handling

Generated code tends to look like this: `const { data } = await supabase.from('x').select()`. No `error` check, no loading state, no empty state. When a query fails the page renders blank, and the user assumes they did something wrong. Silent failure is worse than a crash, because a crash at least tells you where to look.

### N+1 queries

List pages are often written as a query per row, the simplest thing to generate. Twenty projects becomes twenty-one round trips: fine with seed data, slow with a real account.

### No indexes

Postgres scans the whole table for `where owner_id = ...` without an index. At fifty rows you will not notice; at fifty thousand you will, and you will be planning a migration on a live table.

### No migrations

The schema was created by clicking, by pasting SQL into the dashboard, or by a tool that rewrote it three times. There is no record of what the schema should be, so staging and production drift, and nobody can rebuild the database from scratch. This one is quiet until the day you need it.

### No auth guards

The UI hides the admin link, so it looks protected. The route itself has no check. Anyone can call it directly, and with RLS off, the data layer will not stop them either.

### No rate limiting

Sign-up, password reset, AI endpoints and contact forms are all open. A single script can burn your OpenAI credit or fill your database overnight, with nothing between the public internet and the expensive call.

## Rebuild or patch: a decision rule

The instinct after reading that list is to start again. Sometimes that is right, but a rebuild throws away the only thing the prototype has: decided product logic.

I use one test: ignore the code and look at the data model. If the tables and relationships are broadly the ones you would design today, patch in place. The failures above are operational: keys, policies, indexes, error paths. They are mechanical to fix, and fixing them does not require touching the UI.

If more than about a third of the screens depend on entities or relationships you would now restructure, rebuild. Patching a bad model means migration after migration to preserve data that does not match the product, and that takes longer than a clean build with the schema you now understand.

The middle case: the model is fine but business logic is spread across components. Keep the schema and the UI, and rewrite the data layer. That is usually a week, not a quarter.

## The migration path

### 1. Export, and get it into git

Download the project from Lovable or Bolt and push it to a private repository before you change a single line. Make one commit that represents the state you received, unmodified. It is the reference point you will diff against when something breaks, and your only clean "before". If the project is already on GitHub, clone it and check the default branch actually builds.

Then run the app locally with the production environment variables, not new ones, so you see what your users see.

### 2. Separate schema from code

Stop making schema changes in the dashboard. Initialise the Supabase CLI, link the project, and pull the current schema into a migration:

```bash
supabase init
supabase link --project-ref <your-project-ref>
supabase db pull
supabase migration new add_projects_rls
```

`db pull` records what exists today. From then on, every change is a file in `supabase/migrations`, reviewed like code and applied with `supabase db push`. This is what makes staging possible: without it you cannot build an environment that matches production, or test a policy before it goes live.

### 3. Move every secret to environment variables

Create `.env.local` for development and set the same names in your hosting provider. Keep two variables public, the Supabase URL and anon key, and nothing else. Then audit what actually shipped:

```bash
npm run build
grep -rl "service_role" .next/static
grep -rl "NEXT_PUBLIC_.*KEY" .next/static
```

The first should return nothing. The second is a prompt to check each match by hand. If a service-role key was ever in a deployed bundle, rotate it now and check the logs for use you cannot explain.

### 4. Enable RLS, then write the policies

Turn RLS on for every table in `public`, including the ones you think are internal. A table with RLS enabled and no policies denies everything, which is the correct starting point. Then add policies per operation.

One detail causes most of the confusion: policies are per command. A `select` policy does not grant `insert`. If an insert uses `.select()` to return the new row, as the example below does, you need a `select` policy as well, or the insert succeeds and the response comes back empty.

### 5. Guard routes at the middleware layer

Hiding a link is not access control. Add a middleware that refreshes the session and redirects unauthenticated requests away from protected paths, then check the user again inside each server action. Middleware is a convenience and a redirect; the check in the action is the one that matters, because server actions can be invoked directly.

### 6. Fix the data access patterns

Add an index for every filtered or sorted column, composite where the query uses both:

```sql
create index projects_owner_id_created_at_idx
  on public.projects (owner_id, created_at desc);
```

Select only the columns the page renders. `select('*')` is how a table with a `billing_address` column ends up in a JSON response to a browser that never displays it.

Then remove the N+1. Supabase can embed the count or the related rows in one request:

```ts
// Avoid a query per project; embed the count instead.
const { data, error } = await supabase
  .from('projects')
  .select('id, name, created_at, tasks(count)')
  .eq('owner_id', user.id)
  .order('created_at', { ascending: false })
  .limit(25)
```

If a page needs full related records, fetch the ids first and query the child table once with `.in('project_id', ids)`, then group in memory.

### 7. Replace silent failures with an error path

Every Supabase call returns `{ data, error }`. Check `error`, log the code and message server-side, and return something a user can act on. Add an `error.tsx` boundary per route segment so a render failure shows a real page, and a `not-found.tsx` for missing records.

The rule I use: the user gets a short, generic message; the log gets the detail. Never surface a Postgres error string to the browser, because it names your tables and constraints.

### 8. Preview deployments and a CI check

Connect the repository to your host so every pull request gets a preview URL, and point previews at a staging Supabase project, never production. Add one CI job that typechecks and lints:

```yaml
on: [pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
```

## Worked example: a projects table with owner-only access

Start with a role column on the profile, so an admin can be handled without weakening the owner rule:

```sql
create table public.profiles (
  id uuid primary key references auth.users (id) on delete cascade,
  role text not null default 'member'
    check (role in ('member', 'admin'))
);

alter table public.profiles enable row level security;

create policy "users read their own profile" on public.profiles
for select to authenticated
using ((select auth.uid()) = id);
```

The admin check goes in a `security definer` function. A policy on `profiles` that queried `profiles` would recurse, so the check cannot live inline:

```sql
create or replace function public.is_admin()
returns boolean
language sql
stable
security definer
set search_path = public
as $$
  select exists (
    select 1 from public.profiles
    where id = auth.uid() and role = 'admin'
  );
$$;
```

Now the table and its policies. `auth.uid()` is wrapped in a subquery so Postgres evaluates it once per statement rather than once per row:

```sql
create table public.projects (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references auth.users (id) on delete cascade,
  name text not null check (char_length(name) between 1 and 120),
  status text not null default 'active' check (status in ('active', 'archived')),
  created_at timestamptz not null default now()
);

alter table public.projects enable row level security;

create policy "read" on public.projects for select to authenticated
using ((select auth.uid()) = owner_id or (select public.is_admin()));

create policy "insert" on public.projects for insert to authenticated
with check ((select auth.uid()) = owner_id);

create policy "update" on public.projects for update to authenticated
using ((select auth.uid()) = owner_id)
with check ((select auth.uid()) = owner_id);

create policy "delete" on public.projects for delete to authenticated
using ((select auth.uid()) = owner_id);
```

`owner_id` is set from the session, never from the form, which is why the insert policy can be this strict. If the client sends `owner_id`, ignore it.

The server action that writes to it:

```ts
'use server'

import { revalidatePath } from 'next/cache'
import { z } from 'zod'
import { createClient } from '@/lib/supabase/server'

const schema = z.object({ name: z.string().trim().min(1).max(120) })

export async function createProject(formData: FormData) {
  const parsed = schema.safeParse({ name: formData.get('name') })
  if (!parsed.success) return { error: 'Name must be 1-120 characters.' }

  const supabase = await createClient()
  const { data: { user } } = await supabase.auth.getUser()
  if (!user) return { error: 'Sign in to create a project.' }

  const { data, error } = await supabase
    .from('projects')
    .insert({ name: parsed.data.name, owner_id: user.id })
    .select('id, name, status, created_at')
    .single()

  if (error) {
    console.error('createProject', error)
    return { error: 'Could not create the project.' }
  }

  revalidatePath('/projects')
  return { data }
}
```

`auth.getUser()` validates the token with Supabase rather than trusting the cookie, so it is the right call in a server action. Note that `revalidatePath` is only called on success: caching a failed write is a subtle way to make a bug look intermittent.

## Checklist

Work through this before you take real money.

- Every table in `public` has RLS enabled.
- Every table has explicit policies for select, insert, update and delete.
- No `service_role` key anywhere in `.next/static`, and no secret behind `NEXT_PUBLIC_`.
- Schema lives in `supabase/migrations`, and a fresh database can be built from those files alone.
- Staging exists and was built from the same migrations.
- Protected routes redirect when there is no session, and every server action re-checks the user.
- Every filtered or sorted column has an index.
- No `select('*')` in a page that renders a subset of columns.
- No query inside a loop on a list page.
- Every Supabase call checks `error`, logs detail server-side and shows a generic message.
- An `error.tsx` exists for the main route segments.
- Rate limiting is in front of sign-up, password reset and any AI or email endpoint.
- CI runs typecheck and lint, and pull requests get their own preview URL.

The prototype is not the problem. The defaults are. Most of this list is a few days of work, and doing it in this order means each step is verifiable before the next one depends on it.
