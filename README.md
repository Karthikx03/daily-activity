# Daily activity

A GitHub Actions workflow that makes 1–4 small commits to this repo every day,
so your contribution graph fills in.

## Setup (5 minutes)

1. Create a new repo on GitHub, e.g. `daily-activity`.
   - **Public** is simplest.
   - If you make it **private**, turn on *Profile → Contribution settings →
     Private contributions*, or the squares won't show.
2. Push this folder to it:
   ```
   cd github-daily-activity
   git init -b main
   git add .
   git commit -m "init"
   git remote add origin https://github.com/<your-username>/daily-activity.git
   git push -u origin main
   ```
3. In the repo: **Settings → Actions → General → Workflow permissions** →
   choose **Read and write permissions** → Save.
4. **Actions** tab → *Daily activity* → **Run workflow** to test it now.
   Within a few minutes a green square should appear for today.

From then on it runs every day at 04:30 UTC (10:00 IST) by itself.

## Tweaks

- **Time:** edit the `cron` line in `.github/workflows/daily-activity.yml`.
- **Shade:** change `MIN_COMMITS` / `MAX_COMMITS` (more commits = darker green).
- **Stop it:** Actions tab → *Daily activity* → `...` → *Disable workflow*.

## Notes

- Commits count only on the default branch (`main`) and only if authored with an
  email linked to your account. The workflow uses your GitHub `noreply` address,
  which is linked automatically and keeps your real email private.
- Scheduled runs can start a few minutes to an hour late when GitHub is busy.
- It fills days **from now on**. Past empty days stay empty.
