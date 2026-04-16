# Paste - Clipboard History Manager for macOS

## Product Requirements Document

### Overview

Paste is a native macOS application that runs as a background service, automatically saving clipboard history and allowing users to recall and insert previous clipboard entries via a global keyboard shortcut.

### Problem Statement

macOS provides only a single clipboard slot. When users copy new content, the previous clipboard content is lost. Users frequently need to access previously copied text but have no native way to do so.

### Goals

- Automatically capture and persist all text copied to the system clipboard
- Provide instant recall of clipboard history via a global shortcut (`Ctrl + Shift + V`)
- Allow users to select and insert any historical clipboard entry at the current cursor position
- Run silently as a background service with minimal resource usage
- Launch automatically on system startup

### Non-Goals (Phase 1)

- Image or file clipboard support (planned for Phase 2)
- Cloud sync across devices
- Clipboard sharing with other users
- Rich text formatting preservation (store as plain text initially)

---

## User Experience

### Service Behavior

- The app runs as a **menu bar agent** (no Dock icon, no main window)
- A small icon in the macOS menu bar indicates the service is running
- Clicking the menu bar icon shows a dropdown with:
  - "Search History..." option
  - "Preferences..." option
  - "Clear History" option
  - "Quit Paste" option
- The app launches at login via a Login Item

### Copy Flow

1. User copies text anywhere on the system (`Cmd + C`, right-click > Copy, etc.)
2. Paste detects the clipboard change via polling or pasteboard observation
3. The text is saved to local storage with a timestamp
4. Duplicate consecutive entries are ignored (no saving the same text twice in a row)

### Recall Flow

1. User presses `Ctrl + Shift + V` from any application
2. A floating panel appears near the current cursor/focus position
3. The panel displays a scrollable list of recent clipboard entries, showing:
   - A preview of the text (first ~100 characters, single line)
   - Relative timestamp ("2 min ago", "1 hour ago", etc.)
4. User can:
   - **Click** an entry to paste it
   - **Arrow keys** to navigate, **Enter** to select
   - **Type** to filter/search through history
   - **Escape** to dismiss without pasting
5. The selected text is inserted at the current cursor position in the frontmost application
6. The panel dismisses after selection

### Paste Mechanism

When the user selects an entry:
1. The selected text is placed onto the system clipboard
2. A synthetic `Cmd + V` keystroke is sent to the frontmost application
3. This ensures compatibility with all applications that support standard paste

---

## Technical Architecture

### Platform & Language

- **Language:** Swift
- **UI Framework:** AppKit (for menu bar agent and floating panel)
- **Minimum macOS version:** 13.0 (Ventura)
- **Distribution:** Direct download (DMG) initially; Mac App Store later

### Components

#### 1. Clipboard Monitor

- Uses `NSPasteboard.general` with a polling timer (every 0.5s) to detect changes
- Compares `changeCount` to detect new clipboard content
- Extracts `NSPasteboard.PasteboardType.string` content
- Sends new entries to the Storage Manager

#### 2. Storage Manager

- **Storage engine:** SQLite via Swift's native SQLite3 or GRDB library
- **Database location:** `~/Library/Application Support/Paste/clipboard.db`
- **Schema:**

```sql
CREATE TABLE clipboard_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    content TEXT NOT NULL,
    content_hash TEXT NOT NULL,
    char_count INTEGER NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_created_at ON clipboard_entries(created_at DESC);
CREATE INDEX idx_content_hash ON clipboard_entries(content_hash);
```

- Deduplication: hash the content (SHA-256) and skip if the most recent entry has the same hash
- Retention policy: keep last 1,000 entries by default (configurable)
- Max entry size: 1 MB of text (configurable)

#### 3. Global Shortcut Handler

- Register `Ctrl + Shift + V` as a global hotkey using `CGEvent` tap or the `HotKey` Swift package
- Requires **Accessibility permissions** (prompt user on first launch)
- When triggered, activates the History Panel

#### 4. History Panel (Floating Window)

- `NSPanel` with `.floating` level, non-activating (doesn't steal focus from current app)
- Styled as a modern macOS popover/HUD
- Components:
  - Search/filter text field at the top
  - Scrollable list of clipboard entries
  - Each row: text preview (truncated), timestamp
- Keyboard navigation: arrow keys, Enter to select, Escape to dismiss
- Click to select
- Search filters entries in real-time (case-insensitive substring match)

#### 5. Paste Executor

- Sets `NSPasteboard.general` content to the selected entry
- Uses `CGEvent` to simulate `Cmd + V` keypress in the frontmost application
- Restores the original clipboard content after a short delay (optional, configurable)

### Permissions Required

| Permission | Purpose | Prompt Timing |
|---|---|---|
| Accessibility | Global shortcut capture & synthetic keystrokes | First launch |
| Login Item | Launch at startup | Preferences toggle |

### Resource Constraints

- **Memory:** < 30 MB resident memory
- **CPU:** < 1% average CPU usage
- **Disk:** Database grows ~1 MB per 1,000 text entries (typical)
- **Startup time:** < 1 second to begin monitoring

---

## Preferences

| Setting | Default | Description |
|---|---|---|
| Launch at login | On | Start Paste when macOS boots |
| History limit | 1,000 entries | Max entries before oldest are pruned |
| Max entry size | 1 MB | Skip clipboard content larger than this |
| Shortcut key | Ctrl+Shift+V | Global recall shortcut (customizable) |
| Restore clipboard | Off | Restore previous clipboard after pasting from history |
| Show in menu bar | On | Display status icon in menu bar |

Preferences stored in `UserDefaults` with suite name `com.paste.app`.

---

## Data Privacy & Security

- All data stored locally only; no network requests
- Database file permissions set to user-read/write only (0600)
- "Clear History" permanently deletes all entries
- Sensitive app detection: optionally skip capture when password managers or banking apps are frontmost (Phase 2)
- No analytics or telemetry

---

## Phase 2 Roadmap

- **Image support:** Store images as files in `~/Library/Application Support/Paste/media/`, reference in DB
- **Rich text support:** Preserve HTML/RTF formatting
- **File reference support:** Store file paths for copied files
- **Pinned entries:** Favorite frequently-used snippets
- **Sensitive app exclusion:** Configurable list of apps to ignore
- **Snippet templates:** User-defined text templates with variables
- **iCloud sync:** Optional sync across user's devices
- **Quick actions:** Paste as plain text, paste with transformation (uppercase, trim, etc.)

---

## Success Metrics

- Clipboard changes captured with < 1 second latency
- History panel appears within 200ms of shortcut press
- Zero missed clipboard events during normal usage
- App runs continuously without memory leaks over 7+ days

---

## Project Structure

```
Paste/
├── Paste.xcodeproj
├── Paste/
│   ├── App/
│   │   ├── PasteApp.swift              # App entry point, menu bar setup
│   │   └── AppDelegate.swift           # Lifecycle, login item, permissions
│   ├── Services/
│   │   ├── ClipboardMonitor.swift      # Pasteboard polling & change detection
│   │   ├── StorageManager.swift        # SQLite CRUD operations
│   │   ├── HotkeyManager.swift         # Global shortcut registration
│   │   └── PasteExecutor.swift         # Clipboard set + synthetic Cmd+V
│   ├── Views/
│   │   ├── HistoryPanel.swift          # Floating panel window
│   │   ├── HistoryListView.swift       # Scrollable entry list
│   │   └── ClipboardEntryRow.swift     # Single row in the list
│   ├── Models/
│   │   └── ClipboardEntry.swift        # Data model
│   ├── Storage/
│   │   └── Database.swift              # SQLite connection & migrations
│   └── Resources/
│       └── Assets.xcassets             # Menu bar icon, app icon
├── PasteTests/
└── README.md
```
