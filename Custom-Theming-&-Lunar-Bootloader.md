# 🎨 Custom Theming & Lunar Bootloader

To keep the repository clean and festive, the engine uses a highly modular CSS framework driven by a temporal bootloader.

-----

## The Temporal Bootloader

Embedded directly in the `<head>` of both `index.html` and `tools.html` is an auto-executing script. If the user's theme is set to `Auto`, this script calculates the current real-world date.

For static holidays (like Christmas on Dec 25th), it uses simple date matching. For dynamic lunar holidays (like Easter), it executes the Meeus/Jones/Butcher algorithm to mathematically determine the correct month and day for the current year.

Once the holiday is determined, it dynamically injects the corresponding stylesheet (e.g., `theme-easter.css`) to overwrite the global CSS variables before the page renders.

## Creating a Custom Theme

All structural layouts are handled by `global.css`. Theme files only need to overwrite the root color variables and specific aesthetic classes.

### 1. Overriding Core Colors
To build a new theme, create a new CSS file in `/styles/` and overwrite these core variables in the `:root` block:

    :root {
        --bg-main: #0d1117;
        --bg-panel: #161b22;
        --bg-hover: #1f2937;
        --text-main: #c9d1d9;
        --text-muted: #8b949e;
        --accent: #58a6ff;
        --success: #10b981;
        --warning: #ffca3a;
        --border: #30363d;
    }

### 2. Advanced Aesthetic Overrides (Optional)
Because the CSS architecture is modular, you can go beyond colors and completely override fonts, cursors, and background patterns without breaking the UI grid. For example, you can inject custom cursors and fonts:

    * {
        font-family: 'Comic Sans MS', sans-serif !important;
        cursor: url("data:image/svg+xml;utf8,<svg xmlns='[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)' width='32' height='32'><text y='20' font-size='20'>🐾</text></svg>"), auto !important;
    }

You can also override the main background with CSS gradients or patterns:

    .app-main, .tools-main {
        background-color: #fff0f5 !important;
        background-image: radial-gradient(#ffeb3b 15%, transparent 15%) !important;
        background-size: 60px 60px !important;
    }

### 3. Registering the Theme
Once your custom CSS file is created (e.g., `theme-mycustom.css`), add it to the theme dropdown menus so users can select it manually. 

Add your new `<option>` to the `<select id="themeSwitch">` block in both `index.html` and `tools.html`:

    <select id="themeSwitch" class="matrix-select">
        <option value="auto">Auto (Holiday)</option>
        <option value="default">Default (Midnight)</option>
        <option value="theme-mycustom.css">My Custom Theme</option>
    </select>