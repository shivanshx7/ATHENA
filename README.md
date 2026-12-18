# ATHENA Quiz

ATHENA Quiz is a desktop multiple-choice quiz prototype built with Electron, React, and Vite. It guides a user through camera setup and exam information, presents a timed quiz, and shows a submission summary.

## Features

- Camera permission request and live preview before the quiz
- Fullscreen/kiosk mode through Electron
- Exam rules dialog and a 60-minute countdown
- Multiple-choice questions loaded from `quiz/quiz.json`
- Previous/next navigation with answers kept while moving between questions
- Submission confirmation and answered/unanswered question summary
- Periodic camera snapshots while a quiz is active

This is a local prototype. It does not send responses to a server or calculate a score. Camera snapshots are saved locally in Electron's application data directory (`cameraFeed` under `app.getPath("userData")`). Review and remove those files as appropriate. Do not use this prototype for high-stakes or secure exams without adding appropriate server-side validation, data handling, and security controls.

## Requirements

- Node.js and npm
- macOS for building a `.dmg`
- A camera for exercising the camera preview and snapshot features

## Install

From the project directory, install dependencies:

```bash
npm install
```

## Run in development

Vite serves the React interface, and Electron opens it. Start the Vite server in one terminal:

```bash
npm run dev
```

In a second terminal, from the project directory, start Electron:

```bash
npm start
```

Keep the Vite server running while using the Electron app in development.

## Quiz questions

Edit `quiz/quiz.json` to change the sample quiz. It is an array of question objects. Each question should provide an `id`, `question`, an `options` array, and a `correctAnswer` string. The current UI records selected options and reports completion counts; it does not evaluate `correctAnswer` or display a score.

## Build

Build the React renderer into `dist/`:

```bash
npm run build
```

Run the linter with:

```bash
npm run lint
```

## Build a macOS disk image

On a Mac, run:

```bash
npm run dist:mac
```

The script builds the renderer and packages an Apple Silicon (`arm64`) `.dmg` in `release/`. The generated app is currently unsigned; macOS may warn when opening it. Distribution outside your own machine generally requires signing and notarization with an Apple Developer account.

## Project layout

```text
electron/
  main.cjs       Electron main process, window, timer, dialog, and file saving
  preload.cjs    Restricted API bridge from renderer to Electron IPC
quiz/
  quiz.json      Sample question data
src/
  App.jsx        Quiz screens and React state
  App.css        Application component styles
  index.css      Global styles
```

The renderer requests privileged actions through the API exposed by `electron/preload.cjs`; Electron handles those requests in `electron/main.cjs`.
