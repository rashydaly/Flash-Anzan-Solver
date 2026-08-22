# Flash Anzan Solver

**Flash Anzan Solver** is a high-speed Chrome extension designed for automated numerical recognition and solving. Built for extreme speeds, it leverages an optimized local OCR engine combined with advanced image preprocessing techniques to capture and process digits with near-perfect accuracy[cite: 13].

---

## Key Features

* **Optimized Local OCR Engine:** Tailored specifically for fast and reliable numerical recognition[cite: 13].
* **Advanced Image Preprocessing:** Features **3.5x scaling** and **high-contrast binarization** to ensure near-perfect digit accuracy even under extreme operational speeds[cite: 13].
* **Manifest Version 3 Architecture:** Built on modern Chrome extension standards utilizing service workers and content scripts[cite: 13].
* **Modular Structure:** Clean separation of concerns with dedicated background scripts, UI popups, and a custom math solving engine[cite: 13].

---

## Project Structure

* `manifest.json` — Extension configuration and Manifest V3 permissions[cite: 13]
* `background.js` — Background service worker handling extension state and messaging[cite: 13]
* `content.js` — Content script for page interaction and data extraction[cite: 13]
* `solver.js` — Core mathematics and calculation engine[cite: 13]
* `popup.html` / `popup.css` / `popup.js` — Extension popup interface and controls[cite: 13]

---

## Installation & Usage

1. Open Google Chrome and go to `chrome://extensions/`.
2. Enable **Developer mode** in the top-right corner.
3. Click **Load unpacked** and select the folder containing the Flash Anzan Solver extension files.
4. Open your target application or game page, launch the extension popup, and let the OCR engine process numbers instantly[cite: 13].
