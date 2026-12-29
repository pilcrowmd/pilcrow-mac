# Your files are safe

PilcrowMD opens your files and writes them back. It does not upload anything, and does
not change what you wrote unless you edit it. With File history turned on (Settings › History),
it keeps copies of earlier versions of notes in My folders, on your Mac only, in a folder you
choose. It is off until you choose one. This page lists
every rule the app follows when it saves, in plain words, so you can check them.

---

## The rules

| Rule | What it means for you |
|---|---|
| **Nothing is written unless you edited** | Opening, reading, scrolling and pressing ⌘S on an unchanged file write nothing. The file's date does not change. |
| **A save is all-or-nothing** | The new text is written to a separate file first, flushed to disk, then swapped in. A crash or power cut leaves either the old file or the new one, never half of each. |
| **An interrupted save is finished** | If the app stops in the middle of a save, it completes that save the next time it starts. |
| **Another app's changes are never overwritten silently** | If the file changed on disk since you opened it, saving asks first: Save As… / Overwrite / Cancel. This covers ⌘S, closing, quitting, and leaving a note through a link or Back. |
| **Cancel means nothing is written** | In every save box, Cancel leaves the file on disk exactly as it was. |
| **Your bytes stay yours** | A file that starts with a byte-order mark (BOM) keeps it. A file without one never gets one. Windows (CRLF) and Mac/Linux (LF) line endings are kept. |
| **No autosave** | The app writes your file only when you save. After a crash it offers to restore your unsaved edits. |
| **No network** | The app makes no network connections. Mermaid diagrams are drawn on your Mac. In the sandbox, Mermaid's drawing engine needs a permission that allows a connection; the app still makes none (checked with `lsof` while diagrams are drawn). |

---

## What happens when you save – step by step

1. You press ⌘S (or close, quit, or leave the note and choose Save).
2. If you made no edits, nothing happens.
3. PilcrowMD checks the file on disk: its date and size, and then its contents. If another
   app changed it since the app last read or wrote it, you get the box:
   **Save As… / Overwrite / Cancel**.
4. The text is written to a staging file in the app's own folder and flushed to disk.
5. A copy is placed next to your file and swapped in with one system call.
6. The status line shows *"Saved name.md"*.

![When another app changed the file, saving asks first](../images/overwrite-box.png)

---

## What we tested

Every rule above was checked on the beta build, on a real Mac, by looking at the file on
disk (its bytes and its date) after each step:

| Test | Result |
|---|---|
| Another app saves while you have unsaved edits, then ⌘S → Cancel | File unchanged, same date |
| Same, then close → Save → Cancel | File unchanged, window stays open |
| Same, then Overwrite | Your text written, window closes |
| Same, leaving the note through a link or Back → Save → Cancel | File unchanged |
| ⌘S on an unedited file | Nothing written, same date |
| Edit and save a file with a BOM and Windows line endings | BOM and CRLF kept, only the edited word changed |
| Edit and save a plain file | No BOM added, LF kept |

The app also runs about 700 automated tests before every build, including tests written to
fail if any of these rules break.

---

## Limits you should know

These are not hidden. They are also listed under [Known issues](../README.md#known-issues-in-this-beta).

- **No autosave.** Save often. After a crash, PilcrowMD offers to restore your unsaved edits
  (crash recovery, since 0.2).
- **Mixed line endings become uniform** when you edit and save a file that mixes CRLF and LF.
- **A lone carriage return (CR) inside a line becomes a line break** when you save.
- **Hard links break on save.** Other hard-linked names keep the old text.
- **Only UTF-8 files open.** Other encodings are refused with a general error message.
- **"Changed" marks go by date or size.** A tool that rewrites a file keeping the exact same
  date and size is not marked as changed. Before saving, PilcrowMD does check the contents.
- **Files over 50 MB are not opened.** The message does not yet give the reason.
- **No file locking.** Two apps can still write the same file. PilcrowMD only promises it
  will not overwrite the other app's work without asking you.

---

## Where the app keeps its own data

Since 0.4 the app runs in Apple's App Sandbox, so all of its own data is in one folder,
`~/Library/Containers/com.pilcrowmd.mac/`:

| What | Where, inside that folder |
|---|---|
| Settings, Recent, My folders | `Data/Library/Preferences/com.pilcrowmd.mac.plist` |
| Recovery copies of unsaved edits, reading positions | `Data/Library/Application Support/com.pilcrowmd.mac/` |
| N/U marks for added folders | `Data/Library/Application Support/PilcrowMac/NoteMarks/` |
| Staging files for saves in progress | `Data/Library/Application Support/PilcrowMac/PendingSaves/` |

File history copies are not in that folder. They are in the folder you chose (Settings ›
History, Show in Finder), for example Documents › PilcrowMD History. If you upgraded from 0.4.1
and did not choose a folder, the old copies stay where they were, in
`Data/Library/Application Support/com.pilcrowmd.mac/History/` inside the folder above.

Apart from those History copies, all of the app's own data is in the folder above. To remove
it, delete the app from Applications and delete that folder. This does not remove your History
folder; delete it yourself if you no longer want the copies.

0.3.x kept the same data in `~/Library/Preferences/` and `~/Library/Application Support/`; the
first open of 0.4 moves it into the container.
