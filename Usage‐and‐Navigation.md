# 🌐 Usage & Navigation

Access the engine locally by navigating to:
http://localhost:8080/

-----

## 🧭 Routes

The engine uses hard route separation rather than a Single Page
Application (SPA) router to maintain clean logic boundaries.

  * / : The primary Catch Appraiser dashboard.
  * /tools : The Data Miner Terminal for reverse-engineering
    economy stats.

-----

## ⚖️ Main Appraiser (index.html)

The main dashboard is powered by app.js and provides end-to-end
appraisal and forecasting.

  * Catch Appraisal: Input physical weight, mutations, and
    buffs to calculate exact coin and XP yields.
  * Big Catch Analysis: Analyze how positive or negative Big
    Catch points shift the Sine curve RNG floor and ceiling.
  * Luck Simulation: View rarity drop-table distributions
    scaled by your specific total luck multiplier.
  * XP Forecasting: Predict average XP/Hour and XP/Minute based
    on attraction rates, reel times, and catch volume.
  * Database Matrix: Search and sort the full fish entity list
    with dynamic preview modifiers.
  * Scrap Simulator: Simulate RNG outcomes for opening scrap
    bundles based on community-sourced drop rates.

-----

## 🧪 Data Miner Terminal (tools.html)

A specialized reverse-algebra suite powered by tools.js for
verifying source-level economy data.

  * Dual Sample Input: Cross-reference two catches of the same
    species to solve for scaling rates.
  * Multiplier Stripping: Automatically removes "Huge" size
    and mutation multipliers to find normal-state values.
  * Reverse Sine Solving: Extrapolates observed weights back
    to 0.0-1.0 RNG rolls to solve for true base boundaries.
  * Base Stat Recovery: Recovers the raw integers for base
    min weight, max weight, floor price, and ceiling price.
  * Economy Validation: Performs algebraic diff-checks
    against the current JSON database to expose inaccuracies.

-----

## 🔀 Navigation Model

The engine architecture relies on strict separation of concerns
between the two main views.

  * Independent JS: index.html loads app.js, while tools.html
    loads tools.js.
  * No Shared DOM State: Calculations and UI states on one
    page do not influence the other.
  * Hard Route Separation: Switching between the Appraiser
    and Tools requires a full page load via the server router.

-----

## 🌍 Internationalization (i18n)

The engine features a robust, dynamic translation layer.

  * JSON-Based System: Language mappings are stored in
    /lang/\*.json files (e.g., en.json, jp.json).
  * Dynamic UI Updates: Language can be hot-swapped without
    page reloads.
  * Persistent Settings: User language preferences are saved
    to LocalStorage.

-----

## ⚠️ Operational Notes

  * Localhost Only: Always access the engine via the Node.js
    server (localhost:8080). Opening files
    via file:// will break JSON fetching and routing.
  * Validate Inputs: Ensure rod Big Catch constraints and
    mutation types are accurate before trusting Data Miner outputs.

-----