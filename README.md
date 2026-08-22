# Flash Anzan Solver

**Flash Anzan Solver** is a high-performance Chrome extension designed for automated puzzle extraction, calculation, and auto-filling on fast-paced mental arithmetic or puzzle platforms. 

Instead of heavy or slow external OCR methods, this extension features a **Direct DOM Extractor** engine. By parsing live mathematical elements directly from the webpage DOM (such as numbers, operators, and rendered mathematical structures), it achieves near-instantaneous and precise puzzle recognition at extreme speeds.

---

## Key Features

* **Direct DOM Extraction:** Swiftly reads puzzle modes and mathematical expressions straight from live DOM elements without relying on heavy image-processing workflows.
* **Smart Math Engine (`solver.js`):** Instantly processes and solves targeted numerical problems and expressions.
* **Manifest Version 3 Architecture:** Built on modern Chrome extension standards, utilizing background service workers and content scripts[cite: 13].
* **Modular Structure:** Clean codebase split into background workers, interactive popup interfaces, content scripts, and a core math engine[cite: 13].

---

## Project Structure

* `manifest.json` — Extension configuration and Manifest V3 permissions[cite: 13]
* `background.js` — Background service worker managing extension state and runtime messaging[cite: 13]
* `content.js` — Content script responsible for DOM inspection, text extraction, and input auto-filling[cite: 13]
* `solver.js` — Core calculation engine for computing solutions[cite: 13]
* `popup.html` / `popup.css` / `popup.js` — Extension user interface popup controls and state binding[cite: 13]

---

## Installation & Usage

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click **Load unpacked** and select the folder containing the Flash Anzan Solver extension files.
4. Open your target game or puzzle page, trigger the extension popup, and watch it extract and solve instantly[cite: 13].
