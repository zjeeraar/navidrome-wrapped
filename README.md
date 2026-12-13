# 🎧 Navidrome Wrapped

A free, self-hosted "Spotify Wrapped"-style experience for **Navidrome** (or any Subsonic-compatible server): a single self-contained HTML page that pulls your real listening statistics via the Subsonic API and plays them as a 60-second animated slideshow.

🌐 **English (primary) with optional Dutch** — switch top-left (EN | NL) or via `?lang=nl` in the URL (share links keep the chosen language).

## ✨ Features

- 60-second animated slideshow (8 scenes, animated counters, progress bar)
- 100% client-side — talks **only** to your own Navidrome server
- Real statistics: albums played since a date (`played` timestamps), top artist / song / album, genres, starred (favorites), last played track
- **Shareable link**: the "📤 Kopieer deel-link" button encodes the stats (no credentials!) into the URL (`?wrapped=…`), so anyone opening the link sees the Wrapped instantly — perfect for WhatsApp / social media (Open Graph tags included for a nice link preview)
- Config (server URL, username, Player API key) is stored in `localStorage` only

## 🚀 Deploy (GitHub Pages)

1. Fork or copy this folder to a public GitHub repo.
2. In the repo: **Settings → Pages → Source: Deploy from a branch → `/` root**.
3. Open `https://<you>.github.io/<repo>/` — done.

No build step, no dependencies, no backend.

## 🔧 Use

1. In Navidrome, create a **Player API key**: click your avatar → **API Tokens**.
2. Open the page, fill in:
   - Server URL (e.g. `https://navidrome.example.com`)
   - Username
   - API key (starts with `nds_`)
   - "Statistics since" date
3. Click **Verbind & maak mijn Wrapped**.

## 🔒 Privacy & security

- The API key never leaves your browser except to **your own** Navidrome server (over HTTPS), and is stored only in `localStorage`.
- Shared links (`?wrapped=…`) contain **only the rendered statistics**, never server URL, username or key.
- ⚠️ Never commit your real credentials anywhere. The key in this repo's demo files should be treated as public — revoke it in Navidrome if in doubt.
- Note: Subsonic `playCount` values may be imported from other players; this page uses `played` timestamps for the "since" statistics and play counts only for rankings.

## 📁 Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML + CSS + JS, self-contained) |
| `og-image.svg` | Link-preview image for WhatsApp/social |

## 🛠 Tech

Vanilla HTML/CSS/JS + the Subsonic API (`getAlbumList`, `getTopSongs`, `getStarred`). Click the page to pause; it loops every 60 seconds.
