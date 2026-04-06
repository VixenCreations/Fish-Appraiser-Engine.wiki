# 🛠️ Installation & Setup

The Fish! Appraiser Engine features a fully automated deployment pipeline. Our built-in bootstrapper scripts will handle validating your OS environment, installing required core software (Node.js, Git) if missing, and compiling all engine dependencies for you.

## 🪟 Windows Deployment

**1. Get the Engine**
Clone the repository or download the ZIP from GitHub and extract it.
```cmd
git clone https://github.com/VixenCreations/Fish-Appraiser-Engine.git
cd Fish-Appraiser-Engine
```

**2. Install & Bootstrap**
Run the installer script located in the `Scripts` folder. *(Note: Right-click and select **Run as Administrator** to allow silent installation of missing core software).*
```cmd
Scripts\install.bat
```

**3. Boot the Server**
Start the engine using the automated start script.
```cmd
Scripts\start.bat
```

---

## 🐧 Linux Deployment (Ubuntu/Debian)

**1. Get the Engine**
```bash
git clone https://github.com/VixenCreations/Fish-Appraiser-Engine.git
cd Fish-Appraiser-Engine
```

**2. Install & Bootstrap**
Make the scripts executable, then run the installer. The Linux bootstrapper requires `sudo` to safely fetch and install NodeSource and Git repositories.
```bash
chmod +x Scripts/*.sh
sudo ./Scripts/install.sh
```

**3. Boot the Server**
```bash
./Scripts/start.sh
```

---

## ⚙️ Operations Toolkit

All daily operational tasks are managed via the utilities located in the `Scripts/` directory. You do not need to manually navigate directories or manage Node.js processes; the scripts dynamically lock to the project context regardless of where you run them from.

* **`start`** - Boots the Node.js server.
* **`restart`** - Finds any running instances of the engine, gracefully terminates them, and boots a fresh instance.
* **`update`** - Connects to GitHub, forces a sync with the latest `main` branch, and prompts to restart the server.
* **`install`** - The master bootstrapper. Validates your OS environment, installs missing system packages via Winget/APT, and compiles the Node packages.