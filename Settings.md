**English** · [Español](Settings-es)

# Settings

CyberNotes groups its options in six tabs of the Settings modal: `GENERAL`, `APPEARANCE`, `FLOATING NOTES`, `SECURITY`, `BACKUP & DATA` and `STATISTICS`.

---

## GENERAL

| Setting | Description |
|---|---|
| **Interface Language** | English, Español, Deutsch, Français, Italiano or Português (Brasil); applied immediately |
| **Greeting name** | Name used in CyberNotes greetings (`Your name`) |
| **Close to system tray** | Pressing X keeps the app running in the tray |
| **Minimize to system tray** | Minimizing hides the window from the taskbar |
| **Keep visible in the system tray** | Keeps the tray icon visible (hides it when off) |
| **Suite recommendations** | About strip and tray menu entry |
| **Start with Windows (minimized)** | Opens in the tray when Windows starts |
| **Global window shortcut** | Show/hide hotkey (default `Alt+Shift+N`), with restore and clear |
| **Restore latest tabs session** | Reopens all tabs and the active note from the last session |
| **Autosave** | Saves while you type; when off, use the Save button |
| **Auto-unlock Caps Lock on inactivity** | Turns Caps Lock off after a configurable keyboard inactivity period, with **Inactivity timeout**, **Caps Lock Sound** (Muted, Mechanical Click, Cyber-Beep Chirp, Digital Chime, Glitch Blip), **Preview** and **Sound Scope** (only inside the app or global) |
| **Dismissed warnings** | Count of dismissed notices with **Restore warnings** |
| **Personal dictionary** | Words added to the spell checker |

## APPEARANCE

| Setting | Description |
|---|---|
| **Theme** | CyberNotes, Gray, Light |
| **Accent color** | Original (cyan), Indigo, Pink, Green, Orange, Violet, Blue, Red, Mint, Amber. Applies to CyberNotes and Light; Gray stays neutral. Saved across restarts. |
| **Color Intensity** | 0–100 % for themes with colour (not applicable to Gray or Light) |
| **Custom Background** | Background image with **Change image** |
| **Glass Blur Effect** | 0–40 px |
| **Overlay Opacity** | 0–95 % |
| **Tab Width** | Normal or Wide (+30 %) |
| **Show line counter** | Current line and column |
| **Line numbers (gutter)** | Numbering on the left |
| **Wrapped line guides** | Marks wrapped continuation rows in the gutter |
| **Minimap** | Document overview |
| **Word counter** | Words, characters and reading time in the status bar |
| **Keyboard indicators** | CAPS, NUM and INS in the editor footer |
| **Floating text toolbar** | Mini toolbar on text selection |
| **Image toolbar** | Alignment and size controls for selected images |
| **Table toolbar** | Row, column and header controls |
| **Toolbar** | Choose visible buttons; hidden ones move to the More menu, with **Show all** |
| **Editor Typography** | Base font of the editor |

### Quick Settings
Open **More → Quick Settings** in the title bar for the common editor toggles (minimap, line counter, gutter, keyboard indicators, word count and floating toolbar).

---

## FLOATING NOTES

| Setting | Description |
|---|---|
| **Restore floating notes on startup** | Reopens the desktop notes that were active on close |
| **Floating notes as desktop widgets** | Hides floating notes from the taskbar |
| **Floating notes session lock action** | **Hide while locked** or **Keep visible with an opaque, blurred layer** |
| **Global floating notes shortcut** | Hotkey to create a floating note (default `Alt+Shift+F`), with restore and clear |
| **Default note color** | A fixed colour or **Random (Random)** |
| **Default opacity** | Window opacity for new notes |
| **Pin by default** | New notes stay always on top |
| **Default zoom** | Initial zoom level |
| **Default window size** | Compact (280 × 300), Standard (320 × 360) or Large (400 × 450) |

---

## SECURITY

| Setting | Description |
|---|---|
| **Unlock method** | Password or PIN (4 to 8 digits) |
| **Password** | Current and new secret with confirmation; **Save password** / **Save PIN**, **Delete password** and **Lock now** |
| **Recovery code** | **Generate recovery code** / **Regenerate code**, plus an optional hint shown at login |
| **Auto-lock on inactivity** | Never, 1, 5, 15, 30 minutes, 1, 2, 4, 8, 12 or 24 hours |
| **Access log** | History of locks and unlocks |
| **Privacy shield** | Screen shield while the app is hidden |

---

## BACKUP & DATA

| Setting | Description |
|---|---|
| **Backups** | Automatic copies with **Frequency** (every 6 or 12 hours, daily or weekly), **Copies kept**, **Last backup**, **Back up now**, **Restore…** and **Backups folder** (default or custom, **Open folder**, **Change…**, **Use default**) |
| **Local Storage** | Application data folder and database size, with **Open folder** |
| **Danger Zone** | **Reset to factory defaults** (settings only) and **Delete all data** (notes, folders, floating notes, images, statistics and password; automatic backups are kept) |

---

## STATISTICS

| Setting | Description |
|---|---|
| **Count statistics** | Local opens and active days (on by default) |
| **Show statistics** | Cards for Created, Words, Folders, Floating, Images, Streak, Unlocks, Average and New (7 days), calculated on demand |
| **Reset statistics** | Deletes the usage history after confirmation |

---

## Database

- better-sqlite3 (SQLite with WAL journaling)
- Single database file `cybernotes.db` in `%APPDATA%\CyberNotes\`
- WAL persists every write automatically; list queries omit content HTML and full content loads only when a note is opened
- Images live in `%APPDATA%\CyberNotes\images\` and the first image is used as thumbnail

Export, import and backup retention are documented in [Backup](Backup).
