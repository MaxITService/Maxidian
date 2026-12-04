# Changelog

Each release has a `## v<VERSION>` section. `tools/release.mjs` copies the section of the
current `VERSION` into `RELEASE_NOTES.md` of the release repo and uses it as the GitHub release notes.

## v1.7.1

### New
- **Find closes when you type in the note.** Clicking into the text and typing (or deleting) closes the Ctrl+F panel; typing in the Find box, stepping and Replace keep it open. Turn it off in Settings > Editor > **Close find when typing**.
- **Outline settings**: Settings > Appearance > Outline (or right-click the Outline heading > **Outline settings…**) sets the size step, an **extra size for H1** (H1 is now a little larger by default) and which heading levels are **bold**.
- The fold arrow of a collapsed outline heading is bigger and bolder, but never taller than its text line.

### Fixed
- **Clicks in Live Preview landed a line too low.** With the caret in a heading whose revealed `####` made it wrap, clicking the paragraph below put the caret on the next line (and End seemed to go there too). The line being left now keeps its look until the mouse button is released, like in Obsidian.

## v1.7.0

### New
- **Double-click a word in Reading view** to switch to editing with the cursor on that word. Triple-click still selects; links are ignored. Turn it off in Settings > Editor > **Double-click to edit**.
- **Movable sidebar panels.** Drag Favorites, Outline, Tags or Backlinks by its heading to reorder it or move it to the other sidebar, or right-click the heading for the same without dragging.
- **Outline matches the page**: headings use the page's heading colors and get slightly smaller per level (Settings > Appearance > **Outline heading colors** and **Outline size step**). Hover a heading to fold its sub-headings; folds last until the note closes.
- **Title bar color** in Settings > Appearance sets the installed app's (PWA) title bar color. **Auto** follows the tab bar.
- **Callout colors and icons** in Settings > Appearance > Callouts: a color and an icon per callout type, plus a background strength slider. The default callout colors no longer use blue or green.
- **Open in another tab** notice: a red dot in the status bar shows that the vault is open in another browser tab. The notice has **Don't show again** (per browser; Settings > Vault turns it back on).

### Fixed
- **Spellcheck** is on by default and toggles in Settings > Editor. Misspelled words get underlined and right-click shows the browser's suggestions, including in the split view. Edge's writing suggestions no longer replace the spelling menu.
- Long outline headings cut with "…" leave less empty space on the right, so more of the title is visible.

## v1.6.9

### New
- **Settings > Help lists every shortcut and feature**, grouped and with a filter box: navigation, editing, tables, find & replace, search, files and tabs, Reading view, Live Preview and vault safety. Remappable shortcuts show your current keys.
- **Better vault search.** Fuzzy search requires all words and ranks literal title, alias and heading matches first, then phrases, then scattered words. English and Russian word forms match. A wrong keyboard layout gets a suggestion. Large searches run in the background and stay responsive.
- **Opening a search result in Reading view** scrolls to and flashes the exact match, including text inside links, formatting and code.

### Fixed
- Jumping to a heading works when the heading contains inline code, links, reference links or HTML entities.
- A tag property that isn't a valid tag (for example a number) is shown as text instead of an empty pill.
- A note that fails to index no longer breaks search for the rest of the vault.

## v1.6.8

### New
- **Insert current date**: a toolbar button and `Alt+Shift+D` (remappable in Settings > Hotkeys). The format is set in Settings > Editor > **Date format**, using Obsidian tokens such as `YYYY-MM-DD`, `dddd, D MMMM YYYY` or `HH:mm`, with `[text]` for literal text. The setting shows a live preview as you type.
- **Word wrap for code blocks**: a **Wrap** button under **Copy**. It glows red while wrapping is on, and the setting applies to every note. With wrapping off, a block whose lines run past the edge gets a red right border.
- **Drag a note from the file tree into the editor** to insert a link to it at the drop point.
- **Move to…** ends with a "Successfully moved" notice.

### Fixed
- **Make link** in the selection menu now always opens the URL prompt. Before, it could do nothing while the browser waited on a clipboard permission.

## v1.6.7

### New
- **Copy link** from the right-click menu in Live Preview or Reading view. The menu copies the full URL for a web link or a wiki link for a vault note. Right-click keeps the link rendered.
- **Remove from note…** is available in the image viewer and the image's right-click menu. The viewer button stays visible while a large image is zoomed or scrolled. You can also press `Delete` in the viewer. Removal asks for confirmation, supports undo, and keeps the image file in the vault.
- **Edit tables in place in Live Preview.** Click a rendered cell to edit it. `Tab` / `Shift+Tab`, `Enter` and the arrow keys move between cells. `Enter` on the last row adds a row, and `Esc` leaves the table. A `|` typed in a cell is escaped automatically.

### Fixed
- Right-clicking an image in Live Preview no longer moves the cursor.

## v1.6.6

### Fixed
- A remembered vault that the browser no longer answers for (seen in Edge) no longer leaves an empty window: the start screen says so, and opening it offers **Choose folder…**.
- Choosing a folder is no longer blocked by other remembered vaults that do not answer; **Add / open vault…** and the vault list work again. Such old entries stay in the list, so a vault may be listed twice.

### New
- `maxidian.min.html`: the same app, minified to a smaller file.

## v1.6.5

### New
- **On-page Find & Replace** (`Ctrl+F` / `Ctrl+H`): live match counter, case (`Aa`), whole word (`ab`) and regex (`.*`) toggles, Fuzzy mode, smooth scrolling and an adjustable highlight color. The card floats over the note, so the text never jumps. Regex replace supports `$1`, `$<name>`, lookarounds and anchors.
- **List dragging changes the nesting level**: drag a list item by its bullet or checkbox and move sideways (one level per 32 px) to nest or outdent it. Nested items move along, a drop line shows the new level, and one `Ctrl+Z` undoes it all.
- **Settings > Help**: documents hidden features (`Ctrl+D`, `Ctrl+Alt+G`, `Ctrl+G` / `Ctrl+Shift+G` / `F3`, double `Ctrl`, list dragging, selection wrap, URL paste, split panes, sidebar auto-hide).
- Renaming a note shows the new name at once with a small spinner while links are rewritten, and rolls back cleanly on failure.

### Fixed
- Zero-length regex over emoji no longer hangs; accent folding keeps match offsets correct; whole-word regex finds overlapping matches.
- The active match is revealed in Live Preview inside bullets, checkboxes, rules, tables, callouts and code blocks; folded headings open when they contain the match.
- `Esc` in rename, Suggest, tree filter, split pane and Reading view no longer closes the Find card by accident.
- Rename and move keep correct labels in the split title, filtered tree and across tab switches.
- Removed dead multi-cursor shortcuts (Maxidian is single-cursor); `Ctrl+D` still selects the word under the cursor.

## v1.6.4

- Deleted notes and folders are removed from favorites.
