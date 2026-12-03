# Mission 2027

An IntelliJ IDEA-inspired, local-first personal learning workspace. Independent project, not affiliated with JetBrains.

## Run
Open `index.html` in a desktop browser. No npm install or dependencies are required. For consistent browser storage, use a local server:

```sh
python -m http.server 8000
```

Then open http://localhost:8000. To deploy using GitHub Pages, upload `index.html` at the root of a repository and enable Pages from the main branch/root in repository settings.

## Features
- IDE-style welcome dashboard with live progress, next task, milestones and resource shortcuts
- Collapsible project explorer, editor-style tabs, tool window rail, Run button, status bar and read-only learning console
- 13 monthly milestones, 52 tasks, 1,000 estimated hours
- Project file browser and README
- Tasks with search, filters, notes and completion status
- Roadmap milestone view and status board
- Resource links, progress analytics, light/dark mode
- Browser-local storage with JSON import/export

Progress is local to a browser and origin, not synced to GitHub. Export backups periodically. No sign-in or external service integration. External resources require internet access. The website is a visual recreation, not an official JetBrains product or functioning code editor.

## Interactive workspace extensions (v2)
- Search Everywhere: Ctrl+K (Cmd+K on macOS), type to filter, arrow keys and Enter to select.
- Kanban Plus: open Roadmap → Board, drag cards between columns or use their status selectors.
- Focus Timer: Ctrl+Shift+F, 15/25/50-minute sessions with pause/resume and local session history.
- Scratchpad: Ctrl+Shift+N, autosaving text notes and Markdown export.
- Window Manager: drag the explorer or console divider; keyboard arrow keys also resize.
- Distraction Free: Ctrl+Shift+J toggles the sidebar and tool rail.
- Plugins: enable or disable the six built-in extensions. They are browser-local features, not JetBrains marketplace plugins.

Roadmap backups retain their original format. Extension settings, timer history and scratchpad are saved separately in browser storage; export the scratchpad separately. No third-party runtime dependencies. Implementation consulted MDN drag-and-drop documentation through Context7: https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API


## Time-first workspace (v3)

- Today: local-date countdown to 31 December 2027, next task, and focus timer.
- Week: navigate calendar weeks, select days, log study sessions, and set an adjustable weekly goal (20 hours by default).
- Month: interactive 13-month roadmap and individual task checkboxes.
- Actual study time is tracked separately from estimated completed-task hours. Focus timer completions and manual entries share the study log.
- Existing task IDs, storage keys, notes, themes, and extensions are preserved. Extra tools are accessible from the command palette, tool windows or Plugins menu instead of a repeated toolbar.
- Study logs and goals are saved locally in the browser extension storage; the original task-progress export does not back up extension data.

## Practice workspace
Open **Practice** from the editor tabs/project tree, or **Practice code** from a learning task. Create a named source file, link it to a task, and type or paste your exercises. Files autosave to the existing browser progress store; Ctrl+S checks the save. The editor includes line numbers, indentation, a file search, task filter, source import, rename, relink, download and deletion. Progress JSON exports include source files, and imports restore them when present. Browser storage is local to the site/browser; back up before clearing site data. This editor does not execute or compile programs. Run downloaded files in your local IDE.

## Blue Lock startup (minimal)
A 96px native SVG morphs between a circle and infinity, inspired by [Loading UI MorphingInfinity](https://www.loading-ui.com/docs/components/morphing-infinity). The original React/Motion component is not bundled; this is a dependency-free recreation for the existing standalone HTML. Select Enter workspace after the brief intro, or press Escape at any time. Click the project logo to replay. Reduced-motion preferences are respected. No external assets, simulated loading percentages, authentication or security. Existing roadmap and practice data are unchanged.

### Study activity heatmap
The homepage shows the last 365 days of actual logged study time. Green intensity represents minutes studied (1–29, 30–59, 60–119, 120+); click a date to open its weekly study log. No simulated activity is displayed.

### Editor tab management
- Click the × on any editor tab to close it; use the Project explorer or tool rail to reopen it.
- Alt+W closes the active tab. Closing a tab does not delete any saved files or progress.
- Closing the last tab displays an empty editor with quick reopen actions.
