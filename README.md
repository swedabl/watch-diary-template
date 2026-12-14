# Build Your Own Watch Diary (PWA)

A mobile-friendly, installable accuracy-tracking log for a mechanical/quartz
watch. Log a check-in with a photo (its EXIF timestamp is the reference
clock), type what the watch itself displays, and the app computes your daily
drift rate, a resting-position advisor ("does dial-up or dial-down run
faster for you?"), a weekly expandable log, and basic duplicate-entry
detection.

No build step, no framework, no backend code to run — static HTML/CSS/JS
plus a free [Supabase](https://supabase.com) project for storage.

<p>
  <img src="screenshots/dashboard.png" alt="Dashboard: stat cards, resting-position advisor, and drift chart" width="360" />
  <img src="screenshots/add-checkin.png" alt="Log a check-in form" width="360" />
</p>

> Screenshots show a mocked-up "Demo Diver 300" running against synthetic
> data — not a real watch or real check-in history.

## 1. Create your Supabase project

1. Sign up free at supabase.com and create a new project.
2. In the SQL editor, create the table:

   ```sql
   create table entries (
     id uuid primary key default gen_random_uuid(),
     logged_at timestamptz not null,
     period text,            -- 'morning' | 'day' | 'evening' | null (Other)
     activity text,          -- e.g. "Worn", "Rested dial up", "Rested dial down"
     watch_time text not null,
     ref_time text not null,
     offset_seconds numeric not null,
     notes text,
     created_at timestamptz default now()
   );
   ```

3. Enable Row Level Security and add **only** the policies you actually need.
   For a single-user personal diary, read + insert is enough — **do not**
   grant update/delete to the anon role unless you add an owner check. If
   your repo or key is ever public, this is what stands between "someone
   can see my log" and "someone can erase my log":

   ```sql
   alter table entries enable row level security;

   create policy "anon can read"   on entries for select using (true);
   create policy "anon can insert" on entries for insert with check (true);
   -- deliberately no update/delete policy for the anon role
   ```

4. Copy your **Project URL** and the **anon/publishable** key (Settings →
   API). Never use the `service_role` key client-side — only the restricted
   anon key belongs in `config.js`.

## 2. Configure the app

Copy `config.js.example` to `config.js` and fill in your own values —
**this is the only file you need to personalize**:

```js
window.WATCH_DIARY_CONFIG = {
  SUPABASE_URL: "<your project URL>",
  SUPABASE_KEY: "<your anon/publishable key>",

  watch: "<your watch's name>",                 // e.g. "Omega Seamaster 300"
  movement: "<movement + accuracy spec>",       // e.g. "cal. 8800, spec -1/+5 sec/day"
  specMin: -1,
  specMax: 5,
  banners: {
    background: "<optional: watch's history/baseline note>",
    experiment: "<optional: any resting-position experiment note>",
    service: "<optional: last service note>",
  },
  serviceDate: "<YYYY-MM-DD, or omit this line entirely>",
};
```

`config.js` is already in `.gitignore` in the template — keep it that way so
your personal watch details and Supabase key never get committed.

## 3. Host it

- Simplest: GitHub Pages (repo Settings → Pages → deploy from `main`).
- Or Netlify / Vercel free tier — point at the repo, no build command.
- On iPhone: open the hosted URL in Safari → Share → **Add to Home Screen**
  for an installable, app-like experience (manifest.json + service worker
  are already wired up).

## 4. Log a check-in

1. **Take the photo first, with your phone's regular Camera app** — not
   inline through the website. Frame the watch's dial so the time it's
   showing is readable.
2. Open the app (the dashboard), tap the round **+** button in the bottom
   corner to go to "Log a check-in".
3. Tap "Add photo" and pick that same photo **from your Photo Library**
   (choose "Photo Library" in the picker, not "Take Photo" — a live in-page
   capture loses its EXIF timestamp and the app will refuse it and ask you
   to pick from your library instead).
4. The app reads the photo's EXIF timestamp and shows it as the
   **reference time** (converted to your configured timezone) — this is
   the "true" time the photo was taken, independent of what the watch
   itself displays. It also pre-fills the "time shown on the watch" field
   with that same value as a starting point.
5. Look at the photo and correct that field to the **exact time the watch's
   dial is actually showing** (use the −10s/−1s/−0.5s / +0.5s/+1s/+10s
   buttons to nudge it, or type the digits directly). The difference
   between this and the EXIF reference time *is* the watch's offset — you
   don't need to calculate it by hand, the app does that automatically
   when you save.
6. Pick what you did with it (Worn / Rested dial up / Rested dial down /
   Worked out / Slept with it on / Desk dived) and the period (Morning /
   Day / Evening / Other).
7. Save. The entry is logged with the computed offset (watch time minus
   reference time, in seconds) against the EXIF timestamp as your
   reference clock — that's what feeds the dashboard's drift chart and the
   resting-position advisor.

## Notes

- Everything in `config.js` is yours to customize — watch name, movement,
  spec range, and any free-text banner notes. Don't copy anyone else's real
  watch details in; they're placeholders for a reason.
- This is single-user/single-watch by design. Multi-watch or multi-user
  would need an extra identifier column plus matching RLS policies.
- The resting-position advisor and duplicate-flagging logic work for any
  watch out of the box — no code changes needed beyond `config.js`.
