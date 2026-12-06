# Our Secretary — shared life PWA (GitHub Pages + Supabase)

## What works now
Auth for two users, private/shared tasks with RLS, spaces, nested subtasks, priorities, assignees, deadlines vs. work dates, prep lead times, recurring tasks, carry-forward with history, Today screen with next-best-action, overdue/at-risk/overload/conflict detection, morning/midday/evening/shared/weekly reports with Done/Start/Snooze/Tomorrow/Need help, status updates, realtime sync, BUZZ with Done/Working/More time/Help acknowledgements (dismissal never completes a task), calendar (week/month/agenda), search, activity log, JSON export, installable PWA.
Real push (works when the app is closed) is sent by the Supabase Edge Function in `supabase/functions/send-reminders`.

## Not built yet
File attachments (add Supabase Storage), full collaborator lists, per-category colour editing, a dedicated activity-history screen (data is already in `activity`), timezone-aware quiet hours (edge function uses UTC).

## 1. Supabase
1. Create a project at supabase.com.
2. Authentication → Sign In / Providers → turn ON **Allow anonymous sign-ins** (this removes sign-up/sign-in; the app signs in silently).
3. SQL Editor: paste and run `supabase/schema.sql`.
4. Project Settings → API: copy Project URL and anon key into `config.js`.
5. Open the app on both phones, enter your names and the **same secret code** (long and private, e.g. `ahmed-yasmin-7392-kx`). Max two people per code. Anyone who knows the code and a partner's name could join, so keep it secret. On a new device, enter the same name + code to get your data back.

## 2. Push notifications (VAPID)
```
npx web-push generate-vapid-keys
```
Put the **public** key in `config.js`. Then:
```
supabase login && supabase link --project-ref YOUR_REF
supabase secrets set VAPID_PUBLIC=... VAPID_PRIVATE=... VAPID_SUBJECT=mailto:you@example.com
supabase functions deploy send-reminders --no-verify-jwt
```
Schedule it every 5 minutes (SQL Editor, after enabling the pg_cron and pg_net extensions):
```sql
select cron.schedule('reminders','*/5 * * * *',$$select net.http_post('https://YOUR_REF.supabase.co/functions/v1/send-reminders')$$);
```
Each of you then opens the app → More → "Enable push on this device".
iOS requires iOS 16.4+ and "Add to Home Screen" before push works.

## 3. GitHub Pages
Push this folder to a repo (files at the root), then Settings → Pages → Deploy from branch → `main` / root. Open the URL on both phones and install ("Add to Home Screen").

## Notes
- The BUZZ edge function repeats unacknowledged buzzes according to each recipient's insistence level (gentle 4h/max 3, persistent 1h/max 6, insistent 15m/max 12) and skips quiet hours.
- Never commit the service-role key or VAPID private key.
