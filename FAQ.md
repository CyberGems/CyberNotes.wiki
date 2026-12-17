**English** · [Español](FAQ-es)

# Frequently Asked Questions

General questions about CyberNotes features, configuration, and troubleshooting.

---

## General

### What is CyberNotes?
CyberNotes is a privacy-focused desktop note-taking application with rich text, folders, tabs, and floating notes. It stores all data 100% locally in a SQLite database (better-sqlite3 with WAL), with no cloud, no accounts, and no tracking.

### Is CyberNotes free?
Yes. CyberNotes is free and open source under the GPL-3.0-only license. You can help keep it free [here](https://github.com/CyberGems/CyberNotes#%EF%B8%8F-donate).

### Where is my data stored?
All data is stored locally in `%APPDATA%\CyberNotes\`. No data is sent to external servers.

### Can I use CyberNotes offline?
Yes. CyberNotes works fully offline. Only auto-update checks require internet.

---

## Editing

### What editor does CyberNotes use?
CyberNotes uses TipTap (ProseMirror) for rich text editing with markdown shortcuts.

### Can I use markdown?
Yes. Type markdown shortcuts (`##`, `>`, `-`, etc.) for instant formatting.

### Does CyberNotes support images?
Yes. Insert images into notes. They are stored locally in `%APPDATA%\CyberNotes\images\`.

### Is there spell check?
Yes. Multi-language spell checking with a footer badge to switch dictionaries. See [Editing](Editing#spell-check).

### Does notes save automatically?
Yes. Autosave is enabled by default, and Ctrl+S saves manually. The editor footer and floating notes show the current save state and the time of the last successful save; hover or keyboard focus reveals its full date and time.

---

## Organization

### Can I organize notes into folders?
Yes. Create folders with custom names, icons, and colors. Drag notes between folders.

### How do I favorite notes?
Click the star icon or right-click → Toggle favorite. Starred notes appear in the Favorites filter.

### Can I search notes?
Yes. Full-text search across titles, previews, and content.

### Does CyberNotes support tabs?
Yes. Open multiple notes in tabs. Session restoration remembers open tabs.

---

## Security

### How do I set a master password?
Go to Settings → Security → pick an unlock method (password or 4 to 8 digit PIN). Your secret is hashed with bcrypt. Save the recovery code shown afterwards.

### Forgot master password
Click "Forgot your password?" on the lock screen and enter your recovery code to set a new secret. Without a configured code, access cannot be restored: export notes first if possible, otherwise the database must be reset.

### What is auto-lock?
Auto-lock secures your notes after a period of inactivity. Set the timeout in Settings → Security.

### What is the privacy shield?
The privacy shield hides note content when the app is minimized or hidden, preventing shoulder surfing.

### What are the lock key settings?
Settings → Lock keys can turn Caps Lock off after an adjustable period of keyboard inactivity in the editor. The title bar shows its state and countdown, and a dismissible notice confirms automatic shutoff. The same tab configures an on-screen toast for Caps Lock, Num Lock, Scroll Lock and Insert, the shared sound with its master switch, and a preview of every notified key. The toast pauses on hover, dismisses on click and can stay until closed.

---

## Customization

### What themes are available?
- CyberNotes (default)
- Gray
- Light

### Can I change the accent color?

Yes. **Settings → Appearance → Accent color** offers eleven colors, including the default **Original (cyan)**, the former original **Indigo** and **Silver**. The selection applies to CyberNotes and Light and is saved across restarts. Gray stays neutral and preserves your selection for the other themes. See [Accent Color](Customization#accent-color) for the full list.

### Can I use a custom background?
Yes. Set a custom wallpaper in Settings → Appearance.

### Can I adjust the glass effects?
Yes. Configure blur intensity (0–40px) and overlay opacity (0–95%).

### Is CyberNotes multilingual?
Yes. Full interface in English, Spanish, German, French, Italian and Portuguese (Brazil), with instant switching.

---

## Data

### Can I export notes?
Yes. Export as Markdown, HTML, or JSON backup. See [Backup](Backup).

### Can I import notes?
Yes. Import from JSON backup. A safety backup is created automatically before import. See [Backup](Backup).

### How do I backup my data?
Export to JSON for a full backup including all notes, folders, metadata, and images. CyberNotes can also create automatic backups on a schedule you choose: each copy is a single portable file with the database and images, kept in a folder of your choice with the last 1 to 7 copies. Restore any of them from Settings → Backup & Data. See [Backup](Backup) for all the options.

### Can I delete everything at once?
Yes. Settings → Backup & Data has a Danger Zone action that permanently deletes notes, folders, sticky notes, images, statistics, and settings, including the access password. Automatic backups are kept. This cannot be undone.

---

## Troubleshooting

### Windows shows a SmartScreen warning on install
Expected for new releases until Windows builds enough reputation for the file; see [Installation & Setup](Installation-and-Setup#windows-smartscreen): click **More info**, then **Run anyway**.

### Notes are not saving
- Check if autosave is enabled
- Try manual save (Ctrl+S)
- Verify disk space is available

### The hotkey doesn't work
- Check for conflicts with other apps
- Verify the hotkey in Settings → System
- Try a different key combination

### CyberNotes won't start
- Ensure Node.js dependencies are installed
- Try running as Administrator
- Check Windows Event Viewer for errors

### Spell check not working
- Verify language settings
- Check if spell check is enabled (footer badge)
- A newly enabled language needs internet once to download its dictionary

---

## Contributing

### How can I report a bug?
Open an issue on [GitHub Issues](https://github.com/CyberGems/CyberNotes/issues) with:
- CyberNotes version
- Windows version
- Steps to reproduce
- Expected vs actual behavior

### How can I contribute code?
1. Fork the repository
2. Create a feature branch
3. Submit a pull request
4. Describe your changes in the PR description

### How can I help with translations?
UI strings are in `src/languages.ts`. Submit a PR with your translation.

### How can I donate?
See the [Donate section](https://github.com/CyberGems/CyberNotes#%EF%B8%8F-donate) on the main README.
