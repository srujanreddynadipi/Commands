# 4mPalle Command Deck

Quick-view, copy-paste dev command cheat sheet. One HTML file, no build step.
Light theme, four tabs: **4mpalle** (project-specific), **git**, **linux**,
**docker** — plus a **pinned** tab for commands you star.

## Files
- `index.html` — the standalone page (deploy this to Vercel)
- `popup.html` — same content, sized for a browser extension popup
- `manifest.json` — Chrome/Edge extension manifest (Manifest V3)
- `LOCAL-ONLY-do-not-deploy.md` — sensitive values kept out of the public page; don't commit this to whatever repo you deploy from

## Adding more commands later
Open `index.html`, find `const TABS = [...]` near the bottom. Each tab has
a `categories` array; add a new category object to an existing tab:

```js
{
  title: "New Category",
  note: "optional subtitle",
  commands: [
    { label: "What this does", code: `the command itself` },
    { label: "A risky one", code: `rm -rf whatever`, warn: "shows a red warning strip under the command" }
  ]
}
```

To add a whole new tab, add another object to the top-level `TABS` array
with `{ id, label, categories: [...] }`.

Do the same edit in `popup.html` if you want the extension to match
(they're two separate copies so the popup can be sized differently —
keep them in sync manually, or just replace `popup.html`'s `TABS` block
with `index.html`'s whenever you update one).

## Pinning
Click the ☆ next to any command to pin it — pinned commands collect in
their own "pinned" tab for quick access. This is stored in the browser's
local storage, per browser/profile (not synced, not in the file itself).

## Deploy to Vercel
1. Put `index.html` in a folder (a git repo, or just a local folder).
2. Install the Vercel CLI once: `npm i -g vercel`
3. From that folder: `vercel` (first time) or `vercel --prod` (subsequent deploys)
   — no framework, no build command needed, it's a static file.

Or: push the folder to GitHub, then "Import Project" on vercel.com and
point it at the repo — same result, no config needed since there's no
build step for a plain static HTML file.

## Load as a Chrome/Edge browser extension
1. Keep `manifest.json` and `popup.html` in the same folder.
2. Go to `chrome://extensions` (or `edge://extensions`).
3. Turn on "Developer mode" (top right).
4. Click "Load unpacked" and select this folder.
5. Pin the extension — clicking its icon opens the command deck as a popup.

Any time you edit `popup.html`'s DATA, click the refresh icon on the
extension card in `chrome://extensions` to pick up the change.

## Using it
- Click any command block (or its `copy` button) to copy it to your clipboard.
- Press `/` to jump to the search box and filter by keyword.