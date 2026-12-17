# SGCD Smart Library

A mobile-friendly college library system: student registration & login, book categories with search,
borrow requests with admin approval, 10-day countdown, returns, late fines, wishlist, notifications and an
admin dashboard with monthly PDF reports.

**Stack:** plain HTML/CSS/JS front end (no build step) + **Supabase** (Postgres, Auth, Row Level Security) + **GitHub Pages** hosting.

```
index.html          the whole app
config.js           your Supabase URL + publishable key (edit this)
supabase/schema.sql database tables, security rules, sample books
```

## 1. Create the Supabase project
1. Go to <https://supabase.com> -> **New project** (free plan is fine). Wait until it is ready.
2. **SQL Editor -> New query**, paste all of `supabase/schema.sql`, press **Run** (run it once).
3. **Authentication -> Providers -> Email**: turn **OFF "Confirm email"** (students sign up with an internal email made from
   their name, so there is no real inbox to confirm). Save.
4. Create the admin user: **Authentication -> Users -> Add user -> Create new user**
   - Email: `admin@sgcd-library.app`
   - Password: choose a strong password, tick **Auto Confirm User**
5. Back in **SQL Editor**, run:
   ```sql
   insert into public.profiles (id, name, card, role)
   select id, 'admin', 'ADMIN', 'admin' from auth.users where email = 'admin@sgcd-library.app';
   ```
   The admin logs in with name `admin` and the password from step 4.

## 2. Connect the app
**Project Settings -> API Keys**: copy the **Project URL** and the **Publishable key** (`sb_publishable_...`) into `config.js`.
(A legacy `anon` key also works. Never put a **secret** key or the `service_role` key in this project.)

## 3. Put it on GitHub and publish
1. Create a new GitHub repository and upload all files (keep the folder structure; `.nojekyll` must stay).
2. Repository **Settings -> Pages -> Build and deployment**: Source = **Deploy from a branch**, Branch = `main`, folder = `/ (root)`. Save.
3. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

To test locally run `python3 -m http.server` in this folder and open <http://localhost:8000>. (Opening the file directly
with `file://` will not work: login needs https or localhost.)

## How it works
- **Login is by name + password.** Each student's Supabase account uses an internal email derived from their name
  (`u<hash>@sgcd-library.app`), so no public lookup is needed and nothing about users is exposed before login.
  Names and library card numbers must be unique, and the name `admin` is reserved.
- **Security is enforced in the database** (Row Level Security + triggers): students can only read their own
  requests/wishlist/notifications, can only create *pending* borrow requests, cannot borrow reference books or borrow
  while a book is overdue, and cannot approve anything. Only the admin can add books, approve/reject, edit
  countdowns, handle fines, and see all students.
- Rules: 10-day loan; fine of 2 tk per full day once the book is 1 day overdue; collecting a fine settles the loan.
- Use the **refresh** button (top right) to load the latest data from other users.
- Passwords need at least 6 characters (a Supabase requirement).

## Notes
- `schema.sql` is meant to be run once on a fresh project. To start over, delete the tables or create a new project.
- The publishable (or anon) key in `config.js` is public by design. Do not disable Row Level Security.
- The PDF report is generated in the browser.

## Privacy & access
- **Not logged in = no data.** The page itself is a static file, but without logging in it only shows the welcome and
  login screens. Every table is locked by Row Level Security and the `anon` role has no access to any table.
- **Only the admin can see everything.** Students see the book catalogue plus their *own* requests, wishlist and
  notifications. They cannot read other students or the admin's data, even by calling the Supabase API directly.
- Keep these private: your Supabase account login, the database password and the `service_role` key. Anyone who has
  them can read the database. The publishable key in `config.js` is safe to publish.
- The admin password is the one you set in Supabase. Change it there any time (Authentication -> Users).

### Already ran an older `schema.sql`?
Run this once to apply the tightened rules:
```sql
drop function if exists public.email_for_name(text);
revoke all on public.profiles, public.books, public.requests, public.wishlist, public.notifications from anon;
revoke execute on function public.is_admin() from anon, public;
grant  execute on function public.is_admin() to authenticated;
```
Accounts created with the older version used a different internal email, so those students need to register again.
