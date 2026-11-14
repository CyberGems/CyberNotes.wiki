**English** · [Español](Settings-es)

# Settings

CyberNotes provides extensive configuration options accessible through the Settings modal.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Theme** | CyberNotes, Gray, Light |
| **Color intensity** | 0–100% |
| **Language** | English / Spanish |
| **Greeting name** | Name used in time-based greetings |
| **Custom background** | Background image path |
| **Glass blur** | 0–40 px |
| **Overlay opacity** | 0–95% |
| **Autosave** | Enable/disable autosave |
| **Auto-check updates** | Check for updates on startup |
| **Remember last note** | Restore last opened note |
| **Suite recommendations** | About strip and tray menu entry |

### Quick Settings
Open **More → Quick Settings** in the title bar for common editor controls:

| Control | Description |
|---|---|
| **Minimap** | Show or hide the document overview |
| **Line counter** | Show the total line count in the status bar |
| **Line gutter** | Show or hide line numbers beside the editor |
| **Keyboard indicators** | Show CAPS, NUM and INS states in the footer |
| **Word count** | Show the word count in the status bar |
| **Floating toolbar** | Show or hide the toolbar that appears with selected text |


---

### Security
| Setting | Description |
|---|---|
| **Unlock method** | Password or 4 to 8 digit PIN |
| **Master password** | Set/change secret (current required) |
| **Recovery code** | One-time code, hint, regenerate |
| **Auto-lock timeout** | 1 min to 24 hours (0=disabled) |
| **Privacy shield** | Screen shield when hidden |

---

### Editor
| Setting | Description |
|---|---|
| **Editor typography** | Base font of the editor |
| **Floating toolbar** | Mini toolbar on text selection (default on) |
| **Toolbar buttons** | Choose visible buttons; hidden ones live in the More menu |
| **Keyboard indicators** | Show CAPS, NUM and INS status indicators in the editor footer |

---

### Floating Notes
| Setting | Description |
|---|---|
| **Global shortcut** | Configurable global hotkey (default: `Alt+Shift+F`) to create a floating note anywhere |
| **Default color** | Choose from 10 colors (including Cyber Red) or Random for new floating notes |
| **Default opacity** | Window opacity for newly spawned notes (20%–100%) |
| **Pin by default** | Keep new floating notes always on top |
| **Default zoom** | Initial zoom level (70%–150%) |
| **Default window size** | Compact (240×260), Normal (280×320), Wide (360×300), or Large (420×460) |
| **Restore on startup** | Automatically reload open floating notes when CyberNotes launches |
| **Taskbar visibility** | Hide floating notes from the Windows taskbar |

---

### Statistics
| Setting | Description |
|---|---|
| **Count statistics** | Local opens and active days (default on) |
| **Show statistics** | Calculate on demand |
| **Reset statistics** | Delete history with confirmation |

---

### Caps Lock
| Setting | Description |
|---|---|
| **Auto-unlock on inactivity** | Turns Caps Lock off after keyboard inactivity in the editor; choose a delay from 5 seconds to 24 hours |
| **Title-bar status** | Shows the active state and countdown/progress; a dismissible notice appears after automatic shutoff |
| **Sound preset** | Off, Click, Beep, Chime, Glitch |
| **Sound scope** | App-only or Global |

---

### System
| Setting | Description |
|---|---|
| **Toggle hotkey** | Global shortcut (default: Alt+Shift+N, with restore and validation; see Keyboard Shortcuts) |
| **Close to tray** | Close button minimizes to tray |
| **Minimize to tray** | Minimize button hides to tray |
| **Auto-start** | Launch with Windows |
| **Window bounds** | Saved position/size |
| **Open note IDs** | Session restore tabs |

---

## Data Management

### Export
Export your notes:
| Format | Description |
|---|---|
| **Markdown** | Plain text with markdown formatting |
| **HTML** | Styled HTML document |
| **JSON** | Full backup with all metadata |

### Import
Restore from backup:
1. Go to Settings → Backup & Data → **Import**
2. Select JSON backup file
3. Automatic safety backup created before import
4. Notes are restored

### Export Location
- Choose any save location
- Backup includes all folders and notes
- Images included in JSON backup

### Automatic Backups
Scheduled copies created in the background (Settings → Backup & Data):

| Setting | Options |
|---|---|
| **Automatic backup** | On by default |
| **Frequency** | Every 6 hours, 12 hours, daily (default) or weekly |
| **Copies kept** | 1, 3 (default), 5 or 7; the oldest ones are deleted automatically |
| **Backups folder** | Any folder (default: inside the CyberNotes data folder) |

- Each backup is a single portable JSON file that carries the database and the images together
- Use **Back up now** to create a copy immediately and **Restore…** to recover a backup from inside the app

---

## Database

### Storage
- better-sqlite3 (SQLite with WAL journaling)
- Single database file: `cybernotes.db`
- Location: `%APPDATA%\CyberNotes\`

### Performance
- WAL journaling persists every write automatically (no manual flush)
- Minimizes disk I/O
- Lightweight list queries (no content HTML)
- Full content loaded only on open

### Images
- Stored in `%APPDATA%\CyberNotes\images\`
- Referenced in note content
- Thumbnail extraction from first image

---

## Reset

### Factory Reset
Reset all settings to defaults:
1. Go to Settings → System
2. Click **Factory Reset**
3. Confirm the reset

> ⚠️ This clears all settings. Notes are preserved unless explicitly deleted.

---

## Danger Zone

### Delete All Data
Permanently delete all data (Settings → Backup & Data → Danger Zone):
1. Click **Delete all**
2. Confirm the warning dialog

> ⚠️ Deletes notes, folders, sticky notes, images, statistics, and settings, including the access password. Automatic backups are kept. This cannot be undone.
