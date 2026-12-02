# Changelog

## 2.5.2 - 2026-12-02

- Move the docked `MiniGalaxyView` + `Todo.md` stack out of `rootSplit` editor tabs and into Obsidian's dedicated **Right Sidebar (`ws.rightSplit`)**, automatically migrating any existing `Todo.md` / `MiniGalaxyView` tabs from `rootSplit` so `Todo.md` never behaves as a standard editor tab or shows up in Vertical Tabs.
- Hide redundant tab strips and `.view-header` chrome on the docked `MiniGalaxyView` and `Todo.md` sidebar panes, and automatically redirect any stray markdown note tabs out of `ws.rightSplit` into the center main editor.

## 2.5.1 - 2026-12-01

- Add a dedicated `MiniGalaxyView` (`live-graph-mini`) split pane that docks **above** `Todo.md` in a horizontal split (`createLeafBySplit(todoLeaf, "horizontal", true)`), keeping the mini-galaxy stationary at the top-right while `Todo.md` scrolls independently below it.
- Add floating overlay mode (`.lg-mini-config-overlay`) for the `⚙` settings drawer in `MiniGalaxyView`, plus `Undock Mini Live Galaxy corner` command and `openView()` main-pane routing so clicking `⤢` or the ribbon icon opens the full `Live Galaxy` view in the main editor pane without affecting the corner pane.

## 2.5.0 - 2026-12-01

- Add embedded square mini-galaxy via ```` ```galaxy ```` Markdown code blocks, with a top-left `⚙` button that opens a collapsible configuration and presets drawer directly below the square, plus `⌂` reset and `⤢` open full view buttons.
- Automatically dock, pin, and lock a `Todo.md` sidebar column on startup when `Todo.md` embeds a ```` ```galaxy ```` block (plus command `Dock Todo + Mini Galaxy on the right`), routing star clicks and stray new tabs to the main editor pane.
- Add pane routing commands (`Set this pane as main`, `Clear main pane`, `Lock this pane`, `Unlock this pane`), galaxy-only popout protection (`Popout → Galaxy-only`), and multi-monitor DPI resize handling.

## 2.4.1 - 2026-11-09

- Give galaxy popout windows a dark background and remove extra gaps, borders, shadows, and pane resize handles.
- Rewrite the README in plain language, with grouped features, search examples, and a controls table.

## 2.4.0 - 2026-11-09

- Add an optional Focus on click setting to bring the opened note tab and its window to the foreground (off by default).
- Search results fly to the matching note's own star and open that note in the main window.
- Escape returns to the default galaxy overview; in the search box it also clears the search.

## 2.3.0 - 2026-10-21

- The stream API server and the Local REST API hook are now opt-in (off by default) with toggles under Integrations in the panel; installs that already had them enabled keep them on. Server start/stop applies immediately.
- README: new Permissions and privacy section.

## 2.2.1 - 2026-10-21

- Prefix searches (`:text`, `#tag`, `@folder`) no longer auto-zoom: the result list stays open (up to 15, scrollable) and you click a hit to fly to it. Enter only pulses all hits. Plain name search is unchanged.

## 2.2.0 - 2026-10-21

- Search box prefixes: `:text` searches note content (lazy, incremental index with snippets), `#tag` searches tags, `@folder` searches paths. Enter pulses all hits.

## 2.1.0 - 2026-10-21

- Black hole rework: size slider, Clean event-horizon style, ray-traced lensed disk (default), organic smoke/plasma jets, jets mode (When feeding / Always / Off).
- Presets now also save toggles, link style, black hole style, link types and quality.
- Version shown in the Legend heading.
- Own-window mode: command "Open Live Galaxy in its own window", chrome-free popout with drag bar.
- Earlier in 2.x: visible spiral arms, science-based planets and belts, more link styles, grouped control panel, Shift-click zoom, twinkle randomisation.

## 2.0.0

- Initial Live Galaxy plugin tracked here.
