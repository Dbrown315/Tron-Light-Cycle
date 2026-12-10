# LCD menu and scoreboard

The Pygame app in `display.py` runs fullscreen on the Raspberry Pi 5. It handles player setup, the scoreboard, round results, and BLE connection indicators. It also runs the game session and sends each frame to the LED matrix when the matrix driver is enabled.

## Launch

From the repository root, use the Python environment from the [matrix setup](../Matrix/README.md#raspberry-pi-5-matrix-setup). For desktop simulation, install `pygame` and `numpy` in a virtual environment. Install `bleak` as well if you want to test controllers in simulation mode.

```bash
python3 GUI/display.py --ble
python3 GUI/display.py --simulate
```

The first command runs the arcade with the physical matrix and BLE controllers. The second uses the board preview built into the GUI and supports mouse and keyboard input. Add `--ble` to the second command to test controllers with the preview.

Use `--display 1` when the LCD is the second display listed by Pygame. Display numbering starts at 0. The `--ticks` option sets rider movement in cells per second and defaults to 8. It accepts values greater than 0 through 30.

## Controls

| Screen | BLE controller | Mouse and keyboard |
| --- | --- | --- |
| Setup | D-pad moves the highlight. A selects a color control, **Edit Name**, or **Start**. | Click the menu controls. |
| Name entry | D-pad moves across the on-screen keyboard. A selects a key. B deletes the last character. Select **Done** to confirm or **Cancel** to discard. | Click the keys or type. Use Backspace to delete, Enter to confirm, or Esc to cancel. |
| Active round | D-pad steers. | W/A/S/D steers Player 1. The arrow keys steer Player 2. |
| Round or match over | Select **Next Round** or **New Match** with A. | Click the button or press Space. |

**Restart** returns to setup and resets the score, names, and colors. **New Match** resets the score and keeps the current players' settings for the next match. On a fresh launch, names return to their defaults. Use **Exit** or press Esc outside the name editor to close the app.

With `--ble`, the app shows whether each controller is online. If a controller stays offline, check its advertised name and the Pi's adapter with the [BLE receiver guide](../Pi/README.md).
