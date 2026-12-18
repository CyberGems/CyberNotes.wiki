**English** · [Español](System-Tray-es)

# System Tray

CyberNotes stays in the notification area. The tray icon opens a custom HTML popup that is DPI-aware and positioned next to the icon, in the app language and theme.

---

## Main Card

| Item | Action |
|---|---|
| **Header** | CyberNotes icon and `CyberNotes v<version>`. |
| **Show / Hide** | Shows or hides the notes window. The configured shortcut is shown next to it. |
| **Show / Hide sticky notes** | Only appears while at least one sticky note exists. Toggles the sticky notes, with their own shortcut shown next to the row. |
| **New floating note** | Creates a sticky note and shows it. |
| **Lock** | Appears when an app password is configured. Locks the app immediately. |
| **Settings** | Opens CyberNotes settings. |
| **Help** | Opens the help flyout described below. |
| **More from CyberGems** | Opens the suite flyout. Only shown when the suite list has apps to offer. |
| **Exit** | Closes CyberNotes. |

---

## Help

| Item | Action |
|---|---|
| **Keep visible in the system tray** | Opens the tray pin guidance with a shortcut to the Windows taskbar-icon settings. |
| **Keyboard shortcuts** | Restores CyberNotes and opens the searchable keyboard shortcuts sheet. |
| **Set password...** | Opens the app password setup. |
| **Online documentation** | Opens the CyberNotes wiki. |
| **FAQ** | Opens the wiki FAQ. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About CyberNotes...** | Opens the About dialog. |
| **Check for updates** | Looks for a new release on demand. |

---

## Hide to Tray and Security

- **Minimize to tray** and **Close to tray** both hide the window instead of ending the app; they are configured in Settings.
- Hiding to the tray counts as leaving the app, so the privacy shield activates when it is enabled. See [Security](Security).
- The menu is dismissed by clicking outside it; the popup uses the same theme tokens as the main window.

---

## Related Settings

- The icon tooltip shows the toggle hotkey, for example `CyberNotes · Alt+Shift+N`, or just `CyberNotes` when the hotkey is disabled. The version stays in the menu header, never in the tooltip.
- **Toggle hotkey** (default `Alt+Shift+N`) shows or hides CyberNotes. See [Keyboard Shortcuts](Keyboard-Shortcuts).
- **Auto-start** launches the app with Windows.
- **Suite recommendations** control the About strip and the tray menu entry. See [Settings](Settings).
