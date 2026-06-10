# Clipboard Indicator Extension - Development Guide

This guide is designed for humans and AI assistants to quickly understand the custom clipboard preview features and how to rebuild, install, and reload the extension in GNOME Shell.

---

## 🛠️ Feature Summary: History Cycling Preview

We implemented a custom, real-time **On-Screen Display (OSD)** overlay that appears when cycling through the clipboard history (typically using the `Ctrl+F11` and `Ctrl+F12` hotkeys).

### Key Abstractions
- **OSD Element (`extension.js`)**: A custom `St.Label` (`this._historyLabel`) styled with the class `.ci-notification-label`.
- **Logic Functions**:
  - `_createHistoryLabel()`: Dynamically creates and adds the label to `global.stage`.
  - `_showHistoryLabel(text)`: Centers the label on the current monitor, applies a smooth Clutter fade-in animation, and schedules a fade-out after `1500ms`.
  - `_removeHistoryLabel()`: Clears active timeouts and removes the label from the stage on destroy.
- **Cycling Integration**: Updates in `_previousEntry()` and `_nextEntry()` to format and call `_showHistoryLabel` showing `[Index / Total]` and the truncated text.

### Visual Styling (`stylesheet.css`)
Styled under `.ci-notification-label` to provide a translucent, modern look:
```css
.ci-notification-label {
    font-weight: bold;
    color: #c4c4c4;
    background-color: rgba(30, 30, 30, 0.7);
    border: 1px solid rgba(255, 255, 255, 0.10);
    border-radius: 12px;
    font-size: 1.1em;
    padding: 12px 20px;
    width: 580px;
    text-align: center;
}
```

---

## 🔍 Feature Summary: Hover / Focus Menu Item Preview

To make it easy to read long, truncated clipboard entries in the dropdown menu, we implemented an automatic tooltip-style preview overlay when an item is hovered by the mouse or focused via keyboard arrows.

### Key Abstractions
- **Preview Box (`extension.js`)**: A `St.BoxLayout` (`this._hoverPreview`) containing a `St.Label` (`this._hoverPreviewLabel`) styled with the class `.ci-hover-preview`.
- **Logic Functions**:
  - `_createHoverPreview()`: Creates the overlay container, sets up line wrapping, and adds it to `Main.uiGroup`.
  - `_showHoverPreview(menuItem)`: Retrieves the entry's value, preserves newlines, caps text length at 2000 chars, calculates the absolute position of the hovered menu item, and places the preview panel horizontally adjacent to the menu (left/right depending on screen space).
  - `_hideHoverPreview()`: Eases the opacity to `0` and hides the panel.
  - `_destroyHoverPreview()`: Disposes of the actors on destruction.
- **Event Listeners**:
  - Toggles visibility on the `notify::hover` property of the item actor.
  - Toggles visibility on the `key-focus-in` and `key-focus-out` signals of the menu items.
  - Automatically hides the preview if the menu closes (`open-state-changed`).

### Visual Styling (`stylesheet.css`)
```css
.ci-hover-preview {
    background-color: rgba(25, 25, 25, 0.90);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-radius: 8px;
    padding: 10px 14px;
}

.ci-hover-preview-label {
    color: #e0e0e0;
    font-size: 0.95em;
    line-height: 1.3em;
}
```

---

## 🚀 Commands & Development Workflow

The extension source files are developed locally and copied to the local GNOME extensions directory.

### 1. Build & Install locally
Copies the updated files (`*.js`, `stylesheet.css`, translated locales, compiled schemas) into the GNOME extensions directory:
```bash
make install
```

### 2. Reloading After Changes (Crucial)

Depending on the files you modify, you must reload differently:

#### A. Stylesheet/CSS-only Changes (Instant Reload)
Stylesheets can be updated dynamically by disabling and re-enabling the extension:
```bash
make install && gnome-extensions disable clipboard-indicator@tudmotu.com && sleep 1 && gnome-extensions enable clipboard-indicator@tudmotu.com
```

#### B. JavaScript (`.js`) Changes (Wayland Cache Caveat)
⚠️ **Important**: Under Wayland sessions, GNOME Shell caches imported JavaScript ES Modules in memory. Disabling and re-enabling the extension **will not** reload your JavaScript code changes.
1. Run the install command:
   ```bash
   make install
   ```
2. **Log out** of your current desktop session and **log back in**. This forces GNOME Shell to reload all modules.

---

## 🔍 Debugging & Logs
To monitor extension status or errors during development, view the system journal logs:
```bash
journalctl /usr/bin/gnome-shell -f -o cat
```
