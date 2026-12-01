# ISKCON Radhapur Sadhana Tracker

A mobile-first PWA for daily Sadhana tracking.

## Setup

1. Clone the repository.
2. Copy `.env.example` to `.env.local` and fill in Supabase credentials.
3. Install dependencies: `npm install`
4. Run Supabase migration: apply `supabase/migrations/0001_init.sql` to your Supabase project.
5. Run dev server: `npm run dev`

## Deployment

- Push to GitHub.
- Import to Vercel, set environment variables.
- Deploy.

## Roles

- Default registration role: USER.
- Promote admins via Supabase or SUPER_ADMIN.

## Notes

- Timezone: Asia/Kolkata.
- Private notes are never exposed in aggregate reports.
