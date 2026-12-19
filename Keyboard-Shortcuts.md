**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

Complete reference guide for all CyberNotes keyboard shortcuts and navigation patterns.

---

**Window shortcuts use one modifier plus a key.** Two-modifier combinations are reserved for the global hotkeys that work from any app, apart from the ones you already know from Windows: **Ctrl+Shift+N** for a new folder, **Ctrl+Shift+Home** and **Ctrl+Shift+End** to select to the start or the end of a note, **Ctrl+Shift+Z** to redo, and **Shift+Tab** to outdent.

## Global Shortcuts

These system-wide shortcuts work regardless of which application currently has focus:

| Shortcut | Action | Configurable |
|---|---|---|
| `Alt+Shift+N` | Toggle CyberNotes window visibility (show or hide) | Yes (Settings → General) |
| `Alt+Shift+F` | Create new floating note | Yes (Settings → Floating Notes) |

### Customizing the Global Shortcut
1. Open **Settings** (gear icon in the sidebar or via the title bar menu).
2. Go to **General → Global window shortcut**.
3. Click the **Global window shortcut** field.
4. Press your desired key combination. It must include `Ctrl`, `Alt`, or `Win`; `Shift` alone is only accepted with non-printable keys (F1–F12, arrows, etc.). Held modifiers preview live while you press them.
5. The shortcut updates immediately. Use the restore button to go back to `Alt+Shift+N`, the clear button (or `Backspace`) to disable it, and `Esc` to cancel capture.

---

## Application & Workspace Shortcuts

Quickly manage notes, folders, and searches from anywhere within CyberNotes:

| Shortcut | Action | Description |
|---|---|---|
| `Ctrl+N` | New Note | Creates a new note in the current folder and immediately focuses the title field |
| `Ctrl+Shift+N` | New Folder | Opens the folder creation modal and focuses the folder name input |
| `Ctrl+D` | Duplicate Note | Duplicates the selected note in the note list (inside the editor, applies strikethrough) |
| `Ctrl+F` | Search Notes | Highlights and focuses the search input in the sidebar |
| `Alt+N` | Recent Notes | Opens or toggles the recent notes popover; arrows, `Home`/`End`, `Enter` and `Esc` work inside it |
| `Alt+B` | Lock App | Locks the application |
| `Ctrl+S` | Save Note | Manually saves the current note (useful when autosave is disabled) |
| `Alt+L` | Switch Layout | Cycles the note list view layout; works while the editor has focus |
| `Alt+I` | Toggle Sidebar | Collapses or expands the sidebar; works while the editor has focus |
| `Alt+O` | More Options Menu | Opens the title bar More options menu (arrows navigate, `Enter` confirms, `Esc` closes); works while the editor has focus |
| `F1` | About | Opens About |
| `Ctrl+/` | Shortcuts Sheet | Opens or closes the searchable keyboard shortcuts sheet |
| `Ctrl+,` | Settings | Opens Settings |
| `F3` | Find in Note | Opens the in-note search bar; `Enter` next match, `Shift+Enter` previous, `Esc` closes |
| `Alt+V` | Cycle Note Views | Cycles the note-list view. With the editor focused, `Alt+V` opens the video dialog instead |
| `Alt+E` | Emoji Picker | Opens the emoji selector |
| `Alt+P` / `Alt+K` / `Alt+X` / `Alt+W` | Export | Exports the current note as PDF / Markdown / plain text / HTML |
| `Alt+F4` | Close App | Closes CyberNotes, even when the window X is set to minimize to the tray |

### Shortcuts Sheet
The sheet groups every shortcut, filters by group, highlights matches, moves with the arrow keys, copies the highlighted shortcut with `Enter` or a click, and copies the filtered list with **Copy all**. Global window shortcuts show a **Customized** badge, their default chord and a **Reset shortcut** action; conflicting chords show a warning, and Settings rejects a global hotkey that collides with another action.

![Keyboard shortcuts sheet showing groups, filters and copy controls](images/wiki-shortcuts-modal-en.png)

---

## Note List Navigation

Effortlessly browse and manage your notes using only the keyboard:

| Shortcut | Action | Description |
|---|---|---|
| `↑` / `↓` | Navigate Notes | Moves selection up or down through notes with smooth automatic scrolling |
| `Home` | Jump to First Note | Instantly selects the first note at the top of the list |
| `End` | Jump to Last Note | Instantly selects the last note at the bottom of the list |
| `Enter` | Focus Editor | Moves cursor and keyboard focus directly into the editor body to start writing |
| `Delete` | Delete Note | Opens the confirmation prompt to safely delete the selected note |

> **Tip:** Clicking any note item with the mouse automatically focuses the note list container, enabling instant arrow key navigation right away.

---

## Editor Cursor & Line Navigation

Navigate through note text with precision:

| Shortcut | Target | Description |
|---|---|---|
| `Home` | Beginning of Line | Moves the cursor to the start of the current visual line |
| `End` | End of Line | Moves the cursor to the end of the current visual line |
| `Ctrl+Home` | Beginning of Note | Jumps directly to the very start of the note document |
| `Ctrl+End` | End of Note | Jumps directly to the very end of the note document |

---

## Editor Selection Shortcuts

Quickly highlight text ranges without reaching for the mouse:

| Shortcut | Target | Description |
|---|---|---|
| `Shift+Home` | Select to Line Start | Highlights text from the current cursor position to the start of the line |
| `Shift+End` | Select to Line End | Highlights text from the current cursor position to the end of the line |
| `Ctrl+Shift+Home` | Select to Note Start | Highlights all text from the cursor up to the beginning of the note |
| `Ctrl+Shift+End` | Select to Note End | Highlights all text from the cursor down to the end of the note |
| `Ctrl+A` | Select All | Selects all content inside the note editor |

---

## Rich Text Formatting & History

Format text and manage editing history inside the editor:

| Shortcut | Action | Description |
|---|---|---|
| `Ctrl+B` | Bold | Toggles bold formatting on the selected text |
| `Ctrl+I` | Italic | Toggles italic formatting on the selected text |
| `Ctrl+U` | Underline | Toggles underline formatting on the selected text |
| `Ctrl+H` | Highlight | Toggles highlight on the selected text |
| `Ctrl+D` | Strikethrough | Toggles strikethrough on the selected text |
| `Alt+C` | Code block | Toggles code block formatting |
| `Ctrl+1` / `Ctrl+2` | Headings 1–2 | Toggles heading level (also `Ctrl+Alt+1/2`) |
| `Ctrl+8` / `Ctrl+7` | Bullet / numbered list | Toggles lists |
| `Ctrl+Q` | Blockquote | Toggles quote block |
| `Ctrl+L` / `Ctrl+E` / `Ctrl+R` / `Ctrl+J` | Align left / center / right / justify | Paragraph alignment, Word style |
| `Ctrl+K` | Insert / Edit Link | Opens link dialog for the selected text |
| `Ctrl+G` | Insert Image | Opens the image picker |
| `Ctrl+T` | Insert Table | Opens table insert configuration |
| `Alt+V` | Insert Video | Opens the video embed dialog while the editor has focus |
| `Alt+M` | Character Map | Opens the special characters map while the editor has focus |
| `Alt+E` | Emoji Picker | Opens emoji selector modal |
| `Ctrl+Space` | Clear Formatting | Removes marks and block styles from the selection |
| `Shift+F3` | Cycle Case | Repeats through sentence case → lowercase → UPPERCASE → Capitalize Each Word → tOGGLE cASE |
| `Alt+F` / `Alt+T` | Font / size | Focuses the font family or size combo |
| `Tab` | Indent | Inserts indentation (tab or 4 spaces) |
| `Shift+Tab` | Outdent | Decreases indentation by removing leading tab or spaces |
| `Ctrl+Z` | Undo | Reverts the last change in the editor |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo | Reapplies the previously undone change |

---

## Focus & Modal Control

Fluidly move focus between different areas of the application:

| Shortcut | Action | Description |
|---|---|---|
| `Escape` | Return to Note List / Close | When typing in the editor, blurs the editor and returns focus to the note list; closes open modals or menus |
| `Enter` | Confirm / Enter Editor | Enters the editor from the note list; confirms dialogs and form submissions |

---

## Keyboard Flow Summary

CyberNotes is designed to support a 100% mouse-free workflow:

1. Press `Ctrl+N` to create a new note (the title input is automatically focused).
2. Type the title and press `Enter` to jump straight into the editor body.
3. Write content using standard shortcuts (`Tab`, `Ctrl+B`, `Ctrl+End`, etc.).
4. Press `Escape` to return focus to the note list.
5. Use `↑` and `↓` to browse notes, or `Delete` to remove an unwanted note.
6. Press `Enter` to jump back into the selected note and keep writing.
