# 📝 Data Maintenance & Contribution Guide

Because the Fish\! Appraiser Engine uses a decoupled architecture, updating the game’s economy after a TrickForge patch does not require you to write any JavaScript or modify the core engine. All game states are isolated in the `/data/` folder.

-----

## Using the Data Editor

To make contributing as frictionless as possible, the engine includes a built-in Data Editor within the Data Miner Terminal.

1\. **Access the Terminal:** Navigate to `/tools` on your local server.
2\. **Open the Editor:** Click the "Data Editor" tab in the sidebar.
3\. **Select or Create Entity:** Use the dropdown to load an existing fish, or click `+ New Entry` to generate a blank template.
4\. **Modify Parameters:** Update the necessary fields:
  * ID and Display Name
  * Rarity Tier
  * Base Min Weight & Base Max Weight
  * Base Floor & Base Ceiling (Coins)
  * Catch XP & Perfect XP

5\. **Save to Session:** Click `Save to Session` to lock the changes into your browser's temporary memory.
6\. **Export JSON:** Once you have updated all necessary entities, click `Export fish_data.json`. This will prompt a download for the newly compiled database file.

## Submitting Updates

If you are a community maintainer updating the main repository:
1\. Replace the existing `/data/fish_data.json` file in your local clone with your newly exported file.
2\. Commit the changes and open a Pull Request.
3\. The engine will automatically ingest the new data on the next boot.

-----

# 🌍 Localization (i18n) Framework

The engine features a native, zero-dependency localization system capable of hot-swapping languages dynamically without requiring page reloads.

-----

## The Translation Pipeline

Language strings are stored in JSON payloads within the `/lang/` directory (e.g., `en.json`, `jp.json`).

When the application boots, it follows this priority order to determine the active language:
1\. **User Preference:** Checks LocalStorage.
2\. **Server Default:** If no local preference exists, it reads `window.SERVER_DEFAULT_LANG` (which is injected by the Node server from the `DEFAULT_LANG` variable in your `.env` file).
3\. **Fallback:** Defaults to English (`en`).

## Mapping UI Elements

To translate a new UI element, you do not need to write JavaScript. Simply add a `data-i18n` attribute to the HTML tag pointing to the JSON path:

    <h3 data-i18n="appraiser.title">Catch Appraiser</h3>
    <input data-i18n-placeholder="global.placeholder_weight" placeholder="0.00">

The engine's recursive resolution function will automatically traverse the active JSON file (e.g., matching `appraiser.title`) and replace the inner text or placeholder.

## Adding a New Language

1\. Create a new file in `/lang/` (e.g., `fr.json` for French).
2\. Copy the structure of `en.json` and translate the string values.
3\. Add the new option to the language dropdown in both `index.html` and `tools.html`.

-----

# 🎨 Custom Theming & Lunar Bootloader

To keep the repository clean and festive, the engine uses a highly modular CSS framework driven by a temporal bootloader.

-----

## The Temporal Bootloader

Embedded directly in the `<head>` of both `index.html` and `tools.html` is an auto-executing script. If the user's theme is set to `Auto`, this script calculates the current real-world date.

For static holidays (like Christmas on Dec 25th), it uses simple date matching. For dynamic lunar holidays (like Easter), it executes the Meeus/Jones/Butcher algorithm to mathematically determine the correct month and day for the current year.

Once the holiday is determined, it dynamically injects the corresponding stylesheet (e.g., `theme-easter.css`) to overwrite the global CSS variables before the page renders.

## Creating a Custom Theme

All structural layouts are handled by `global.css`. Theme files only need to overwrite the root color variables.

To build a new theme, create a new CSS file in `/styles/` and overwrite these core variables:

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

Add your new theme file to the dropdowns in the HTML files to make it selectable by users.

-----

# 📜 Credits, Acknowledgments & Data Sources

The accuracy of this engine is the result of immense community collaboration, extensive data mining, and developer transparency. 

-----

## Data Sources & Community Miners
The reverse-engineered math modules were built by triangulating hints and massive datasets provided by the community:

* **Dev Hints & Math Verification:** The TrickForge Team
* **Giant Datasets (Luck Engine):** Basutei, Mic Xiao, Queen_Cactoos
* **Time Tables (XP Calculator):** m.max, Snerx
* **Bug Finders:** plebicide
* **Primary Source Data:** The Japanese Fish\! Wiki Community
* **Additional Spreadsheets:** Snerx and LucyferVC

## Engine Accuracy Disclaimer
The **Luck Scaling**, **Big Catch Limits**, and **Economy Pricing** algorithms in this tool have been mathematically triangulated to perfectly match explicit constraints and hints provided directly by the TrickForge Developers. While the core physics engine is exact, community-sourced Database values (like specific fish weights) may still contain slight UI rounding errors.