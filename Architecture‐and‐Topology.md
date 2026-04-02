My apologies—the manual line breaks I was adding to make it fit the screen are probably creating hard returns when you paste it into GitHub's Markdown editor. 

Here is the Architecture & Topology page completely clean. I have removed all hard line breaks in the paragraphs so it will flow perfectly into your Markdown file.

---

# 📂 Architecture & Topology

The Fish! Appraiser Engine relies on a strict separation of concerns (Structure, Logic, and Data) while isolating the frontend UI from the backend payloads. It is built entirely on native APIs with zero external dependencies to ensure maximum longevity and performance.

---

## 🌳 File Topology
Below is the structured file tree of the engine, reflecting the routing paths established by the native Node.js server.

<pre>
/Fish-Appraiser-Engine
|-- .env (Network configuration & SSL overrides)
|-- server.js (Native Node.js web server & custom router)
|-- package.json (Project metadata & versioning)
|
|-- /data (Decoupled Game State)
|   |-- fish_data.json (Master entity list: Weights, Prices, XP)
|   |-- modifiers_data.json (Fixed scalar arrays for Mutations)
|
|-- /web (Frontend UI & Logic)
|   |-- index.html (Main Appraiser Dashboard)
|   |-- tools.html (Data Miner Terminal)
|   |-- app.js (Core appraisal & forecasting engine)
|   |-- tools.js (Data Miner reverse-algebra engine)
|   |
|   |-- /styles (Modular CSS Architecture)
|   |   |-- global.css (Unified structural styles)
|   |   |-- theme-*.css (15+ dynamic holiday themes)
|   |
|   |-- /lang (Internationalization)
|   |   |-- en.json (English payload)
|   |   |-- jp.json (Japanese payload)
|   |
|   |-- /assets (Static images and branding)
</pre>
---

## 🏗️ Layered Architecture Breakdown

The engine is divided into four distinct operational layers to prevent logic overlap and make community updates as frictionless as possible.

### 1. The Data Layer (/data/)
Game state is entirely decoupled from the application logic. `fish_data.json` and `modifiers_data.json` act as a static database. When the game receives a balance patch, maintainers only need to update these JSON files. The JavaScript engine automatically ingests the new data on boot without requiring any code refactoring.

### 2. The Logic Layer (app.js & tools.js)
Built entirely in Vanilla JavaScript using ES6+ standards.
* **SPA-Lite Routing**: JavaScript handles UI view switching via DOM manipulation without triggering server requests.
* **Fetch Pipelines**: Asynchronous promises load the Language and Data JSON payloads before unlocking the UI.

### 3. The Presentation Layer (HTML & CSS)
The engine utilizes a highly modular CSS framework.
* **global.css**: Contains the base grid layouts, flexbox containers, and generic component classes.
* **Temporal Bootloader**: A script embedded directly in the `<head>` of the HTML calculates the current date, evaluates lunar algorithms, and dynamically requests a specific holiday stylesheet to overwrite CSS variables before the page even renders.

### 4. The Server & Routing Layer (server.js)
Because this is a zero-dependency project, it does not use Express. Instead, `server.js` acts as a highly specialized file router.
* **Direct Mapping**: Hardcodes routes to prevent directory traversal attacks.
* **Dynamic Cache Control**: Reads the `.env` file to determine if it should send aggressive `max-age` headers for static assets or `no-store` headers to force immediate reloads.
* **Automated Cache Busting**: The server intercepts `.html` files as they are being served and dynamically injects version query strings into `.js` references to ensure browsers always pull the latest engine code after an update.