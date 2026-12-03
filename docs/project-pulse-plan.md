# Project Pulse implementation plan

## 1. Summary

Project Pulse is a small static dashboard for Mona's contributors. It shows which projects are active, who owns each one, its current status, recent activity, its priority or risk level, and a short summary. Projects appear as polished cards with status badges, a clear priority treatment, readable spacing and a responsive layout.

The app has three files in `app/`: `index.html`, `styles.css` and `project-data.json`. A fourth file, `.vscode/launch.json`, defines a **Run Project Pulse Dashboard** launch configuration. It runs `python3 -m http.server 5500` from `app/` and opens `http://localhost:%s/index.html`. A local HTTP server is needed because `fetch()` of a local JSON file fails over `file://`. Opening `index.html` directly means the learner sees the dashboard, not a directory listing.

Team roles:

- **Orchestrator:** coordinates the work and does not implement.
- **Planner:** wrote this plan.
- **Coder:** owns markup, rendering logic, data and launch config.
- **Designer:** owns all visual, accessibility and responsive styling.
- **Learner:** handles all staging, commits and pushes through Copilot CLI. No agent runs git operations.

This plan follows the exercise checks in `.github/workflows/3-step.yml` and the prompt in `.github/steps/3-step.md`. Those files require certain exact strings, listed in section 9.

---

## 2. File assignments

| File | Owner | Contents |
| --- | --- | --- |
| `app/index.html` | **Coder** (Designer reviews it for accessibility and hierarchy, but does not edit it) | The page skeleton and an inline `<script>`. Has the exact title "Project Pulse" in `<title>` and `<h1>`. Links `styles.css`. Fetches `project-data.json`. Renders one `.project-card` per project, showing `name`, `owner`, `status`, `recentActivity`, `priority` and `summary`. Also renders a summary bar plus loading, empty and error states. |
| `app/styles.css` | **Designer** | All styling: design tokens (CSS custom properties), `.dashboard` layout, `.project-card` cards (`border-radius`, `box-shadow`), status badges, priority treatment, focus states, the responsive grid and `prefers-reduced-motion`. |
| `app/project-data.json` | **Coder** | Strict JSON with a top-level `projects` array of 5–6 sample projects. Uses the schema below. |
| `.vscode/launch.json` | **Coder** | Strict JSON with no comments. Contains one configuration named "Run Project Pulse Dashboard". Uses `cwd` `${workspaceFolder}/app`, command `python3 -m http.server 5500`, and a `serverReadyAction` that opens `http://localhost:%s/index.html`. |

### 2.1 Data schema: `app/project-data.json`

```json
{
  "projects": [
    {
      "id": "pulse-docs",
      "name": "Contributor Docs Refresh",
      "owner": "Mona Lisa",
      "status": "on-track",
      "priority": "high",
      "recentActivity": "Merged onboarding guide updates",
      "lastUpdated": "2026-11-30",
      "summary": "Rewriting the getting-started docs so new contributors can ship a first PR in a day."
    }
  ]
}
```

| Field | Required | Type | Allowed values / notes |
| --- | --- | --- | --- |
| `projects` | yes | array | Top-level key. May be empty. |
| `id` | recommended | string | A unique slug used for `data-project-id` and keys. If missing, fall back to the array index. |
| `name` | yes | string | Can be long, so it must wrap. |
| `owner` | yes | string | Person or team name. |
| `status` | yes | string enum | `on-track`, `at-risk`, `blocked`, `completed`. |
| `priority` | yes | string enum | `high`, `medium`, `low`. |
| `recentActivity` | yes | string | One short sentence. |
| `lastUpdated` | optional | string | ISO date `YYYY-MM-DD`. |
| `summary` | optional | string | A short summary written for contributors. |

The sample data should cover every status and every priority value at least once, plus one long project name for testing wrapping.

### 2.2 HTML class/element contract (shared by Coder and Designer)

The Coder must output exactly these hooks, and the Designer styles only these hooks. Any change to the contract must go through the Orchestrator.

```text
body
└─ main.dashboard                                  (landmark: <main class="dashboard">)
   ├─ header.dashboard__header
   │  ├─ h1.dashboard__title            "Project Pulse"
   │  └─ p.dashboard__subtitle
   ├─ section.dashboard__summary  aria-label="Status summary"
   │  └─ ul.summary-list > li.summary-item[data-status="<status>"]
   │        ├─ span.summary-item__count
   │        └─ span.summary-item__label
   ├─ p.dashboard__message  role="status" aria-live="polite"
   │     modifiers: .dashboard__message--loading | --empty | --error
   └─ ul.project-grid  aria-label="Projects"
      └─ li > article.project-card
               [data-status="on-track|at-risk|blocked|completed|unknown"]
               [data-priority="high|medium|low|unknown"]
            ├─ header.project-card__header
            │  ├─ h2.project-card__name
            │  └─ span.status-badge.status-badge--<status>   (visible text label, e.g. "At risk")
            ├─ p.project-card__summary                       (omitted if no summary)
            ├─ dl.project-card__meta
            │  ├─ dt "Owner"           dd.project-card__owner
            │  ├─ dt "Priority"        dd > span.priority-tag.priority-tag--<priority>
            │  ├─ dt "Recent activity" dd.project-card__activity
            │  └─ dt "Last updated"    dd > time.project-card__updated[datetime]  (omitted if missing)
```

Rules:

- Status and priority are always shown as **visible text**, never by color alone.
- Unknown or missing enum values use the modifier `--unknown` and the label "Unknown".
- Sort order is deterministic: by priority (high, medium, low, unknown), then by `name`.

---

## 3. Designer responsibilities

- Own `app/styles.css` only. Do not edit HTML, JS, JSON or launch files.
- Define tokens in `:root`: colors, spacing scale, radius, shadow and font stack. Use a system font stack, so no external font requests are needed.
- `.dashboard`: a centered max-width container (about 1200px) with generous padding and a clear title hierarchy.
- `.project-grid`: CSS Grid using `repeat(auto-fill, minmax(280px, 1fr))` and a consistent gap. Reset the list styles.
- `.project-card`: surface color, `border-radius` (about 12px), `box-shadow`, padding and a hover/focus-within lift. A priority accent such as a left border keyed off `[data-priority]`.
- `.status-badge--*`: pill badges with WCAG AA contrast (4.5:1 or better for text) for on-track, at-risk, blocked, completed and unknown.
- `.priority-tag--*`: a visually distinct treatment for high, medium, low and unknown. High priority must stand out without relying on color alone, for example bold weight or an icon-free text label.
- `.dashboard__summary`: compact count chips.
- `.dashboard__message--*`: styled loading, empty and error states. The error state needs an error color with sufficient contrast.
- Long text: `overflow-wrap: anywhere` on names and activity.
- Responsive: a single column under about 600px with reduced padding. Avoid horizontal scrolling at 320px.
- Accessibility: a visible `:focus-visible` outline, `prefers-reduced-motion` to disable transitions, and an optional `prefers-color-scheme: dark` that still passes contrast.
- Review the Coder's markup against the contract (landmarks, heading order, `dl` semantics). Report issues to the Orchestrator; do not edit the markup.

## 4. Coder responsibilities

- Own `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.
- **`project-data.json`:** write sample data that matches the schema in 2.1. It must pass `python3 -m json.tool`.
- **`index.html`:**
  - `<!doctype html>`, `lang="en"`, the viewport meta tag and `<title>Project Pulse</title>`.
  - `<link rel="stylesheet" href="styles.css">`.
  - An inline `<script>` that calls `fetch("project-data.json")` with a relative path.
  - Check `response.ok`. Validate that `data.projects` is an array. Normalize each project, using defaults for missing fields and `unknown` for unrecognized enums.
  - Sort the projects, render the summary counts, and render `article.project-card` elements following the contract.
  - Build nodes with `textContent` / `createElement`. Do not insert data via `innerHTML`.
  - Show explicit loading, empty and error messages. Log the error to the console with details.
  - The source must contain the literal strings `project-card`, `status`, `recentActivity`, `priority`, `styles.css` and `project-data.json`.
  - Add a `<noscript>` message.
- **`.vscode/launch.json`** (strict JSON, no comments), shaped like this:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Project Pulse Dashboard",
      "type": "node-terminal",
      "request": "launch",
      "command": "python3 -m http.server 5500",
      "cwd": "${workspaceFolder}/app",
      "serverReadyAction": {
        "pattern": "Serving HTTP on .* port ([0-9]+)",
        "uriFormat": "http://localhost:%s/index.html",
        "action": "openExternally"
      }
    }
  ]
}
```

Why `node-terminal`:

- It is built into VS Code through the bundled JavaScript debugger, so it needs no Python extension. The devcontainer only installs Copilot and the Actions extension.
- It runs the command in a real terminal, so the `Serving HTTP on 0.0.0.0 port 5500` line is not buffered and `serverReadyAction` fires.
- Codespaces forwards port 5500 automatically, so the `localhost` URL resolves in the learner's browser.
- The pattern uses `[0-9]+` instead of `\\d+` to avoid JSON escape mistakes.

---

## 5. Ordered implementation steps

| # | Step | Owner | Files |
| --- | --- | --- | --- |
| 1 | Confirm this plan, including the schema (2.1) and the HTML contract (2.2), as the frozen interface. | Orchestrator | none |
| 2a | Write the sample data. | Coder | `app/project-data.json` |
| 2b | Write the launch configuration. | Coder | `.vscode/launch.json` |
| 2c | Build the full stylesheet against the contract. | Designer | `app/styles.css` |
| 3 | Build the markup and rendering script against the schema and contract. | Coder | `app/index.html` |
| 4 | Design review of the rendered markup: accessibility, hierarchy, contrast in context. Fixes go back to the owner of each file. | Designer (review) → Coder / Designer (fixes) | `app/index.html` (Coder), `app/styles.css` (Designer) |
| 5 | Integration validation (section 9) and a report to the learner. | Orchestrator, with Coder running the checks | none |

## 6. Dependencies

- `app/index.html` depends on:
  - `app/project-data.json`, for field names, enum values and the relative path;
  - the contract in 2.2, for class names;
  - `styles.css` by filename only.
- `app/styles.css` depends only on the contract in 2.2, not on the finished HTML. Its visual result depends on `index.html` actually emitting the contract.
- `app/project-data.json` depends only on the schema in 2.1.
- `.vscode/launch.json` depends on the `app/` directory and `app/index.html` existing at runtime. It has no content dependency on the other files.
- Step 4 (review) depends on steps 2a, 2c and 3 being done. Step 5 depends on all earlier steps.

## 7. Parallel work decisions

**Can run in parallel:**

- **Designer (`app/styles.css`) and Coder (`app/project-data.json`, `.vscode/launch.json`, then `app/index.html`).**
  - Their file scopes do not overlap.
  - The only shared interface is the class contract and schema, which are fixed in this plan before work starts. Neither agent needs the other's output to begin.

**Must run sequentially:**

- **Within the Coder:** `app/project-data.json` before `app/index.html`. The renderer depends on the data field names and enum values. Same owner, so there is no conflict, only an order. `.vscode/launch.json` can come at any point in the Coder's sequence.
- **Design review (step 4) after both tracks finish.** It needs real rendered markup plus CSS to check contrast, hierarchy and responsive behavior.
- **Fixes after review are routed to the file owner.** The Designer never edits `index.html` and the Coder never edits `styles.css`, which avoids edit conflicts.
- **Integration validation (step 5) comes last.** It needs every file.
- **Contract changes require the Orchestrator to pause both tracks.** Changing a class name or field mid-stream would break the other track.

## 8. Edge cases

| Case | Expected behavior |
| --- | --- |
| `projects` is an empty array | Show the empty message "No projects to show yet." Summary counts show 0. No JS errors. |
| `projects` is missing or not an array | Treat it as an error. Show "Project data is invalid." and log details to the console. |
| `fetch` fails (404, network, opened via `file://`) | Show the error message: "Could not load project data. Run the 'Run Project Pulse Dashboard' launch configuration." Log the error. |
| Malformed JSON | Catch the `response.json()` rejection and show the same error state. |
| Missing required field | Show a fallback: owner "Unassigned", activity "No recent activity", name "Untitled project". The card still renders. |
| Unknown or misspelled status/priority | Normalize to lowercase and trim. If the value is still not in the enum, use `unknown` with a neutral badge reading "Unknown". |
| Missing `summary` / `lastUpdated` | Omit those elements. Do not render empty labels. |
| Long names or activity text | Wrap with `overflow-wrap: anywhere`. The card height grows and the layout does not break. |
| Many projects | The grid wraps. No fixed heights. |
| Small screens (320–600px) | Single column, no horizontal scroll, and tap-friendly badge sizes. |
| HTML or script in data | Rendered as text via `textContent`, so there is no XSS. |
| Port 5500 already in use | The server fails to start and the terminal shows the error. Documented as a known risk; the learner should stop the earlier server. |
| JS disabled | A `<noscript>` message explains that JavaScript is required. |

## 9. Validation expectations

Run these from the repo root. All are read-only checks.

1. **JSON validity**
   - `python3 -m json.tool app/project-data.json >/dev/null`
   - `python3 -m json.tool .vscode/launch.json >/dev/null`. This also confirms the file has no comments or trailing commas.
2. **Data shape:** every project in `projects` has `name`, `owner`, `status`, `recentActivity` and `priority`, and the values come from the enums. This can be checked with a short `python3 -c` script.
3. **Required strings** (as checked by `.github/workflows/3-step.yml`):
   - `app/index.html`: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
   - `app/styles.css`: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
   - `app/project-data.json`: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`.
   - `.vscode/launch.json`: `Run Project Pulse Dashboard`, `index.html`.
4. **Launch config details:**
   - `cwd` is `${workspaceFolder}/app`.
   - `command` is `python3 -m http.server 5500`.
   - `serverReadyAction.uriFormat` is `http://localhost:%s/index.html`.
5. **Renders cards:**
   - Run `cd app && python3 -m http.server 5500`, then `curl -s http://localhost:5500/index.html` and `curl -s http://localhost:5500/project-data.json`. Both should return 200.
   - In the browser, the number of `.project-card` elements equals `projects.length`, and the console shows no errors.
   - Manual run: Run and Debug → **Run Project Pulse Dashboard** opens the dashboard, not a directory listing. Stop the server afterward.
6. **Accessibility:**
   - One `h1` followed by `h2` per card, and a `main` landmark.
   - Status and priority are readable as text.
   - Badge and text contrast is at least 4.5:1; check with a contrast checker or DevTools.
   - Visible keyboard focus.
   - The live-region message is announced.
7. **Responsive:** use DevTools at 320, 768 and 1280px widths. Expect one column on small screens and several columns on wide screens, with no horizontal scroll.
8. **Edge states:** temporarily point the fetch at a missing file, or empty the array in a scratch copy, to confirm the error and empty messages. Revert afterward. Do not commit test edits.
9. **Git hygiene:** no agent stages, commits or pushes. `git status` should show only the four assigned files as new or modified.

## 10. Open questions

1. **Status vocabulary:** is `on-track / at-risk / blocked / completed` right for Mona's team, or should it match an existing tool's labels?
2. **Is `summary` required?** The brief mentions a "contributor-friendly summary", but the exercise checks only require five fields. This plan treats it as optional and includes it in the sample data.
3. **Browser action:** `openExternally` opens a new browser tab through Codespaces port forwarding. Should it use the in-editor Simple Browser instead?
4. **Dark mode:** should it be supported now or later? It adds work for the Designer's contrast checks.
5. **Filtering and sorting controls** (by status or owner): out of scope for this version unless the Orchestrator asks for them.
