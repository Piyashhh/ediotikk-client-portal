# EDIOTIKK Client Portal

A lightweight client project intake form and private admin dashboard.

## Deploy
1. Open **Settings → Pages**.
2. Under Build and deployment, choose **Deploy from a branch**.
3. Select `main` and `/(root)`, then Save.
4. Public form: `https://piyashhh.github.io/-ediotikk-client-portal/`
5. Admin dashboard: append `#admin` to the URL.

## Backend
Supabase project URL and publishable key are configured in `index.html`. The public form calls the `submit_project` RPC. Admin sign-in and project access are protected by Supabase Auth and the database RLS policies.

Never put a Supabase service-role/secret key in this repository.
