# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Number the lines of the document, the query editor and the JSON settings tabs relative to the cursor, as Vim's hybrid numbers do, with the cursor's own line number in bold where it is.

## [0.1.7] - 2026-10-28

### Added

- Write SQL in a query editor with `n`, with numbered, coloured lines, and run it with F5, Ctrl-R or Shift-Enter.
- Show the query editor's results as one JSON array, and load more with ↓ at the end.
- Show the request charge, round trips and query metrics in a stats tab, switched to with `s`.
- Copy the query results with `y`, save them to a JSON file with `w`, and save the query with Ctrl-S.
- Show the request charge of each query on the status line.
- Show why a query failed in a dialog, with the service's own message and the line and column it points at, and explain queries such as aggregates that the Azure Cosmos DB SDK for Rust cannot run across partitions yet, or parameters termos cannot set.
- Edit a container's settings with `s`: time to live, geography or geometry for spatial data, the indexing policy and computed properties as JSON, and save them with Ctrl-S.
- Start where the last run left off: the same accounts, containers, documents, search and query show at once, and refresh in the background without moving the selection.
- Edit the query, the document and the JSON settings tabs with Vim keys: normal, insert and visual modes, motions, operators, counts, undo and redo, with the mode in colour on the status line and pane title, a block or bar cursor, and Ctrl-S going back to normal mode.
- Edit the selected document and save it with Ctrl-S, replacing it by its id and partition key only while it is unchanged since it was read, and ask before discarding unsaved changes.

### Changed

- `d` deletes documents from the results pane only, as it edits text in the document pane.
- The query editor starts in Vim's normal mode, so `i` or `a` starts typing and Esc goes back to normal mode before leaving the editor.

## [0.1.5] - 2026-10-02

### Added

- Browse the local Cosmos DB emulator with `--emulator`, without Azure or `az login`.
- Delete the selected document with `d` in the results or document pane, after confirming in a dialog.
- Mark several results with Space or Ctrl-A, and delete them together with `d`.
- Show `SELECT * FROM c` to the left of the search bar, and a dimmed hint in it while it is empty.
- Show a scrollbar on the right border of the accounts, results and document when they hold more than fits.
- Move the tree selection a page with PgUp and PgDn, half a page with Ctrl-D and Ctrl-U, and to the first or last row with `gg` and `G`.

### Changed

- Selecting a container lists its documents at once, and Enter on it moves to the results.
- Tab and Shift-Tab skip the search bar, which is reached with `/`.

## [0.1.3] - 2026-10-01

### Added

- Scroll the results and the document with PgUp, PgDn, Home and End.
- Scroll half a page with Ctrl-D and Ctrl-U, and jump to the top or bottom with `gg` and `G`.
- Select the first or last tree row with Home and End.
- Mouse support: click to pick and open, and scroll with the wheel.
- Toggle the accounts tree with Ctrl-B; the other panes take its room while it is hidden.
- Zoom the focused pane to the whole screen with `z`.
- Pick document text by dragging the mouse over it, and copy the picked text (or the whole document) to the system clipboard with `y`. Esc drops the selection.

### Fixed

- The install script no longer fails after a successful install.

## [0.1.2] - 2026-09-30

First release of termos, a terminal UI for browsing Azure Cosmos DB.

### Added

- Accounts tree listing every Cosmos DB account across all subscriptions, with containers grouped by database.
- Query a container's documents, with a search bar that accepts a full `SELECT` statement, extra clauses or a bare filter condition.
- Results pane showing the id and partition key of each document, loading more pages on demand.
- Document pane with pretty-printed, syntax-coloured JSON.
- Keyboard navigation with arrow and vim keys, and key help on `?`.
- Entra ID authentication with fallback to account keys, with token caching and prefetching.
- Cached account list so the tree shows at once on startup while it refreshes.
- Release builds for Linux, macOS and Windows on x64 and ARM64.
- Install scripts for macOS, Linux and Windows.

[0.1.7]: https://github.com/christianhelle/termos/compare/0.1.5...0.1.7
[0.1.5]: https://github.com/christianhelle/termos/compare/0.1.3...0.1.5
[0.1.3]: https://github.com/christianhelle/termos/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/christianhelle/termos/releases/tag/0.1.2
