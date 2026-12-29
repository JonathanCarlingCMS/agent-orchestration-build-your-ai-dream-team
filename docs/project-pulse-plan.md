# Project Pulse dashboard: implementation plan

## 1. Overview / goal

Project Pulse is a lightweight static dashboard for Mona's team. Contributors use it to see at a glance:

- which projects are active
- who owns each one
- current status
- recent activity
- priority or risk level
- a short summary written for contributors

The first view should look like a polished dashboard, with project cards, status badges and readable spacing. It is not a bare HTML page.

Deliverables (from `.github/project-pulse-brief.md`):

- `app/index.html`: page structure plus an inline script that loads and renders the data
- `app/styles.css`: visual design
- `app/project-data.json`: project data with a top-level `projects` array
- `.vscode/launch.json`: a **Run Project Pulse Dashboard** configuration that serves `app/` and opens `index.html`, not a directory listing

Roles: the Orchestrator coordinates, the Planner writes this plan, the Designer owns visual design and accessibility, and the Coder owns implementation. No agent stages, commits or pushes.

## 2. File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder (reviewed by Designer) | Semantic page with the exact title "Project Pulse". Links `styles.css`. An inline `<script>` fetches `project-data.json` and renders one `.project-card` per project, showing name, owner, status, recentActivity and priority. It also handles loading, error and empty states. |
| `app/styles.css` | Designer | Polished, responsive styling. Must include `.dashboard` and `.project-card` selectors, `border-radius`, `box-shadow`, a responsive grid, status and priority badges, focus styles, and reduced-motion handling. |
| `app/project-data.json` | Coder | Strict JSON with a top-level `"projects"` array of 4–6 sample projects. Each has `name`, `owner`, `status`, `recentActivity` and `priority`, plus an optional `summary`. Include a variety of statuses and priorities. |
| `.vscode/launch.json` | Coder | Strict JSON with no comments. One configuration named `"Run Project Pulse Dashboard"`. It runs `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`, and its `serverReadyAction` opens `http://localhost:%s/index.html`. |
| `docs/project-pulse-plan.md` | Planner | This plan. Read-only for the other agents. |

No file has two owners in the same phase. Only the Coder edits `app/index.html`. The Designer's feedback on it goes back through the Orchestrator.

### Shared contracts (fixed here so Phase 2 can run in parallel)

**Data schema** (`app/project-data.json`):

```json
{ "projects": [ { "name": "string", "owner": "string",
  "status": "On Track | At Risk | Blocked | Completed",
  "recentActivity": "string", "priority": "High | Medium | Low",
  "summary": "string (optional)" } ] }
```

**CSS class contract.** The Coder emits these classes and the Designer styles them:

- `.dashboard`: `<main>` wrapper
- `.dashboard-header`: `<header>` containing the `<h1>Project Pulse</h1>` and a subtitle
- `.dashboard-summary`: optional counts by status
- `.project-grid`: `<ul>` or section that holds the cards
- `.project-card`: one `<article>` per project
- `.project-card__header`, `.project-name` (h2), `.project-owner`, `.project-summary`, `.project-activity`
- `.status-badge` plus a modifier: `--on-track`, `--at-risk`, `--blocked`, `--completed`, or `--unknown` as the fallback
- `.priority-badge` plus a modifier: `--high`, `--medium`, `--low`, or `--unknown`
- `.dashboard-message` (`role="status"`): loading, error and empty states

To build a modifier, lowercase the value and replace spaces with hyphens. Any value not in the lists above gets `--unknown`.

## 3. Designer responsibilities

**Owns:** `app/styles.css`. Also returns written design guidance (palette, type scale, spacing, badge colors) in the hand-off report to the Orchestrator.

- **Layout and hierarchy.** A header with the title and subtitle, an optional status summary, then a card grid. Use `repeat(auto-fill, minmax(280px, 1fr))` or similar: one column on mobile, more on wider screens.
- **Visual style.** Cards with `border-radius`, a subtle `box-shadow`, generous padding and clear typography (a system font stack). Status and priority each get a pill badge.
- **Accessibility.**
  - Text and badge colors must meet WCAG AA contrast (4.5:1 for text).
  - Badges show a text label, so meaning isn't carried by color alone.
  - Add a visible `:focus-visible` style.
  - Respect `prefers-reduced-motion` for any hover or transition effects.
  - Long names and activity text must wrap (`overflow-wrap: anywhere`).
- Style every class in the contract, including the `--unknown` fallbacks and `.dashboard-message`.
- **Phase 3:** review the Coder's `app/index.html` for semantic landmarks, heading order and focus behavior. Report change requests; don't edit the file.

## 4. Coder responsibilities

**Owns:** `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.

**`app/project-data.json`**

- Strict JSON following the schema above.
- Realistic, contributor-friendly sample data.
- At least one project for each status and each priority.

**`app/index.html`**

- Start with `<!DOCTYPE html>` and include `lang="en"`, a viewport meta tag, and `<title>Project Pulse</title>`.
- Link `styles.css`.
- Use landmarks: `<header>`, `<main class="dashboard">`, and `<footer>` if needed.
- An inline script that:
  - calls `fetch('project-data.json')`
  - checks `response.ok`
  - validates that `projects` is an array
  - renders `.project-card` elements using `textContent` (never `innerHTML` with data)
  - shows labeled status, recentActivity and priority fields
  - shows "Not provided" for any missing field
  - shows a clear error message, including a hint to use the launch config, if loading fails
  - shows an empty-state message for an empty array
- No external libraries and no build step.

**`.vscode/launch.json`**, suggested shape:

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

## 5. Dependencies

**Between tasks**

1. Data schema and CSS class contract (this plan) → both the Designer's CSS and the Coder's HTML. They are fixed now, so neither agent waits on the other.
2. `app/project-data.json` → rendering in `app/index.html`. Same owner, so the Coder writes the data first.
3. `app/index.html` and `app/styles.css` → Designer accessibility review (Phase 3) → Coder fixes in `app/index.html`.
4. All four files → integrated validation (Phase 4).

**External tools and runtime**

- **Data must be served over HTTP.** `fetch()` of a local JSON file fails over `file://`, so the page must be served. Use `python3 -m http.server 5500` from `app/`. Python 3 is in the devcontainer's `universal:2` image.
- **Launch type.** `node-terminal` is built into VS Code's JavaScript debugger, so it needs no extra extension. The devcontainer doesn't install the Python extension, which makes a `debugpy` launch risky.
- **Port forwarding.** Codespaces forwards port 5500 automatically, and `serverReadyAction` opens the forwarded URL.

## 6. Parallel work decisions (phases)

**Phase 1 (sequential, done):** the Planner fixes the contracts and file ownership in this plan. Everything else depends on it.

**Phase 2 (parallel):** the two tasks below have no overlapping files and both depend only on the contracts above.

- Designer: `app/styles.css`
- Coder, in this order: `app/project-data.json`, then `app/index.html`, then `.vscode/launch.json`

**Phase 3 (sequential):**

1. The Designer reviews `app/index.html` against the rendered output and reports findings without editing.
2. The Coder applies the changes to `app/index.html`. Only if a needed class is missing does the Designer make a small follow-up edit to `app/styles.css`.

This phase must be sequential because the review needs the Phase 2 output, and only one owner edits each file.

**Phase 4 (sequential):** the Orchestrator checks that the integrated result works and meets the validation list below.

## 7. Validation expectations

**Files and structure**

- [ ] `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` both succeed.
- [ ] `app/project-data.json` has a top-level `projects` key, and every project has `name`, `owner`, `status`, `recentActivity` and `priority`.
- [ ] `app/index.html` contains "Project Pulse", `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
- [ ] `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius` and `box-shadow`.
- [ ] `.vscode/launch.json` contains "Run Project Pulse Dashboard" and `index.html`, and sets `cwd` to `${workspaceFolder}/app`.

**Runtime**

- [ ] **Run and Debug → Run Project Pulse Dashboard** opens `/index.html`, not a directory listing.
- [ ] All projects render as cards with visible badges.
- [ ] The DevTools console shows no errors, and the Network tab shows `project-data.json` returning 200.
- [ ] Error state: temporarily rename the data file or open the page over `file://` and confirm a friendly message appears. Revert afterwards.

**Responsive layout**

- [ ] One column at 375px, multiple columns at 1280px or wider, no horizontal scrolling.

**Accessibility**

- [ ] One `<h1>`, with an h2 per card, and landmarks present.
- [ ] Badges show text labels.
- [ ] AA contrast passes (check with DevTools or Lighthouse).
- [ ] Keyboard focus is visible.
- [ ] `lang` attribute is set.
- [ ] A Lighthouse Accessibility score of 90 or higher is the target.

**Scope**

- [ ] `git status` shows changes only to the four assigned files (plus this plan).
- [ ] Nothing is staged, committed or pushed.

## Edge cases

- **Missing or invalid data:** a missing or invalid JSON file, a non-array `projects` value, or an empty array each produce a clear message, not a blank page.
- **Missing fields:** show the fallback text "Not provided".
- **Unknown status or priority:** use the `--unknown` badge style.
- **Long text:** wraps without breaking the layout.
- **Unsafe data:** data is never inserted as HTML, which prevents XSS.
- **Port 5500 in use:** the launch fails. Stop the other server, or change the port in both `command` and the docs.
- **Browser cache:** stale JSON may be cached. Hard-refresh, or optionally fetch with `{ cache: 'no-store' }`.

## Open questions

- Does `serverReadyAction` reliably match `http.server` output in `node-terminal`? Python's stdout is line-buffered in a terminal, so it should. Fallback: add `"env": { "PYTHONUNBUFFERED": "1" }`, or open the forwarded port manually.
- Should the optional `summary` field and the status-count summary be included? Recommended yes, since the brief asks for a contributor-friendly summary, but they aren't checked.
- Is the fixed status and priority vocabulary acceptable, or should the Designer support free-form values beyond the `--unknown` fallback?
