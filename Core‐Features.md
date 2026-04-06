---

# 🚀 Core Features & Technical Capabilities

The Fish! Appraiser Engine is built with a focus on mathematical accuracy, high-performance architecture, and deep-level statistical analysis. Below is a breakdown of what it actually does under the hood.

---

## ⚖️ Developer-Verified Catch Appraiser

No guesswork. No rough estimates. The engine uses Linear Interpolation (Lerp) to map the exact physical weight of your catch directly to its precise decimal coin value. This guarantees that your appraisals mirror the game's internal server math down to the exact coin.

---

## 🧪 Fish Validator (/tools)

A completely standalone reverse-algebra suite built specifically for wiki managers, spreadsheet maintainers, and hardcore stat analysts.

* **Stat Normalization**: Automatically strips "Huge" size modifiers and mutation multipliers from your observed catches to expose the raw, naked base stats.
* **Algebraic Diff-Checking**: Cross-references your actual game catches against the expected database limits. If the developers drop a silent patch to tweak the economy, this tool exposes the broken math instantly.

---

## 📈 XP Efficiency & Farm Forecaster

End-to-end predictive analytics for optimizing your fishing grind.

The engine crosses your active, luck-modified drop tables against the actual time it takes to complete a fishing cycle. By factoring in attraction rates, reel times, and cast delays, it spits out a hyper-accurate forecast of your dynamic average XP/Hour and XP/Minute. 

---

## 🏗️ Decoupled Data Architecture

Game state data (fish weights, prices, XP, and mutations) is completely isolated in lightweight JSON payloads.

When the game drops a balance patch, you simply update `fish_data.json` or `modifiers_data.json` in the `/data/` folder. The frontend code and core math engine never need to be touched. This makes community updates frictionless and completely eliminates the risk of breaking the app.

---

## 🎨 Dynamic Theme Engine & Bootloader

The engine features a native JavaScript temporal bootloader injected directly into the application's head.

If your theme is set to 'Auto', the engine calculates the current real-world date before the page even renders. It even runs complex lunar math (the Meeus/Jones/Butcher algorithm) to track floating holidays like Easter, automatically injecting the correct bespoke CSS override from a roster of 15+ completely unique architectural themes.

---

## ⚡ Zero-File Favicon

To keep the repository perfectly clean and free of binary bloat, the engine uses programmatic, server-side SVG interception.

When a browser requests `/favicon.ico`, the Node.js server intercepts the call and serves a highly optimized, infinitely scalable inline SVG image directly from code. No messy image files required.