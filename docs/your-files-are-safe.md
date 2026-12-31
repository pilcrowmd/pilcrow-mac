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
| **Nothing is written unless you edited** | Opening, reading, scrolling and pressing ⌘S on an unchanged file write nothing. The file's date does not change. The one exception is your own choice: Overwrite writes the text you see. |
| **A save is all-or-nothing** | The new text is written to a separate file first, flushed to disk, then swapped in. A crash or power cut leaves either the old file or the new one, never half of each. |
| **An interrupted save is finished** | If the app stops in the middle of a save, it completes that save the next time it starts, but only if the file has not changed since. If it has, the file is left alone, and text that exists nowhere else is offered to you. |
| **Another app's changes are never overwritten silently** | If the file changed on disk since you opened it, saving asks first: Save As… / Overwrite / Cancel. This covers ⌘S, closing, quitting, and leaving a note through a link or Back. If the file changes again while the question is open, it asks again. |
| **Cancel means nothing is written** | In every save box, Cancel leaves the file on disk exactly as it was. |
| **Your bytes stay yours** | A file that starts with a byte-order mark (BOM) keeps it. A file without one never gets one. Windows (CRLF) and Mac/Linux (LF) line endings are kept. |
| **Autosave is your choice** | Off by default. With Save automatically on (Settings › General), PilcrowMD saves about 2 seconds after you stop typing, and when you leave the note, close it or quit, and never over another app's change. After a crash it offers to restore your unsaved edits. |
| **No network** | The app makes no network connections. Mermaid diagrams are drawn on your Mac. In the sandbox, Mermaid's drawing engine needs a permission that allows a connection; the app still makes none (checked with `lsof` while diagrams are drawn). |

---

## What happens when you save – step by step

1. You press ⌘S (or close, quit, or leave the note and choose Save), or Save automatically
   does it.
2. If your text is what the file already has, nothing is written.
3. PilcrowMD checks the file on disk: its date and size, and then its contents. If another
   app changed it since the app last read or wrote it, you get the box:
   **Save As… / Overwrite / Cancel**.
4. The text is written to a staging file in the app's own folder and flushed to disk.
5. A copy is placed next to your file and swapped in with one system call.
6. The line at the bottom shows *"Saved name.md at 14:05:12"*. Until then it says
   *"Edited, not saved yet"*.

A new note is asked for a name first, and gets `.md` if you type no ending. Closing and
quitting ask about saving exactly when the text differs from the file.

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

The app also runs about 1,700 automated tests before every build, including tests written to
fail if any of these rules break.

---

## Limits you should know

These are not hidden. They are also listed under [Known issues](../README.md#known-issues-in-this-beta).

- **Autosave is off by default.** Turn on Save automatically in Settings › General. After a
  crash, PilcrowMD offers to restore your unsaved edits (crash recovery, since 0.2).
- **Mixed line endings become uniform** when you edit and save a file that mixes CRLF and LF.
  With Save automatically on, such a file waits for your first ⌘S.
- **A lone carriage return (CR) inside a line becomes a line break** when you save.
- **Hard links break on save.** Other hard-linked names keep the old text.
- **Only UTF-8 files open.** Other encodings are refused, and the message says why.
- **"Changed" marks go by date or size.** A tool that rewrites a file keeping the exact same
  date and size is not marked as changed. Before saving, PilcrowMD does check the contents.
- **Files over 50 MB are not opened.** The message says why.
- **No file locking.** Two apps can still write the same file. PilcrowMD only promises it
  will not overwrite the other app's work without asking you.

---

## Where the app keeps its own data

Since 0.4 the app runs in Apple's App Sandbox, so all of its own data is in one folder,
`~/Library/Containers/com.pilcrowmd.mac/`:

| What | Where, inside that folder |
|---|---|
| Settings, Favorites, Recent, My folders | `Data/Library/Preferences/com.pilcrowmd.mac.plist` |
| Recovery copies of unsaved edits, reading positions | `Data/Library/Application Support/com.pilcrowmd.mac/` |
| N/U marks for added folders | `Data/Library/Application Support/PilcrowMac/NoteMarks/` |
| Staging files for saves in progress | `Data/Library/Application Support/PilcrowMac/PendingSaves/` |

File history copies are not in that folder. They are in the folder you chose (Settings ›
History, Show in Finder), for example Documents › PilcrowMD History. If you upgraded from 0.4.1
and did not choose a folder, the old copies stay where they were, in
`Data/Library/Application Support/com.pilcrowmd.mac/History/` inside the folder above. Settings ›
History shows them, and you can move them to your folder or delete them.

Apart from those History copies, all of the app's own data is in the folder above. To remove
it, delete the app from Applications and delete that folder. This does not remove your History
folder; delete it yourself if you no longer want the copies.

0.3.x kept the same data in `~/Library/Preferences/` and `~/Library/Application Support/`; the
first open of 0.4 moves it into the container.
