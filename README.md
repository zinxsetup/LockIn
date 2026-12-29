# LockIn 2.0

A dark, monochrome personal workspace with username/password accounts, cloud-synced tasks, a customizable daily rhythm, and a focus timer.

## Files

- `index.html` — complete frontend. This replaces the old `index.html`.
- `supabase/schema.sql` — database tables and row-level security policies.

## 1. Create the Supabase project

1. Create a free project at [supabase.com](https://supabase.com/).
2. In the Supabase dashboard, open **SQL Editor**, paste all of `supabase/schema.sql`, and run it.
3. Open **Project Settings → API** (or **Data API**) and copy the Project URL and the `anon` / publishable key.
4. In Supabase, open **Authentication → Providers → Email** and disable **Confirm email**. This app uses a synthetic internal email address derived from each username, so users cannot receive confirmation or password-reset emails. This is suitable for a small private prototype, not a production identity system.
5. In `index.html`, replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY` with the values from your project.

Only use the public anon/publishable key in the browser. **Never put the service-role key in `index.html` or commit it to GitHub.** Row-level security is enabled on both data tables.

## 2. Deploy on Vercel

1. Upload/commit the contents of this folder to your GitHub repository. Replace the old root `index.html` with this one, and add the `supabase` folder.
2. In Vercel, make sure the project is connected to that repository and the root directory is the repository root.
3. No build command is required. The site is static HTML; deploy with the default settings (or leave Build Command empty and Output Directory as `.`).

## Account behavior and limitations

- Usernames are 3–24 lowercase letters, numbers, or underscores. The app lowercases usernames before sign-in.
- Passwords are handled by Supabase Auth; this app does not store passwords itself.
- Supabase Auth stores the synthetic address `username@users.lockin.invalid` as the login identifier. Email confirmation must be disabled or account creation will not complete.
- Because users do not provide a real email address, there is no email-based password recovery. If a user forgets their password, an administrator would need to reset it in Supabase.
- The synthetic-email method is a lightweight username-login workaround. For a public launch with many users, use a proper username mapping/identity service and provide a recovery method.

## Included features

- Separate user accounts and per-user cloud data
- Add, complete, and delete tasks
- Today's task count and completion progress
- Add, edit, delete, and reorder daily rhythm items
- 25-minute focus timer followed by a 5-minute break
- Responsive layout and dark monochrome styling
