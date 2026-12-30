---
layout: post
title: Install and setup Geany as default markdown editor on Ubuntu 24.04
categories: markdown
---

## Problem: 

You need to edit Markdown, and you need a lightweight (so fast-loading) GUI with a preview pane and a distraction-free interface.

## Solution:
To solve this, install and set up the Geany editor. This is a complete guide to configuring Geany on Ubuntu as a fast, lightweight Markdown editor with a side-by-side live preview.

### Step by step:

## 1. Install Geany, Plugins & Fonts

Install Geany, the standalone Markdown preview plugin, and the local system fonts (`Inter` and `JetBrains Mono`) via `apt`:

```bash
sudo apt update
sudo apt install geany geany-plugin-markdown fonts-inter fonts-jetbrains-mono
```

### Enable the Markdown Plugin
1. Open **Geany**.
2. Go to **Tools → Plugin Manager**.
3. Check **Markdown** and click **OK**.

---

## 2. Customize the Live Preview HTML/CSS Template

Replace the contents of `~/.config/geany/plugins/markdown/template.html` with the following template. It uses **Inter** for text/headings, **JetBrains Mono** for code blocks, deep blue titles (`#1E40AF`), and a soft cool off-white background (`#F4F6F8`):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <style type="text/css">
    body {
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 16px;
      line-height: 1.65;
      color: #1F2937;
      background-color: #F4F6F8;
      max-width: 780px;
      margin: 0 auto;
      padding: 28px 36px;
      -webkit-font-smoothing: antialiased;
    }

    h1, h2, h3, h4, h5, h6 {
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      color: #1E40AF;
      font-weight: 700;
      line-height: 1.3;
      margin-top: 1.5em;
      margin-bottom: 0.5em;
    }

    h1 {
      font-size: 2em;
      border-bottom: 2px solid #DCE1E7;
      padding-bottom: 0.3em;
    }

    h2 {
      font-size: 1.5em;
      border-bottom: 1px solid #DCE1E7;
      padding-bottom: 0.25em;
    }

    h3 {
      font-size: 1.25em;
    }

    p {
      margin-top: 0;
      margin-bottom: 1em;
    }

    a {
      color: #1D4ED8;
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    blockquote {
      border-left: 4px solid #1E40AF;
      background-color: #E8EEF5;
      color: #334155;
      margin: 1.2em 0;
      padding: 0.6em 1.1em;
      border-radius: 0 4px 4px 0;
    }

    code, pre {
      font-family: "JetBrains Mono", monospace;
      font-size: 0.9em;
    }

    code {
      background-color: #E6E9EF;
      color: #111827;
      padding: 2px 6px;
      border-radius: 4px;
      border: 1px solid #D5DAE2;
    }

    pre {
      background-color: #EAECEF;
      border: 1px solid #D5DAE2;
      border-radius: 6px;
      padding: 14px 18px;
      overflow-x: auto;
      line-height: 1.5;
      margin: 1.2em 0;
    }

    pre code {
      background: none;
      border: none;
      padding: 0;
      font-size: inherit;
    }

    table {
      border-collapse: collapse;
      width: 100%;
      margin: 1.2em 0;
    }

    th, td {
      border: 1px solid #CBD2D9;
      padding: 8px 12px;
      text-align: left;
    }

    th {
      background-color: #E6E9EF;
      color: #1E40AF;
      font-weight: 600;
    }

    hr {
      border: 0;
      border-top: 1px solid #DCE1E7;
      margin: 2em 0;
    }
  </style>
</head>
<body>
  @@markdown@@
</body>
</html>
```


## 3. Hide Extra IDE Toolbars & Panels

### View Menu Adjustments
Open the **View** menu and uncheck:
- **Show Toolbar**
- **Show Message Window**
- **Show Line Numbers**
- **Show Markers Margin**
- **Show White Space**

### Preferences Adjustments (`Ctrl+Alt+P`)
1. **Interface → Interface:**
   - Set **Sidebar position** to **Right**.
   - Uncheck **Show status bar**.
   - Under **Sidebar**, uncheck **Show symbol list** and **Show open file list**.
2. **Interface → Notebook tabs:**
   - Under **Editor**, uncheck **Always show tab bar**.

### _Optional:_ Toggle the Top Menu Bar via Lua
1. Install the Lua plugin:
   ```bash
   sudo apt install geany-plugin-lua
   ```
2. Create `~/.config/geany/plugins/geanylua/toggle-menubar.lua`:
   ```lua
   local menubar = geany.widget("menubar1")
   menubar:set_visible(not menubar:get_visible())
   ```
3. Enable **Lua Script** in **Tools → Plugin Manager** and bind it to a shortcut (such as `F12`) in **Edit → Preferences → Keybindings**.

---

##  4. _(Optional)_ Hide the Sidebar Tab Strip via GTK3 CSS

To remove the sidebar tab header (`Documents / Symbols / Markdown`) completely:

1. Create or open `~/.config/gtk-3.0/gtk.css`:
   ```bash
   mkdir -p ~/.config/gtk-3.0
   nano ~/.config/gtk-3.0/gtk.css
   ```
2. Add the following CSS rule:
   ```css
   #GeanyMainWindow paned > notebook:first-child > header,
   #GeanyMainWindow paned > notebook:last-child > header {
     min-height: 0;
     padding: 0;
     margin: 0;
     opacity: 0;
     font-size: 0;
   }
   ```
3. Save the file and restart Geany.


## Sources:  
- Geany - The Flyweight IDE. <https://www.geany.org/>
- General Template Information.  <https://wiki.geany.org/config/templates>
- Customizing templates. <https://www.geany.org/manual/current/index.html#customizing-templates>
- Google Gemini AI designed the custom template.