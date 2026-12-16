# Flappy Doy Boyz

A browser-based Flappy Bird-style game hosted on GitHub Pages.

The game includes a visible YouTube player for The Weeknd's "Hong Kong." Press
START to begin playback; the video loops, and the YouTube controls remain
available. On portrait phones, the minimum-size player appears in the upper
right while playing; it is paused and removed when the game is paused or over.
If the browser blocks playback from START, press Play in the player.

## Shared top-10 leaderboard setup

The game stores each completed score in Supabase and displays the ten highest
scores. To enable it:

1. Create a Supabase project at [supabase.com](https://supabase.com/).
2. In the Supabase SQL Editor, run:

   ```sql
   create table if not exists public.game_scores (
       id uuid primary key default gen_random_uuid(),
       player_name text not null check (
           char_length(btrim(player_name)) between 1 and 20
       ),
       player_key text generated always as (lower(btrim(player_name))) stored unique,
       character_id text not null check (
           character_id in (
               'sparrow', 'chick', 'fox', 'frog', 'panda',
               'monkey', 'cat', 'dog', 'rabbit', 'owl'
           )
       ),
       score integer not null check (score between 0 and 100000),
       updated_at timestamptz not null default now()
   );

   alter table public.game_scores enable row level security;

   revoke insert, update, delete on public.game_scores from anon, authenticated;
   grant select on public.game_scores to anon, authenticated;

   drop policy if exists "Anyone can view scores" on public.game_scores;
   create policy "Anyone can view scores"
       on public.game_scores for select
       to anon, authenticated
       using (true);

   create or replace function public.submit_game_score(
       p_player_name text,
       p_character_id text,
       p_score integer
   )
   returns void
   language plpgsql
   security definer
   set search_path = pg_catalog, public, pg_temp
   as $$
   begin
       if char_length(btrim(p_player_name)) not between 1 and 20 then
           raise exception 'Player name must be 1 to 20 characters';
       end if;
       if p_character_id not in (
           'sparrow', 'chick', 'fox', 'frog', 'panda',
           'monkey', 'cat', 'dog', 'rabbit', 'owl'
       ) then
           raise exception 'Unknown character';
       end if;
       if p_score not between 0 and 100000 then
           raise exception 'Score is out of range';
       end if;

       insert into public.game_scores (player_name, character_id, score)
       values (btrim(p_player_name), p_character_id, p_score)
       on conflict (player_key) do update
       set player_name = case
               when excluded.score > game_scores.score then excluded.player_name
               else game_scores.player_name
           end,
           character_id = case
               when excluded.score > game_scores.score then excluded.character_id
               else game_scores.character_id
           end,
           score = greatest(game_scores.score, excluded.score),
           updated_at = case
               when excluded.score > game_scores.score then now()
               else game_scores.updated_at
           end;
   end;
   $$;

   revoke all on function public.submit_game_score(text, text, integer) from public;
   grant execute on function public.submit_game_score(text, text, integer) to anon, authenticated;
   ```

3. In Supabase, open **Project Settings → API Keys → Publishable and secret
   API keys**. Copy the project URL and the **default Publishable key** (starts
   with `sb_publishable_`). The **Connect** dialog also shows both values.
   Older projects can
   use the legacy `anon` key instead; put either public key in the `apiKey`
   field below. Never use a `secret` or `service_role` key in this website.
4. Put those values in `supabase-config.js`:

   ```js
   window.FLAPPY_SUPABASE = {
       url: 'https://YOUR-PROJECT.supabase.co',
       apiKey: 'sb_publishable_YOUR_KEY'
   };
   ```

5. Commit and push the config file to `main`. GitHub Actions will redeploy the
   site. The start screen will show the shared leaderboard once it can connect.

Players enter a name and choose one of ten animal characters before starting.
Each name (case-insensitive) gets one leaderboard entry; finishing another
game automatically updates that entry only when the new score is higher.
Names are not authenticated or reserved, and public submissions cannot prove
that a score was earned fairly. Use authenticated accounts and server-side
score verification if verified competitive scores are required.
