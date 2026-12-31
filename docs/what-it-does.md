# What PilcrowMD does – and what it does not

A plain list. If something is not on the "does" side, assume it is not there yet.

---

## Reading and writing

| Feature | Details |
|---|---|
| **Three modes** | **Read** (⌥⌘1) the rendered page · **Split** (⌥⌘2) editor and page side by side · **Edit** (⌥⌘3) the Markdown text |
| **Tabs** | Several documents in one window (⌘T). Each tab keeps its own mode, position and history. |
| **Sidebar** | **Favorites** (files you starred), **Recent** (last 10 files) and **My folders** (your added folders) – see [Folders and agents](folders-and-agents.md) |
| **Contents** | The headings of the open note, on the right (⌥⌘0). Click one to jump. |
| **Find** | ⌘F in the open note. Next ⌘G, previous ⇧⌘G. Options: Match case, Whole word, Regular expression. Searches the page in Read mode, the text in Edit mode. |
| **Find and Replace** | ⌥⌘F, or **Edit › Find and Replace…**. Replace and Replace All; Replace All is one undo step. Available in Split and Edit mode; hidden in Read. |
| **Large files** | Files over 50 MB are not opened. The message says why. |
| **Save** | ⌘S. Off when there is nothing to save: a note you just opened, just saved, or undid back to what is on disk. Or turn on **Save automatically** in Settings › General. The line at the bottom says whether your text is saved, and when. The first save of a new note asks for a name, and adds `.md` if you type no ending. |
| **Languages** | English, German, French, Spanish, Chinese (Simplified), Italian, Ukrainian and Hindi. PilcrowMD follows your macOS language, or pick one for PilcrowMD only in **Settings › General › Language** (it asks to restart). |
| **Text size** | A− / A+ in the toolbar, ⌘− / ⌘+, reset ⌘0. 85% to 160%. |
| **Themes** | Dark (default) and Light. No "follow the system" option yet. Reading looks: Calm (default), Document, Open, with Line width (Wide by default) and Line spacing settings. |
| **Fonts** | Classic (Source Serif 4), Book (Merriweather), Modern (Atkinson Hyperlegible). Code uses JetBrains Mono, without ligatures. |
| **Export** | **File › Export as PDF…** (⇧⌘E) |
| **Editor** | Line numbers (can be turned off), syntax colours for Markdown, undo/redo. After a save, one undo goes back to the saved text. |

![Split view: Markdown on the left, the page on the right](../images/split-dark.png)

---

## Markdown it draws

| Element | Notes |
|---|---|
| Headings, paragraphs, **bold**, *italic*, ~~strike~~, `code` | |
| Lists, numbered lists, task lists `- [ ]` / `- [x]` | Task boxes are drawn as ticked or empty boxes |
| Quotes | |
| Tables | Column alignment; wide tables scroll sideways |
| Code blocks | Colours for 28 languages (Swift, Kotlin, Python, JavaScript, TypeScript, Rust, Go, Java, C, C++, C#, SQL, YAML, JSON, Bash, CSS, HTML/XML, LaTeX and more). The fence name must be lower case: `python`, not `Python`. Copy button on each block. |
| Math | `$…$` inline, `$$…$$` display. `$5 and $10` stays text. A formula that cannot be drawn is shown as its source. |
| Footnotes | `[^1]` – click to jump and back |
| Callouts | `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]` |
| Collapsible sections | `<details><summary>…</summary>…</details>` |
| Front matter | The `---` block at the top, shown as a YAML box |
| Pictures | Local pictures up to 50 MB (beside a note opened from outside My folders: one Allow Folder… click, see [System](#system)). **Web pictures are never downloaded** – a box shows the description and the address instead. |
| Links | Web links, email, links between notes, heading links. Bare `https://…`, `www.…` and email addresses become links. |
| Mermaid diagrams | Drawn on your Mac, with no internet. A diagram it cannot draw is shown as its code. Quick Look, Compare and PDF export show the code block instead. |

Pictures of each kind of document: [Use cases](use-cases.md).

## Markdown it shows as plain text

These never crash the app and never damage the text around them. They are simply shown
as you typed them:

- `[[wiki links]]`
- `==highlight==`, `~sub~`, `^super^`
- `:emoji:` codes
- HTML (other than `<details>`)

---

## Privacy

- No accounts, no tracking, no analytics, no ads.
- The app makes **no network connections**. Mermaid diagrams are drawn on your Mac.
  In the sandbox, Mermaid's drawing engine needs a permission that allows a connection; the app
  still makes none (checked with `lsof` while diagrams are drawn).
- Web pictures in your notes are never fetched.
- Links open in your browser only when you click them.

---

## Settings

| Tab | Setting | Default |
|---|---|---|
| General | Open documents ready to write, not to read | Off |
| General | Open documents in: Tabs / New Windows / Follow System Settings | Tabs |
| General | Save automatically | Off |
| General | Language: System default, or one language for PilcrowMD only | System default |
| Appearance | Theme: Dark / Light | Dark |
| Appearance | Reading and code font: Classic / Book / Modern | Classic |
| Reader | Preview text size | 100% |
| Reader | Wrap long lines in code blocks | On |
| Editor | Edit text size | 100% |
| Editor | Line numbers | On |

---

## Keyboard shortcuts

| Action | Keys |
|---|---|
| New · New Tab · New Window | ⌘N · ⌘T · ⌥⌘N |
| Open · Close | ⌘O · ⌘W |
| Save · Save As | ⌘S · ⇧⌘S |
| Export as PDF | ⇧⌘E |
| Find · Find and Replace · Next · Previous | ⌘F · ⌥⌘F · ⌘G · ⇧⌘G |
| Read · Split · Edit | ⌥⌘1 · ⌥⌘2 · ⌥⌘3 |
| Sidebar · Contents | ⌃⌘S · ⌥⌘0 |
| Back (between notes) | ⌘[ |
| Text bigger · smaller · reset | ⌘+ · ⌘− · ⌘0 |
| Settings | ⌘, |

---

## System

- macOS 14 (Sonoma) or later.
- Tested on Apple Silicon. The download also contains an Intel build, which has not been tested.
- Signed and notarized by Apple. macOS asks once before the first open ([Install](../INSTALL.md)).
- Runs in Apple's App Sandbox (since 0.4). It reads and writes only the files and folders you open or add.
- Pictures beside a note opened from outside My folders need one click: Allow Folder…, then
  Allow. PilcrowMD remembers that folder after you quit.
- Opens `.md`, `.markdown` and `.txt` files.
