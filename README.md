# Wrapped 2026

A tap-through "year in music" story for you and your friends. One static page, no server, no build step.

Two ways in:

- **Upload my Spotify data** – works for anyone. Drop the zip from Spotify's *Extended streaming history* download and get real 2026 minutes, top artists and songs with play counts, your loudest month, listening type and streak. Everything is processed in the browser; nothing is uploaded.
- **Connect Spotify** – quick top lists (4 weeks / 6 months / 12 months) via the Spotify Web API with PKCE sign-in. Spotify Development Mode limits this to 5 allowlisted users and requires the app owner to have Premium.

## Deploy (Vercel)

1. Vercel → Add New Project → pick this repo → Deploy. No settings needed.

## Turn on "Connect Spotify"

1. Create an app at https://developer.spotify.com/dashboard (Web API).
2. Add your site URL with a trailing slash as the Redirect URI, e.g. `https://spotify-wrapped-2026.vercel.app/`.
3. Under User Management, add each friend's Spotify email (max 5).
4. Paste the Client ID into `var CLIENT_ID=""` near the top of the script in `index.html` and push.

Set `var ENABLE_CONNECT=false;` to hide the sign-in option entirely.

## Run locally

```bash
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/ (Spotify rejects `localhost` redirects).

Not affiliated with Spotify.
