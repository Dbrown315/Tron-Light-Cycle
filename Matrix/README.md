# Game engine and RGB matrix

The game engine moves both riders each tick on a 64 × 64 grid. It checks for walls, occupied cells, and both riders entering the same cell. Riders cannot reverse direction. A round ends when either rider crashes, and a simultaneous crash scores zero for both players. The first player to win three rounds wins the match.

`Game/frame_builder.py` converts the board to an RGB frame. `Game/matrix_renderer.py` sends it to the HUB75 panel with PioMatter, using the Adafruit Matrix Bonnet pinout and five row address lines. After a round, the matrix flashes a border in the winner's color or a red-and-white border for a tie.

## Raspberry Pi 5 matrix setup

Connect the 64 × 64 panel through the Matrix Bonnet using the [Adafruit wiring guide](https://learn.adafruit.com/rgb-matrix-panels-with-raspberry-pi-5/wiring). On Raspberry Pi OS, create a Python virtual environment and install the requirements from the repository root.

```bash
python3 -m venv ~/venvs/tron_venv
source ~/venvs/tron_venv/bin/activate
python3 -m pip install -r requirements.txt
```

<<<<<<< HEAD
```bash
python3 -m pip install -e .
python3 -m unittest discover -s Tests -v
```

The simulator automatically scans for both BLE controllers while remaining
playable with the keyboard. `TRON-P1` controls Player 1 and `TRON-P2` controls
Player 2; these advertised names are configured in `Pi/settings.env` and each
Pico's `settings.env`. One controller is enough to play against a keyboard player.
Do not run `Pi/ble_receiver.py` separately while playing: the simulator runs its
own receiver and needs to connect to the controllers itself.
=======
If the Pi reports a PIO permission error, follow the PIO subsystem rule instructions in the [Adafruit setup guide](https://learn.adafruit.com/rgb-matrix-panels-with-raspberry-pi-5/raspberry-pi-5-setup).
>>>>>>> origin/main

Run the hardware pattern from the repository root. It displays four squares for 10 seconds, then clears the panel.

```bash
python3 -m Matrix.Game.matrix_test
```

The older `color_test.py` and `label_test.py` scripts are set up for a 64 × 32 panel. For the 64 × 64 arcade with its LCD and controllers, launch [the integrated GUI](../GUI/README.md#launch) from the Pi desktop.

## Run the standalone simulator

The simulator draws the board in a Pygame window. With `pygame` installed, run from the repository root.

```bash
python3 -m Matrix.Game.simulator --keyboard-only
```

Use **W/A/S/D** for Player 1, the **arrow keys** for Player 2, **Space** to advance after a round or match, and **Esc** to quit. To use BLE, install `bleak` and omit `--keyboard-only`. The simulator starts its own receiver, so close any standalone receiver first. The keyboard stays active, so one player can use a controller while the other uses the keyboard. In the standalone simulator, A advances after a round or match and B has no assigned action.

The separate matrix demo accepts keyboard controls and lets you set the rider colors and movement speed. Run this command from the `Matrix` directory.

```bash
python3 -m Game.matrix_game --simulate
```

Omit `--simulate` to use the physical panel. In hardware mode, keep the small Pygame control window focused for keyboard input.

## Run the unit tests

With `pygame` and `numpy` installed, run these suites from the repository root. They cover the game engine, frame building, session state, input routing, name entry, and simulator behavior using test doubles where needed.

```bash
PYTHONPATH=Matrix python3 -m unittest discover -s Matrix/Tests -v
```
