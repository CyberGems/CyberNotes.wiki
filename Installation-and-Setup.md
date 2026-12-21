**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberNotes, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 4 GB |
| **Disk space** | ~200 MB |
| **Runtime** | None (Electron bundles all dependencies) |
| **Privileges** | Standard user |

## Installation Methods

### Installer (Recommended)
1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberNotes/releases/latest)
2. Run the `.exe` installer
3. Follow the setup wizard
4. Launch CyberNotes

### What the Installer Does
- Installs the application
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Offers to start with Windows

### Portable
1. Download the portable build from releases
2. Run directly, no installation needed
3. Settings stored in application folder

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberNotes installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On the first launch with a new profile, CyberNotes opens a welcome screen before any note is created:

1. Choose the interface language; the welcome notes are created in that language
2. Pick a theme, previewed live as you choose
3. Optionally set the name used in time-based greetings (you can skip it)
4. Choose **Get started** or **Skip** to complete setup and create the welcome notes, or close the app from the welcome screen to leave setup pending for the next launch

Existing libraries skip this screen. There is no menu entry to reopen it after setup.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | v18+ (LTS recommended) |
| **npm** | Latest |

### Setup

```powershell
# Clone the repository
git clone https://github.com/CyberGems/CyberNotes.git
cd CyberNotes

# Install dependencies
npm install

# Run in development mode
npm run dev
```

### Build for Production

```powershell
# Build Electron app with installer
npm run build:electron
```

### Build Outputs
| Output | Location |
|---|---|
| **NSIS Installer** | `release/CyberNotes_Setup_X.X.X.exe` |
| **Portable** | `release/CyberNotes_Portable_X.X.X.exe` |

---

## Auto-Start

CyberNotes can launch automatically when you sign in:

### Enable/Disable
- **Settings** → System → **Auto-start**
- Or: Windows Settings → Apps → Startup → Toggle CyberNotes

---

## Auto-Update

### How It Works
1. CyberNotes checks GitHub Releases on startup
2. Background check every 6 hours
3. Progress bar shows download status
4. Auto-download and restart when complete

### Update Settings
| Setting | Description |
|---|---|
| **Auto-check updates** | Enable/disable update checking |

### Manual Update
1. Go to Settings → System → **Check for Updates**
2. Or: Download the latest installer from releases

---

## System Tray

See [System Tray](System-Tray) for the full menu, the help flyout and the tray behaviour.

---

## Data Location

### Default Locations
| Data | Location |
|---|---|
| **Database** | `%APPDATA%\CyberNotes\cybernotes.db` |
| **Images** | `%APPDATA%\CyberNotes\images\` |
| **Settings** | SQLite settings table |

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberNotes → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- Auto-start entry

### What Is Kept
- Database and images (in `%APPDATA%\CyberNotes`)

> ⚠️ To remove all data, manually delete `%APPDATA%\CyberNotes` after uninstalling.
