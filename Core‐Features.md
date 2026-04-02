# 🚀 Core Features & Technical Capabilities

The Fish! Appraiser Engine is built with a focus on mathematical
accuracy, high-performance architecture, and deep-level data
analysis. Below is a breakdown of its core capabilities.

---

## ⚖️ Developer-Verified Catch Appraiser

The engine does not rely on rough estimates for fish values. It
utilizes Linear Interpolation (Lerp) to map the exact physical
weight of your catch to its precise decimal coin value.
This ensures your appraisals match the game's internal server math
down to the exact coin.

---

## 🧪 Reverse-Engineering Terminal (/tools)

A completely standalone suite built specifically for wiki and
spreadsheet maintainers.

* **Normalization**: Automatically strips "Huge" and mutation
multipliers from observed catches to reveal base stats.
* **Algebraic Diff-Checks**: Compares observed game values against
expected baseline limits to expose inaccuracies or silent patches
in the community data.

---

## 📈 XP Efficiency & Farm Forecaster

End-to-end predictive analytics for optimizing your fishing loops.

The engine cross-references your live, modified RNG rarity
drop-tables against piecewise linear interpolated catch-cycle
times. This allows it to output your exact,
dynamic average XP/Hour and XP/Minute, accounting for
attraction rates, reel times, and cast delays.

---

## 🏗️ Decoupled Data Architecture

Game state data (fish weights, prices, XP, and mutations) is fully
isolated in lightweight JSON payloads.

When the game receives a balance patch, you simply update the
fish_data.json or modifiers_data.json files in the /data/
folder. The frontend code and math engine
never need to be touched, completely eliminating the risk of
breaking the app during routine updates.

---

## 🎨 Dynamic Theme Engine & Bootloader

The engine features a native JavaScript temporal bootloader injected
directly into the application head.

If the user's theme is set to 'Auto', the engine calculates the
current date—including complex lunar math (Meeus/Jones/Butcher algorithm) 
for holidays like Easter—and automatically injects the appropriate bespoke 
holiday CSS override. It supports 15+ 
completely unique architectural themes.

---

## ⚡ Zero-File Favicon

To keep the repository perfectly clean and free of binary bloat,
the engine uses programmatic, server-side SVG interception.

When a browser requests /favicon.ico, the Node.js server intercepts
the call and serves a highly optimized, scalable inline SVG image.