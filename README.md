# foranthropic

A showcase of what I build with Claude: a consumer learning app and its content engine, a digital product with its sales page, AI video ads and a printable game. The source code lives in private repositories; this repo holds the results.

| Project | What it is | Look here |
|---|---|---|
| [Feedswap](#feedswap) | Learning app that replaces doomscrolling, plus an automated reels pipeline | [`feedswap/`](feedswap) |
| [The Leadership Playbook](#the-leadership-playbook) | Complete digital product: book, workbook, 30-day plan and a sales page | [`leadership-playbook/`](leadership-playbook) |
| [AI video ads](#ai-video-ads) | Vertical ads for real estate in Cyprus and for e-shops | [`ads/`](ads) |
| [Night Shift escape game](#night-shift-escape-game) | Printable medical mystery game (Czech) | [`escape-game/`](escape-game) |

---

## Feedswap

**Swap your doomscroll for ideas that stick.** Short ideas from great books and real studies, one swipe at a time, each with a source you can check. Ideas you read come back as quick questions right before you would forget them (spaced repetition hidden in the feed).

- **Mobile app** (React Native / Expo, iOS, Android and web): 2,000+ ideas from 200 books across 10 topics, book summaries, a reels-style feed, a personal library, streaks and a daily goal, light and dark theme.
- **Waitlist site:** [feedswap.tasstudio.eu](https://feedswap.tasstudio.eu), with double opt-in, an admin panel and legal pages.
- **Reels engine:** scripts in JSON are turned into finished vertical videos (voice, captions, motion graphics) with Remotion, then scheduled to Instagram and TikTok ([@feedswap.app](https://www.tiktok.com/@feedswap.app)) from a small dashboard.

| App, light | App, dark | Onboarding |
|---|---|---|
| ![Home screen, light](feedswap/screenshots/app-home-light.png) | ![Home screen, dark](feedswap/screenshots/app-home-dark.png) | ![Onboarding](feedswap/screenshots/app-onboarding.png) |

![Waitlist site](feedswap/screenshots/waitlist-desktop.png)

**Sample reels** ([`feedswap/reels/`](feedswap/reels)):

| File | Format |
|---|---|
| `00-start-here.mp4` | Brand intro, pinned on the profile |
| `01-ai-hallucination.mp4` | An AI concept in 30 seconds |
| `03-money-rule-of-72.mp4` | Quiz with the answer |
| `04-learning-forgetting-curve.mp4` | Learning science |
| `30-skit-choice-overload.mp4` | Short skit |
| `34-host-ai-jagged-frontier.mp4` | Host format |
| `38-psych-dunning-kruger.mp4` | Psychology |

Instagram brand assets (profile picture, highlight covers) are in [`feedswap/instagram/`](feedswap/instagram).

## The Leadership Playbook

*How to Be the Leader Everyone Actually Respects and Follows.* A complete digital product built around an original framework, the Five Anchors (Steady, Clear, Fair, Accountable, Reliable): a ~100-page book, a workbook with 12 printable tools, a 30-day plan, a library of 15 difficult-conversation scripts, a cheat sheet, launch marketing and a static sales page. Everything is generated from Markdown by one repeatable build (Markdown to HTML to PDF through headless Chrome, with a second pass for real page numbers and a checker for cited DOIs).

- [`free-preview.pdf`](leadership-playbook/free-preview.pdf): Introduction and Chapter 1.
- [`mockups/`](leadership-playbook/mockups): product mockups.

![Sales page](leadership-playbook/sales-page.png)

## AI video ads

- [`ads/reality-cyprus/`](ads/reality-cyprus): 1080×1920 walkthrough spots for real listings in Larnaca and Paralimni, built from the listings' own visualizations. Calm and premium, no voice or text, soft music. Goal: leads from Czech and Slovak buyers.
- [`ads/ecommerce/`](ads/ecommerce): sample ads for e-shops (Bellmedi Black Friday, Mavero).

## Night Shift escape game

*Noční služba: Záhadné diagnózy.* A printable A4 escape game in Czech: players work through patient charts, vital signs and phone consultations with specialists to solve medical mysteries. Generated from one HTML file. See [`escape-game/nocni-sluzba.pdf`](escape-game/nocni-sluzba.pdf).
