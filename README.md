# Testaccino ☕ — QA Automation & Exploratory Testing IDE

**Testaccino** is a modern cross-platform QA test automation desktop IDE powered by **Playwright** and **Electron**. Visually record web interactions, run real-time **Exploratory Testing**, build reusable & data-driven test suites, test REST/GraphQL APIs with variable chaining, and export executive reports (`.xlsx`, `.html`, `.pdf`, BDD Gherkin, Playwright `.spec.ts`, and CI/CD pipelines).

> **Latest Release:** `v1.3.0` • **Created by:** Yayang Taopik • **Published by:** Appyeay

---

## Download Installer (GitHub Releases)

Visit the **[Releases](../../releases/latest)** page and download the installer for your operating system:

| Platform | Architecture | Installer File | Notes |
| :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (M1/M2/M3/M4) | `Testaccino-1.3.0-arm64.dmg` / `.zip` | Recommended for modern Macs |
| **macOS** | Intel | `Testaccino-1.3.0-x64.dmg` / `.zip` | For Intel-based Macs |
| **macOS** | Universal | `Testaccino-1.3.0-universal.dmg` / `.zip` | Works on both Apple Silicon & Intel |
| **Windows** | 64-bit (`x64`) | `Testaccino Setup 1.3.0.exe` / `Testaccino 1.3.0.exe` (Portable) | Windows 10 / 11 |
| **Linux** | 64-bit (`x64`) | `Testaccino-1.3.0.AppImage` / `testaccino_1.3.0_amd64.deb` | Ubuntu, Debian, Fedora, Arch, etc. |

---

## What's New, Improved & Fixed in `v1.3.0`

### ✨ New Features
- **Auth Session Persistence (`storageState`):** Save authenticated browser sessions (cookies + `localStorage`) per project/environment and reuse them automatically across single playback and batch suite runs without repeated logins.
- **Suite-Level Dataset Execution:** Attach a project dataset and row (`Row #N` or `All Rows` loop) directly in Batch Runner & Saved Test Suites so `${variable}` placeholders resolve consistently across every test case in a folder or suite.
- **Recursive Nested Subfolders & 16-Icon Folder Picker:** Organize collections across unlimited subfolder levels with hover tooltip counts (subfolders + test cases) and custom folder icons persisted in SQLite & `.testaccino`.
- **Multi-Select & Bulk Operations:** Select All, individual checkboxes, and `Shift+Click` range selection in both **Reproduce Steps** (bulk Pass/Fail/Blocked/Reset/Delete) and **Collections** (recursive folder selection + bulk Move/Duplicate/Delete).
- **Human-Readable Reproduce Steps (10 Languages) & QA Matrix Export:** Switch between **Readable (QA)** and **Technical (DOM)** step views; localized human-readable steps are included across Excel (`.xlsx`), CSV, TestRail CSV/XML, Copy TSV, Markdown, QA Matrix, and HTML/PDF reports.
- **Failed Step Diagnostic Card + 1-Click Jump:** Shows the exact failing step `#N`, summary, error details, failure screenshot preview, and a **`Go to Step #N`** button that scrolls, highlights, and opens the step in the Inspector.
- **File Upload (`<input type="file">`) & `maximize_window` Step:** Records uploaded files into project `_uploads/` and replays via Playwright `locator.setInputFiles(...)`; records & replays browser window maximization (auto-record, Floating HUD `⤢` button, CDP `Browser.setWindowBounds`, manual step, and codegen).
- **6-Step Interactive First-Time App Tour:** Guided walkthrough with miniature UI previews (auto-opens on first run and re-openable anytime from **Settings**).

### 🚀 Improvements
- **Pro-IDE Density & UI De-Slop Refactor:** Removed decorative amber/yellow containers and oversized elements, tightened spacing/padding for higher information density, deduplicated repeated toolbar buttons, and bundled the local offline **Quicksand** variable font.
- **100% 10-Language i18n Parity & RTL Support:** Translated all `611/611` static UI phrases across all 10 languages (`en`, `id`, `ms`, `th`, `de`, `fr`, `zh`, `ja`, `ko`, `ar`) and standardized `dir="rtl"` + `max-h-[85vh]` modal scrolling.

### 🐛 Bug Fixes
- **SQLite Persistence Completeness:** Added idempotent schema columns (`meta_json`, `raw_json`, `description`, `version`, `folder_icons_json`) so scripts, folder paths, API responses, screenshots, and element metadata survive restarts.
- **Concurrent Batch Runner & API Runner Fixes:** Resolved concurrent playback browser/pause deadlock, added `${VAR}` + regex-safe variable substitution in API runner, and fixed API tab rendering (`Request & Body`, `Assertions`, `Response`) + automatic Web/API tab switching.
- **UI & Layout Overlap Fixes:** Added missing CSS layout utilities, fixed modal `<select>` and search-icon padding collisions, fixed scenario card icon overlap, and fixed Top Bar title clipping.
- **Security & Stability:** Bound local WebSocket server to `127.0.0.1` with Origin check, escaped HTML/PDF report interpolation against XSS, guarded Playwright export against path traversal, cleaned up macOS window re-activation listeners, and added fallback handling for legacy `C:\fakepath\` uploads.

---

## Key Features (`v1.3.0`)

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
1. Download `Testaccino Setup 1.3.0.exe` from the Releases page.
2. Double-click the installer to launch setup.
3. **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"*, click **More info** → **Run anyway**.
4. Follow the installation wizard (custom install directory and Desktop/Start Menu shortcuts supported).

#### Option B — Portable (`.exe`)
1. Download `Testaccino 1.3.0.exe` (Portable).
2. Place it in any folder and double-click to run immediately without installation.

---

### 3. Linux (64-bit)

#### Option A — AppImage (All Distributions)
```bash
chmod +x Testaccino-1.3.0.AppImage
./Testaccino-1.3.0.AppImage
```
*(On Ubuntu 22.04/24.04, if AppImage does not launch, install `libfuse2`: `sudo apt install libfuse2`.)*

#### Option B — Debian / Ubuntu Package (`.deb`)
```bash
sudo dpkg -i testaccino_1.3.0_amd64.deb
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
