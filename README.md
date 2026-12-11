# Family Rhythm

A mobile-first, family habit tracker for daily routines, weekly commitments, meals, and shared household progress.

## How it works

- GitHub Pages hosts a static Progressive Web App.
- Supabase Auth provides individual household logins.
- Supabase Postgres and Realtime sync tasks and completions across family members.
- Row-level security keeps each household's data separate.

## Setup

1. Create a free Supabase project at https://supabase.com.
2. Open **SQL Editor** in Supabase and run `supabase/schema.sql`.
3. Copy `config.example.js` to `config.js` and fill in the **project URL** and **publishable/anon key**. These are public client settings, **never use service-role or secret keys**.
4. In Supabase Authentication → URL Configuration, set the site URL to `https://thejacobbennett.github.io/family-rhythm/` and add it to redirect URLs.
5. GitHub repository → Settings → Pages → Source: **Deploy from a branch**, `main` / `/(root)`.
6. Open `https://thejacobbennett.github.io/family-rhythm/` in Safari → Share → Add to Home Screen.

You can explore demo mode with no Supabase configured, but demo state is local to the current device and does not sync.

## Household invitations

The first person signs up and clicks **Create household**. Another person signs up and uses the household invitation code in **Join household**. Shared changes appear on each phone.

## Security

Every household record is protected by row-level security. Invitation codes are random and should be treated as private; anyone with the code and an account can join while invitations are enabled. Rotate the code after inviting your household using the regenerate button. Do not commit passwords or database secret keys.

## Limitations

This is the first working release, not a production-audited service. Online connection is required for synchronized changes; installed PWA files may be cached offline but writes cannot sync until reconnected. Email confirmation depends on your Supabase Auth settings. Larger households and more complex child-specific assignments can be added in future releases.
