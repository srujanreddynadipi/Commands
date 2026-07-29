# Local-only notes — do NOT put these in index.html / Vercel

These were in your source cheat sheet but are excluded from the hosted
page and the extension on purpose, since both are visible to anyone
with the URL / anyone who installs the extension.

- PostgreSQL `postgres` user password (local dev): `7671879587`
- AWS EC2 key file referenced: `MaaRoot.pem` (keep this file itself out
  of any repo/site entirely — it's a private key, not just a secret string)

Keep this file only on your own machine, or in a private password
manager — not in the git repo you deploy to Vercel.
