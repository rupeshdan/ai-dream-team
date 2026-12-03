# Project Pulse final handoff

Project Pulse is a static dashboard for Mona's contributors. It shows each project's owner, status, recent activity and priority as responsive cards. A custom agent team built it, orchestrated with GitHub Copilot CLI in a Codespace. The build was committed as `dbd09a4`.

## Agent team

| Agent | Role in this build |
| --- | --- |
| Orchestrator | Coordinated the team and delegated scoped work to each specialist. Did not implement code. |
| Planner | Wrote `docs/project-pulse-plan.md`, which covers the schema, HTML class contract, file ownership, sequencing, edge cases and validation. |
| Designer | Owned `app/styles.css` and did the design review of the rendered markup. |
| Coder | Owned `app/index.html`, `app/project-data.json` and `.vscode/launch.json`, and ran validation. |

## Files

- `app/index.html`: The page markup plus an inline script. It fetches `project-data.json` and renders one `.project-card` per project, along with a status summary and loading, empty and error states.
- `app/styles.css`: Design tokens, the `.dashboard` layout, `.project-card` styling, status badges, priority tags, focus states and responsive `@media` rules.
- `app/project-data.json`: Strict JSON with a top-level `projects` array of 6 sample projects.
- `.vscode/launch.json`: Strict JSON with the "Run Project Pulse Dashboard" launch configuration.

## How to run

1. In VS Code, open **Run and Debug** and choose **Run Project Pulse Dashboard**.
2. The configuration runs `python3 -m http.server 5500` from `app/`. When the terminal prints `Serving HTTP on ... port 5500`, it opens `http://localhost:5500/index.html`. That URL shows the dashboard, not a directory listing.

To run it manually instead: `cd app && python3 -m http.server 5500`, then open `http://localhost:5500/index.html`.

## Dashboard validation results

All checks were run on 2026-12-03 against commit `dbd09a4`.

- **PASS: Strict JSON.** `python3 -m json.tool` succeeded for both `app/project-data.json` and `.vscode/launch.json`.
- **PASS: Data shape.** The file has a top-level `projects` array with 6 projects. Every project has a non-empty `name`, `owner`, `status`, `recentActivity` and `priority`.
  - Statuses used: `on-track`, `at-risk`, `blocked`, `completed`.
  - Priorities used: `high`, `medium`, `low`.
  - All values are in the plan's enums.
- **PASS: Required literals in `app/index.html`.** It has `<title>Project Pulse</title>` and an `<h1>` that reads "Project Pulse". It also contains `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
- **PASS: Required literals in `app/styles.css`.** It contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow` and `@media` (4 `@media` rules).
- **PASS: Launch configuration.**
  - name: "Run Project Pulse Dashboard"
  - command: `python3 -m http.server 5500`
  - cwd: `${workspaceFolder}/app`
  - `serverReadyAction.uriFormat`: `http://localhost:%s/index.html`
- **PASS: Server smoke test.** Port 5500 was already taken by an existing `python3` server, which I left running. I ran the same command on port 5501 instead.
  - Startup line: `Serving HTTP on 0.0.0.0 port 5501 (http://0.0.0.0:5501/) ...`
  - The pattern `Serving HTTP on .* port ([0-9]+)` matched that line and captured `5501`.
  - `/index.html`, `/styles.css` and `/project-data.json` each returned HTTP 200.
  - After I stopped the server, requests returned no response (`000`) and nothing was listening on port 5501.
- **PASS: Render check (jsdom).**
  - The page rendered 6 `.project-card` elements, matching `projects.length` of 6.
  - Each card showed the expected status badge text (for example "On track" or "At risk"), its `recentActivity` text and its priority text ("High", "Medium" or "Low").
  - The status message read "Showing 6 projects." The page produced 0 console errors.
  - The jsdom work used a temporary directory in `/tmp`, which I deleted afterward.
- **PASS: Git status.** `git --no-pager status --short` was clean before I wrote this file.

## Next steps for handoff

**Remaining manual checks (not done in this session):**

- Start **Run Project Pulse Dashboard** from the VS Code Run and Debug panel. Confirm the browser opens the dashboard at `/index.html`, then stop the server.
- In DevTools, check the layout at 320px, 768px and 1280px widths. Expect one column on small screens, several columns on wide screens and no horizontal scrolling.
- In DevTools, check contrast for status badges, priority tags and the error message. Text should be at least 4.5:1. Also confirm keyboard focus is visible.

**Known risks:**

- **Port 5500 is already in use.** During validation, an existing `python3` server was already listening on 5500. If that server is still running, the launch configuration will fail to start. Stop the earlier server, then launch again.
- **Opening `index.html` via `file://`.** The browser blocks the `fetch()` of `project-data.json`, so the page shows the load error: "Could not load project data. Run the 'Run Project Pulse Dashboard' launch configuration." Always serve the app over HTTP.

**Open questions from the plan:**

- **Status vocabulary:** should Mona's team keep `on-track / at-risk / blocked / completed`, or switch to an existing tool's labels?
- **Dark mode:** should it be supported now or later?
- **Filtering:** should filtering or sorting controls (by status or owner) be added? They are out of scope for this version.

**Git:** The learner controls all staging, commits and pushes through Copilot CLI prompts. No agent staged, committed or pushed this file.
