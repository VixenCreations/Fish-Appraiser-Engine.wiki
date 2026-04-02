# 🌐 Usage & Navigation

Access the engine locally by navigating to:
http://localhost:8080/

---

## 🧭 Routes

The engine uses hard route separation rather than a SPA router to 
maintain clean logic boundaries and performance stability.

* **/** : The primary Catch Appraiser dashboard.
* **/tools** : The Data Miner Terminal for reverse-engineering 
economy stats.

---

## ⚖️ Main Appraiser (index.html)

The main dashboard provides end-to-end appraisal and forecasting 
capabilities.

* **Catch Appraisal**: Input physical weight, mutations, and buffs 
to calculate exact coin and XP yields.
* **Big Catch Analysis**: Analyze how Big Catch points shift the 
Sine curve RNG floor and ceiling.
* **Luck Simulation**: View rarity drop-table distributions 
scaled by your specific luck multiplier.
* **XP Forecasting**: Predict average XP/Hour and XP/Minute 
based on attraction rates and cycle volume.
* **Fish Database**: Search and sort the full entity list with 
dynamic matrix modifiers.

---

## 🧪 Data Miner Terminal (tools.html)

A specialized reverse-algebra suite used for verifying 
source-level economy data.

* **Dual Sample Input**: Cross-reference two catches of the same 
species to solve for scaling rates.
* **Multiplier Stripping**: Automatically removes "Huge" size 
and mutation multipliers.
* **Reverse Sine Solving**: Extrapolates observed weights back 
to RNG rolls to solve for true base boundaries.
* **Base Stat Recovery**: Recovers raw integers for base weight 
and floor/ceiling prices.
* **Economy Validation**: Performs algebraic diff-checks 
against the current JSON database.

---

## 🔀 Navigation Model

The architecture relies on a strict separation of concerns between 
the two main views.

* **Hard Route Separation**: Switching between views requires a 
full page load via the server router.
* **Independent Logic**: index.html loads app.js, while 
tools.html loads tools.js.
* **No Shared DOM State**: Calculations and UI states on one 
page do not influence the other.

---

## 🌍 Internationalization (i18n)

The engine features a robust, dynamic translation layer.

* **JSON-Based System**: Language mappings are stored in 
/lang/*.json files (e.g., en.json, jp.json).
* **Dynamic UI Updates**: Language can be hot-swapped without 
page reloads.

---

## ⚠️ Operational Notes

* **Localhost Only**: Access the engine via the Node.js server 
(http://localhost:8080). Opening files via 
file:// will break JSON fetching and routing.
* **Validate Inputs**: Ensure rod constraints and mutations 
are accurate before trusting reverse outputs.