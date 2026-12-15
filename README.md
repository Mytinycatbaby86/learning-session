# Learning session

A one-page app that walks you through a study session using Justin Sung's 14-step learning flowchart (iCanStudy).

- **Plan a topic** (steps 1 to 4, once per topic): purpose, objectives, how you'll be tested, reverse plan, schedule, priming slots.
- **Learning session** (steps 5 to 10): priming timer, environment check, a 15-minute drift timer with prompts, integration questions, confusion log, distraction sheet, and a 3-minute wrap-up that sets your next test date.
- **Test session** (steps 11 to 14): style/level/cue, attempt-before-feedback, timing check, timed conditions, results.
- **Weekly review** and monthly rate-limiter check, plus history and backup.

Everything saves in your browser (localStorage). Use **History → Backup** to copy your data to another device.

Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main`).

## Sync between devices (optional)

Sync uses a free [Supabase](https://supabase.com) project. Put the project URL and its anon/publishable key in `SB_URL` and `SB_KEY` near the top of the script in `index.html`. The key is meant to be public; row level security keeps each account's data private. Table setup:

```sql
create table public.learning_data (
  user_id uuid primary key default auth.uid() references auth.users on delete cascade,
  data jsonb not null,
  updated_at timestamptz default now()
);
alter table public.learning_data enable row level security;
create policy "own row" on public.learning_data for all to authenticated
  using (auth.uid() = user_id) with check (auth.uid() = user_id);
grant select, insert, update, delete on public.learning_data to authenticated;
```
