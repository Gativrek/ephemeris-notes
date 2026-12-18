# Changelog

What changed in each release of Ephemeris, newest first. Installers and checksums are on the [Releases](https://github.com/Gativrek/ephemeris-notes/releases) page. Plugins live in [ephemeris-plugins](https://github.com/Gativrek/ephemeris-plugins), which has its own releases.

Each entry says whether `@ephemeris-notes/plugin-api` changed. Plugins written for an earlier API version keep working on every later one.

## v1.5.1 — 2026-11-14

Plugin API: unchanged at 1.4.0.

- `Ctrl+O` opens a note (**Open Note…**), and **Switch Vault** moves to `Ctrl+Shift+H`. Keys you set yourself stay as you set them.
- Notes changed while the app was closed or a plugin was off now reach that plugin's lists once it loads.
- Typing right after pressing Enter to name a new note no longer loses the first letters.
- Picking a `[[` link suggestion puts the cursor after the closing `]]`.
- Typing a word in the Vault chooser no longer runs commands, so "edit" doesn't open Edit Vault.
- The outline panel folds in windows narrower than 1440px and comes back when the window widens, unless you closed it.
- Section tiles count PDFs the way the section's header does.
- Plugin settings that take a library file have a **Browse…** button.

## v1.5.0 — 2026-11-14

Plugin API: 1.3.0 → 1.4.0. Adds `ctx.ui.openNote(path, { line })`, `ctx.index.links()` and `ctx.index.onLinksChanged()`. The Tasks, Kanban and Graph view plugins need this release.

- **Note history from git:** list a note's versions, compare one with the note or see what its commit changed, and restore it as one undoable edit.
- **PDF highlights:** highlight a selection (`H`) into a highlights note beside the PDF, or copy the quote with its link. Linked passages are marked on the page and listed under **Highlights**. The links use Obsidian's selection format.
- **Equation references across notes:** `[[Note#eq:label]]` links to an equation in another note, `![[Note#eq:label]]` embeds it, and suggestions after `#` include equations.
- Section tiles sit two per row, and the sidebar can be dragged wider.
- Opening a Vault animates its cover from the chooser to the workspace, or only fades with reduced motion.
- Plugin help pages are grouped in one **Plugins** folder, and new help pages cover the workspace, PDFs, history and plugins.
- A plugin editing a note that changed on disk now edits the latest version.

## v1.4.1 — 2026-11-04

Plugin API: unchanged at 1.3.0.

- Opening a Vault and quitting without changing anything no longer empties the Desk.
- A long note shows before its outline is built, so switching to it is faster.
- On macOS, the Keyboard shortcuts help page shows Cmd instead of Ctrl for copy, cut, paste and select all.

## v1.4.0 — 2026-10-30

Plugin API: 1.1.0 → 1.3.0. 1.2 adds block starters (`BlockRenderer.starter`). 1.3 adds `ctx.editor.activeNote()`, `ctx.editor.insertText()` and `ctx.footers`, and the plot colour tokens `viz-1` to `viz-6`.

Versions 1.1 to 1.3 were test builds and never released, so their changes are listed here.

- Every shortcut can be changed in Settings > Keyboard, for the app, the editor and plugin commands. A key that's taken offers to swap.
- **Insert Code Block** (`Ctrl+Shift+C`) writes a fence or wraps the selection in one.
- Picking a plugin's block from the ```` ``` ```` suggestions writes a small example to edit.
- Code and plugin blocks with `title="…"` show up in the outline.
- Pandoc citations (`[@key]`) are read as citations, not links.
- Markdown in plugin views uses note typography instead of a monospace font.
- The first drag inside a plugin block works even when the editor wasn't focused.

## v1.0.0 — 2026-10-24

Plugin API: first release, 1.1.0.

The first release: a desktop app for a library of plain Markdown notes, organized into Vaults under the Academic, Work and Personal Domains.

- Vault chooser with draggable cards per Domain.
- Live-preview editor with a source mode, KaTeX math with numbered equations and `@eq:` references, highlighted code, tables, tasks, properties and embeds.
- `[[Wikilinks]]` with suggestions, backlinks, and link updates on rename or move.
- Search over the Vault, its Domain or everything, with phrases, exclusions, tags, paths and file types.
- PDFs open beside notes, with links to a page.
- A Desk of note cards instead of tabs, and an outline panel in four styles.
- Sections with icons, a banner per Vault, an Inbox folder, and optional git auto-commit.
- Plugins through a typed API, with a sample plugin.
- Light and dark themes and settable shortcuts. No account, no server, no network use.
