# 📝 Data Maintenance & Contribution Guide

Because the Fish\! Appraiser Engine uses a decoupled architecture, updating the game’s economy after a TrickForge patch does not require you to write any JavaScript or modify the core engine. All game states are isolated in the `/data/` folder.

-----

## 📊 Database Updates

If you have used the **Data Editor** to update entity parameters after a game patch:

1\. Replace the existing `/data/fish_data.json` file in your local clone with your newly exported file.
2\. Commit the changes to a new branch and open a Pull Request.
3\. The engine will automatically ingest the new data on the next boot—no code changes required.

*(Note: If you are establishing new baselines from scratch, please follow the Data Validator workflow to ensure mathematical accuracy before submitting a PR.)*

-----

## 🐛 Reporting Bugs & Issues

If you find a calculation error, a UI bug, or a broken theme, please open an Issue on GitHub. To help maintain a clean development pipeline, please follow these guidelines:

1\. **Check for Duplicates:** Briefly search the existing Issues tab to see if the bug has already been reported.
2\. **Provide Context:** Include your browser, OS, and whether you are running the engine locally via the native Node server or through another method.
3\. **Steps to Reproduce:** Clearly outline how to trigger the bug. 
4\. **Data Warnings (Math Bugs):** If you are reporting a math or reverse-algebra error in the Validator, please ensure you haven't hit a hardware cap (e.g., your Rod's Max Weight is lower than the fish you are catching). Include the exact weight, coins, and rod stats used in your report.

-----

## 💡 Suggesting Enhancements

Have an idea for a new calculator, a holiday theme, or a better UI layout? Feature requests are always welcome.

When opening an Enhancement issue:
* Explain exactly what the feature is and why it benefits spreadsheet maintainers or standard users.
* Keep the engine's architecture in mind: proposals should align with the zero-dependency, vanilla JavaScript, and local Node.js server environment.
* If proposing a UI change, attaching a mockup or screenshot is highly appreciated.

-----

## 💻 Code Contributions (Pull Requests)

For developers looking to contribute directly to the engine's logic (`app.js`, `tools.js`, or the `server.js` router):

1\. **Fork & Branch:** Fork the repository and create a descriptive feature branch (e.g., `feature/scrap-simulator-update`).

2\. **Zero Dependencies:** Do not introduce `npm` packages, build steps, or heavy external libraries. The engine must remain 100% vanilla ES6+ JavaScript and native Node.js.

3\. **i18n Compliance:** If your PR adds new UI elements, you must use the `data-i18n` attributes and update the English JSON payload (`/lang/en.json`). Do not hardcode text directly into the HTML if it belongs in a translated block.

4\. **Theme Compatibility:** If adding new UI components, utilize the existing CSS variables in `global.css` (e.g., `var(--bg-panel)`, `var(--accent)`) so the elements seamlessly adapt to the temporal bootloader's holiday themes.

5\. **Test Locally:** Ensure your changes do not break the strict route separation between the Main Appraiser (`/`) and the Data Miner Tools (`/tools`).

6\. **Submit:** Open a Pull Request detailing your changes, the logic behind them, and any related Issue numbers.