# Goal Tracker — Version 1

A dependency-free, private, mobile-first PWA. No account, cloud database, analytics, or paid service. The hosted website serves static code only. User data stays in localStorage on the device/browser. Browser data can be cleared or evicted, so make regular JSON backups.

## GitHub Pages installation (free)

1. On GitHub, create a new public repository named `goal-tracker` (do not upload personal JSON backups).
2. Extract the ZIP. Upload the **contents** of this folder to the repository root, including the `icons` folder. `index.html` must be at the root, not inside an extra folder. Commit the files. Alternatively use GitHub Desktop or Git to preserve directories.
3. Open repository Settings → Pages. Under Build and deployment, choose Deploy from a branch, then `main` and `/ (root)`, and Save.
4. When Pages displays the published URL, open it in Android Chrome. It normally looks like `https://YOUR-USERNAME.github.io/goal-tracker/` (replace YOUR-USERNAME).
5. After loading online once, use the in-app Install app button, if shown, or Chrome's menu → Add to Home screen / Install app. Launch it once online. In Settings verify “Offline cache active.” Then check airplane mode and reload. No APK is required.

## Use on your computer

In the extracted folder run `python -m http.server 8000` and open `http://localhost:8000/`. A local web server or HTTPS is necessary to test the service worker. Double-clicking index.html is not an installation method. The separate self-contained HTML preview can be opened locally for inspection; persistence on file URLs varies by browser. Its source toggle displays the app logic and stylesheet.

## How it works

- Categories: Personal Life, Chess and Work start empty; rename, add, or delete as needed.
- Tasks: tap + Task or + Subtask. Tap a task name for progress, notes, priority, date, history, time, move and order controls. Move changes the category or parent; arrows reorder siblings. There is no hard-coded nesting limit, and indentation is capped on narrow screens for usability. The checkboxes set leaves to 100%/0%.
- Progress: each leaf counts equally across its ancestors, including the overall dashboard. Parents calculate from descendant leaves rather than averaging immediate children. A former leaf keeps its previous manual value and history; if all children are removed, the manual value becomes active again. Empty categories count as zero visually, but do not contribute a fictitious leaf to overall progress. Daily trend points reflect the last saved progress on days the app is used, not invented historical data.
- Time: log a date, hours/minutes, and optional note against any task. Parent totals sum each active descendant's entries once plus direct entries. Active entries follow moved tasks. Deleted tasks are archived: all entries and progress history remain in backups and overall/category historical totals, but they no longer contribute to active ancestor totals. Deleted categories remain included in overall historical time. Week starts Monday.
- Filters: category, subtopic subtree, title/path/notes search, priority, completion, and due-date range. Dashboard task links open and reveal the exact node. Calendar cells list the tasks/time entries for a date.
- Backup: Settings → Export JSON saves all tasks, categories, time entries, progress history, archives and daily snapshots. Import validates the data (including cycles/invalid references) and replaces the workspace only after confirmation. Back up before restoring.
- Local storage is origin-specific. The preview, localhost and GitHub Pages have separate data. Use export/import to transfer between origins. The app is intended for one active tab at a time; concurrent tabs do not merge edits.

## Tests

- `node tests/model.test.cjs` — passed in the build environment. Checks 7 task levels, equal leaf weighting, historic parent values, direct + descendant time, moving tasks and cycle rejection, archiving, backup round trip and invalid backup rejection.
- `node tests/runtime.test.cjs` — passed. Executes the actual scripts with simulated DOM and storage APIs, exercises rendering, persistence, restore and invalid backup protection, and checks service-worker precaching and offline responses using mocks.
- `python tests/browser_test.py` — real-browser end-to-end test (requires Python Playwright and Chromium; adjust executable_path if necessary). The build environment blocked local navigation (`ERR_BLOCKED_BY_ADMINISTRATOR`), so the real browser UI, install prompt, service worker registration and Android home-screen installation could not be verified. The tests are provided to rerun on a normal computer. No deployment has been performed.

No dependencies are required to run the application itself.
