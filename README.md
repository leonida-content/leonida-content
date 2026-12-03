# Sidequest content

This repo holds `content.json`, the file the Sidequest app downloads for its news, walkthroughs, cheats, guides and checklists.

**To publish an update:** edit `content.json`, raise `version` by 1, and merge. The app picks it up the next time players open it or pull to refresh.

Every change is checked automatically (see the **Actions** tab), and Cloudflare re-runs the same check before publishing to codex-content.pages.dev. A red ❌ means something is broken, so don't merge it. A green ✅ means it's safe.

See `CONTENT-GUIDE.md` for the format of each entry.
