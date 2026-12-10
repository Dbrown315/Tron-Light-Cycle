# TRON Light Cycles

Clemson University ECE 4960 Senior Design, Fall 2026, Team 9.

We built a two-player arcade game with two Bluetooth Low Energy (BLE) controllers, a Raspberry Pi 5, and a 64 × 64 HUB75 RGB LED matrix. A separate 7-inch HDMI LCD shows the setup menu, controller status, and score. The Pi runs the game and drives the LED matrix through an Adafruit RGB Matrix Bonnet.

Each handheld uses a BLE-capable Raspberry Pi Pico-series board. MicroPython reads six active-low GPIO buttons, debounces each press, and sends the button event to the Pi. The Pi assigns the event to a player and routes it to the menu or the game.

## Run the arcade

On the Raspberry Pi 5, follow the [matrix setup](Matrix/README.md#raspberry-pi-5-matrix-setup) to install the project dependencies and set up access to the matrix driver. Upload the [controller firmware](Pico/controller/README.md) and give the two boards distinct names (`TRON-P1` and `TRON-P2`).

From the repository root, with the virtual environment active, run this command from the Pi desktop.

```bash
python3 GUI/display.py --ble
```

Add `--display 1` if the HDMI LCD is the second display listed by Pygame. On the setup screen, check that both controllers are online. Choose names and different trail colors, then select **Start**. The direction pad moves through menus or steers during play. **A** selects the highlighted menu action. **B** deletes a character in the name editor.

Both riders move one cell at a time and leave trails. Hitting a wall or either trail ends the round. If both riders crash on the same update, the round is a tie and neither player scores. The first player to win three rounds wins the match.

## Try it on a computer

With Python 3.10 or newer, create and activate a virtual environment, then run these commands from the repository root. The fullscreen GUI includes a board preview. Use the mouse for menus, **W/A/S/D** for Player 1, and the **arrow keys** for Player 2.

```bash
python -m pip install pygame numpy
python GUI/display.py --simulate
```

## Repository guide

| Area | What it contains |
| --- | --- |
| [GUI](GUI/README.md) | Pygame menu, name entry, scoreboard, and controls |
| [Matrix](Matrix/README.md) | Game engine, RGB matrix driver, simulator, and tests |
| [Pi](Pi/README.md) | BLE receiver, packet layout, and connection checks |
| [Pico controller](Pico/controller/README.md) | MicroPython firmware, button wiring, and upload steps |

See [Credits](CREDITS.md) for contributors and source code references.
