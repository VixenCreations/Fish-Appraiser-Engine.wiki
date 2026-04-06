# 🌐 How to Use the App

To open the engine, make sure your server is running, then open your web browser and go to:
`http://localhost:8080/`

---

## 🧭 The Two Main Pages

The app is split into two completely separate areas so it doesn't get confused or slow down.

* **`/` (The Home Page)**: This is your main dashboard for calculating catches and XP.
* **`/tools` (The Hacker Tools)**: This is the reverse-engineering terminal where you figure out the game's hidden math.

---

## ⚖️ The Main Dashboard (`index.html`)

This page is your daily driver. It calculates exactly what your fishing runs will look like.

* **Value Calculator:** Type in a fish's weight and your active buffs to see exactly how many coins and XP it will drop.
* **Rod Stats Checker:** See exactly how your rod's "Big Catch" points force fish to spawn at larger sizes.
* **Luck Predictor:** Shows you the brutal math of how many rare fish you will *actually* catch based on your current luck stat.
* **Grind Estimator:** Predicts how much XP you will grind per minute or hour so you can plan your farming sessions.
* **The Fish Encyclopedia:** Search the whole game's database to see base stats and how different mutations change their value.

---

## 🧪 Fish Validator Tools (`tools.html`)

Think of this as a lie-detector test for the game's economy. It does the math backward to find the hidden, raw numbers the game uses to spawn and price fish. 

Here is how it works:

* **Compare Two Fish:** You punch in the stats of two fish of the exact same type. The tool compares them to figure out exactly how the game prices them based on their size.
* **Strip the Extra BS:** Caught a "Huge" or mutated fish? This tool automatically strips away those extra bonuses so you are only looking at the basic, naked fish stats.
* **Find the Hard Limits:** It takes the fish you actually caught and works the math backward to figure out the absolute smallest and largest sizes that specific fish can physically spawn at.
* **Find the True Starting Stats:** It uncovers the exact, hidden base weight and the absolute lowest and highest possible prices hardcoded into the game for that fish.
* **Double-Check the Math:** It checks your findings against the main database to make sure the numbers actually make sense and the game's economy hasn't been secretly changed.

---

## 🔀 Under the Hood: Page Separation

We built this so the two pages do not talk to each other. This prevents bugs.

* **Fresh Reloads:** Clicking between the dashboard and the tools forces your browser to completely reload the page. 
* **No Crossed Wires:** The dashboard runs its own code (`app.js`), and the tools run totally separate code (`tools.js`).
* **Clean Slates:** Typing numbers or changing settings on one page will absolutely never screw up the other page.

---

## 🌍 Languages & Translations

The engine supports multiple languages effortlessly.

* **Easy Text Files:** All the words in the app are saved in simple text files (like `en.json` for English or `jp.json` for Japanese).
* **Instant Switching:** You can change the language in the app instantly without having to refresh the page.

---

## ⚠️ Important Rules

* **Use the Server:** You *must* open this through `http://localhost:8080`. If you try to open the HTML files by just double-clicking them on your desktop, the app will break because it won't be able to read the fish database.
* **Garbage In, Garbage Out:** Make sure you type in your rod's actual limits and the correct fish mutations. If you feed the tool bad data, it will spit out bad math.

***