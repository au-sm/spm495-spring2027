# AU Soccer League: SPM495 Spring 2027 setup

This repo is a copy of the SPM261 Spring 2027 league (au-sm/spm261-spring27), made on 2026-12-19, with
every feature as of v2027.1.23: Tickets with the seat chart, Fan Zone, the one-move trade rule, and links
opening in the same tab except the logo. It has no student data.
It has **11** placeholder teams, its own player pool (season_seed 20270495), an 11-round schedule (each team
plays 10 matches, 5 at home, and has 1 bye), and the phase set to pre-draft.

## Before the first class
1. **New Google Sheet and Apps Script (required).** This league must NOT share SPM261's backend.
   Create a new Sheet, open Extensions > Apps Script, paste in this repo's `backend.gs`, then
   Deploy > New deployment > Web app (Execute as **Me**, Who has access **Anyone**).
2. **Web App URL.** Paste the new /exec URL into `assets/config.js` and `engine/pull_submissions.py`
   Done 2026-12-19: connected to the AU Soccer League-SPM495-2027 Sheet.
3. **Students.** Put each owner's name in `data/league_config.json`. Put owners and PINs in the Sheet's
   Teams tab. Don't type real PINs into `backend.gs`, because this repo is public.
4. **Season dates.** Draft Thu Jan 21, 2027; 11 rounds on Thursdays Jan 28 to Apr 15; spring break
   Mar 13-21 skipped; three trade sessions with Owners' Meetings Tue Feb 9, Mar 2, Mar 30; Apr 22 and Apr 29 left open for playoffs. These dates were
   copied from SPM261's Tue/Thu calendar: change `data/season_calendar.json` if SPM495 meets on other days.
5. **Automatic updates.** Add the repo secrets the workflow needs, then re-enable the `schedule:` lines in
   `.github/workflows/auto-resolve.yml`. They are turned off for now.
6. Sponsor/Local TV clause check is at Round 11 (the final round); rank targets are top 3 / top 6 / top 8.

## The app: install, login and the instructor page (new for Spring 2027)

The site is now an installable web app (PWA). Students open
`https://au-sm.github.io/spm495-spring2027/team/`, pick their team, type their
4-digit PIN **once**, and stay signed in on that device until the end of the
semester. The device keeps only a random session token, never the PIN.
Every form then submits for the signed-in team automatically (the team and
PIN boxes are hidden). The old team + PIN boxes still work as a fallback
whenever a student is not signed in.

Until the real Web App URL is in `assets/config.js`, the app shows a calm
"League opens soon" screen instead of the login form.

### Switch it on (Google Apps Script)
1. Open the Sheet > Extensions > Apps Script. Replace ALL code with the current `backend.gs` and save.
2. Project Settings (gear icon) > Script Properties > Add script property:
   - `ADMIN_PIN` = a PIN only you know (for the instructor page). Never type it into this repo.
   - optional `SEMESTER_END` = e.g. `2027-05-15`. Student sign-ins expire at the end of that day
     (default: 2027-05-31).
   - keep `GEMINI_API_KEY` (AI Coach) as before.
3. Put each owner's real 4-digit PIN in the Sheet's **Teams** tab, column `pin`. Format that column as
   Plain text (Format > Number > Plain text) so PINs like 0427 keep the leading zero.
   A team with a blank PIN cannot sign in at all.
4. Deploy > Manage deployments > edit (pencil) > Version: **New version** > Deploy. The /exec URL stays
   the same. (First time only: Deploy > New deployment > Web app, Execute as **Me**, Who has access
   **Anyone**, then paste the URL into `assets/config.js` and `engine/pull_submissions.py`.)
5. The **Sessions** tab (token | team_id | created | expires | revoked) is created automatically on the
   first sign-in. Do not share it: the tokens in it are live sign-ins. Typing TRUE in `revoked` signs
   that device out (takes effect within 5 minutes).

### Security rules built in
- 5 wrong PINs for one team (login or any PIN form) lock that team for 15 minutes. Same for the admin PIN.
- Sessions are checked on the server for every submission; a token only works for its own team.
- The admin PIN lives only in Script Properties.

### Instructor page
**Any team as the instructor:** on the normal login page (`/team/`) or any team + PIN form, pick any team and type your `ADMIN_PIN` instead of the team PIN. You are then signed in as that team. Sign out to switch teams.

`https://au-sm.github.io/spm495-spring2027/admin/` (not linked in the menus). Sign in with `ADMIN_PIN`.
It shows every team's lineup status for a round, how many devices are signed in, lockouts, and lets you
reset a team's PIN (this also signs that team's devices out) or sign all students out.

### Lineup deadline countdown
My Team counts down to the next match day in `data/season_calendar.json` (`match_day_schedule`). The
deadline time is `lineup_deadline_time` in that file if you add it (24-hour local time, e.g. `"09:30"`);
without it the app uses 08:00 on match day. Set it to match the time you actually resolve rounds.

### Notifications
In-app alerts (bell) and phone/desktop notifications fire only while the app is open or comes back to
the foreground (it re-checks the data every 3 minutes). There is no push server, so nothing arrives
while the app is closed.

### When you change the shell
If you edit `assets/app.css`, `assets/app.js`, `assets/myteam.js` or `sw.js`, bump `APP_VERSION` in
`engine/site_nav.py` and `VERSION` in `sw.js` to the same new value, then regenerate the pages. That
replaces the installed app's cached copy on students' phones.


## Admin key for the data-export workflow
In Script Properties add `ADMIN_KEY` with a new random value. Add the same value as the repo secret `ADMIN_KEY` in GitHub (Settings > Secrets > Actions). It is no longer written in backend.gs.
