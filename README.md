# Kazari

A web app for planning a photo exhibition wall at true scale, all the way to a hanging guide you can use as-is on installation day. ("Kazari" means "decoration" or "display" in Japanese.)

> This repository is a showcase. It contains no source code.

[日本語](README.ja.md)

## The problem

- Hanging a photo show means calculating positions, copying numbers onto paper, and re-measuring on site, again and again.
- When someone else does the hanging, the intended positions are hard to communicate.
- Kazari lets you arrange the wall and the works at true scale, then produces a guide that tells you exactly where each hook goes. The plan and the installation-day work come from one set of data.

Who it's for: photographers holding solo or group shows, and the people who help them hang. The author used it to prepare their own exhibition and turned the manual steps into features.

## What it does

- True-scale walls and works: wall width and height, an eye-level line, framing with print, mat and frame set separately, mounting type (framed, panel, or direct), standard print sizes, mm or cm units, and your own photos.
- The venue: multiple walls (tabs or side by side), doors, windows and pillars, a human silhouette for scale, and wall color. A photo of the real wall can be straightened by marking its four corners and used as the wall background.
- Arranging: snapping and guides, rulers, align and distribute, fixed spacing, grouped works, a holding tray for unplaced works, auto-layout (single row, two rows, grid), and a "tidy numbers" tool that rounds a hand-made layout to clean measurements. It shows a before-and-after table first, and can be undone.
- Checking how it looks: lighting simulation (spotlights and ceiling lights), whether a work can be seen whole from the available viewing distance, hints on the wall's visual balance, color and gaze, a layout check, a presentation mode, and side-by-side comparison of plan A and plan B.
- Output for installation day:
  - Two kinds of hanging guide: a drawing-only version to send to helpers, and a detailed version for hanging it yourself
  - Hook positions, a shopping list, and caption labels printed at actual size
  - Images and PDFs that read well on a phone or in a messaging app
  - Install navigator: shows one work at a time on a phone and records what has been hung
  - A visitor handout and a CSV list of works
- AI (optional): with the user's own API key for Claude (Anthropic) or Grok (xAI), it can suggest layouts, give a critique, suggest lighting, draft captions and propose exhibition titles. The key stays in the browser, and photos are never sent.

## How it works

- Runs entirely in the browser with no external libraries. Works offline.
- The screen, PNG export and printable PDF are all drawn directly on Canvas.
- The perspective correction for wall photos is implemented from scratch.
- Color and brightness analysis of photos happens on the device only.
- Data is saved in the browser and can be exported and imported as JSON.
- Self-diagnosis: 51 checks, run automatically with GitHub Actions on every change.
- A public version is served on the web.

## Design decisions

- True-scale accuracy comes first. The numbers on screen, in images and in print must never disagree.
- Give the wall and the works as much screen as possible. Tool panels float and appear only when something is selected.
- Warnings are guidance, never automatic changes. "Too large to see whole" is flagged, but "too small" is not, because people can always step closer.
- Keep the number of measurements small and the numbers round, so nobody has to calculate on the day.
- Personal photos never leave the device.

## Status (December 2026)

- The public version is the November 19, 2026 build. The Grok provider was added in December 2026 and goes into the public build next.
- Used for real in preparing the author's exhibition.
- Remaining: confirming the guide-type choice, image export and "tidy numbers" on a phone and a tablet.

## Demo

The works shown are sample landscapes; the exhibition is a placeholder.

The full wall layout, with lighting on each work

![Wall layout](images/01-wall-layout.png)

Presentation mode

![Presentation mode](images/02-presentation.png)

The drawing-only guide for helpers

![Hanging guide](images/03-hanging-guide.png)

The install navigator on a phone

![Install navigator](images/04-install-navigator.png)

The AI panel with Grok (xAI) selected as the provider

![AI panel with Grok](images/05-ai-grok.png)

## Grok in Kazari

Built (December 2026): Grok (xAI) can be chosen as the AI provider. Layout suggestions, critiques, lighting plans, caption drafts and exhibition titles are wired to Grok through the xAI API, with structured JSON output. The connection is tested up to the xAI API (the request reaches the API from the browser and gets its response); a full run with a live key is next. The key is the user's own and stays in the browser; photos are never sent.

Planned, not built yet:

1. Detect wall corners and fixtures such as doors and outlets from a venue photo, and pre-fill the wall (Grok image understanding). Because the app currently never sends photos out, this would run only when the user opts in.
2. Draft an announcement post for X from the arrangement and the work titles. The author reviews it and posts it themselves.
