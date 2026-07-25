# Logbook — a free job application tracker

*A record for the void that won't keep one for you.*

Most ATS platforms give you a black hole and a canned rejection email. Logbook is a free, private application tracker built for the reality of a modern job search — a dozen resume versions, hundreds of applications, and no feedback loop from the other side.

## What it does

- **Logs every application** — company, role, date, platform/ATS, status, notes, and which resume version you sent.
- **Tracks your resume versions** — label each one, note what it's tuned for, see how often it's been used.
- **Fog index** — a single number showing what share of your applications have gone silent past three weeks with no response. The ATS won't tell you this. Now you can see it yourself.
- **Filter and search** — by status, by company, by role.
- **Export/import backup** — a JSON file you control. No account, no cloud, no sign-up.

## Getting started

1. **Log your first application** — click **+ New entry** top right. Fill in company, role, date applied, and platform (Greenhouse, Workday, LinkedIn, direct, whatever it was). Status defaults to "Applied."
2. **Add your resume versions** — switch to the **Resume manifest** tab, click **+ New version**, and give each one a label and a focus note (e.g. "Agency-facing, growth-strategy angle"). Do this once for each version you're currently rotating.
3. **Link entries to resume versions** — when logging or editing an entry, pick which resume version you used from the dropdown. This is what powers the "used X times" count on each resume card.
4. **Update status as things move** — reopen an entry (click **Edit** on its row) any time a response comes in: viewed, interview, offer, rejected. Anything left on "Applied" past three weeks starts counting toward the fog index automatically — no manual "ghosted" flag needed, though the option exists if you want to set it explicitly.
5. **Filter and search** — use the status dropdown and search box above the log table to narrow down by status, company, or role.
6. **Back up regularly** — click **Export backup** to download a JSON file. Do this before clearing browser data, switching browsers, or moving to a new device. Use **Import backup** to restore it, on this device or any other.

Everything updates live — the stats panel and fog index recalculate the moment you save an entry.

## How it works

Logbook is a single HTML file. Open it in any browser and it runs entirely client-side — all your data is stored in that browser's local storage, on your device, and never sent anywhere. There is no server, no database, no tracking, and no account.

This also means:
- Your data is tied to the browser and device you're using. Export a backup (`Export backup` button) regularly, especially before clearing browser data or switching devices.
- To pick your data back up on another device or browser, use the `Import backup` button with a previously exported file.

## Run it locally

Download `index.html` and open it in any browser. That's it.

## Host your own copy

1. Fork this repo, or copy `index.html` into your own.
2. In your repo: **Settings → Pages → Deploy from a branch → main → / (root)**.
3. Your copy will be live at `https://[your-username].github.io/[repo-name]/` within a couple of minutes.

## Why this exists

Built out of a genuine job search — 300+ applications, twelve resume versions, and the realization that no ATS on the market was going to keep a record of any of it on the candidate's behalf. If it's useful to you, it's yours. Fork it, strip it down, extend it, rebrand it. No attribution required, though a link back is always appreciated.

Built by [bronson.co.za](https://bronson.co.za).

## License

MIT — do whatever you want with it.
