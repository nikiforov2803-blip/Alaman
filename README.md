# ALAMAN FC — Official Website

Premium dark football-club website built with Vite, vanilla JavaScript and Supabase.

## Requirements
- Node.js 20+
- A Supabase project
- GitHub repository with GitHub Pages enabled

## Local setup

```bash
npm install
cp .env.example .env
```

Fill `.env` with the Supabase Project URL and the public anon/publishable key:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_ANON_OR_PUBLISHABLE_KEY
```

Never put a Supabase `service_role` key in this project or in GitHub.

Run the SQL in `supabase/migrations/001_initial_schema.sql` using the Supabase SQL Editor. Then create the first administrator:

1. In Supabase Dashboard → Authentication → Users, create/invite the president's account.
2. Copy that user's UUID.
3. In SQL Editor run the following, replacing the UUID with the exact Auth user ID:

```sql
insert into public.admins (user_id, role)
values ('00000000-0000-0000-0000-000000000000', 'president');
```

Only a user whose UUID is present in `public.admins` receives administrative rights. Do not add the captain or players to this table. Disable public sign-ups in Supabase Auth after creating the president account.

## Run and build

```bash
npm run dev
npm run build
npm run preview
```

## GitHub Pages

Set Vite `base` to `./` for project-site deployment, build with `npm run build`, and publish the `dist` directory using GitHub Actions or Pages artifact deployment. The included app uses hash routing so deep links work on static hosting. Configure the two VITE environment values as build-time GitHub Actions secrets/variables. They are public client credentials; RLS is the security boundary.

## Current features
- Public home, squad, player detail, match center, match detail, statistics, news, article and about pages.
- Responsive dark/metal visual system and mobile navigation.
- Supabase Auth login with a database-backed `admins` allowlist check.
- Admin dashboard with player, match, news and club-settings CRUD.
- Uploads to public Supabase Storage buckets for player images, news covers and club logo.
- SQL RLS policies and aggregate statistics view.
- Player deletion is implemented as archival (`is_visible=false`) to preserve historical references.

## Important implementation notes
- `match_events` is the canonical event ledger. Add one `goal` row per goal; do not also increment a separate player goals field.
- Match score is stored on `matches`; the SQL view uses match score for club W/D/L and match-event rows for player scorer/assist rankings. The club-level goal total therefore follows official match scores and avoids counting event rows twice.
- Admin event editor and media gallery are not yet exposed as full dashboard screens in this initial project version. Match events can be maintained through Supabase Table Editor until that UI is added.
- Player appearance totals are not currently derived; the player page shows a dash until appearance tracking is populated and wired.
- External hero photo is a temporary Unsplash background. Replace it with an owned club image before launch. Put the official emblem at `public/assets/images/alaman-logo.png` or upload it in Club Settings.

## Project structure

```text
src/
  admin/       authenticated admin screens and CRUD
  components/  shared layout
  pages/       public pages
  services/    Supabase client and data access
  styles/      responsive design system
  utils/       formatting and escaping
supabase/migrations/  schema, views, RLS and Storage policies
public/assets/images/  static brand assets
```
