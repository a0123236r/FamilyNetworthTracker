# Family Net Worth Tracker — Project Documentation

**Version:** 1.0
**Last updated:** 17 April 2026
**Repository root:** `VSC Project/`

---

## 1. Overview

The Family Net Worth Tracker is a single-file, browser-based web application that lets a household record assets and liabilities, visualise the split, and save periodic snapshots to observe net-worth changes over time. It is tailored for Singapore households — amounts are displayed in Singapore dollars (`S$`) and the default asset categories include CPF.

The entire application is contained in one HTML file with inline CSS and JavaScript. There is no server, no build step and no account system. All user data lives in the browser's `localStorage` and can be exported to / imported from a JSON file.

### 1.1 Key features

The app provides a tabbed interface with a dashboard of summary cards and two charts, asset and liability registers grouped by category, a history tab for snapshots, and import / export of the full dataset as JSON.

## 2. File layout

| File | Purpose |
|---|---|
| `net-worth.html` | The complete application — HTML, CSS and JavaScript in a single file. |
| `net-worth-backup-2026-04-11.json` | Example backup file exported from the app on 11 Apr 2026. Serves as a reference for the JSON schema. |
| `.github/copilot-instructions.md` | Legacy repo guidance (references an older demo project). Superseded by this document. |
| `PROJECT_DOCUMENTATION.md` | This file. |
| `User Manual.docx` | End-user manual (companion document). |

## 3. Technology stack

The frontend uses plain HTML5, CSS3 and vanilla JavaScript — no framework, no bundler. Charts are rendered with Chart.js 4.4.0, loaded at runtime from the jsDelivr CDN. Persistence is handled entirely through the browser's `localStorage` API under the key `sg-family-net-worth`. Currency formatting uses `Intl` via `Number.toLocaleString('en-SG')`.

There is no package manager, no test harness and no CI pipeline. All verification is manual.

## 4. Running the app

Because the app is a self-contained HTML file, it can be opened directly in any modern browser.

- macOS: `open net-worth.html`
- Windows: double-click `net-worth.html`
- Any OS: drag the file into a browser tab

An internet connection is required the first time the page is loaded so the browser can fetch Chart.js from the CDN. After that the page itself can run offline, although Chart.js will re-fetch if the browser cache is cleared.

## 5. Application architecture

### 5.1 UI structure

The page is organised into a top navigation bar and four tab panels. The nav bar hosts the tab switcher plus Export and Import buttons. Only one tab panel is visible at a time — `renderAll()` refreshes every panel, and tab switching is a pure CSS class toggle (`.tab-content.active`).

The Dashboard tab shows three summary cards (total assets, total liabilities, net worth), a donut chart of the asset breakdown and a line chart of net worth over time. The Assets tab contains six sections — CPF, Bank Accounts, Property, Investments, Insurance and Car. The Liabilities tab lists debts. The History tab lists saved snapshots in reverse-chronological order.

Add / edit flows go through a single modal whose form is generated from a declarative `FORMS` configuration object — one entry per category.

### 5.2 Data model

All application state lives on a single top-level `data` object that is JSON-serialised into `localStorage` on every change:

```js
data = {
  assets: {
    cpf:         [ { id, name, sub, member, amount } ],
    bank:        [ { id, name, sub, member, bank, amount } ],
    property:    [ { id, name, sub, amount } ],
    investments: [ { id, name, sub, member, itype, amount } ],
    insurance:   [ { id, name, sub, member, itype, amount } ],
    car:         [ { id, name, sub, amount } ]
  },
  liabilities:   [ { id, name, sub, ltype, amount } ],
  snapshots:     [ { id, date, assets, liabilities, netWorth, breakdown } ]
}
```

Every record carries a unique `id` produced by `uid()` (base-36 timestamp concatenated with a random suffix). The `name` and `sub` fields are what the UI displays in the list rows; the other fields are the originals typed into the form and are used to re-populate the modal during edit. The `amount` field is always a number in SGD.

Snapshots are written by `saveSnapshot()` and contain the totals plus a category breakdown at the moment the button was pressed. They are never mutated afterwards.

### 5.3 Rendering pipeline

`renderAll()` is the single entry point that refreshes the whole UI. It calls `renderDashboard()` (which updates the three summary cards and invokes `renderDonut()` and `renderLine()`), `renderAssets()` (which walks each asset category and delegates to `renderSection()`), `renderLiabilities()` and `renderHistory()`. The two Chart.js instances (`donutChart`, `lineChart`) are held in module-level variables so they can be destroyed and recreated on each render to avoid memory leaks.

### 5.4 Persistence, import and export

`loadData()` reads `localStorage['sg-family-net-worth']` on page load and backfills any missing asset categories or top-level keys. `saveData()` writes the current `data` object after every mutation — add, edit, delete, snapshot save and snapshot delete.

`exportData()` dumps the current `data` object to a `net-worth-backup-YYYY-MM-DD.json` file via a temporary blob URL. `importData()` reads a JSON file, validates that it has the three top-level keys (`assets`, `liabilities`, `snapshots`), asks the user to confirm the replacement and then swaps in the parsed object and persists it.

## 6. Function reference

The table below lists the exported behaviours in `net-worth.html`. All functions are plain, module-scoped declarations (no classes, no modules).

| Function | Responsibility |
|---|---|
| `loadData()` / `saveData()` | Read / write the full `data` object to `localStorage`. |
| `fmt(n)` | Format a number as an `S$` string with thousands separators. |
| `uid()` | Generate a unique record id. |
| `esc(s)` | HTML-escape a string for safe template interpolation. |
| `totalAssets()`, `totalLiabilities()`, `catTotal(cat)` | Aggregate helpers used by the dashboard and section headers. |
| `renderDashboard()`, `renderDonut()`, `renderLine()` | Update the Dashboard tab. |
| `renderAssets()`, `renderSection()`, `renderLiabilities()` | Render the asset / liability lists. |
| `renderHistory()` | Render the snapshot list in the History tab. |
| `saveSnapshot()`, `deleteSnapshot(id)` | Create or remove a snapshot. |
| `openModal(type, id?)`, `closeModal()`, `submitModal()` | Drive the add / edit modal. |
| `deleteItem(type, id)` | Remove an asset or liability after confirmation. |
| `exportData()`, `importData(event)` | Full-dataset JSON backup / restore. |
| `renderAll()` | Composite render; called after every mutation. |

## 7. Backup and restore

Because all data lives in the browser, it is tied to the specific browser profile on the specific device. **Clearing site data or switching browsers will wipe the tracker.** Use Export regularly — the resulting JSON file is a full backup and can be restored on any device with the app by using Import.

The backup filename pattern is `net-worth-backup-YYYY-MM-DD.json`. The file is plain JSON and can be inspected or hand-edited in any text editor if needed. Importing replaces the current dataset entirely, so keep a backup before importing.

## 8. Conventions and constraints

All values are stored as plain numbers in SGD. The `fmt` helper adds the `S$` prefix and handles negative values. Icons throughout the UI use HTML entities (e.g. `&#127968;`) rather than an icon font so the page stays self-contained. State is fully mutable at the top level — any new feature that needs persistence should write through `saveData()` and re-render via `renderAll()`.

Because JavaScript is inline, prefer small, local edits. If a feature grows past a few dozen lines, consider extracting it into a separate `.js` file loaded via a `<script>` tag rather than bloating the single HTML file.

## 9. Known limits and future work

The app has no authentication and no encryption — anyone with access to the browser profile can read the data, and an exported backup is plain text. There is no multi-device sync; the only way to move data between devices is manual export / import. The snapshots line chart plots `netWorth` but does not currently annotate which categories drove a change. Currency is hard-coded to SGD. The `.github/copilot-instructions.md` file still describes an older demo project and should either be refreshed or removed.

---

*For end-user operating instructions, see the companion `User Manual.docx`.*
