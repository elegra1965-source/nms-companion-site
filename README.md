# NMS Companion site

The download page for the free [NMS Companion](https://github.com/elegra1965-source/nms-companion) desktop app, part of the [No Man's Sky Hub](https://nomansskyhub.app) family. Live at **https://companion.nomansskyhub.app**.

![The NMS Companion download page on a phone](screenshots/companion-page.jpg)

## What the page does
- Picks the right installer for the visitor's computer (Windows, Mac Apple chip or Intel, Linux) and downloads it straight from the latest GitHub release, so nobody has to browse GitHub. The links always point at the newest release, so the page never needs updating for a new app version.
- Windows portable version, a short "What it does" box, folds for videos, **Made for playing** (game mode, typed questions, portal address spotter, Laylaps' own voice, start with computer), **Talk to Laylaps** and Help.
- On a phone it says to open the page on a computer, and can send the link to yourself.
- A **Help** box for when Chrome or Windows blocks the unsigned installer: Chrome's Keep step, the Windows blue warning, and Smart App Control (with an own-risk warning), plus a short line under the download button that opens it.
- English plus Spanish, German, Dutch, Polish, French, Portuguese (Brazil), Italian, Russian, Ukrainian, Chinese (Simplified), Japanese and Korean, a quick tour, Calm mode, reviews and feedback, and the Other Nodes list, like every Hub site.

![The Made for playing section: Laylaps in game mode, the type box and a spotted portal address](screenshots/made-for-playing.jpg)

![The Help box open on the Chrome and Smart App Control rows](screenshots/help-blocked.jpg)

The same box (Installing, or blocked?) also has Linux run steps and the current macOS "Open Anyway" steps.

## Privacy
The page sends nothing about you anywhere. Visits, downloads and button use are counted anonymously with GoatCounter (no cookies, nothing that identifies you), the same as the other Hub sites.

## How it is built
A plain static site (no build step): `index.html`, the shared Hub scripts (`lang.js`, `calm.js`, `nms-tour.js`, `nms-events.js`, `nms-totop.js`), `lang/*.json` language packs, `img/` pictures. Netlify publishes the repo root; a commit that only changes `*.md` or `screenshots/` does not trigger a deploy.

Built by elegra1965. Unofficial fan project, not affiliated with Hello Games. No Man's Sky, its names, pictures and sounds belong to Hello Games.
