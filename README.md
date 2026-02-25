# 🌌 Clean IDE Setup 

![VS Code](https://img.shields.io/badge/VS%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Antigravity](https://img.shields.io/badge/Antigravity-1A1A1A.svg?style=for-the-badge&logo=google&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000.svg?style=for-the-badge&logo=json&logoColor=white)

A clean, minimalist, and distraction-free configuration setup optimized for both **VS Code** and Google **Antigravity**. 

This setup is designed for developers who love a "Zen" coding environment, removing unnecessary UI clutter while keeping high readability.

---

## ✨ Key Features

* 🧘 **Ultra-Minimalist UI:** Activity bar, menu bar, minimap, and layout controls are hidden to maximize screen space.
* 🎨 **Theme:** Uses the beautiful and easy-on-the-eyes `Tokyo Night Storm` theme.
* 🔤 **Typography:** Set up for `JetBrains Mono` (Size 18, Line Height 26) for ultimate readability.
* 📏 **Formatting:** Strictly uses `2 Tabs` for indentation (No spaces) and includes 80/120 character rulers.
* ⚡ **Productivity:** Auto-save is enabled by default (`afterDelay`).

---

## 🚀 Installation

1. Open your IDE (**VS Code** or **Antigravity**).
2. Press `Ctrl + Shift + P` (Windows/Linux) or `Cmd + Shift + P` (Mac) to open the Command Palette.
3. Type **Open User Settings (JSON)** and hit Enter.
4. Copy the JSON code below and paste it into your `settings.json` file.
5. Save the file.

---

## ⚙️ The Configuration (`settings.json`)

```json
{
  "workbench.colorTheme": "Tokyo Night Storm",
  "workbench.startupEditor": "none",
  "editor.rulers": [
    80,
    120
  ],
  "editor.fontSize": 18,
  "editor.fontFamily": "JetBrains Mono",
  "editor.lineHeight": 26,
  "editor.tabSize": 2,
  "editor.insertSpaces": false,
  "editor.detectIndentation": false,
  "files.autoSave": "afterDelay",
  "explorer.compactFolders": false,
  "editor.accessibilitySupport": "off",
  "editor.minimap.enabled": false,
  "breadcrumbs.enabled": true,
  "workbench.activityBar.location": "hidden",
  "workbench.editor.editorActionsLocation": "hidden",
  "window.menuBarVisibility": "hidden",
  "workbench.layoutControl.enabled": false
}
