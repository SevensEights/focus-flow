# 🍅 Focus Flow

A clean, single-file Pomodoro timer and task tracker that runs entirely in your browser. No build step, no dependencies, no account — just open the file and start focusing.

## Features

- **Pomodoro timer** with Focus (25 min), Short Break (5 min), and Long Break (15 min) modes, shown on an animated progress ring.
- **Task list** — add tasks, mark them done, reorder by drag-and-drop, and pick one to focus on.
- **Session log** — tracks focus blocks completed, minutes focused, and tasks done for the day, and grows a row of 🍅 as you go.
- **Auto-cycling breaks** — after each focus block the app suggests a break (a long break every 4th block), and an audio chime signals when a block ends.
- **Saves your day** — progress is stored in your browser's `localStorage`, keyed per day, so a refresh won't lose your session.

## Usage

No installation required. Just open the app:

1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

That's it — everything (HTML, CSS, and JavaScript) lives in that one file.

### Keyboard shortcuts

| Key     | Action              |
| ------- | ------------------- |
| `Space` | Start / pause timer |
| `R`     | Reset timer         |

## Tech

Plain HTML, CSS, and vanilla JavaScript — no frameworks or external libraries.
