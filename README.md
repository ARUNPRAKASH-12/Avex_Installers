# Avex — Private Developer Assistant

**Version:** 1.0.0  
**Author:** Arunprakash  
**Platform:** Windows & Linux

---

Avex is a private developer assistant that runs entirely on your local machine. It integrates AI capabilities through Ollama, Git/GitHub support, and a clean graphical interface — all without sending your data to any external server.

---

## Table of Contents

- [Requirements](#requirements)
- [Installation — Windows](#installation--windows)
- [Installation — Linux](#installation--linux)
- [Ollama & AI Features](#ollama--ai-features)
- [Uninstalling Avex](#uninstalling-avex)
- [Troubleshooting](#troubleshooting)

---

## Requirements

### Windows
- Windows 10 or later (64-bit)
- Internet connection during installation (for dependency downloads)

### Linux
- A Debian/Ubuntu, Fedora, or Arch-based distribution
- **Python 3** with `tkinter` and `venv` support
- Internet connection during installation

---

## Installation — Windows

### Step 1 — Run the Installer

1. Download **`Avex-Setup-1.0.0-Windows.exe`**.
2. Double-click the installer to launch it.
3. If a **Windows SmartScreen** or UAC prompt appears, click **"More info" → "Run anyway"** to proceed.

### Step 2 — Follow the Setup Wizard

The installer will walk you through a few steps:

- Choose the installation directory (default is recommended).
- Allow the installer to set up Python dependencies automatically.

### Step 3 — Ollama Prompt (Important)

During installation, the installer checks whether **Ollama** is already installed on your system.

**If Ollama is NOT detected**, the following dialog will appear:

```
Ollama is not installed on this system.
Would you like to download and install Ollama now?

  [ Yes ]   [ No ]
```

> **Click "No".**

You do not need to install Ollama during setup. Avex works fully without it at this stage. Once Avex is installed, you can **enable and install Ollama at any time directly from within the Avex application** — no need to re-run the installer.

See [Ollama & AI Features](#ollama--ai-features) for how to do this after installation.

### Step 4 — Complete the Installation

- Click **"Finish"** when the installer is done.
- Avex will appear in your **Start Menu** and optionally as a **Desktop shortcut**.

### Step 5 — Launch Avex

- Open **Avex** from the Start Menu or Desktop shortcut.
- The application window will open and Avex is ready to use.

---

## Installation — Linux

### Step 1 — Verify Prerequisites

Ensure Python 3 and tkinter are installed before running the installer.

**Ubuntu / Debian:**
```bash
sudo apt install python3 python3-pip python3-tk python3-venv
```

**Fedora:**
```bash
sudo dnf install python3 python3-pip python3-tkinter
```

**Arch Linux:**
```bash
sudo pacman -S python python-pip tk
```

### Step 2 — Make the Installer Executable

Open a terminal in the folder containing the installer and run:

```bash
chmod +x Avex-Setup-1.0.0-Linux.sh
```

### Step 3 — Run the Installer

```bash
./Avex-Setup-1.0.0-Linux.sh
```

The installer will automatically:

| Step | Action |
|------|--------|
| 1/6 | Verify Python 3 and tkinter |
| 2/6 | Extract application files to `~/.local/share/avex` |
| 3/6 | Install Python dependencies (inside a virtual environment) |
| 4/6 | Check for Git and install it automatically if missing |
| 5/6 | Create a terminal launcher at `~/.local/bin/avex` |
| 6/6 | Create a desktop application entry for your app menu |

### Step 4 — Launch Avex

**From the terminal:**
```bash
avex
```

> If the `avex` command is not found, add `~/.local/bin` to your PATH:
> ```bash
> echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
> source ~/.bashrc
> ```

**From the application menu:**  
Search for **"Avex"** in your desktop environment's application launcher (GNOME, KDE, etc.).

---

## Ollama & AI Features

Ollama powers the local AI features inside Avex. You do **not** need to install Ollama during the initial setup — it can be installed and managed at any time from inside the app.

### Enabling Ollama After Installation

1. Open the **Avex** application.
2. Navigate to the **Settings** or **AI / Ollama** section in the app.
3. Click **"Enable Ollama"** or **"Install Ollama"**.
4. Avex will handle the download and setup for you.

### Why Skip Ollama During Windows Installation?

Clicking **"No"** at the Ollama prompt during setup is recommended because:

- Avex is fully functional for non-AI tasks without Ollama.
- You can install Ollama later when you actually need the AI features.
- Installing through Avex gives you a guided, integrated setup experience.
- It keeps the initial installation fast and lightweight.

---

## Uninstalling Avex

### Windows

1. Open **Settings → Apps & Features** (or **Control Panel → Programs**).
2. Find **"Avex"** in the list and click **Uninstall**.
3. Follow the uninstall wizard.

### Linux

Run the following commands in a terminal:

```bash
rm -rf ~/.local/share/avex
rm -f ~/.local/bin/avex
rm -f ~/.local/share/applications/avex.desktop
```

---

## Troubleshooting

### Windows

| Problem | Solution |
|---------|----------|
| Installer is blocked by SmartScreen | Click "More info" → "Run anyway" |
| Avex does not open after install | Try running as Administrator |
| AI features not working | Open Avex → Settings → Install Ollama |

### Linux

| Problem | Solution |
|---------|----------|
| `python3-tk` not found error | Install tkinter: `sudo apt install python3-tk` |
| `avex` command not found | Add `~/.local/bin` to your `$PATH` (see Step 4) |
| App not appearing in menu | Run `update-desktop-database ~/.local/share/applications` |
| Permission denied on installer | Run `chmod +x Avex-Setup-1.0.0-Linux.sh` first |

---

## Support

For issues, feedback, or contributions, please contact the developer or open an issue in the project repository.

---

*Avex — Your private developer assistant, running entirely on your machine.*
