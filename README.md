<div align="center">

# 🏆 GoldenFocus
**A premium study timer — Pomodoro, Deep Focus, and Stopwatch modes wrapped in gold & crimson visuals.**

Pick a mode, hit start, and let GoldenFocus track your sessions, streaks, and focus score, all from a single self-contained HTML page with no install and no account required.

[![Live Demo](https://img.shields.io/badge/OPEN%20TIMER-Live%20Demo-F7B900?style=for-the-badge&logo=vercel&logoColor=0C1117)](https://goldenfocus-psi.vercel.app/)
[![Single File](https://img.shields.io/badge/Single--File-HTML%20App-F7D56F?style=for-the-badge)](https://goldenfocus-psi.vercel.app/)
[![No Backend](https://img.shields.io/badge/No%20Backend-Local%20Storage-070D0C?style=for-the-badge)](https://goldenfocus-psi.vercel.app/)
[![Type](https://img.shields.io/badge/Type-Study%20Timer-0C1117?style=for-the-badge)](https://goldenfocus-psi.vercel.app/)

</div>

---

## About

GoldenFocus is a **premium, single-page study timer** built to help you stay focused and track how your study time actually adds up.

Behind the gold-and-crimson visuals and particle effects sits a straightforward focus-session tracker: pick a timer mode, work through it, and watch your streak, focus score, and weekly progress build up over time, entirely in your own browser.

> **Heads up:** this is a **single self-contained HTML file.** There's no backend and no database, all session history, stats, and settings are saved locally in your browser. Open it, and it just works.

---

## Session Flow

```
Choose a Mode          →  Pomodoro, Deep Focus, Stopwatch, Custom, or Exam
    ↓
Set Duration           →  Hours / Minutes / Seconds, or use the mode default
    ↓
Focus Session          →  Timer runs with optional Lo-Fi / Jazz / Nature / Classical music
    ↓
Session Complete       →  Sound notification, stats updated, streak extended
    ↓
Dashboard & Rewards    →  Heatmap, weekly progress, session history, daily goal tracking
```

---

## Features

- **Five Timer Modes** — Pomodoro, Deep Focus, Stopwatch, Custom, and Exam countdown
- **Built-In Music Player** — Lo-Fi Study, Jazz Cafe, Nature, and Classical tracks to focus alongside
- **Live Dashboard** — Today's sessions, total hours, day streak, and a computed focus score
- **Daily Goal Tracking** — Set a daily focus-hours target and watch your progress fill in
- **Focus Heatmap & Weekly Progress** — Visualize consistency over the week at a glance
- **Session History** — A running log of every completed session
- **Configurable Settings** — Custom Pomodoro, short-break, long-break, and Deep Focus durations
- **Sound & Auto-Start** — Optional end-of-session bell and auto-starting breaks
- **Particle Effects Toggle** — Ambient background animation you can turn on or off
- **Premium Gold & Crimson Theme** — A distinctive, polished visual identity throughout

---

## Built For

```
Purpose  → Personal study/focus session tracking
Backend  → None — single HTML file, browser local storage only
Theme    → Gold and crimson, premium/dark aesthetic
Status   → Complete, ready to run — no setup or configuration needed
Not For  → Multi-device sync or shared/team focus tracking
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure, Styling, Logic | Single-file HTML, CSS, and JavaScript |
| Persistence | Browser local storage |
| Deployment | Vercel (static hosting) |

---

## Project Structure

```
GoldenFocus/
├── index.html      Complete app — markup, styles, and logic
└── README.md
```

---

## Run Locally

No build step, no installation, no environment variables.

1. Clone the repo
2. Open `index.html` directly in your browser, **or** serve it with any static file server, e.g.:
   ```
   npx serve .
   ```
3. Pick a timer mode and start your first focus session, everything saves automatically in your browser

---

## Demo-Only Notice

GoldenFocus has **no backend.** Sessions, streaks, stats, and settings are all stored locally in your browser, so they won't sync across devices and will clear if your browser storage is cleared.

---

## Roadmap / Ideas

- [ ] Account sync across devices
- [ ] Custom music upload
- [ ] Shareable weekly focus reports
- [ ] Browser notification support
- [ ] Mobile app wrapper

---

<div align="center">

*GoldenFocus — a complete study timer, gold-plated and ready to focus. No setup required.*

[goldenfocus-psi.vercel.app](https://goldenfocus-psi.vercel.app/)

</div>
