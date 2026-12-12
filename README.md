<div align="center">
# AayuQuiz-Studio
College and School Quiz Event Management, Hosting &amp; Stage Display Software

<img src="qwithtextlogodark.svg" alt="Alt text description" width="600" />


**Live quiz event management, hosting and stage display for schools and colleges.**

Bilingual (English and नेपाली) · Seven round formats · Works offline



### 🚀 Live App — Currently Free to Use!

Experience **AayuQuiz** right now in your browser—no setup required.

<a href="https://aayuquiz.eu.cc/">
  <img src="https://img.shields.io/badge/TRY_NOW-aayuquiz.eu.cc-2ea44f?style=for-the-badge&logo=rocket&logoColor=white" alt="Try AayuQuiz Now" height="44" />
</a>

> **Note:** The source code for this project is currently private, but the live platform is open and completely free to use via the link above.

</div>
</div>

---

## Overview

AayuQuiz is a stage application for running live quiz competitions. It covers the full event: building the quiz, configuring rounds, managing teams and scores, and presenting everything to the audience on a projector or large display.

It is designed for school and college auditoriums and for classroom use. Questions, on-screen text and the built-in quiz master voice all support both English and Nepali. Quizzes can be exported as portable files and their media cached ahead of time, so an event does not depend on a live internet connection.

---

## The seven rounds

| Round | Key | What happens on stage |
|---|---|---|
| General Q&A | `QA_ROUND` | Teams choose from a question-number board. Optional MCQs with image options. Passed questions carry a transferable timer, and the points drop at each pass. |
| Audio / Visual | `IDENTIFY` | Name the image, song or clip. Media comes from local files or URLs, with an optional blur that sharpens as time runs down. |
| Quick Response | `BUZZER` | First to buzz answers. Circular countdown, a sharper cue in the last five seconds, negative marking if you want it. |
| Wipeout | `WIPEOUT` | Teams wager points (10 / 20 / 30, or your own presets) before they see the question. Nerve gets tested before knowledge does. |
| Rapid Fire | `RAPID_FIRE` | Two modes: sealed packets (n questions in t seconds, answers reviewed at the end) or a head-to-head duel. |
| Card Flip | `CARD_FLIP` | A grid of face-down challenge cards with custom patterns, topic icons, instructions and nested sub-questions. |
| Master Questions | `MASTER_ROUND` | Up to three hints. The fewer you need, the more you score. |

---

## A quiz master that speaks Nepali

The stage ships with an in-browser text-to-speech runtime and an offline Nepali voice model , with lighter models as fallbacks. No network call, no API key, nothing to break mid-event.

- Reads each question aloud, repeated 1 to 10 times
- Adjustable speaking speed
- Devanagari and romanized bridge phrases between segments
- Optional narration of MCQ options

---

## What the audience sees

**Show flow.** Launch screen, Setup Hub, Sequence Builder, contest rules and intro, round transitions, a live mini scoreboard, a full score matrix with leaderboard, a tiebreaker and emergency backup deck, a pause overlay, and the finale.

**Themes.** Seventeen of them, light and dark. Highlights include Pixel Sky and Pixel Sky Dark (animated 8-bit skies on canvas), Grand Premium (a nod to KBC), Himalayan Crimson, Cobalt Stage, AayuQuiz Dark and AayuQuiz Light.

**Type.** Presets for JetBrains Mono, Anek Devanagari, Orbitron and Inter, so Devanagari and Latin text both look intentional.

**Sound.** Stage effects for correct, wrong, tick, tick warning, time up, buzz, reveal, event start and finale. Background music with a toggle, selectable countdown tracks, and per-cue uploads if you want your own sounds.

---

## Before you go on stage

Venue Wi-Fi is not a plan.

- **Quiz packages.** Export an entire quiz, embedded media included, as one `.json` file. Import it on any machine. Recent quizzes are remembered.
- **Offline pre-downloader.** Scans your quiz for external image, audio and video URLs and caches them in the browser's IndexedDB. The Express server helps through `/api/resolve-media` and `/api/fetch-asset` (see `server.ts`).


---


## Layout

```text
aayuquiz/
├── assets/                 app icons
├── electron/               main process, preload, local file manager
├── public/
│   ├── assets/aayuquiz/    stage music, countdown tracks, quiz audio cues
│   ├── sakhiya/            Nepali TTS runtime, transliteration, v2b model
│   └── sounds/             default WAV effects
├── src/
│   ├── components/
│   │   ├── animations/     score bursts, floating points
│   │   ├── common/         theme switcher, background audio, particles, media display
│   │   ├── events/         the seven round stages
│   │   ├── game/           scoreboards, timers, intro, summary, finale, tiebreakers
│   │   └── setup/          launch screen, Setup Hub, editors, offline packager
│   ├── store/              Zustand game and UI state
│   ├── themes/             the 17 stage themes
│   └── utils/              event defaults, audio and voice managers, IndexedDB asset cache
├── server.ts               Express server and media proxy endpoints
├── vite.config.js          Vite and Tailwind config
└── package.json            scripts, dependencies, Electron Builder config
```

---

## Author

Made by [Aayush Parajuli](https://github.com/buildsbyAayush).
