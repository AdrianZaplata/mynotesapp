# To Do, Ideas &amp; Shopping

A calm, personal app with three lists — **To do**, **Ideas**, and **Shopping** —
built as a single self-contained web page. Plain HTML, CSS, and JavaScript: no
accounts, no server, no build step, no dependencies. Your data is saved in the
browser on your device.

## Features

- Three lists in one app: **To do**, **Ideas**, and **Shopping**, switched with the toggle up top.
- Each to-do: mark done, due date, priority (High / Medium / Low), notes, edit, delete.
- To-dos sort by status → priority → due date; completed ones strike through and sink.
- Overdue dates are highlighted; "Today" / "Tomorrow" shown in plain language.
- **Shopping list:** add items with an optional quantity, tick items off as you shop,
  edit or delete them, and use **Tick all / Untick all / Clear basket** for the whole list.
- Installs to your phone's home screen and **works offline** (PWA).
- **Backup &amp; restore** from the ⋯ menu — export your lists to a file, or restore one.

## Run it locally

The service worker (offline support) needs the files served over HTTP, not opened
as `file://`. From inside this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser. (You can also just double-click
`index.html` to use the app — only the offline/install features need the server.)

## Put it on your phone (free hosting)

These are static files, so any static host works. **GitHub Pages** is the simplest
if the project is already a git repo:

1. Commit and push these files to a GitHub repository.
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, set **Source: Deploy from a branch**, pick your
   branch (e.g. `main`) and the `/root` folder, then **Save**.
4. Wait ~1 minute. GitHub gives you a URL like
   `https://<your-username>.github.io/<repo>/`.
5. Open that URL on your phone.

> If you keep the app in a subfolder of the repo, point Pages at that folder, or
> move these files to the repo root. All paths here are relative, so it works either way.

**Alternative:** drag this folder onto [app.netlify.com/drop](https://app.netlify.com/drop)
for an instant URL — no git needed.

### Add to Home Screen

- **iPhone (Safari):** open the URL → Share → **Add to Home Screen**.
- **Android (Chrome):** open the URL → menu (⋮) → **Install app** / **Add to Home Screen**.

It launches full-screen like a native app and opens offline after the first visit.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app — markup, styles, and logic. |
| `manifest.webmanifest` | App name, colors, and icons for installing. |
| `service-worker.js` | Caches the app so it opens offline. |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Home-screen icons. |

## Notes &amp; limits

- **Data lives in this browser, on this device.** It does not sync across devices,
  and clearing your browser's site data will erase it. Use **Export a backup** now
  and then — that's your safety net.
- To update the app after editing `index.html` or the icons, bump the `CACHE`
  version string near the top of `service-worker.js` so visitors get the new version.
- Possible future additions: cloud sync (needs a backend + accounts), recurring
  tasks, reminders, tags.
