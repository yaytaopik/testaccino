# Testaccino ☕ — QA Automation & Exploratory Testing IDE

**Testaccino** is a modern cross-platform QA test automation desktop IDE powered by **Playwright** and **Electron**. Visually record web interactions, run real-time **Exploratory Testing**, build reusable & data-driven test suites, test REST/GraphQL APIs with variable chaining, and export executive reports (`.xlsx`, `.html`, `.pdf`, BDD Gherkin, Playwright `.spec.ts`, and CI/CD pipelines).

> **Latest Release:** `v1.2.0` • **Created by:** Yayang Taopik • **Published by:** Appyeay

---

## Screenshots ##
<img width="677" height="425" alt="Screenshot at Dec 15 05-25-02" src="https://github.com/user-attachments/assets/5d528d06-f2ca-4a6f-b875-195abd989ee2" />
<img width="675" height="426" alt="Screenshot at Dec 15 05-25-21" src="https://github.com/user-attachments/assets/6b52cb40-920f-4623-bf80-8bc77b2d355b" />
<img width="671" height="423" alt="Screenshot at Dec 15 05-25-40" src="https://github.com/user-attachments/assets/bdfc5303-2763-4029-957b-2550148d6273" />
<img width="675" height="423" alt="Screenshot at Dec 15 05-26-00" src="https://github.com/user-attachments/assets/5a913f5e-4775-4b9b-a214-b4cc2538cb80" />
<img width="750" height="438" alt="Screenshot at Dec 15 05-26-46" src="https://github.com/user-attachments/assets/9d819469-d350-4e83-8796-ae174f5b2b62" />

## Download Installer (GitHub Releases)

Visit the **[Releases](../../releases/latest)** page and download the installer for your operating system:

| Platform | Architecture | Installer File | Notes |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (M1/M2/M3/M4) | `Testaccino-1.2.0-arm64.dmg` / `.zip` | Recommended for modern Macs |
| **macOS** | Intel | `Testaccino-1.2.0-x64.dmg` / `.zip` | For Intel-based Macs |
| **macOS** | Universal | `Testaccino-1.2.0-universal.dmg` / `.zip` | Works on both Apple Silicon & Intel |
| **Windows** | 64-bit (`x64`) | `Testaccino Setup 1.2.0.exe` / `Testaccino 1.2.0.exe` (Portable) | Windows 10 / 11 |
| **Linux** | 64-bit (`x64`) | `Testaccino-1.2.0.AppImage` / `testaccino_1.2.0_amd64.deb` | Ubuntu, Debian, Fedora, Arch, etc. |

---

## Key Features (`v1.2.0`)

- **Visual Web Recorder & Post-Recording Save:** Capture clicks, text inputs, dropdowns, toggles, and URL navigations directly in Chrome with 4-tier fallback selectors (`Primary TestID/ID → ARIA → CSS → XPath`). Includes a **⏹ Stop** button on the Chrome Floating Toolbar and an automatic **Save Recorded Steps** dialog to save into a **New Test Case** or an **Existing Test Case** (*Append* / *Replace*).
- **Exploratory Testing Mode:** Evaluate each step in real time (**Pass / Fail / Blocked**), compare **Expected vs Actual Results**, log bug notes, and attach **Evidence Screenshots** directly from the Chrome Floating Bar or Desktop IDE.
- **Multi-Browser, Headless Mode & 1-Click Self-Healing:** Execute tests across **Chrome (Chromium)**, **Firefox**, and **Safari (WebKit)** in **Headed** (visible) or fast **Headless** (background) mode. When a primary selector breaks but a fallback succeeds, repair it permanently in 1 click via the **Self-Healed** badge.
- **Katalon-Style Automation Suite:**
  - **Call Test Case (`call_scenario`):** Reuse shared flows (such as Login) across multiple scenarios with circular-call protection.
  - **Data-Driven Loop Runner:** Automatically run a scenario across dozens of CSV/table dataset rows with live per-row `PASS/FAIL` status.
  - **Batch Runner, Saved Test Suites & Run History:** Run entire projects, folders, or saved suites sequentially or in parallel (`2x`–`4x` workers) and inspect the last 50 runs in the Project Dashboard.
- **REST / GraphQL API Testing & Variable Chaining:** Send HTTP requests, validate JSONPath assertions, and automatically extract values (e.g., `$.data.token`) into Project Environment Variables.
- **Multi-Format Reports & CI/CD Export:**
  - **Native Microsoft Excel (`.xlsx`):** Genuine OpenXML workbook with styled headers, frozen header row, auto-filter, status colors, and zero Excel warning popups.
  - **Interactive HTML Report (`.html`)** & **Print-Ready PDF Report (`.pdf`)** with SVG charts and full Exploratory Testing evaluation tables.
  - **Playwright `.spec.ts`**, **BDD Gherkin `.feature`**, **TestRail CSV/XML**, and **CI/CD YAML** (GitHub Actions, GitLab CI, Jenkins, Bitbucket).
- **10 Languages & Built-in Complete Guide (`?`):** Supports **EN, ID, MS, TH, DE, FR, ZH, JA, KO, AR (RTL)** with a dedicated **Tutorial & Guide** window accessible via the **`?`** button in the Top Bar.
- **1 Project = 1 Folder Storage:** Automatic workspace organization (`~/Documents/Testaccino`) backed by a real-time local SQLite WAL database.

---

## Installation Guide

### 1. macOS (Apple Silicon & Intel)

1. Download the `.dmg` matching your Mac architecture (`arm64` for Apple Silicon, `x64` for Intel, or `universal`).
2. Double-click the `.dmg` file and drag **Testaccino.app** into your **Applications** folder.
3. **Gatekeeper Note (Unsigned Public Build):** Because this open-source/indie release is not Apple-notarized yet, if macOS displays *"Apple could not verify Testaccino"* or *"Testaccino is damaged and can't be opened"*, open **Terminal** and run this command **once**:
   ```bash
   xattr -cr /Applications/Testaccino.app
   ```
4. Launch **Testaccino** from Launchpad or your **Applications** folder.

---

### 2. Windows (Windows 10 / 11 — 64-bit)

#### Option A — Installer (`.exe` Setup)
1. Download `Testaccino Setup 1.2.0.exe` from the Releases page.
2. Double-click the installer to launch setup.
3. **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"*, click **More info** → **Run anyway**.
4. Follow the installation wizard (custom install directory and Desktop/Start Menu shortcuts supported).

#### Option B — Portable (`.exe`)
1. Download `Testaccino 1.2.0.exe` (Portable).
2. Place it in any folder and double-click to run immediately without installation.

---

### 3. Linux (64-bit)

#### Option A — AppImage (All Distributions)
```bash
chmod +x Testaccino-1.2.0.AppImage
./Testaccino-1.2.0.AppImage
```
*(On Ubuntu 22.04/24.04, if AppImage does not launch, install `libfuse2`: `sudo apt install libfuse2`.)*

#### Option B — Debian / Ubuntu Package (`.deb`)
```bash
sudo dpkg -i testaccino_1.2.0_amd64.deb
sudo apt-get install -f
```
Then open **Testaccino** from your Application Menu.

---

## Post-Installation Setup

### 1. Choose Your Default Workspace Folder
On first launch, select your workspace root folder (default: `Documents/Testaccino`). Every project is stored cleanly as **1 Project = 1 Folder** containing its `.testaccino` bundle, screenshots, reports, and videos.

### 2. Enable Firefox & Safari (WebKit) Browser Drivers
System Google Chrome works out of the box. To run automation in **Firefox** and **Safari (WebKit)**:
- Open **Settings (⚙) → Playwright Framework & Browser Drivers → Check for Updates** inside Testaccino, **or**
- Run in Terminal (if Node.js is installed):
  ```bash
  npx playwright install firefox webkit
  ```

### 3. Open the Built-in Complete Guide
Click the **`?`** button in the Top Bar anytime to open the **Testaccino Complete Guide & Tutorial** window (available in all 10 languages).

---

## Tech Stack & Credits

- **Created by:** **Yayang Taopik**
- **Published by:** **Appyeay**
- **Desktop & Automation Engine:** Electron 45 • Playwright 1.64 (Chromium, Firefox, WebKit) • Chrome Extension MV3 • Native SQLite (WAL)
- **Languages & Core Stack:** TypeScript • JavaScript (Node.js) • React 19 • Vite 8 • Zustand 5 • HTML5 / CSS3 • WebSocket Bridge • Native OOXML (`.xlsx`)

---

## License & Support

Copyright © 2026 **Appyeay** — Created by **Yayang Taopik**.  
Report bugs or request features via the **[Issues](../../issues)** tab.
