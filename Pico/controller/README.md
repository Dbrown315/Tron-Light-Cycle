# Wireless Pico controller

Each controller runs MicroPython on a BLE-capable Raspberry Pi Pico-series board. It reads six buttons and sends one BLE notification per debounced press. Use the MicroPython firmware for the exact wireless board you have. [Raspberry Pi MicroPython setup](https://www.raspberrypi.com/documentation/microcontrollers/micropython.html)

## Wire the buttons

Connect each switch between its GPIO input and ground. The firmware enables the internal pull-up, so an open switch reads high and a press pulls the input low. The numbers below are GPIO labels on the board pinout.

| Button | GPIO |
| --- | --- |
| Up | GP0 |
| Down | GP1 |
| Left | GP2 |
| Right | GP3 |
| A | GP22 |
| B | GP21 |

Edit the `GPIO_*` values in [settings.env](settings.env) if your wiring uses different GPIOs. The firmware requires a stable input for 20 ms. Holding a button sends one command, and the next press is accepted after a stable release.

## Upload and run

1. Connect the Pico over USB and open this folder in VS Code with the MicroPico extension. If needed, run **MicroPico: Initialize MicroPico project**.
2. Set `DEVICE_NAME` to `TRON-P1` for the first controller and `TRON-P2` for the second. Save the matching `settings.env` on each board when uploading. If you change the BLE UUIDs, use the same values in [Pi/settings.env](../../Pi/settings.env).
3. Run **MicroPico: Upload project to Pico**. Check that `main.py`, `buttons.py`, `ble_controller.py`, `config.py`, and `settings.env` are at the root of the board's filesystem.
4. Reset the board to run `main.py`. Check the MicroPython console for `Advertising TRON-P1` or `Advertising TRON-P2`, then launch the [arcade GUI](../../GUI/README.md#launch) or the [standalone receiver](../../Pi/README.md#check-button-delivery).

## Check the controls

In the arcade, the direction buttons move through the menu or steer a rider. A selects a menu action, including **Next Round** or **New Match** when offered. B deletes the last character during name entry. For a bench check, the standalone receiver prints the player and button. The Pico console reports the estimated BLE delivery time based on the Pi's acknowledgment.

Run the firmware's simulated button tests from the repository root with desktop Python.

```bash
python3 -m unittest discover -s Pico/Tests -v
```
