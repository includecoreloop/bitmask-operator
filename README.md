# BITMASK // OPERATOR

A futuristic 4-bit logic puzzle game built with Three.js in a single self-contained HTML file.

**Play online:** https://includecoreloop.github.io/bitmask-operator/

![BITMASK // OPERATOR](./preview.jpg)

## About the Game

- **Single-File & Zero Setup:** Runs directly from `index.html` in any modern browser without a build step or local server.
- **LED Schematic Modules:** Every 4-bit value is rendered as 4 circular LEDs (`lit = 1`, `unlit = 0`) inside a sci-fi circuit module.
- **Live Pre-Calculator:** Preview the exact outcome before committing, with coral `Δ` rings highlighting which bits flipped relative to **Input A**.
- **7 Bitwise Operators:** Binary (`XOR`, `AND`, `OR`) and unary (`NOT`, `SHL`, `SHR`, `PASS`).
- **Dynamic Targets & Scoring:** Matched targets regenerate automatically; every operation and undo increments your **STEPS** counter.

## How to Play

1. **Inspect the 3 Targets** at the top (`TARGET 01` – `TARGET 03`).
2. **Select Tiles & Operator:**
   - For **binary operators** (`XOR ^`, `AND &`, `OR |`), select two tiles (**A** and **B**) from the 4×4 grid.
   - For **unary operators** (`NOT ~`, `SHL <<`, `SHR >>`), select one tile (**A**).
   - Use **`PASS =`** when a single tile already matches a target (shown with a `= T01/T02/T03` badge) to clear it directly.
3. **Check the Pre-Calculator** and click **SUBMIT** (or press `Enter`):
   - **Target Match:** Selected tile(s) are cleared from the board and the matched target regenerates.
   - **No Match (Binary):** The result replaces **B**, while **A** is replaced by a new random 4-bit schematic.
   - **No Match (Unary):** The result replaces **A** in place.
4. **Clear all 16 tiles** in as few steps as possible! Use **UNDO** (`Z`) to revert a move at the cost of **+1 step**.

## Controls

- **Click tile:** Select / deselect **A** or **B**
- **`1` – `7`:** Switch operator (`XOR`, `AND`, `OR`, `NOT`, `SHL`, `SHR`, `PASS`)
- **`Enter`:** Submit operation
- **`Esc`:** Clear selection / close modal
- **`Z`:** Undo last move (`+1` step)
