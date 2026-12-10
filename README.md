<div align="center">

# ⚙️ AutoGearRefiner

**A Python vision-automation bot that plays the gear-refining grind for you, plus an optimiser that works out which gear to wear.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-Tesseract-4B8BBE)
![Automation](https://img.shields.io/badge/Automation-PyAutoGUI-success)
![Status](https://img.shields.io/badge/Status-Personal%20project-lightgrey)

</div>

---

## 📖 Overview

In *Warriors & Adventure*, gear is improved by repeatedly **refining** it: every refine re-rolls its stats, and you may need hundreds or thousands of attempts to land the combination you want. Doing that by hand means thousands of repetitive clicks.

**AutoGearRefiner** automates the whole loop. It drives the game running in the **BlueStacks** Android emulator, reads the on-screen stats with **OCR**, decides whether each roll is worth keeping, locks the stats it wants, and carries on until it either gets the result or hits a budget you set.

The repo also contains a second tool, **`gear_combinations_for_max_skill_lvl.py`**, a standalone optimiser that searches gear combinations to find the best loadout for your target skill levels.

<div align="center">

![Coordinate visualisation mode](game_visualisation_example.png)

*Visualisation mode overlays the bot's click targets and OCR regions on a capture of the game window.*

</div>

---

## ✨ Features

- 🖱️ **GUI automation:** clicks, scrolls and navigates the game's inventory and refine screens with PyAutoGUI.
- 👁️ **Screen reading via OCR:** captures screen regions, pre-processes them with Pillow and reads stat text with Tesseract.
- 🎨 **Pixel-colour detection:** identifies high-rarity (orange) stats and detects popups by sampling pixel colours within a tolerance.
- 🔒 **Smart stat locking:** locks the stats you care about so further refines only re-roll the rest.
- 💰 **Budget limits:** stops gear at a maximum number of refine stones and coins, and protects a coin reserve for daily shop purchases.
- 🧭 **Calibration mode:** helps you capture the screen coordinates for your own setup.
- 🔍 **Visualisation mode:** draws every configured button and region over a screenshot so you can check alignment visually.
- 🪵 **JSON run logging:** writes a timestamped log of the run to `debug/automation_log.json`.
- 🛑 **Emergency stop:** press **F9** at any time. PyAutoGUI's fail-safe (mouse to the top-left corner) also works.
- 🧮 **Gear optimiser:** brute-forces valid gear combinations (respecting slot limits), reports the closest result if a perfect one is impossible, and suggests which items to swap.

---

## 🧠 How it works
1. The bot walks through your inventory, selecting one gear item at a time.
2. It opens the refine screen and screenshots the stat rows.
3. Each row is OCR'd and colour-checked against your `DESIRED_STATS`.
4. Wanted stats are locked, unwanted rolls are rejected, and the loop repeats until the target is met or the stone/coin budget runs out.
5. Everything is logged so you can review what happened afterwards.
### Overall Run
```mermaid
flowchart LR
    A([Gear tab open in inventory]) --> B[Pick the next gear item]
    B --> C{"Can this item be refined?"}
    C -- No --> B
    C -- Yes --> D{"Enough refine stones and coins?"}
    D -- No --> Z
    D -- Yes --> E[[Refine the item]]
    E --> F[Return to inventory]
    F --> G{"More items to process?"}
    G -- Yes --> B
    G -- No --> Z([Show summary of stones used])
```

### Refine for desired stats
```mermaid
flowchart LR
    A([Start refining item]) --> B["Lock any wanted stats already on the gear"]
    B --> C{"All Skills plus 2 other wanted stats locked?"}
    C -- Yes --> DONE([Success, keep the gear])
    C -- No --> D["Refine and check the new roll"]
    D --> E{"Wanted stat in the new roll?"}
    E -- Yes --> F["Save the roll and lock that stat"]
    F --> C
    E -- No --> G{"Out of budget, or All Skills taking too long?"}
    G -- No --> D
    G -- Yes --> P2([Move to Phase 2])
```

### Didn't get desired stats in budget - Locking orange to get refine refund
```mermaid
flowchart LR
    A([Phase 2 starts]) --> B["Unlock everything, then lock any orange stats already there"]
    B --> C{"3 orange stats locked, or out of budget?"}
    C -- Yes --> DONE([Finish item])
    C -- No --> D["Refine and check the new roll"]
    D --> E{"New orange stat?"}
    E -- Yes --> F["Save the roll and lock it"]
    E -- No --> G["Reroll"]
    F --> C
    G --> C
```

---

## 🧰 Tech stack

| Purpose | Library |
|---|---|
| Mouse / keyboard control | `pyautogui`, `keyboard` |
| Image capture and processing | `Pillow` (`ImageGrab`, `ImageEnhance`, `ImageFilter`) |
| OCR | `pytesseract` + [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) |
| Window management | `pywin32` (`win32gui`, `win32con`), `psutil` |
| Optimiser | Python standard library (`itertools`) |

---

## 🚀 Getting started

### Prerequisites

- **Windows** (the bot uses the Win32 API for window handling)
- **Python 3.x**
- [**BlueStacks**](https://www.bluestacks.com/) with the game installed
- [**Tesseract OCR**](https://github.com/UB-Mannheim/tesseract/wiki) installed locally

### Installation

```bash
git clone https://github.com/d-trew/AutoGearRefiner_WarriorsAndAdventure.git
cd AutoGearRefiner_WarriorsAndAdventure

pip install pyautogui pillow pytesseract keyboard pywin32 psutil
```

### Configuration

All settings live at the top of `GearRefine.py`.

| Setting | What it does |
|---|---|
| `TESSERACT_PATH` | Path to your `tesseract.exe` |
| `CALIBRATION_MODE` / `VISUALISATION_MODE` / `REFINE_SCAN_MODE` | Switch between setup and run modes |
| `DESIRED_STATS`, `DESIRED_STATS_AFTER_LOCK`, `DESIRED_STATS_NEEDED` | Which stats to look for and how many are required |
| `MAX_STONES_PER_NON_LUCK_GEAR` / `MAX_STONES_PER_LUCK_GEAR` | Refine-stone budget per item |
| `MAX_COINS_PER_*_GEAR`, `COINS_FOR_SHOP` | Coin budgets and the reserve to keep |
| `MAX_GEAR_ITEMS` | Number of items to process per session |
| `REFINE_DELAY`, `CLICK_DELAY` | Timing between actions (increase if BlueStacks is slow) |

> ⚠️ **Screen coordinates are specific to my setup.** The click targets and OCR regions (including negative X values for a secondary monitor) were calibrated for one monitor layout and one BlueStacks window size. You **must** recalibrate them for your own screen.

### Calibrating for your screen

1. Set `CALIBRATION_MODE = True` and run the script to capture the coordinates of each button and text region.
2. Copy the values into the coordinate constants in `GearRefine.py`.
3. Set `VISUALISATION_MODE = True` and run again to overlay everything on a screenshot, and check each marker lines up with the game.
4. Set both modes to `False` for a normal run.

### Running

```bash
python GearRefine.py
```

Press **F9** at any time to stop.

### Running the gear optimiser

Edit `SKILL_TARGETS`, `SLOT_LIMITS` and the `GEAR` list at the top of the file, then run:

```bash
python gear_combinations_for_max_skill_lvl.py
```

It prints the best loadouts it can find, shows every equally good result, and recommends changes if your target can't be fully reached.

---

## 📁 Project structure

```
.
├── GearRefine.py                          # The automation bot
├── gear_combinations_for_max_skill_lvl.py # Gear loadout optimiser
├── game_visualisation_example*.png        # Example visualisation-mode output
└── debug/                                 # OCR test images, captures and JSON run logs
```

---

## ⚠️ Disclaimer

This is a personal project built to learn about screen automation, OCR and computer vision in Python. Automating a game may break its terms of service, so use it at your own risk. This project is not affiliated with or endorsed by the game's developers.

---

## 📄 License

Released under the [MIT License](LICENSE).

## 👤 Author

**Daniel Trew**: [GitHub](https://github.com/d-trew) · [LinkedIn](https://www.linkedin.com/in/daniel-trew123/)
