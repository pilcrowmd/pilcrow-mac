# PilcrowMD for Mac

A native Markdown reader and editor for the Mac. Open a `.md` file and read it the way it
was meant to look. Edit it, see the result side by side, export it to PDF.
Built for the age of AI agents: it watches your folders, shows every new or changed file
within a second (for folders on your Mac's disk), and, with File history turned on, keeps
earlier versions so you can see exactly what changed.

**[Download PilcrowMD 0.6 (Mac)](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.6)** ·
macOS 14 or later · free beta · [How to install](INSTALL.md)

![A runbook an agent has just edited: a banner says it changed since you last read it, and each change is highlighted in the page](images/changed-highlights.png)

---

## New in 0.6

- **Favorites.** Click the star next to a note's name to keep the note in the new Favorites
  tab of the file panel.
- **Save automatically.** Off by default; turn it on in Settings › General. If another app
  changed the file, nothing is overwritten: you see a banner and decide.
- **See whether your text is saved.** The line at the bottom says so, with the time.
- **Show in Finder.** Right-click a file in Favorites, Recent or My folders.
- **Fixed:** after a failed save, older text could come back into a file at the next start.
  This also happened in 0.5.1.

All changes: [0.6 release notes](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.6).

In 0.5.1: History keeps its copies in a folder you choose, which you can see in Finder
([0.5.1 release notes](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.5.1)).

In 0.4.1: History only for notes in My folders, and a fixed crash after Replace All
([0.4.1 release notes](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.4.1)).

## New in 0.4

- **PilcrowMD now runs in Apple's App Sandbox.** macOS keeps the app to the folders and files
  you give it. Reading and writing work as before.
- **Your folders, settings and history move with you.** The first time 0.4 opens, macOS moves
  PilcrowMD's data into the app's own container. My folders, Recent, History, recovery copies,
  reading positions and settings are all kept. (Since 0.5.1, History copies are kept in a
  folder you choose instead.)
- **Pictures beside a note you opened from outside My folders.** A short line under the note
  says the pictures are outside My folders. Click Allow Folder…, then Allow. You do this once
  per folder, and PilcrowMD remembers it after you quit.
- **Links that leave My folders** still do not open, as before. They now say
  "Outside My folders" instead of "Note not found".
- **Going back to 0.3.x after 0.4:** an older version cannot see the moved data and starts
  with an empty profile. Your notes are untouched, and installing 0.4 again shows everything.

All changes: [release notes](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.4).

![A note opened from outside My folders: a line under it says its pictures are outside My folders, with Not Now and Allow Folder… buttons](images/allow-folder.png)

## New in 0.3.5

- **Seven more languages:** German, French, Spanish, Chinese (Simplified), Italian, Ukrainian
  and Hindi. PilcrowMD follows your macOS language, or pick one for PilcrowMD only in
  Settings › General › Language. The translations are new: if a word reads wrong, please tell us.
- **Find & Replace** (⌥⌘F, or Edit › Find and Replace…): Match case, Whole word and Regular
  expression, Replace and Replace All. Replace All is one undo step.
- **Changes inside tables** are marked in the Reader and in Compare, row by row.
- **File › Save (⌘S) is off when there is nothing to save:** a note you just opened, just
  saved, or undid back to what is on disk.
- **Maths:** `\middle|` between `\left` and `\right` now stretches to the height of its brackets.
- **New names, the same as in the Android app:** My folders (was Browse), Recent (was Recents),
  Contents (was Outline), Open source licenses (was Licences).

0.3.5 release notes: [v0.3.5](https://github.com/pilcrowmd/pilcrow-mac/releases/tag/v0.3.5).

![Find & Replace above a note in the editor: Match case, Whole word, Regular expression, Replace and Replace All](images/find-replace.png)

---

## File history

![An agent edits a runbook you are reading: a banner says it changed, Highlight changes marks each change, Compare shows the two versions side by side, and the History window lists every stored version](images/file-history.gif)

New in 0.3. PilcrowMD keeps earlier versions of your notes in a folder you choose on your Mac, so you can
see what changed, compare versions and go back to an older one.

- **See what changed.** When a note changed since you last read it, a banner says so. Click
  Highlight changes and every change is highlighted in the page: blue where text was added,
  orange where it was removed or edited. In My folders, the Changed filter lists the notes that
  changed.
- **Compare versions.** The Compare window shows two versions side by side, as the rendered
  page or as the source. Pick any stored version.
- **Go back.** The History window lists every stored version, who changed it and how much.
  Restore one, and the file as it is now and any unsaved edits are kept in History first.

File history is off until you turn it on by choosing a folder for its copies: PilcrowMD asks
once, at first launch (**Choose Folder…** or **Not Now**). Once it is on,
it tracks only files in folders added to My folders, so a change an agent makes to a note you
only read is kept too. A file outside My folders gets no new versions; copies it already has
stay. In Settings under History you can change which of those files are kept (files you save,
every file you open, or all files), how long copies are kept (10, 20 or 30 days) and how much
space they may use (50 to 500 MB).

Copies stay on this Mac, in the folder you chose, for example Documents › PilcrowMD History.
They are never uploaded. Settings under History shows that folder, with Change… and Show in
Finder. PilcrowMD looks after it, so do not edit or move the files in it. If the folder is
renamed, moved or deleted, History pauses and says so until you choose the folder again with
Change….

PilcrowMD keeps every change to a note you have open. For a note that is not open, it keeps one version per save when saves are at least a second apart; if another app saves faster, some in-between versions are not kept.

![The Compare window: the earlier version and the file as it is now, side by side, with the changes marked](images/compare-reader.png)

![The History window: stored versions on the left, the chosen version and the file as it is now side by side](images/history-window.png)

### Also new in 0.3

- **⌘B, ⌘I and ⌘K** make text bold, italic or a link, also from the new Format menu.
- **Quick Look:** press Space on a `.md` file in Finder to see it drawn the PilcrowMD way.
- **Maths:** `\middle|` now draws.
- A new window opens at 1100 × 800, with a wider left pane.

![The Format menu: Bold ⌘B, Italic ⌘I and Link ⌘K](images/format-menu.png)

![Space on runbook.md in Finder: the Quick Look preview draws it the PilcrowMD way, with an Open with PilcrowMD button](images/quicklook.png)

---

## Reading looks

Every note can be read in one of three looks. Calm is the default: roomy and
easy on the eyes. Document is denser, like a printed page. Open has shorter
lines and more space around them.

You switch looks from the menu in the toolbar, or in Settings under Reader.
Settings under Reader also offers Line width (narrower or wider lines) and
Line spacing (closer or more relaxed lines).

![The same runbook read in Calm, Document and Open, one above the other](images/looks-compare.png)

![The look menu in the toolbar](images/looks-menu.png)

![The Look setting in Settings under Reader: Calm, Document, Open](images/settings-reader-look.png)

---

## What it shows, for whom

The same app, nine kinds of documents. Every picture is the real app showing one of our
example notes. Click a name to see three pictures and the full list for that kind of note.

| Who | What they write | What PilcrowMD draws for them | |
|:--|:--|:--|:--|
| **[Developers](docs/use-cases/developers.md)** | READMEs, API notes | Code in 28 languages with colours and a Copy button, tables, callouts, task lists, footnotes, collapsible sections | <img src="images/use-cases/developers-2.png" width="260" alt="Code in Python, TypeScript and Kotlin"> |
| **[Admins and on-call](docs/use-cases/admins.md)** | Runbooks, incident notes | Warning and Caution callouts, shell and SQL with exact spacing, alert tables, checklists | <img src="images/use-cases/admins-1.png" width="260" alt="A runbook with a Caution callout and an alert table"> |
| **[Product](docs/use-cases/product.md)** | Specs, plans | Goal and priority tables, task lists, callouts, links between notes | <img src="images/use-cases/product-2.png" width="260" alt="Requirements with priorities and an Important callout"> |
| **[Business](docs/use-cases/business.md)** | Reports, reviews | Tables with numbers aligned right, bold totals, numbered lists, the Light theme | <img src="images/use-cases/business-3.png" width="260" alt="A quarterly review in the Light theme"> |
| **[Legal](docs/use-cases/legal.md)** | Agreements, clause reviews | Numbered clauses, a contents list with links, definitions tables, review comments in boxes, footnotes | <img src="images/use-cases/legal-2.png" width="260" alt="A clause with its table and a review comment"> |
| **[Science](docs/use-cases/science.md)** | Lab notes | Formulas with subscripts, results tables, the chart picture inside the page | <img src="images/use-cases/science-3.png" width="260" alt="A pH curve picture inside a lab note"> |
| **[Maths](docs/use-cases/maths.md)** | Lectures, problem sets | Inline and display maths, matrices, aligned equations, cases | <img src="images/use-cases/maths-2.png" width="260" alt="Matrices and a table of powers"> |
| **[Writers](docs/use-cases/writers.md)** | Chapters, drafts | A calm serif page, italics and quotes, footnotes you can click, three font sets | <img src="images/use-cases/writers-1.png" width="260" alt="The opening of a short story"> |
| **[AI answers](docs/use-cases/ai-answers.md)** | Saved answers from any AI assistant | Tables, steps, a formula, a checklist and code, as a page instead of raw symbols | <img src="images/use-cases/ai-answers-1.png" width="260" alt="A saved answer with a weekly table"> |

Try the same notes yourself: [samples](samples/).

---

## Every Markdown element it draws

| Element | You write | Notes |
|:--|:--|:--|
| Headings, **bold**, *italic*, ~~strike~~, `code` | `# Title`, `**bold**`, `*italic*` | |
| Lists and task lists | `- item`, `1. item`, `- [ ] to do`, `- [x] done` | Ticked and empty boxes |
| Quotes | `> quoted text` | |
| Tables | `\| a \| b \|` with `:--` / `--:` | Column alignment; wide tables scroll sideways |
| Code blocks | ` ```python ` | Colours for 28 languages, Copy button. Fence name in lower case. |
| Maths | `$x^2$`, `$$\frac{a}{b}$$` | Matrices, aligned equations, cases. A formula it cannot draw is shown as its source. |
| Footnotes | `text[^1]` | Click to jump and back |
| Callouts | `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]` | |
| Collapsible sections | `<details><summary>…</summary>…</details>` | |
| Front matter | `---` block at the top | Shown as a box |
| Pictures | `![text](figures/chart.png)` | Local pictures; web pictures are never downloaded |
| Links | `[text](other-note.md#heading)`, bare `https://…` | Between notes, to headings, to the web |
| Mermaid diagrams | ` ```mermaid ` | Drawn on your Mac, with no internet. A diagram it cannot draw is shown as its code. |

Shown as plain text, never broken: `[[wiki links]]`, `==highlight==`, `:emoji:` codes, other
HTML. Full list, with what it does not do: [What it does](docs/what-it-does.md).

---

## Folders and agents

Add a folder. When an agent, a script or another app writes a file there, it appears with
**N** (new) or **U** (updated) within a second (for folders on your Mac's disk). An open note
updates by itself.

![An agent creates a report and edits a runbook; PilcrowMD marks them N and U and updates the open page](images/agent-folder.gif)

If you are editing a file and an agent saves it too, PilcrowMD shows a banner and asks before
saving: **Save As… / Overwrite / Cancel**. Cancel writes nothing. With Save automatically on,
PilcrowMD stops saving that note until you decide.

![You have an unsaved edit; the agent saves the same file; a banner warns you and saving asks first](images/agent-conflict.gif)

More: [Folders and agents](docs/folders-and-agents.md) · [AI agents use case](docs/use-cases/agents.md)

---

## Your files are safe

- Nothing is written unless you edit, or choose Overwrite. A save is all-or-nothing.
- Another app's changes are never overwritten without asking you.
- No account, no tracking, no network. Mermaid diagrams are drawn on your Mac too.
- Runs in Apple's App Sandbox: it reads and writes only the files and folders you give it.

Like the Android app, the Mac app draws every page natively. The one exception is Mermaid:
a hidden web view with no internet access turns each diagram into a picture. Nothing web is
ever shown. In the sandbox, the drawing engine behind Mermaid needs one more permission to
start, even offline. That permission allows a connection but does not make one: PilcrowMD still
never connects to the internet. We checked with `lsof`: no network lines for the app or its
helpers while diagrams are drawn.
Details: [Your files are safe](docs/your-files-are-safe.md).

---

## Also on Android

The Android app is released, open source (GPL-3.0), on Google Play and F-Droid.

[<img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80">](https://play.google.com/store/apps/details?id=com.pilcrowmd&referrer=utm_source%3Dgithub%26utm_campaign%3Dmac_readme)
[<img src="https://f-droid.org/badge/get-it-on.png" alt="Get it on F-Droid" height="80">](https://f-droid.org/packages/com.pilcrowmd/)

Source and releases: [github.com/pilcrowmd/pilcrow](https://github.com/pilcrowmd/pilcrow)

---

## Install

macOS 14 (Sonoma) or later. Tested on Apple Silicon; the download also contains an Intel
build, which has not been tested.

Download the DMG, open it, drag PilcrowMD into Applications. The first time you open it,
macOS asks once whether to open an app downloaded from the internet: click **Open**.
PilcrowMD is signed and notarized by Apple. Every step, with a picture:
[INSTALL.md](INSTALL.md).

To remove it, drag it to the Trash. To remove its data too, delete the folder
`~/Library/Containers/com.pilcrowmd.mac/` (in Finder: Go › Go to Folder…). That does not remove
your History folder, the one you chose; delete it yourself if you no longer want the copies.
0.3.x kept its data in `~/Library/Preferences/com.pilcrowmd.mac.plist` and
`~/Library/Application Support/PilcrowMac/`; 0.4 moves it into that container on first open.

## Known issues in this beta

- **Autosave is off by default.** Turn on Save automatically in Settings › General. After a
  crash, PilcrowMD offers to restore edits you had not saved.
- **Mixed line endings become uniform when you save.** Files that use one style throughout
  are saved exactly as they were. With Save automatically on, a mixed file waits for your
  first ⌘S.
- **A lone carriage return becomes a line break** when you save.
- **Saving breaks hard links.** Aliases and symbolic links are not affected.
- **"Changed" marks go by date or size.** A tool that rewrites a file with exactly the same
  date and size is not marked as changed. Before saving, PilcrowMD does check the contents.
- **Files over 50 MB are not opened.** The message says why.
- **Only UTF-8 files open.** Other encodings are refused with a message saying so.
- **Some characters do not draw inside maths:** curly double quotes and `\blacksquare`.
  The formula then shows as its source text; nothing is lost.
- **Intel Macs are untested.**

## Report a problem

[Open an issue on GitHub](https://github.com/pilcrowmd/pilcrow-mac/issues)

## Licence

Free to use, including at work. Install it on any number of Macs and share the link to the
download page. Please do not put the installer on other sites. You may not sell it, change
it, or present it as your own. Provided as is, without warranty – keep backups of your files.

Full text: [LICENSE.md](LICENSE.md).
