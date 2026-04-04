# 🌍 Localization (i18n) Framework

The engine features a native, zero-dependency localization system capable of hot-swapping languages dynamically without requiring page reloads.

-----

## The Translation Pipeline

Language strings are stored in JSON payloads within the `/lang/` directory (e.g., `en.json`, `jp.json`).

When the application boots, it follows this priority order to determine the active language:

1. **User Preference:** Checks LocalStorage.
2. **Server Default:** If no local preference exists, it reads `window.SERVER_DEFAULT_LANG` (which is injected by the Node server from the `DEFAULT_LANG` variable in your `.env` file).
3. **Fallback:** Defaults to English (`en`).

## Mapping UI Elements

To translate a new UI element, you do not need to write JavaScript. Simply add a `data-i18n` attribute to the HTML tag pointing to the JSON path:

    <h3 data-i18n="appraiser.title">Catch Appraiser</h3>
    <input data-i18n-placeholder="global.placeholder_weight" placeholder="0.00">

The engine's recursive resolution function will automatically traverse the active JSON file (e.g., matching `appraiser.title`) and replace the inner text or placeholder.

## Adding a New Language

1. Create a new file in `/lang/` (e.g., `fr.json` for French).
2. Copy the structure of `en.json` and translate the string values.
3. Add the new option to the language dropdown in both `index.html` and `tools.html`.