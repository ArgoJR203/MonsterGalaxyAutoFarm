# Monster Galaxy Auto-Farm

A computer-vision automation bot and **WebApp control panel** for farming battle resources (XP, Blue Coffee, drops) on **Monster Galaxy** (`https://monstergalaxy.online`).

Run the game inside an isolated background Playwright Chromium browser so you can **switch tabs, browse, or work freely without losing your mouse cursor**, and configure everything from a browser dashboard at `http://127.0.0.1:8000`.

---

## Features

- **Background Browser Automation (WebApp Mode):** Runs the game in a dedicated Chromium session (`.browser_profile/`) with `page.screenshot()` and `page.mouse.click()`, leaving your main browser and physical mouse untouched.
- **Interactive Map Node Picker:** Preview the live game canvas in the dashboard and click any node on the overworld map to save and farm custom coordinates.
- **Custom Party Priority Order:** Enable/disable squad slots `1–6` and reorder their priority (e.g., `2 → 3 → 1`) so protected or low-level Mogas are skipped.
- **Priority-Ordered 8-State FSM:** Evaluates states from `QUEST_COMPLETE` → `CAPTURE_POPUP` → `BATTLE_VICTORY` → `BATTLE_SELECT_MOGA` → `BATTLE_ACTIVE` → `BATTLE_READY` → `NODE_POPUP` → `MAP_IDLE`.
- **Quest Complete Auto-Dismiss (`✓`):** Automatically clicks the checkmark button when a `QUEST COMPLETE!` popup appears on the map.
- **Accidental Capture Modal Failsafe (`X`):** Detects if `CAPTURE` was accidentally opened mid-battle and closes it automatically so combat resumes.
- **Smart Upper-Skill PP Fallback & Mid-Battle Squad Switching:** Uses only **Upper-Left** and **Upper-Right** skills (never the two lower skills). Automatically detects when the primary upper skill is dimmed/out of PP and switches to the secondary upper skill; when **both** upper skills are out of PP, automatically swaps to the next alive team member in your party priority order (or halts safely if all enabled Mogas are out of PP).
- **Multi-Island & Multi-Arena Background-Invariant Vision:** Uses a universal overworld map anchor (`templates/map_anchor.png`), DOM `<canvas>` locking in Playwright, micro-scale template matching, masked `CHOOSE YOUR MOGA` text matching, and trimmed `Continue` button matching so the bot works reliably across any world map/island and arena background. (When switching to a new island or node, use **Pick Node on Preview** in the WebApp or update `COORDS["farm_node"]`.)
- **Rare Moga Finder & Hunt Mode (Super Rare / Epic / Legendary):** Detects target rarity encounters (`Super Rare`, `Epic`, and/or `Legendary`) by their colored enemy header, immediately pauses the bot with a glowing dashboard banner and Web Audio chime so you can capture manually, and optionally auto-RUNs from non-target Mogas to hunt faster.
- **3-Tick Alive Check Debounce & Dry-Run Mode:** Retries transient battle-entry frames before halting, and supports dry-run logging without clicking.
- **Classic Desktop Mode Included:** Still includes the standalone `mss` + `pyautogui` CLI runner (`python bot.py`).

---

## Project Structure

```text
MonsterGalaxyAutoFarm/
├── README.md
├── install.bat               # One-click Windows setup (creates .venv, installs deps & Chromium)
├── start.bat                 # One-click Windows launcher (starts WebApp & opens dashboard)
├── requirements.txt          # Python dependencies
├── config.py                 # Reference dimensions, template paths, and default coordinates
├── vision.py                 # Canvas detection, template scaling/matching, and HP bar scanner
├── settings_store.py         # Thread-safe JSON persistence (settings.json)
├── engine.py                 # Background Playwright worker & 8-state FSM controller
├── webapp.py                 # FastAPI server & API endpoints
├── web/
│   └── index.html            # WebApp dashboard UI (node picker, party priority, live logs)
├── bot.py                    # Classic desktop-window CLI mode (mss + pyautogui)
├── tools/
│   └── setup_wizard.py       # Interactive ROI template cropper & calibration overlay tool
└── templates/                # Reference UI landmark PNGs
    ├── quest_ok.png          # "QUEST COMPLETE!" checkmark button
    ├── capture_modal.png     # Capture modal "Moga Cash:" header (failsafe)
    ├── battle_continue.png
    ├── choose_moga.png
    ├── battle_capture.png
    ├── battle_red_go.png
    ├── popup_go.png
    ├── map_anchor.png        # Overworld sidebar chevron (collapsed 'v', opaque against snow/weather)
    └── map_anchor_open.png   # Overworld sidebar chevron (expanded '^', opaque against snow/weather)
```

---

## Prerequisites

- **OS:** Windows 10 / 11 (WebApp mode also works on Linux/macOS; CLI `bot.py` uses Windows DPI APIs)
- **Python:** 3.10 or newer

---

## Quick Start (Windows — Beginner Friendly)

1. Make sure **Python 3.10+** is installed (check **"Add Python to PATH"** during setup).
2. Double-click **`install.bat`** *(first time only)* — automatically creates `.venv`, installs all Python packages, and downloads Playwright Chromium.
3. Double-click **`start.bat`** — starts the WebApp server and opens **http://127.0.0.1:8000** in your browser automatically.

---

## Manual Installation (Advanced / Non-Windows)

1. Clone the repository and enter the folder:
   ```bash
   git clone https://github.com/ArgoJR203/MonsterGalaxyAutoFarm.git
   cd MonsterGalaxyAutoFarm
   ```

2. *(Optional)* Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. Install Python dependencies:
   ```bash
   python -m pip install -r requirements.txt
   ```

4. Install Playwright's Chromium browser (required for WebApp mode):
   ```bash
   python -m playwright install chromium
   ```

---

## Usage (Recommended: WebApp Mode)

1. Double-click **`start.bat`** (or run `python webapp.py`) and open **http://127.0.0.1:8000**.
2. Click **Open Game Browser** — a dedicated Chromium window opens `https://monstergalaxy.online` (your login is saved locally in `.browser_profile/`).
3. Log in once and navigate to the overworld map.
4. Configure your setup in the WebApp UI:
   - **Pick a Farm Node:** Click **Pick Node on Preview**, click any node on the live map preview, give it a name, and click **Save & Use**.
   - **Set Party Priority:** Reorder slots `1–6` with `▲` / `▼` and uncheck any slot you want to skip.
   - **Combat & Safety:** Choose primary skill (Upper-Left or Upper-Right), `Max Primary Turns`, `Confidence Threshold`, toggle **Dry-Run**, or enable **Rare Moga Finder** (select `Super Rare`, `Epic`, and/or `Legendary` plus optional **Hunt Mode** to auto-RUN from non-target Mogas).
5. Click **Start**. You can now cover the Playwright browser window with other apps or switch tabs in your main browser while the bot farms in the background.

---

## Usage (Classic CLI Mode)

If you prefer running directly against your existing desktop browser window (note: uses your physical mouse cursor and requires the game window to stay visible on screen):

1. Check `WINDOW_TITLE` and `DRY_RUN` in [config.py](config.py).
2. Run:
   ```bash
   python bot.py
   ```
3. Move your mouse cursor to `(0, 0)` top-left corner at any time for emergency stop, or press `Ctrl + C`.

---

## Optional: Recalibrating Templates

If game UI buttons change, run the interactive cropper while your browser is visible:

```bash
python tools/setup_wizard.py
```

Inspect `calibration_overlay.png` to confirm coordinate alignment.

---

## Troubleshooting

- **Game pauses when Playwright window is minimized:** Do **not** minimize the Playwright Chromium window to the taskbar; instead, leave it open behind your other windows (the engine launches Chromium with background-throttling disabled for occluded windows).
- **`[HALT] No enabled alive Mogas found in priority list`**: Either all enabled squad slots fainted (`0 HP`) or all slots are unchecked in the Party Priority editor.
- **`[HALT] All enabled alive Mogas are out of usable upper skills (PP)`**: Every alive Moga in your priority list has run out of PP on both Upper-Left and Upper-Right skills. Heal/restore your squad before restarting.
- **`[WATCHDOG] No known screen matched`**: Check for depleted energy/coffee or an unexpected modal in the game browser window.

---

## Disclaimer

This project is provided for educational and personal automation purposes. Use responsibly and in accordance with the game's terms of service.
