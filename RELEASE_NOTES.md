### New
- **Tables stay tables in Live Preview.** A table no longer turns into Markdown source when the caret comes near it, including a table at the very top of a note. Ctrl+Enter in a cell adds a row below and Ctrl+Shift+Enter a row above, each undone in one step. A small "Edit as Markdown" button at the table's top right shows its source until you leave the table; Source mode still shows it as before.
- **Headings up to 12 levels.** Settings > Editor > Heading levels (1-12, default 8) sets how far the Heading button cycles. Maxidian shows levels 7-12 as headings in every view, the Outline and folds; Markdown and Obsidian support only 6, so other apps show them as plain text.
- **Choose the toolbar buttons.** Settings > Editor > Toolbar turns each editing toolbar button on or off, in both panes.
- **History takes less space.** Settings > History sets the minimum time between snapshots of a note (5 minutes to 1 day, default 1 day), so a day of small edits keeps one version instead of dozens. A total size limit (default 100 MB) removes the oldest versions across the vault when history grows past it; each note's newest version is always kept. Settings shows how much space history uses. Your existing history settings are kept; the limit applies from the next snapshot or vault open.
- **Back to note from an old version.** The Changes view has a "Back to note" button; Esc and the tab's close button also return you to editing the note.

### Changed
- Bold, Italic and Code in the selection menu are now compact icons.

### Fixed
- Clicking the horizontal scrollbar of a wide table no longer shows the table's source, so you can scroll it.
- After turning selected lines into a bullet or numbered list, the list stays rendered and the line below no longer shows its Markdown.
- Text typed or deleted right under a rendered table no longer joins the table's last row.
- Cancelling an input method (IME) or dead key right before or under a table no longer leaves blank lines in the note.
- Notes whose recovery history is already larger than the new 100 MB limit keep it: the limit is raised to fit once, with a notice, instead of deleting old versions.
