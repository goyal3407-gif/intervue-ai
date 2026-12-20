# Intervue AI

**A desktop AI assistant for interview preparation and practice.**
Built by [Goyal Kumar](https://github.com/goyal3407-gif) · Version **1.3.2** · Windows (Electron)

Intervue AI is a Windows desktop app with a main window and a compact floating
chat window. It connects to AI providers using **your own API keys** — keys are
entered in the app and stored locally, encrypted with Electron `safeStorage`
when available. No keys are bundled with the app.

## Features

- **Main window + floating chat** — a full-size window for setup and longer
  sessions, plus a small always-on-top floating chat window you can resize and
  adjust the opacity of.
- **Bring your own keys, many providers** — built-in support for providers
  such as Gemini, Groq, Mistral, Cerebras, OpenRouter, SambaNova and GitHub
  Models, plus custom OpenAI-compatible providers (name, base URL, model, key).
- **Provider fallback order** — requests can fall through providers in a
  configurable order when one is unavailable or rate-limited.
- **Screenshot question** — capture the screen and ask the AI about it
  (`Ctrl+Shift+S`).
- **Keyboard shortcuts**
  - `Ctrl+Shift+P` — show / hide the main window
  - `Ctrl+Shift+T` — show / hide the floating chat
  - `Ctrl+Shift+S` — screenshot + ask
  - `Ctrl+Shift+Q` — quit the app
- **Local, encrypted key storage** — API keys never leave your machine except
  to the provider you configured; they are encrypted at rest via
  `safeStorage` where the OS supports it.
- **Windows installer** — packaged with electron-builder (NSIS installer +
  ZIP), with desktop and Start Menu shortcuts.

## What's new in 1.3.2

- **Character counter** under the question box in both windows (warns near
  the 8,000-character limit, red when over it).
- **Empty-send feedback** — pressing Send with no question now tells you to
  write one first instead of doing nothing.
- **Shortcut help panel** — `? Shortcuts` button or `Ctrl+/` in the main
  window lists every keyboard shortcut.
- **Custom provider validation** — base URL must be a valid `https://` URL
  (plain `http://` only for `localhost`), with a clear error and focus back
  on the field.
- **Copy feedback** — the Copy button confirms with "✓ Copied".
- **Floating-window draft autosave** — a half-typed question survives
  closing/reloading the floating window.
- **Accessibility** — screen-reader live regions for status messages,
  labels on settings/interview fields, and visible keyboard focus rings.

## Tech stack

- [Electron](https://www.electronjs.org/) 38 — desktop shell
- Vanilla HTML / CSS / JavaScript — UI (`index.html`, `float.html`)
- Node.js main process (`main.js`, `preload.js`, `ai-engine.js`)
- [electron-builder](https://www.electron.build/) — Windows packaging

## Run from source

Requirements: Node.js and npm, on Windows for the full experience.

```bash
git clone https://github.com/goyal3407-gif/intervue-ai.git
cd intervue-ai
npm install
npm start
```

On first launch, open the settings in the app and add your own API key for at
least one provider (for example a free Gemini or Groq key). Keys are stored
locally on your machine only.

## Build the Windows installer

```bash
npm run build
```

This runs electron-builder and produces the NSIS installer and ZIP in `dist/`.

## Project structure

```
intervue-ai/
├── main.js            # Electron main process: windows, shortcuts, IPC, key storage
├── preload.js         # Secure bridge between renderer and main process
├── ai-engine.js       # Provider routing, fallback order, model selection
├── index.html         # Main window UI
├── float.html         # Floating chat window UI
├── installer/
│   └── installer.nsi  # NSIS installer script
├── qa-deep.js         # QA checks
├── sim-test.js        # Simulation tests
├── test-suite.js      # Test suite
└── package.json       # App metadata, scripts, build config
```

## Responsible use

Intervue AI is a study and practice tool. Always follow the rules of any
interview, exam, or assessment you take part in — if AI assistance is not
permitted there, do not use it. The author is not responsible for misuse.

## Roadmap

- [ ] Screenshots and a short demo in this README
- [ ] Signed Windows builds
- [ ] More providers and model presets
- [ ] Automated test run in CI

## Author

**Goyal Kumar** — full-stack developer (React, Next.js, Node.js, TypeScript).
GitHub: [@goyal3407-gif](https://github.com/goyal3407-gif)

## Licence

Proprietary — `UNLICENSED`. All rights reserved by the author. This code is
shared for viewing and personal evaluation only; no permission is granted to
copy, redistribute, or use it commercially without written consent.
