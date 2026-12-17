**English** · [Español](Security-es)

# Security

CyberNotes includes robust security features: PIN or password unlock, offline recovery codes, auto-lock, privacy shield, and the lock keys manager.

---

## Unlock Method (Password or PIN)

### Choosing a Method
1. Go to Settings → Security
2. Pick **Unlock method**: Password or PIN (4 to 8 digits)
3. Enter and confirm the new secret (current one required to change it)
4. Secrets are hashed with bcrypt before storage; reuse of the current secret is rejected

### Recovery Code
Each lock secret should have a one-time recovery code:
1. After saving a password or PIN with no code configured, a dialog shows the generated code
2. Copy it somewhere safe **away from this computer** and confirm to continue
3. Regenerate anytime from Settings → Security (old code stops working)
4. Optional hint field, shown on the lock screen
5. Forgot flow on the lock screen: enter the code, set a new secret; the code is single use and is replaced in the same step, and the new code is shown before unlocking
6. After five wrong attempts within ten minutes, each further failure waits 30 seconds, doubling with repeated lockouts up to 30 minutes; the same throttle applies to password and recovery attempts
7. Changing or removing the password revalidates the current secret inside the main process

### Password Hashing
- bcryptjs (pure JavaScript)
- Salted hashing
- No plaintext storage

### Lock Screen
When locked:
- Password required to unlock
- Notes are inaccessible
- Timer shows time since lock

---

## Auto-Lock

### Configuration
Automatically lock after inactivity:
| Setting | Range |
|---|---|
| **Timeout** | 1 minute to 24 hours |
| **Disabled** | 0 (auto-lock off) |

### How It Works
1. No keyboard/mouse activity detected
2. Countdown reaches timeout
3. Lock screen appears
4. Password required to continue

### Use Case
- Step away from computer
- Prevent unauthorized access
- Shared or public environments

---

## Privacy Shield

### What It Does
When the app is hidden or minimized:
- Screen shield activates
- Prevents shoulder surfing
- Hides note content from view

### When It Activates
| Trigger | Action |
|---|---|
| **Minimize** | Shield activates |
| **Hide to tray** | Shield activates |
| **Switch to another app** | Shield activates |

---

## Lock Keys Manager

### What It Does
Monitors Caps Lock, Num Lock, Scroll Lock and Insert, and can:
- Turn Caps Lock off after a configurable keyboard-idle period (5 seconds to 24 hours)
- Show the active state and countdown/progress in the title bar
- Display a dismissible notice after automatic shutoff
- Show an on-screen toast when a notified key changes, with a per-monitor anchor, opacity, timed or persistent duration, hover pause, click to dismiss, a hover close button and automatic hiding while a fullscreen window is active
- Play a shared sound notification for every notified key

### Sound Presets
| Preset | Description |
|---|---|
| **Click** | Mechanical click |
| **Beep** | Cyber-beep |
| **Chime** | Digital chime |
| **Glitch** | Glitch blip |

A master **Play lock key sound** switch mutes every lock-key sound without losing the chosen preset. The preset and scope follow the notified keys selected in Settings → Lock keys.

### Sound Scope
| Scope | Description |
|---|---|
| **App** | Sound only when CyberNotes is focused |
| **Global** | Sound anytime a notified key changes |

### Audio Technology
- Web Audio API synthesizer
- Zero external files required
- Pure JavaScript audio generation

---

## Data Encryption

### Storage
- SQLite database (better-sqlite3) stored locally
- Images in local app data
- No cloud transmission of your notes
- Automatic update checks contact GitHub; no notes or settings are sent

### What Stays Local
| Data | Location |
|---|---|
| **Database** | `%APPDATA%\CyberNotes\cybernotes.db` |
| **Images** | `%APPDATA%\CyberNotes\images\` |
| **Settings** | SQLite settings table |
| **Password hash** | SQLite settings table |

### Privacy policy

The full per-app statement, including the list of automatic connections and how to disable them, is in [PRIVACY.md](https://github.com/CyberGems/CyberNotes/blob/main/PRIVACY.md). The suite-wide statement is at [cybergems.org/privacy](https://cybergems.org/privacy).

