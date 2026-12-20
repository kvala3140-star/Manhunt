# Manhunt Radio

Real-life manhunt app: random teams, team chat, location pings, radar.
Runners auto-ping every 3, 4 or 5 minutes. Hosted free on GitHub Pages, data in Firebase.

## Setup (about 10 minutes)

**1. Firebase (the shared database)**
1. Go to https://console.firebase.google.com and create a project (turn Analytics off).
2. Build > **Firestore Database** > Create database > pick any region > start in production mode.
3. Open the **Rules** tab, paste the contents of `firestore.rules`, and Publish.
4. Project settings (gear) > **Your apps** > add a **Web app** (`</>`) > copy the `firebaseConfig` values.
5. Paste them into `FIREBASE_CONFIG` near the top of the `<script>` in `index.html`.

**2. GitHub Pages**
1. Create a new GitHub repo (public) and upload `index.html`, `manifest.json`, `icon.svg` and `README.md`.
2. Repo **Settings > Pages** > Source: *Deploy from a branch* > `main` / root > Save.
3. After a minute your game is live at `https://YOURNAME.github.io/REPO/`.

## Playing
1. Everyone opens the link on their phone and allows location (needs HTTPS, which Pages gives you).
2. One person taps **Create new game** and shares the 4-letter code.
3. Everyone joins with the code and waits in the lobby.
4. The host picks the number of hunters and taps **Randomize & start**. Everyone gets a full-screen reveal.
5. Keep the app open on screen. Pings only send while it is open.

## Notes
- The rules above are open so friends can play without logins. Anyone who finds your site and a game code can join. Don't share codes publicly, and delete the Firebase project when you are done.
- Firebase's free tier is plenty for a few friends.

## Install on your phone
Open the live link, then use the browser menu: **Add to Home Screen** (iOS Safari: Share > Add to Home Screen).

## Features
Random teams, head-start countdown, game timer, tag button (hunter within 30 m of a runner), proximity alert (hunter within 100 m), fuzzed runner dots, trails, hunters hidden from runners until 150 m, runner cards (Ghost, Cloak, Decoy), hunter Scan, team-only chat, siren, screen wake lock.

Also: play-zone radius (set by the host at the start, optional shrinking), 3-strike zone penalties for runners.
