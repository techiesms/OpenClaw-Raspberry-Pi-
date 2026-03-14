
# 🦞 OpenClaw Installation Guide (Linux / Raspberry Pi)

This guide explains how to install **OpenClaw** step‑by‑step on **Linux or Raspberry Pi**.

You can share this file in your GitHub repository so users can simply open the link and follow the instructions in their browser.

---

# 1️⃣ Update Your System

Before installing new software, update your system packages.

```bash
sudo apt-get update
sudo apt-get upgrade
```

### Explanation

- **sudo apt-get update**
  - Downloads the latest package lists from the Debian/Ubuntu repositories.
  - This ensures your system knows about the latest available software versions.

- **sudo apt-get upgrade**
  - Installs the newest versions of all currently installed packages.

---

# 2️⃣ Install Essential Development Tools

These packages are required to download code and build dependencies.

```bash
sudo apt install -y git curl build-essential
```

### Explanation

- **git**
  - Used to download code from GitHub repositories.

- **curl**
  - A command‑line tool used to download files and scripts from the internet.

- **build-essential**
  - Installs compilers and development tools required to build many Node.js modules.

---

# 3️⃣ Install Node.js (Required for OpenClaw)

OpenClaw runs on **Node.js**, so we must install it first.

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
```

### Explanation

- The first command downloads and runs the **NodeSource setup script**.
- This script adds the **Node.js v24 repository** to your system.

- The second command installs:
  - **Node.js**
  - **npm (Node Package Manager)**

---

# 4️⃣ Verify Node.js Installation

Check if Node.js installed correctly.

```bash
node --version
npm --version
```

### Explanation

- **node --version**
  - Displays the installed Node.js version.

- **npm --version**
  - Displays the installed npm version.

---

# 5️⃣ Install OpenClaw

Now install OpenClaw using the official install script.

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Explanation

- This command downloads the **OpenClaw installer script**.
- The script automatically installs and configures OpenClaw on your system.

---

# 6️⃣ Run OpenClaw Onboarding

Start the OpenClaw setup wizard.

```bash
openclaw onboard
```

### Explanation

This command launches the **OpenClaw onboarding process**, which:

- Connects your device to OpenClaw services
- Configures integrations
- Prepares your system for automation

---

# 🚀 What You Can Do With OpenClaw

After installation you can:

- Automate tasks on your Raspberry Pi
- Run commands remotely
- Integrate with Telegram or other services
- Control files and scripts
- Build powerful AI-driven automations

---

# 📺 Tutorial

If you are following a YouTube tutorial, make sure you:

1. Run each command in order
2. Verify Node.js installation
3. Complete the OpenClaw onboarding process

---

# ⭐ Support

If you found this guide helpful, consider:

- Starring the repository ⭐
- Sharing it with others
