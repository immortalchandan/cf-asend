# CF Ascend: The System (Solo Leveling Codeforces Trainer)

Multi-user, gamified Codeforces training OS combining ThemeCP-style Dungeon Gates, CF Recommender skill diagnostics, Solo Leveling Daily Quests, Shadow Army ("ARISE!"), RPG stat leveling, and free Supabase cross-device cloud sync.

## 1. Deploy to GitHub Pages (Auto-Updates on Every Push)
1. Create a public GitHub repo (e.g. `cf-ascend`) and upload all files from this folder (`index.html`, `README.md`, `supabase/schema.sql`, `.github/workflows/deploy.yml`).
2. Go to **Settings -> Pages -> Build and deployment -> Source** and select **GitHub Actions**.
3. Your live site deploys automatically to `https://<your-username>.github.io/cf-ascend/`.

## 2. Enable Free Multi-User Cloud Sync (Supabase — 2 Minutes)
1. Create a free project at https://supabase.com.
2. Open **SQL Editor**, paste `supabase/schema.sql`, and click **Run**.
3. Copy your **Project URL** and **anon public key** from **Project Settings -> API**.
4. Either paste them into the **Cloud / Hunters** modal inside the app, OR hardcode them into `DEFAULT_SUPABASE_URL` and `DEFAULT_SUPABASE_ANON_KEY` near the top of `<script>` in `index.html` so every user who visits your site gets instant cloud sign-up and shared Guild Leaderboard!

## 3. Pushing Future Feature Updates Live
Whenever you add or update features in `index.html`, simply commit/upload the updated `index.html` to the `main` branch (via GitHub Web UI or `git push`). GitHub Actions automatically redeploys the live site in ~30 seconds without touching any user data stored in Supabase.
