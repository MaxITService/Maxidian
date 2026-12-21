# Changelog

Each release has a `## v<VERSION>` section. `tools/release.mjs` copies the section of the
current `VERSION` into `RELEASE_NOTES.md` of the release repo and uses it as the GitHub release notes.

## v1.8.6

- Code blocks: when the window leaves room to the right of a code block, Copy and Wrap move out of the block next to its right edge and stay fully visible, so they never cover code. Without room they stay in the corner as before, and an active Wrap button now fades like Copy when the pointer leaves the block.
- Favorites: "Grab from Obsidian" shows in the Favorites pane only while it is empty; otherwise it is in Settings > Vault ("Favorites from Obsidian"). The New group button moved into the Favorites heading, right of the title, so the pane has no extra button row.
- Continue where you left off remembers up to 1000 notes (Settings > Editor, "Remembered notes"), dropping the least recently used first; a note moved to trash or deleted forgets its position at once.
- Local AI (experimental file): after Apply the note has the focus, so Ctrl+Z undoes the AI edit at once. An applied edit also has an Undo button; it keeps everything you typed elsewhere in the note since and refuses (saying why) when you have changed the edited text itself.

## v1.8.5

- New, experimental: `maxidian-ai-experimental.html`, a separate file with a **Local AI** tab in the right sidebar (Alt+I). It uses the AI model built into Chrome (the Prompt API): the browser downloads the model once when you click Download, then it runs on your computer and your notes never leave it. It can read and search your notes and answer with links to them, and it can propose edits to the note or selection you add to the chat; nothing changes until you press Apply, and it can never edit any other note. Where the browser has no built-in AI, the tab says so in one line. `maxidian.html` stays exactly as before, with no AI code in it.
- Reveal animation: big blocks (long code, large callouts and tables) and long paragraphs animate now too. Settings > Editor has two limits for slower computers: "Largest animated block" (words) and "Longest animated line" (characters), both 10000 by default.
- Reveal animation: when Find opens a link or a block to show a match, that is smooth too.
- Reveal animation: a block with a video, an embedded page or a custom element now switches at once, so nothing in it can start twice.

## v1.8.4

### New
- **Markdown syntax appears smoothly in Live Preview.** When the caret enters or leaves bold text, a link, a heading, a quote, a callout, a code block or any other element, its Markdown syntax fades in or out, the words glide to their new places and the lines below slide instead of jumping. Typing is never delayed: it ends the animation at once. Settings > Editor turns it off, sets the speed (300, 180 or 120 ms) and how a word moves to another line (Conveyor, Fade or Diagonal). It is skipped when your system asks for reduced motion.

## v1.8.3

### New
- **Delete current note in the tab menu.** Right-click a note tab (main or split pane) and choose "Delete current note". It always asks first (Cancel is focused), then moves the note to the vault's `.trash` and closes the tab; Settings > Trash restores it.
- **Setting "Don't create a note when clicking a broken link"** (Settings > Editor, on by default). Clicking a link to a note that does not exist now only shows a message and creates no file. Turn it off to create the note on click, as Obsidian does.
- **Smooth scrolling for the Outline.** Clicking a heading in the Outline glides to it with an eased motion, in Reading view and in the editor, in both panes. Settings > Editor turns it off or sets the duration (150-1500 ms). Scrolling with the wheel or a key stops it; it is skipped when your system asks for reduced motion.
- **Continue where you left off.** Maxidian remembers where you last typed in each note. When you open a long note and that spot is out of view, a small card at the bottom right offers to take you back there. It fades after a few seconds, with Esc, or when you start typing. Settings > Editor turns it off and sets what counts as a long note (default 150 lines).

### Fixed
- **Tabs are as wide as their title.** With the AnuPpuccin theme a tab could look narrower than its text: the close button covered and faded the end of the title on hover and on the current tab, and titles over about 200 px were cut. A tab now fits its whole title plus a fixed strip for the close button, so nothing resizes or is covered when it appears; only titles longer than about 280 px are shortened with an ellipsis. Tabs that do not fit still go to the "… N" menu.

## v1.8.2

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

## v1.8.1

### New
- **Filter and follow in the Outline.** The Outline heading has two small icons. The funnel opens a filter field: type part of a heading and only matching headings stay, with the headings above them shown dimmed for context and the matched text highlighted; Enter jumps to the first match and Esc clears and closes the field. The crosshair keeps the heading you are working under highlighted in the Outline (caret in the editor, click in Reading view) and scrolls it into view without moving your caret.

## v1.8.0

### New
- **Bullet list and numbered list in the selection menu.** Selecting lines in the editor now offers bullet-list and numbered-list icon buttons right after Bold / Italic / Code: toggle a list on or off, convert between bullet, numbered (`1., 2., 3.`) and checkbox items, keep indentation and blockquote prefixes, skip blank lines, and undo in one step. Both commands (`Toggle bullet list`, `Toggle numbered list`) are also in the command palette and can be given hotkeys in Settings > Hotkeys.
- **Rename this heading…** Right-click a heading in Reading or Editing view, choose it in the Outline, or use the command palette. Maxidian checks vault notes for wiki links, aliases, embeds, nested heading paths, Markdown links, reference definitions and GitHub-style anchors. It preserves encoded path separators and skips links in code and hidden comments. The result reports updated links and names notes it could not update safely.
- The heading and its same-note links are saved together before backlinks in other notes. If verification fails, Maxidian checks the file again. A confirmed write lets the backlink update continue. If the file is unreadable, one notice explains that the rename may already be on disk. A failed write restores untouched rename changes in the editor and identifies any edits that need review. Undo affects the heading and links in that note. Other updated notes have recovery snapshots.
- **Click below the last line to start a new line.** In Live Preview, clicking in the empty space below the last line of a note no longer reveals that line's Markdown (bold, links, headings, list items...). The line stays rendered, nothing changes in the file until you type, and the first input starts on a new line.

### Changed
- **The current tab no longer changes when you click it.** Its title used to shrink to make room for the close button, so a long name suddenly got cut off. Now nothing moves or resizes: the end of the title fades under the close button, and the current tab is marked with an accent line along its bottom edge. Tab titles are also a little larger (13.5 px instead of 12 px).

### Fixed
- **Plain lines under a checkbox start at the left edge again.** Pressing Backspace on the empty checkbox (or bullet, or number) that Enter adds below a list item left an invisible indent instead of clearing the line, so the text typed there and every new line after it started in the middle of the page. Backspace on an empty list item now returns to the left edge instead of leaving a hidden indent that later Enters copied (one Ctrl+Z brings the item back); nested items keep their indentation.
- **GitHub-style heading anchors** such as `#my-heading` and `#my-heading-1` now resolve repeated heading text. Reading view counts headings in blockquotes in the rendered order. Editing view and section embeds can target top-level headings by slug. Anchor generation uses github-slugger 2.0.0's character table, and exact heading-text matches keep priority.
- **Toolbar list buttons** now behave like the new list commands: Numbered list counts `1., 2., 3.` instead of writing `1.` on every line, and adding a list inside a quote keeps the `>`.
- **Keys pressed below a final code block, table, frontmatter or callout no longer change its hidden text.** With the caret below such a block at the end of a note, typing, paste, Enter, Tab and the list, checkbox, quote, heading and callout commands start on a new line under it (Shift+Tab does nothing). Other editing keys, such as delete line, move or copy line, indent, comment or cut, used to change the block's hidden last lines (deleting a closing fence, for example); now they change nothing and the block shows its source instead.
- **Dropping images and IME input below a final rendered block.** Dropping an image onto a note while the caret was below a final table, code block, callout or HTML block saved the file without inserting its link; it now inserts the link where dropped. Typing with an IME (or dictation / emoji picker) below such a block no longer duplicates or drops text.
- **A code block without its closing fence** runs to the end of the note, so there is no position below it: a click there shows its source with the caret at the end, and what you type is part of the code. No closing fence is added for you.
- **Table cells next to the typing position.** After clicking below a table at the end of a note, editing one of its cells dropped out of the cell after the first character.
- **Enter after a numbered checkbox** (`1. [ ] task`) now starts `2. [ ] ` like a bulleted checkbox does, also inside quotes.
- **Bracketed text in list items is no longer erased.** Toggle bullet or numbered list, Ctrl+L and Enter treated any `[a]` or `[q]` after a list marker as a checkbox and removed or replaced it. Only `[ ]`, `[x]` and `[X]` followed by a space or the end of the line are checkboxes now.
- **Ctrl+L on a horizontal rule** (`* * *`, `- - -`) turned it into a broken checkbox item. Rules are now left alone.
- **AnuPpuccin tab styles no longer change tab widths.** With the Safari, mini or depth tab style (or the card layout) chosen in Style Settings, note tabs could grow when clicked, slide around or change height. They now keep the same size and place in every style; the theme still sets their colors and corners. Its "Custom tab height" setting is ignored, so the tab bar keeps its height.
- **Below a final rendered block:** an image or note dropped on the block itself now goes on a new line below it. A cancelled IME composition leaves the note unchanged. Typed brackets and backticks pair as on a normal line. Source mode inserts text at the caret. A read-only note can no longer be changed from there. Enter on an empty `1.<Tab>[ ] ` item ends the list. Text dragged out of the note and dropped on or just below such a block is copied onto a new line under it instead of being lost or attached to its closing line.

## v1.7.3

### New
- **Command palette (Alt+P).** Every command with its hotkey, plus the note commands of the file menu (rename, move, delete, version history, print, copy as rich text, favorites, reveal, open to the right). Type to filter, ↑↓ and Enter to run; the last used commands come first. Editor commands act on the note and selection you were in. Ctrl+P stays the browser's print; Alt+P can be rebound in Settings > Hotkeys.
- **Insert template** (in the command palette; bind a key in Settings > Hotkeys): picks a note from Obsidian's template folder (Settings > Templates in Obsidian) and inserts it at the cursor with `{{title}}`, `{{date}}`, `{{time}}` and `{{date:FORMAT}}` filled in, using Obsidian's date and time formats. One Ctrl+Z removes it.
- **Arrow keys step into rendered blocks** in Live Preview: ArrowDown/ArrowUp next to a code block, callout or HTML block now opens it for editing instead of jumping over it, keeping the column, like Obsidian.

### Fixed
- **Rich paste turned literal text into markup**: copied text such as `<div>`, `&amp;`, `%%`, `==x==`, `~x~` or a line starting `1)` became HTML, a comment hiding the rest of the note, a highlight, strikethrough or a list. It now pastes as the text you copied.
- **Pasting a copied wiki link added an escaped alias** (`[[my_note|my\_note]]`). It now pastes as `[[my_note]]`.
- **The link right-click menu decoded wiki links**: "Copy link", "Copy path" and "Open in new tab" on `[[A%20B]]` used "A B" although a click opens "A%20B" (as in Obsidian), and Reading view links were decoded twice.
- **Callouts with metadata (`> [!info|wide]`) showed as a plain quote.** They render as callouts again, with the metadata available to themes.
- **Headings with a #tag, link or highlight carried HTML in their `data-heading`**, which themes could show and which could make a heading link jump to the wrong heading.
- **Live Preview: clicking `[x](<A B.md>)` or `[x](<https://…>)` did nothing useful** because the angle brackets were kept; `[[Note\|alias]]` (escaped bar) also opened "Note\". Both now open what Reading view opens.
- **"Close others" and "Close all" on a tab opened every tab first**: each note was loaded (and checked on disk) just to be closed. Tabs that are not shown now close without loading; unsaved notes are still saved, or the close stops.
- **Renaming or moving a note or folder while folder access was lost** tried to work on the disk anyway and failed with an error. It now shows the folder access notice and does nothing until access is restored (an unsaved note that the move depends on is still named).
- **A search result in a list flashed the whole list in the right-hand split** (Reading view) instead of just the matching item. It now flashes the item, as in the main pane.
- **Renaming "A B.md" also changed the literal link [[A%20B]]**, which never pointed to that note. Only real links to the note are rewritten now; Markdown links like [x](A%20B.md) still are.
- **Search's "Did you mean" ignored Shift+punctuation keys** when correcting text typed in the wrong keyboard layout: `<jhbc` became `<орис` instead of `Борис`. The keys that type Б, Ю, Ж, Э, Х, Ъ and Ё now convert both ways.
- **Exact search result lines could show a broken character** where the excerpt edge cut through an emoji, and a very long match (such as `/.+/` on a huge line) printed the whole line. Excerpts now end on whole characters and long matches are shortened with "…".
- **The highlighted search result jumped back to the top** when the vault changed twice in a row while the search was still running, so Enter opened the wrong note. It now stays on the result you chose.
- **A block link to a table or list did not jump in the right-hand split**: `[[Note#^id]]` with the `^id` on its own line under a table, list or quote did nothing when the note was open in the split (in both Reading view and Editing view). It now scrolls to that block, as in the main pane.
- **The right-hand split reopened on the wrong tab** after a reload when one of its earlier tabs no longer existed (deleted or renamed meanwhile). It now opens the tab you had active.
- **Search results did not highlight the match in the right-hand split**: opening a result whose note was already open in the split showed the note but did not select or flash the matching text. It now does, as in the main pane.
- **Restoring folder access opened the wrong tab in the right-hand split**: when you closed a split tab while folder access was lost, Restore opened the first split tab instead of the one next to the closed tab. It now opens that tab.
- **"Remove from list" on the start screen could remove a different vault** when the same list had been changed in another browser tab meanwhile (for example by opening a vault there). It now removes the vault you clicked.
- **Ctrl+E kept your place only roughly.** Going to Reading view and back now shows the same part of the note and keeps the caret where it was (it drifted by about half a screen).
- **Switching back to a tab drifted** a few sections up or down in long notes with rendered blocks; the scroll position and caret are now restored exactly.
- **ArrowDown / ArrowUp next to a table opened its Markdown source** in Live Preview. They now enter the rendered table instead, ArrowDown in its first row and ArrowUp in its last row, in the column under the cursor; the source stays hidden.
- **ArrowUp after a code block at the end of a note skipped the block**: with the caret below the final code block, callout or HTML block (a click under the note), ArrowUp jumped over it to the line above. It now opens the block at its last line.
- **Insert template could land in the wrong place or overwrite text** if the note changed on disk while the template picker was open, or if the caret moved while a slow vault was still reading the template. It now goes where the caret was when you picked the template; if the note changed while the template was still loading, nothing is inserted and a message says so.
- **Coming back to a tab scrolled inside a long code block** jumped to the start of the block. The exact position is now kept.
- **Coming back to a tab in the right-hand split showed a different line**, a few lines off from where you left it in a long note. It now shows the same line.
- **A link like [[What now?]] worked only once**: the first click created "What now.md" (a file name cannot have "?"), the second failed with "already exists". It now opens that note.
- **Ctrl+L on a line of a quote broke the quote**: it put the checkbox before the ">" ("- [ ] > text"). It now goes inside the quote ("> - [ ] text"), like in Obsidian.
- **Lists inside a quote**: Tab put the indent before the `>` (a tab before `> - item`), which broke the quote; Enter on an empty `> - ` item left a blank `>` line and a new marker instead of ending the list; and Enter at the start of a numbered item in a quote did not renumber the items below. All three now work as outside a quote.
- **The toolbar's quote, list and heading buttons**: the heading button put `# ` before a quote's `>` (`# > text`) instead of inside the quote; quoting a list or a heading removed its `- ` or `#` marks, and a quote with an empty `>` line or a numbered list `1. 2. 3.` could not be switched off (pressing the button again changed nothing). Quoting now keeps the lines as they are, and both switch off.
- **Renaming a note broke links written as `[text](<Note name.md>)`**: links with the path in angle brackets were not updated, so they pointed at the old name. They are now rewritten like other links, keeping the angle brackets.
- **Copy URL in the selection menu copied too much**: for `[text](https://… "Title")` it copied the title as well, and for `[text](<…>)` the angle brackets. It now copies just the address.
- **Copy URL on a plain web address** cut a closing parenthesis (`https://en.wikipedia.org/wiki/Foo_(bar)` lost its `)`), kept the `>` of `<https://…>` and the full stop of a sentence ending with the address. It now copies just the address.
- **Headings indented by 1–3 spaces were missing from the outline**: Reading view showed `  ## Heading` as a heading, but the outline, the `[[note#` suggestions, heading links and the heading fold arrow ignored it, and the heading button turned it into `#   ## Heading`. They all treat it as a heading now (4 spaces is still a code block).
- **Links with parentheses in the address were missed**: after renaming a note to something like `Draft (1)`, its links read `[text](Draft%20(1).md)`; renaming it again left them pointing at the old name, and Copy URL on `[text](https://…/Foo_(bar))` cut off the closing parenthesis. Balanced parentheses now count as part of the address.
- **Renaming a note to a name with a single parenthesis broke its links**: `[text](Old.md)` became `[text](New%20(draft.md)`, which is not a link. Parentheses in a rewritten address are now encoded (`New%20%28draft.md`), as in new links.
- **Renaming a note missed links whose text holds brackets or a picture**: `[see [1]](Note.md)` and a linked image `[![logo](Note.md)](Note.md)` kept the old name and did not count as linking notes, and so did a reference definition (`[ref]: Note.md` used by `[text][ref]`). They are now rewritten like other links.
- **Renaming a note changed links inside indented code blocks and dropped `./`**: a link in a block indented by 4 spaces is code, like a fenced block, and now stays as written (an indented paragraph of a list item is still updated). A relative link like `[text](./Note.md)` keeps its `./`.
- **Searching for an emoji or a symbol found nothing**: Fuzzy search ranks words, so `🙂`, `§` or `…` on its own returned 0 notes even when a note contained it. A query without any words is now matched as written (the status shows "Exact (no words)").
- **Searching for `->`, `--` or `-` did not find them**: a leading `-` was taken as "exclude", so `->` listed every note without a `>` and `--` asked for a word. A query of only symbols is now matched as written (`-` and `--` also in Exact mode); `-word` still excludes.
- **Pasted strikethrough did not show as strikethrough**: copying crossed-out text from a web page or Word pasted it as `~text~`, which Obsidian shows as plain text with tildes. It is now pasted as `~~text~~`.
- **Pasted tables fell apart** when a cell held paragraphs or a list (tables from Confluence, Notion or Google Docs): the line breaks split the row. Such a cell is now one line, and a table inside a cell (e-mail layouts) is its cells' text. A header cell spanning several columns no longer drops the extra columns of the rows below, and a cell spanning several rows no longer shifts the cells below it one column left.
- **Two touching bold runs pasted as `**a****b**`**, shown as "a\*\*\*\*b". Touching runs of one style (bold, italic, strikethrough, code) are now merged: `**ab**`.
- **Text pasted from Google Docs was all bold**: Google Docs wraps a copy in a "not bold" `<b>`, which was pasted as `**…**` around everything (stray `**` lines for several paragraphs), while its real bold, italic and strikethrough (styled spans) were lost. Both are fixed.
- **Lists pasted from Word**: items were separated by blank lines, a numbered list became `- 1.  one`, a second-level item `- o  sub`, and bold or links inside an item were lost. Word lists now paste as one list (numbered when Word numbered it) with their formatting; nesting levels are flattened.
- **A link around a picture pasted as an invisible `[](https://…)`** (a site's logo or a thumbnail; pictures are not pasted). Such a link is now left out.
- **Code pasted from GitHub and many other sites lost its code block**: they mark code with `<pre>` only, so it was pasted as plain lines that run together into one paragraph (and `# comment` lines got escaped). It is now pasted as a fenced code block.
- **Pasted code whose lines a site draws as separate boxes ran together into one line** inside the code block. Each line now stays a line.
- **Pasted bold italic text in two touching pieces became `***a**b***`**, which shows stray asterisks. It is now `***ab***`.
- **Pasted tables with a cell spanning several rows and columns at once** shifted the cells of the rows below to the left. They now stay in their columns.
- **A link whose address contains `|` split its table row when pasted** (the `|` ended the cell). The address now uses `%7C`, which is the same link.
- **Word list items lettered `a.`, numbered `iv.` or bulleted with arrows or ticks** kept that marker as text (`- a.  sub`). It is dropped like the other markers.
- **Pasted tables with a caption or an empty top-left cell stayed raw HTML** in the note. They now paste as Markdown tables, the caption as a line above.
- **A pasted heading with a line break in it** was cut at the break, the rest becoming a normal paragraph. The heading now stays one line.
- **Pasted inline code containing bold, italic or a link** showed the `**` and `[…](…)` inside the code. The code's plain text is pasted.
- **Text after `` `%%` `` disappeared in Reading view**: a line starting with one character and then `%%` (for example inline code `` `%%` ``) was taken as the start of a `%%` comment, hiding everything up to the next `%%`, even one inside a code block. Only `%%` at the start of a line opens a comment block now.
- **Headings inside comments showed in the outline**: a heading between `%%` … `%%` or inside `<!-- … -->` is hidden in Reading view but was listed in the outline and the `[[note#` suggestions. It is skipped there now.
- **`{{title}}` in the daily-note template included folders** when the daily-note format makes subfolders (`YYYY/MM/YYYY-MM-DD`): the note started with `# 2026/12/2026-12-05`. It is now just the note's name, as in Obsidian. A bare `{{date}}` there now uses the daily-note format too, not always `YYYY-MM-DD`.
- **Links to a sub-heading by its path did nothing**: Obsidian writes `[[Note#Parent#Child]]` for a heading under another (for example a repeated "Intro"); following it did not scroll to the heading, and `![[Note#Parent#Child]]` embedded the whole note. Such links now go to (and embed) that heading, even when another heading reads like the whole path ("Parent: Child"), and Reading view shows them as "Note > Parent > Child" (it showed "Note > Parent#Child").
- **The "Entire vault" file filter, a lone `#tag` in search and the Backlinks pane listed "Note 10" before "Note 2"**; they now sort numbers by value, like the file tree.
- **One tilde struck text through in Reading view**: `H~2~O` showed a crossed-out 2, while Obsidian and Live Preview strike only `~~two tildes~~`. Single tildes are now plain text.
- **Copy as plain text joined the lines**: copying a few selected lines from the selection menu gave one long line (`- one- two`). Each line now stays a line.
- **A property named with a space or in Cyrillic** (`date created`, `Автор`) made Reading view show the whole frontmatter as raw YAML, and that note's `tags` and `aliases` were ignored by the tag pane and search. Such names now work like any other.
- **Links to a heading with `:`, `|`, `^` or `#` went nowhere.** Obsidian cannot put those characters in a link and writes spaces instead (`[[Note#Step 1 Setup]]` for `## Step 1: Setup`); such links and embeds did not find the heading, and picking such a heading in the `[[Note#` suggestions wrote it unchanged (`[[#A | B]]` became a link with the alias “B”). Both now work the way Obsidian does.
- **Copy as Markdown broke a table** selected in Reading view: a `|` inside a cell became a column border and a line break inside a cell split the row. Both are now kept inside the cell, as when pasting a table.
- **Pasted lists had extra spaces**: `-   item`, `1.  item` and `-   [x]  done` instead of `- item`, `1. item` and `- [x] done` as Obsidian writes them. Nested items keep their level.
- **Make link with an address that has a space** (a note such as `My note.md`) wrote `[word](My note.md)`, which is not a link; pasting a URL with an unbalanced `)` over a selection, or Insert link on such a URL, cut the link short. Such addresses are now written as `[word](<My note.md>)`.
- **12-hour time formats were filled in only partly**: `h:mm A` gave `h:05 A` in Insert current date, the `{{time}}` of templates and daily-note names. `h`, `hh`, `A`, `a`, `m`, `s`, `d` and `dd` now work as in Obsidian.
- **Footnotes turned into links to a new note** in Reading view. `[^1]` with `[^1]: text` linked to a note named after the footnote text (a click created that note), and the footnote line vanished. Markers now show as superscripts and the footnote text is shown. In Live Preview a one-word footnote (`[^1]: Wikipedia`) was such a link too; it is plain text now.
- **Block IDs on their own line were ignored.** Obsidian names a table, list or quote with `^id` on a line of its own below it; `![[Note#^id]]` embedded nothing, `[[Note#^id]]` went nowhere and Reading view showed `^id` as text. The embed now shows that block, the link goes to it, and the ID is hidden.
- **`C#x` or `a#b` showed a tag in Reading view**: after a single letter or digit (or right after bold text or a link: `**b**#t`), `#b` became a clickable tag, though Obsidian, Live Preview, the tag pane and search treat it as text. A tag now needs a space or `(` before it there too.
- **A tag at the start of bold or highlighted text was missing from the tag pane**: `**#tag**`, `*#tag*` or `==#tag==` shows as a tag in Reading view (as in Obsidian) but was not listed under Tags or found by `tag:` search. It now is.
- **Headings underlined with `===` or `---` were missing from the outline**: Reading view shows them as headings, but the outline, heading autocomplete after `[[Note#` and `[[Note#Heading]]` links in Editing view did not know them.
- **A dropped image with `#` or `^` in its name did not show**: `shot #1.png` was embedded as `![[shot #1.png]]`, which Obsidian reads as the heading "1.png" of a note "shot ". Such characters become `_` in the saved name, as `[` and `]` already did.
- **Typing without a pause never saved.** Autosave waited for a pause in typing, so fast typing or dictation could go unsaved for minutes. It now also saves at least every 4 seconds (4× the autosave delay) while you type.
- A note opened right after closing a dialog sometimes did not get the keyboard focus.
- **A new note (Alt+N, a click on a link to a missing note) or daily note (Alt+D) did not always get the caret**: after naming it you had to click into it before typing. Now you can type at once.
- **More Obsidian date format tokens** in daily note names, templates and Insert current date: week numbers (`ww`, `WW`, `gggg`, `GGGG`), day of year (`DDDD`), quarter (`Q`), ordinals (`Mo`, `DDDo`), `LL`/`LT` shortcuts and `\` escapes now work like in Obsidian instead of showing raw letters (`DDDD` gave `3030`).
- Insert template ignores non-text `dateFormat`/`timeFormat` values in the Obsidian templates settings and uses the defaults instead of inserting `5` or `[object Object]`.
- **The command palette ignored the right-hand split**: with the right pane focused, the note commands (rename, move, delete, version history…) were missing, and with that pane in Editing view but no cursor in it (for example after closing a dialog) the editor commands were missing too. Both now act on the note of the pane you were in; "Open this note to the right" is offered only in the left pane.
- **A daily-notes setting that is not text broke the daily note**: a number as the date format created a note named like that number, a list or object as the folder created a "[object Object]" folder. Such values in Obsidian's daily-notes settings are now ignored (today's date as YYYY-MM-DD in "Daily notes").
- **Reveal in file tree on a deleted note did nothing** and remembered its folders as expanded. It now says the note is not in the file tree.
- **The Changes view broke after renaming or moving a note**: an open Changes tab showed "Cannot load changes" and "Restore this version" failed, because the note's saved versions had moved with it. Both now find the version in its new place.
- **Daily notes went into "Daily notes" when Obsidian keeps them in the vault root**: Obsidian treats a missing or blank daily-notes folder as the vault root, so Maxidian created a second note for the same day. It now uses the vault root too. Without any Obsidian daily-notes settings, "Daily notes" stays the default.
- **A damaged favorites list stopped the vault from opening**: entries in `.maxidian/state.json` that are not bookmarks (for example `null` after a hand edit) are now skipped, and the valid favorites stay.
- **Move up / Move down in a sidebar panel's menu sometimes did nothing**: with Show backlinks off, they counted the hidden Backlinks panel, so a move past it changed nothing on screen and the last visible panel still offered Move down. They now step over visible panels only.
- **Pasting from some apps did nothing**: when the clipboard held only formatted text (HTML) and no plain text, nothing was inserted. The text is now pasted (formatted content converts to Markdown as usual).
- **Links to a heading that spans several lines did not work in Reading view**: a heading underlined with `===` or `---` whose text runs over two lines (`Sub two` / `line`) was not found by `[[Note#Sub two line]]` there. It now is.
- **"Put in code block" in the paste menu made no code block** when the text was pasted in the middle of a line (the fence ended up after the text before it). The block now goes on lines of its own.
- **A trashed note could get the old versions of another note**: when `.trash` had been emptied outside Maxidian (for example by Obsidian), a newly deleted note with the same name inherited the saved versions of the earlier one. It now goes into `.trash` under a free name ("Name 1.md"), and the old versions are left alone. They count as orphaned history.
- **Delete and its Undo ignored lost folder access**: while the browser had dropped the folder permission, moving a note to trash or undoing that went to the disk anyway. Both now show the "Restore folder access" notice and change nothing.
- **A hotkey set on two commands in a hand-edited `.maxidian/state.json`** showed on both rows in Settings > Hotkeys but ran only one of them. The key now stays with the first command and is taken off the other one.
- **Bulleted or numbered list on a selection with empty lines** put "- " or "1. " on the empty lines too. Empty lines are now left alone, like in Obsidian, and the list still toggles off.
- **Table columns did not line up with Chinese, Japanese or Korean text or emoji**: formatting a table counted these as one column wide. They now count as two, so the pipes line up.
- **Restoring from trash into a folder spelled with different capitals** (a trashed "notes" while the vault has "Notes") showed a second folder in the file tree. Restore now goes into the existing folder, with its spelling.
- **Search result snippets lost part of a highlight**: overlapping matches (searching "docker docker-compose") highlighted only "docker", and the last word of a long match could fall outside the snippet. The whole match is now highlighted.
- **Block ids on a line of their own** (`^id` under a list, table or paragraph) showed as plain text in Live Preview and, right under a paragraph line, also in Reading view. Live Preview now dims them and Reading view hides them, like other block ids.
- **A bare `www.example.com` in Live Preview opened (or created) a note** with that name instead of the web page. It now opens the address, like Reading view.
- **`[[A%20B]]` opened the note "A B" from Live Preview** while Reading view showed it as an unresolved link. A click now takes wiki link targets literally, like Obsidian; `[text](A%20B.md)` still opens "A B".
- **The outline and heading suggestions left out headings that Reading view shows** after a line such as `text %%` followed by a blank line. They now follow Reading view: only a `%%` block starting at the beginning of a line hides the headings inside it, blank lines included.
- **Tab with a word selected deleted it**: the selection was replaced by a tab. Tab now indents the line and keeps the text, like Obsidian.
- **Tab or Enter in a table inside a list item moved the table out of the list**: re-aligning the columns dropped the table's indentation. It now stays indented.
- **"Plain text" or "Escape Markdown" after a rich paste left hidden characters** (Windows line breaks) in the note. Pasted lines now end like the rest of the note.
- **"Make link" on a triple-clicked line made no link**: the line break ended up inside the link text. The link now wraps only the text.
- **Dragging a numbered list item kept its number**, so the list could start at 3 or the old list at 2. Both lists are renumbered; a list written as all "1." stays that way.
- **The Changes view of a long note marked thousands of unchanged lines as changed**: with more than about 2,000 lines, everything between the first and the last edit showed as removed and added again. It now marks only the lines that really changed.
- **Empty trash stopped halfway on a trashed folder with its own `.obsidian` folder** (a vault inside the vault): part of that folder was deleted and the items after it were not. Such a folder is now kept whole, the notice says why, and the rest of the trash is still emptied.
- **Confirming Japanese, Chinese or Korean input with Enter could pick a link suggestion**: with the `[[` list open, the Enter that ends the composition is now left to the input method.
- **Enter in the last row of an indented table added an unindented row**. The new row now gets the table's indentation.
- **Bold, Italic, Code and the other formatting commands on several lines did not render**: the markers went around the whole selection, across list markers, quotes and blank lines. Each line is now wrapped on its own (markers outside), and the same command removes them again. A whole selected list item or heading line keeps its marker outside too, so it stays a list item or heading.
- **Dragging an item of a list with blank lines between the items left an extra blank line** at its old place and joined it tightly at its new one. The blank line now moves with the item.
- **The Changes view could show a diff that did not match its header** when an earlier, slower comparison finished after "Compare with previous snapshot" or "Compare with current". The latest comparison always wins now.
- **Recovery history after the computer clock was set back**: versions stamped in the future stopped new automatic versions from being kept and made retention delete the version just saved. Such versions are now kept and no longer count against the limits.
- **Enter in search did nothing while a long search was still running.** It now opens the highlighted result as soon as the results appear (typing or moving the selection cancels it).
- **A note starting with `---` directly followed by `---` showed two horizontal rules** in Reading view. Like Obsidian (and Live Preview), it is empty front matter now.
- **Image alt text and link tooltips showed `&amp;` for `&`** (and `&quot;` for quotes). They show the text as written.
- **`![alt|100](image.png)` ignored the size.** Markdown images now take a width (`|100`) or width and height (`|100x50`) like `![[image.png|100]]`, as in Obsidian.
- **Live Preview showed `[[Note#Heading]]` as "Note#Heading"** and `[[#Heading]]` as "#Heading". It now shows "Note > Heading" and "Heading", as Reading view and Obsidian do.
- **Back and Forward could open the note shown in the split pane in the main pane too**, where typing in one pane could be lost. A note open in the split is now skipped.
- **Next/Previous tab (Alt+PageDown/PageUp) in a split pane with a single tab switched the main pane's tab.** It now stays in the split.
- **Moving a folder showed a "Renamed" notice for every note in it**, and a case-only rename showed it twice. Each now reports once.
- **An embedded note (`![[Note]]`) showed its Properties box.** Like Obsidian, the embed now shows only the note's body.
- **Home on a list item or task in Live Preview put the cursor before the bullet or checkbox**, so typed text broke the item. Like Obsidian, it now stops at the start of the item text.
- **Reading view linked an escaped `\<https://…>` to an address ending in `>`.** The `>` now stays plain text after the link.
- **Live Preview: Backspace at the start of the line below a code block, table or frontmatter (or Delete at the end of the line above one) joined the text onto the block's hidden closing fence, table row or `---` line** and broke the block. It now moves into the block (a table cell, or the block's source) instead; Backspace on an empty line there only removes that line.
- **Backspace on an empty nested task (`- [ ] ` under another item) removed only the `]`**, leaving `- [ ` behind. It now removes the whole marker and keeps the indentation, like an empty nested bullet.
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
