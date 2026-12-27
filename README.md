# ChatGPT Freetime — Personal Command Center

A responsive personal dashboard for projects, GitHub activity, tasks, notes and AI experiments. Built with plain HTML, CSS and JavaScript so it can run as a static site without a build step.

## Features
- **Overview:** repository, task, note and browser-connection stats.
- **GitHub activity:** public profile, repositories, stars, recent public events and refresh.
- **Projects:** add and remove personal project cards.
- **Tasks:** create, complete, filter and delete tasks, with optional due dates.
- **Notes & scratchpad:** quick capture with automatic local saving.
- **AI playground:** optional chat-completions-compatible endpoint configuration.
- **Personalization:** light/dark theme, local JSON export/import and reset.
- **Responsive layout:** desktop sidebar and mobile navigation.

## Run it
Open `index.html` in a browser, or serve this folder with any static file server. No package installation or compilation is required.

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub connection
Open **Settings → GitHub connection** and enter a GitHub username. The dashboard reads public profile, repository and public event data through GitHub's public API. It does not need a token. GitHub may rate-limit frequent anonymous requests.

## AI playground
Open **Settings → AI playground** and provide a chat-completions endpoint, model identifier and API key. The key is stored in this browser's localStorage and sent directly from the browser to the configured endpoint. It is not committed to this repository.

**Security note:** browser localStorage is not a secure secrets vault; anyone using the same browser profile can inspect it. Do not configure a personal key on a shared device. For a public multi-user deployment, move AI requests behind a private backend and never ship a shared secret in frontend code. Workspace exports include saved settings, so keep exported JSON private.

## Data & privacy
Tasks, notes, projects, scratchpad content, theme and settings are stored locally in the current browser. They do not sync between devices. Use **Settings → Export workspace JSON** to make a backup.

The GitHub section fetches public data from GitHub. The AI playground sends prompts and the configured key to the endpoint you choose.

## Project structure
- `index.html` — dashboard layout and dialogs
- `styles.css` — responsive visual design and themes
- `app.js` — local state, UI interactions and service integrations

## Current limitations
- GitHub Actions workflow step-by-step status is not included yet; the current GitHub feed shows public profile events and repositories.
- Local device status is limited to browser online/offline state. A webpage cannot safely inspect the host device's full system metrics.
- Data is browser-local, not cloud-synced.
-its fully opensorce
