# 🎵 Noir Player

A production-grade, accessible web music player — built with **React + TypeScript + Vite + Tailwind** and a self-contained **vanilla HTML/CSS/JS** fallback. Both implementations share the same feature set and design language.

---

## Features

| Feature | React | Vanilla |
|---|---|---|
| Playlist (title, artist, duration, art) | ✅ | ✅ |
| Play/Pause, Next, Prev | ✅ | ✅ |
| Seek/scrub bar + real-time progress | ✅ | ✅ |
| Repeat (off/one/all) & Shuffle | ✅ | ✅ |
| Crossfade ~200–300 ms | ✅ | ✅ |
| Volume + mute + persisted in localStorage | ✅ | ✅ |
| Keyboard shortcuts | ✅ | ✅ |
| Web Audio API visualizer (frequency bars) | ✅ | ✅ |
| Drag-and-drop playlist reorder | ✅ | ✅ |
| Search / filter | ✅ | ✅ |
| Queue preview | ✅ | ✅ |
| Light / dark theme (persisted) | ✅ | ✅ |
| Local file support + ID3 parsing | ✅ | ✅ |
| Import / Export playlist (M3U + JSON) | ✅ | ✅ |
| PWA (service worker + manifest) | ✅ | — |
| ARIA / screen-reader labels | ✅ | ✅ |
| CI (lint + test + build) | ✅ | — |

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `←` / `→` | Seek ±5 s |
| `Ctrl + ←` / `Ctrl + →` | Previous / Next track |
| `↑` / `↓` | Volume ±5 % |
| `M` | Mute / Unmute |
| `R` | Cycle repeat mode |
| `S` | Toggle shuffle |

---

## Project Structure

```
music-player/
├─ README.md
├─ LICENSE
├─ .gitignore
├─ package.json          ← root (workspaces)
├─ tsconfig.json
├─ .eslintrc.js
├─ .prettierrc
├─ vite.config.ts
├─ public/
│  ├─ manifest.json
│  └─ icons/
├─ player-react/         ← React + TS production app
│  ├─ index.html
│  ├─ src/
│  │  ├─ main.tsx
│  │  ├─ App.tsx
│  │  ├─ components/
│  │  ├─ hooks/
│  │  ├─ data/
│  │  ├─ utils/
│  │  └─ tests/
│  └─ public/
├─ vanilla/              ← Standalone HTML/CSS/JS fallback
│  ├─ index.html
│  ├─ css/styles.css
│  ├─ js/{app,songs}.js
│  └─ tests/manual-test-plan.md
└─ .github/workflows/ci.yml
```

---

## Quick Start

### React App

```bash
cd player-react
npm install
npm run dev        # http://localhost:5173
npm run build      # production build → dist/
npm run preview    # preview production build
npm test           # Jest + RTL
npm run lint       # ESLint
```

### Vanilla Fallback

```bash
# No build step needed — just open in a browser:
open vanilla/index.html
# or serve locally:
npx serve vanilla
```

---

## Adding Real Songs

Edit `player-react/src/data/songs.ts` (and `vanilla/js/songs.js` for the vanilla build).

```ts
{
  id: '1',
  title: 'My Track',
  artist: 'My Artist',
  album: 'My Album',
  duration: 213,           // seconds
  src: '/audio/my-track.mp3',   // local path under public/
  art: '/covers/my-cover.jpg',  // optional
}
```

**CORS Note:** If you host audio on a different origin (e.g. a CDN), the server must respond with `Access-Control-Allow-Origin: *` (or your domain). Without this header the Web Audio API `AnalyserNode` cannot connect and visualizer will silently skip. The `<audio>` element will still play, but CORS errors appear in the console. Set `crossOrigin="anonymous"` on the audio element only when the server supports CORS headers.

Placeholder URLs in `songs.ts` use [files.freemusicarchive.org](https://freemusicarchive.org) tracks licensed under Creative Commons — replace with your own files for production.

---

## Local File Support

Click **"Open Files"** (folder icon) to load MP3s from your device. The player uses the browser `File` API and parses basic ID3v2 tags (title, artist, album, cover art) without any server round-trip.

---

## Import / Export Playlists

- **Export JSON** — saves current queue as `playlist.json`
- **Export M3U** — saves current queue as `playlist.m3u` (compatible with VLC, foobar2000, etc.)
- **Import JSON / M3U** — loads a previously exported playlist file

---

## Deployment

### Netlify / Vercel (recommended)

```bash
# build output is player-react/dist/
cd player-react && npm run build
# then deploy the dist/ folder
```

`netlify.toml` example:
```toml
[build]
  base    = "player-react"
  command = "npm run build"
  publish = "dist"
```

### GitHub Pages

```bash
cd player-react
npm run build
npx gh-pages -d dist
```

Add `base: '/repo-name/'` to `vite.config.ts` if deploying to a sub-path.

---

## PWA & Offline

The service worker (`public/sw.js`) caches the app shell (HTML, CSS, JS, icons). It does **not** cache cross-origin audio files — doing so would require `Access-Control-Allow-Origin` headers on the audio server and could silently serve stale files. Local files opened via the File API are also not cached (they live in memory only).

What to cache safely:
- App shell assets (JS, CSS, fonts, icons)
- Album art hosted on your own domain
- Song files hosted on your own domain with appropriate headers

What NOT to cache:
- Cross-origin audio streams
- Dynamic API responses with sensitive user data
- Large audio files unless you have storage budget and user consent

---

## Audio Pipeline (Developer Notes)

```
File / URL
  └─► HTMLAudioElement (src)
        ├─► MediaElementSourceNode
        │     └─► AnalyserNode ──► canvas (visualizer)
        │     └─► GainNode (A) ──► AudioContext.destination
        │
        └─► [next track] HTMLAudioElement
              └─► MediaElementSourceNode
                    └─► GainNode (B) ──► AudioContext.destination

Crossfade: ramp GainNode(A) 0→1 on play; on track-end ramp A 1→0
           while simultaneously ramping B 0→1 over ~250 ms.
```

The `AnalyserNode` runs at `fftSize: 256` (128 frequency bins). A `requestAnimationFrame` loop reads `getByteFrequencyData` and paints bars to a `<canvas>`.

---

## Security & Production Considerations

- All user-supplied playlist text is sanitized before insertion (textContent / DOMPurify, never innerHTML with raw strings)
- No `eval()` anywhere in the codebase
- ID3 parser reads only declared byte ranges; oversized tag values are truncated
- Service worker validates URLs against an allowlist before caching
- CSP header recommendation: `default-src 'self'; media-src 'self' blob: data:; img-src 'self' blob: data:;`

---

## CI/CD

The `.github/workflows/ci.yml` pipeline runs on every push/PR:
1. `npm ci` (root + workspace)
2. `npm run lint`
3. `npm test`
4. `npm run build`

---

## Chromecast / Remote Playback

The [Remote Playback API](https://developer.mozilla.org/en-US/docs/Web/API/Remote_Playback_API) (`HTMLMediaElement.remote`) can hand off local audio to Chromecast-enabled TVs with ~10 lines of JS. See `src/utils/audio-utils.ts` for a commented stub. Full integration requires the Cast SDK loaded from Google's CDN and a registered Cast Application ID.

---

## License

MIT — see [LICENSE](./LICENSE)
