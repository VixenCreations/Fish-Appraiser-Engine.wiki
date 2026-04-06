-----

# 📂 Architecture & Topology

The Fish\! Appraiser Engine relies on a strict separation of concerns (Structure, Logic, Data, and Operations) while isolating the frontend UI from the backend payloads. It is built as a lightweight, modular ecosystem designed for maximum longevity, performance, and ease of deployment.

-----

## 🌳 File Topology

Below is the structured file tree of the engine, reflecting the routing paths established by the native Node.js server and the operational pipeline.

<pre>
/Fish-Appraiser-Engine
|-- .env (Network configuration & SSL overrides)
|-- server.js (Native Node.js web server & custom router)
|-- package.json (Project metadata & versioning)
|-- update.bat / update.sh (GitHub origin sync utilities)
|
|-- /Scripts (Automated Deployment & Operations)
|   |-- install.bat / install.sh (OS validation & dependency bootstrapper)
|   |-- start.bat / start.sh (Server initialization wrappers)
|   |-- restart.bat / restart.sh (Process-targeted server recyclers)
|
|-- /data (Decoupled Game State)
|   |-- fish_data.json (Master entity list: Weights, Prices, XP)
|   |-- modifiers_data.json (Fixed scalar arrays for Mutations)
|
|-- /web (Frontend UI & Logic)
|   |-- index.html (Main Appraiser Dashboard)
|   |-- tools.html (Fish Validator)
|   |-- app.js (Core appraisal & forecasting engine)
|   |-- tools.js (Fish Validator reverse-algebra engine)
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

-----

## 🏗️ Layered Architecture Breakdown

The engine is divided into five distinct operational layers to prevent logic overlap and make community updates as frictionless as possible.

### 1\. The Data Layer (`/data/`)

Game state is entirely decoupled from the application logic. `fish_data.json` and `modifiers_data.json` act as a static database. When the game receives a balance patch, maintainers only need to update these JSON files. The JavaScript engine automatically ingests the new data on boot without requiring any code refactoring.

### 2\. The Logic Layer (`app.js` & `tools.js`)

Built entirely in Vanilla JavaScript using ES6+ standards.

  * **SPA-Lite Routing**: JavaScript handles UI view switching via DOM manipulation without triggering server requests.
  * **Fetch Pipelines**: Asynchronous promises load the Language and Data JSON payloads before unlocking the UI.

### 3\. The Presentation Layer (HTML & CSS)

The engine utilizes a highly modular CSS framework.

  * **global.css**: Contains the base grid layouts, flexbox containers, and generic component classes.
  * **Temporal Bootloader**: A script embedded directly in the `<head>` of the HTML calculates the current date, evaluates lunar algorithms, and dynamically requests a specific holiday stylesheet to overwrite CSS variables before the page even renders.

### 4\. The Server & Routing Layer (`server.js`)

Because the core engine is designed to be exceptionally lightweight, it does not rely on heavy frameworks like Express. Instead, `server.js` acts as a highly specialized file router.

  * **Direct Mapping**: Hardcodes routes to prevent directory traversal attacks.
  * **Dynamic Cache Control**: Reads the `.env` file to determine if it should send aggressive `max-age` headers for static assets or `no-store` headers to force immediate reloads.
  * **Automated Cache Busting**: The server intercepts `.html` files as they are being served and dynamically injects version query strings into `.js` references to ensure browsers always pull the latest engine code after an update.

### 5\. The Operations Layer (`/Scripts/` & updaters)

Designed for zero-friction DevOps, this layer handles infrastructure and lifecycle management.

  * **Automated Bootstrapping**: Scripts autonomously validate the host OS, install missing core prerequisites (Node.js, Git) via native package managers (Winget/APT), and compile required NPM packages.
  * **Context-Aware Execution**: Utilizes dynamic path-resolution to lock the execution context to the project root, regardless of where the scripts are launched from.
  * **Targeted Process Management**: Restarts and updates utilize strict process targeting (`wmic` on Windows, `pkill` on Linux) to gracefully recycle the specific server instance without disrupting other host operations.