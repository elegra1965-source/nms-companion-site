# NMS Companion site

The download page for the free [NMS Companion](https://github.com/elegra1965-source/nms-companion) desktop app, part of the [No Man's Sky Hub](https://nomansskyhub.app) family. Live at **https://companion.nomansskyhub.app**.

![The NMS Companion download page on a phone](screenshots/companion-page.jpg)

## What the page does
- Picks the right installer for the visitor's computer (Windows, Mac Apple chip or Intel, Linux) and downloads it straight from the latest GitHub release, so nobody has to browse GitHub. The links always point at the newest release, so the page never needs updating for a new app version.
- Windows portable version, a short "What it does" box with the Laylaps alert clip, and a Help fold-out for the Windows "unknown publisher" warning and "which Mac do I have".
- On a phone it says to open the page on a computer.
- English plus Spanish, German, Dutch, Polish, French, Portuguese (Brazil) and Italian, a quick tour, Calm mode, and the Other Nodes list, like every Hub site.

## Privacy
The page sends nothing about you anywhere. Visits and download clicks are counted anonymously with GoatCounter (no cookies, nothing that identifies you), the same as the other Hub sites.

## How it is built
A plain static site (no build step): `index.html`, the shared Hub scripts (`lang.js`, `calm.js`, `nms-tour.js`, `nms-events.js`, `nms-totop.js`), `lang/*.json` language packs, `img/` pictures. Netlify publishes the repo root; a commit that only changes `*.md` or `screenshots/` does not trigger a deploy.

Built by elegra1965. Unofficial fan project, not affiliated with Hello Games. No Man's Sky, its names, pictures and sounds belong to Hello Games.
