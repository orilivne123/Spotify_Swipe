# Playlist Swipe

A tiny phone web app: shows the song currently playing on Spotify as a card. Swipe left → the song is removed from the playlist and Spotify skips to the next song. ⏭ button skips without removing. "ביטול" (undo) re-adds the removed song at the end of the playlist.

## About the user
- Speaks Hebrew; reply in Hebrew. Not a developer: explain steps simply (where to click), no jargon.
- Uses an iPhone; the app is added to the home screen from Safari.
- UI text is Hebrew, RTL, masculine form.

## Structure
- The whole app is one file: `index.html` (HTML + CSS + JS, no build step, no dependencies). Icons are inlined as base64; the web app manifest is built in JS as a blob. No service worker (old ones are unregistered on load).
- Look: styled after the Spotify app (dark #121212, green #1ed760, album-colour gradient, big cover art, progress bar with times, white round play button, SVG icons, icon tab bar). No Spotify logo. Version label is at the bottom of the stats tab.
- Tabs: now playing (prev / play-pause / next; swipe left = remove, right = like = save to the user's Liked Songs in Spotify via `PUT /me/library`; the heart checks `GET /me/library/contains` once per song), discovery mode (plays N seconds from ~40% of each track; sources: "חיפוש" chip (default; Spotify-style search bar with live results while typing: up to 3 artists (round photo) and 5 playable songs (cover), 300ms debounce, one `/search?type=artist,track&limit=5` call; tapping an artist runs discovery on `artist:"Name"`, tapping a song plays it first then that artist; last 8 picks kept as "חיפושים אחרונים" in localStorage `dRecent`; Enter does a free-text search; if the words match an artist name, searches `artist:"Name"`; no `market` param — `market=from_token` returns 403 "Insufficient client scope" since Feb 2026; Spotify uses the account country for user tokens; tracks with `is_playable:false` are skipped) or "מהפלייליסטים שלי" chip; no Last.fm since v14), "רגעים" (moments: "מה התנגן?" picks a time today and shows the 5 nearest of the last 50 plays; "שמרת ביום הזה" loads the whole saved-tracks library into memory and shows saves from today's date in earlier years, else 10 random saves older than a year), library (playlists picker + "הלהיטים שלך עכשיו" card that makes a private playlist from top 20 short_term tracks), stats. No explanatory captions under the player or in discovery (#hint, #dHint, #dLog are hidden by CSS). Undo history (last 20) and stats log live in localStorage.
- Hosted on GitHub Pages: https://orilivne123.github.io/Spotify_Swipe/ (branch `main`, root).
- Repo was renamed from `swipe` to `Spotify_Swipe`, so the old /swipe/ URL is 404. Deploy = commit `index.html` to `main`; Pages updates in ~1–2 minutes.

## Spotify
- Auth: Authorization Code with PKCE, client-side only (no server, no client secret). Client ID is the `CLIENT_ID` constant in `index.html`, so users only press "התחברות עם Spotify". Users must still be added under User Management in the dashboard.
- Redirect URI registered in the Spotify Developer Dashboard must exactly equal the page URL: `https://orilivne123.github.io/Spotify_Swipe/`
- App is in Spotify Development Mode: owner must have Premium; max 5 users (added under User Management).
- Scopes include `user-top-read`, `user-read-recently-played`, `user-library-read` (added in v11) and `user-library-modify` (v13, for Liked Songs; without it the like toast offers re-login). Granted scopes are saved from the token response (`scope` in localStorage); features check `hasScopes()` and show a "התחברות מחדש" button if a permission is missing. 429 handling: `api()` marks `err.quota` (reason QUOTA_EXCEEDED → stop) and `err.retryAfter`; `apiRetry()` waits and retries rate limits.
- Spotify rules for the moments/snapshot features: unmodified artwork, every track links to Spotify (`external_urls.spotify`), no listening data stored (moments re-fetch each time; the saved library lives only in memory), no counts/charts/patterns in these features.
- Endpoints used (post–Feb 2026 Web API):
  - `GET /me/top/tracks?time_range=short_term&limit=20`, `GET /me/player/recently-played?limit=50`, `GET /me/tracks?limit=50` (paged), `POST /me/player/previous`
  - `GET /me`
  - `GET /me/player/currently-playing` (polled every 3s while the page is visible)
  - `GET /playlists/{id}?fields=name,collaborative,owner(id)`
  - `DELETE /playlists/{id}/items` with body `{ "items": [{ "uri": ... }] }`  (old `/tracks` + `tracks` param are removed)
  - `POST /playlists/{id}/items` with body `{ "uris": [...] }` (undo)
  - `POST /me/player/next` (requires Premium)
- Known limits: can only remove from playlists the user owns or collaborates on. Dev-mode apps cannot read items of other users' playlists, so "copy a friend's playlist" can't be automated — user copies it manually in Spotify.

## History / fixes
- Player endpoints (e.g. `/me/player/next`) can return 200 with a non-JSON body. `api()` parses JSON defensively and treats any `r.ok` as success — fixed a false "הדילוג נכשל" error.

- Discovery/like features (branch `feature/discovery-mode`) are untested against live Spotify: `POST /me/playlists`, `GET /playlists/{id}/items`, `GET /search` (limit 10), `PUT /me/player/play` with `position_ms` and `PUT /me/player/pause`. Not built: shared mode with a friend (needs a server).

- v18: Swipe plays by itself through the Spotify Web Playback SDK (`web`, `loadWebPlayer()`, `webDevice()`, `playOnWeb()`), so the Spotify app needn't be open. Order: device already active → Swipe's own player → other listed device → `wakeSpotify()` as a last resort. Needs scopes `streaming user-read-email user-read-private` (re-login toast if missing) and Premium. iPhone needs a tap first (`activateElement()` on the first click). Not verified on a real iPhone / home-screen app; playback may stop when the screen locks or Swipe is left.
- v19: `playNow()` / `liveDevice()`: only a device with `is_playing: true` is reused; a paused or sleeping Spotify app is skipped and Swipe's own player starts at once (supersedes the v18 order). Song rows in moments and the snapshot are tappable (`[data-uri]` → `playRow()`: that song, then the ones below it).
- v20: the user reported v19 played nothing on the iPhone (exact error unknown). Likely cause, from developer reports: iOS stays silent if `Spotify.Player` is created on page load. Now `unlockSound()` creates the player inside the first tap and calls `activateElement()` on every tap. `webSounds()` asks the SDK player whether the position really moves (the Web API says "playing" even when iOS blocked the sound); if not, `askTap()` shows a "נגן" button that calls `resume()` inside the tap. `webFail()` shows the reason in parentheses. `wakeSpotify()` was removed. Not verified on a real iPhone.
- v21: on v20 the user saw the progress bar move with no sound and no message (Safari and Chrome on iPhone). Matching bug: `liveDevice()` trusted `is_playing`, but Spotify keeps reporting a just-closed app as playing, so the song was sent there. Now Swipe's own player is always first (`playNow`, `findDevice`, `togglePause`); `liveDevice()` is used only if that player is unavailable, with a toast naming the device. `activateElement()` runs twice per tap (the SDK's first call only does `load()`, the next resumes its AudioContext). `soundHelp()` offers "הפעל צליל" once per visit; seeing it means the song is playing inside Swipe. Not verified on a real iPhone.
- v22: v21 was still silent on the user's iPhone (which message appeared is unknown). Spotify's docs do support iOS Safari with Premium (mobile-only Premium plans excluded), and another project (theartcher/juke PR 1) reports it working with `activateElement()` on every touchend/click. Correction to v21: the SDK's AudioProcessor is disabled in the web player, so calling `activateElement()` twice did nothing; removed, along with `navigator.audioSession`. Added `touchend` unlock and "בדיקת צליל" in the stats tab (`openCheck`, `#chkSheet`): 1 = plain beep, 2 = song via the SDK, 3 = Spotify embed (shows "Preview" when signed out). `prog` counts the SDK's `progress` events. Read the user's screenshot before changing playback again. If 1 and 3 are audible but 2 is not, the embed (previews) is a fallback for discovery. Remove the check once sound works.
