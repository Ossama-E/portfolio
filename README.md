# Forest OS — Portfolio

A personal portfolio disguised as a retro desktop operating system. Built with React and Framer Motion.

**Live:** [ossamaelhelali.com](https://ossamaelhelali.com) (or wherever you deploy it)

## What is this?

Instead of a typical portfolio page, visitors boot into **Forest OS** — a fake desktop environment complete with draggable windows, a taskbar, a start menu, and a CRT screen overlay. Each "application" on the desktop opens a window with portfolio content: about me, work experience, projects, and contact info. There are also a couple of playable games tucked in.

## Features

- **Boot sequence** — terminal-style startup messages before the desktop loads
- **Draggable, resizable windows** — each section (About, Experience, Projects, Contact) opens in its own window with minimize/close controls
- **Taskbar & Start Menu** — switch between open windows or launch new ones
- **Desktop icons** — double-click to open windows, just like a real OS
- **Keyboard shortcuts** — `Cmd/Ctrl + 1-6` to quickly open any window
- **Custom cursor** with trail effect
- **Sticky notes & status widget** — decorative desktop widgets that rotate through random messages
- **Glitch error popups** — cheeky fake error dialogs that appear after 30s of idle
- **Snake game** — classic Snake, playable inside a window
- **Typing speed game** — type terminal commands as fast as you can
- **Resume download** — click the Resume desktop icon to download the PDF
- **CRT overlay** — subtle scanline effect for the retro aesthetic

## Tech Stack

- **React 18** — UI framework
- **Framer Motion** — animations and transitions (boot screen, window open/close, popups)
- **Lucide React** — icon set for desktop icons, taskbar, and UI elements
- **Create React App** — project scaffolding

## Project Structure

```
src/
├── App.js                  # Main app — boot flow, window management, desktop layout
├── App.css                 # All styling (desktop, windows, CRT, games, etc.)
├── components/
│   ├── index.js            # Barrel exports
│   ├── BootScreen.js       # Terminal-style boot sequence
│   ├── CustomCursor.js     # Custom cursor with trail
│   ├── DesktopIcon.js      # Clickable desktop icons
│   ├── DraggableWindow.js  # Draggable/resizable window container
│   ├── Taskbar.js          # Bottom taskbar with window buttons
│   ├── StartMenu.js        # Start menu overlay
│   ├── StickyNote.js       # Desktop sticky note widget
│   ├── StatusWidget.js     # Rotating status display widget
│   ├── ErrorBoundary.js    # React error boundary
│   ├── ErrorPopup.js       # Fake glitch error dialog
│   ├── AboutContent.js     # About Me window content
│   ├── ExperienceContent.js# Work experience window content
│   ├── ProjectsContent.js  # Projects window content
│   ├── ContactContent.js   # Contact window content
│   ├── SnakeGame.js        # Playable Snake game
│   └── TypingGame.js       # Typing speed challenge
├── data/
│   ├── config.js           # Boot messages, skills, icons, profile info, UI constants
│   ├── experiences.js      # Work experience entries
│   └── projects.js         # Project portfolio entries
└── assets/
    ├── headShot.jpeg
    └── OssamaElhelali_SWE_2026.pdf
```