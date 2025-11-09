# CoderType

CoderType is a terminal-inspired typing challenge that lets you practice on real code excerpts pulled from well-known open-source projects.

## Overview
- Simulates a retro terminal where you choose a repository and practice typing snippets drawn from its source files.
- Tracks accuracy, error count, and correct characters per minute with a 45-second countdown per round.
- Built with TypeScript and bundled via Parcel; deployable as a static site (Firebase configuration included).

## Getting Started
1. Install dependencies: `yarn install`
2. Start the dev server (Parcel with hot reload): `yarn start`
3. Open the presented URL (usually http://localhost:1234) and begin typing.

### Other Scripts
- `yarn build` – Generates a production build in `dist/`.
- `yarn clean` – Removes the build output.
- `yarn deploy` – Builds and deploys to the configured Firebase Hosting target.

## Game Flow
1. **Repository selection** – `scripts/index.ts` writes a fake terminal prompt and shows the available repositories defined in `scripts/data`.
2. **Snippet preparation** – A random file snippet from the chosen repo is loaded, the faux terminal prints metadata, and the editor view is populated.
3. **Typing phase** – `scripts/editor.ts` normalizes whitespace, paginates the snippet (three lines at a time), starts the timer on the first keystroke, and listens for user input.
4. **Progress feedback** – Stats are refreshed every second to display remaining time, characters typed, and mistakes.
5. **Round summary** – On timeout or completion, results are printed to the terminal view and the user is asked if they want to play again. The loop repeats until the browser tab is closed.

## Architecture
```
index.html
├─ <pre id="terminal"> – terminal-style interaction surface
├─ <pre id="editor">   – code snippet viewport
└─ <pre id="stats">    – live stats panel
```
- `scripts/index.ts` – Main loop orchestrating repo selection, editor lifecycle, and result reporting.
- `scripts/editor.ts` – Typing engine: DOM rendering of code, timer management, key handling (Backspace, Tab, Enter), and stats aggregation.
- `scripts/terminal.ts` – Handles terminal animations, prompts, and input capture for menu selections.
- `scripts/data/*.ts` – Repository definitions (`label`, `url`, `files`) and the actual code excerpts used for practice.
- `scripts/keyboard.ts` – Centralizes key labels to avoid string literals across the app.
- `styles/reset.css`, `styles/theme.css`, `styles/index.css` – Reset defaults, control theme (light/dark), and style the terminal/editor cursors.

Parcel treats `index.html` as the entry point and understands TypeScript modules out of the box, so no build configuration beyond `package.json` is required.

## Customizing the Experience
- **Adjust the timer:** Edit `typingTime` in `scripts/editor.ts` (default: `45000` milliseconds). Increase for longer rounds or decrease for shorter challenges.
- **Change how much code is shown:** Update `linesPerPage` in `scripts/editor.ts` to show more or fewer lines at once.
- **Add new repositories or snippets:** Create another file in `scripts/data/` exporting a `Repo`, then append it to the `repoOptions` array in `scripts/data/index.ts`.
- **Tweak the theme:** Modify CSS custom properties in `styles/theme.css` or extend `styles/index.css` for cursor animations and layout.

## Deployment
- Production builds emit static assets into `dist/`.
- `firebase.json` is preconfigured for Firebase Hosting. Ensure you have the correct project set up, log in with `firebase login`, and run `yarn deploy`.

## License
- Game source code is under the MIT License.
- Embedded code snippets in `scripts/data` inherit the licenses of their originating repositories; review those licenses before redistributing the snippets.
