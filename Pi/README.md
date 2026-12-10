# Raspberry Pi BLE receiver

The Pi 5 uses Bleak and the Raspberry Pi OS Bluetooth service (BlueZ) to scan for both controllers. It assigns inputs to Player 1 or Player 2 by the advertised names in `settings.env`. The defaults are `TRON-P1` and `TRON-P2`. Each controller has its own connection task, so the receiver can reconnect a dropped controller while the other one remains connected.

## Check the Bluetooth adapter

```bash
bluetoothctl show
rfkill list bluetooth
```

Check for `Powered: yes` in `bluetoothctl show` and verify that Bluetooth is unblocked in `rfkill`. If needed, run the following on the Pi.

```bash
sudo rfkill unblock bluetooth
sudo systemctl enable --now bluetooth
bluetoothctl power on
```

If no adapter is listed, check that Bluetooth is enabled in Raspberry Pi OS.

## Check button delivery

With `bleak` installed in the project's Python environment, run this command from the repository root. Power on both controllers and press their buttons. The terminal should show the player and button for each input.

```bash
python3 Pi/ble_receiver.py
```

The [arcade GUI](../GUI/README.md#launch) starts its own receiver when launched with `--ble`. Stop the standalone receiver before starting the GUI or the BLE-enabled simulator so only one process connects to the controllers.

Set each Pico's `DEVICE_NAME` to the corresponding player name in [Pi/settings.env](settings.env). Keep the service and input UUIDs consistent in the [Pico settings](../Pico/controller/settings.env) and Pi settings.

## Packet format

A button notification is five bytes. The first byte is the command. The remaining four bytes are the Pico's timestamp in milliseconds, stored least-significant byte first.

| Command byte | Button |
| --- | --- |
| 1 | Up |
| 2 | Down |
| 3 | Left |
| 4 | Right |
| 5 | A |
| 6 | B |

The receiver drops malformed packets. For a valid notification, it queues `(player_id, button)` and writes back a six-byte acknowledgment containing `0xFE`, the command byte, and the original four timestamp bytes.

The Pico console reports half the notification-to-acknowledgment round trip as an estimate of one-way BLE delivery time. The timer starts after debounce, and the Pi sends the acknowledgment after queueing the input. The display update is outside that measurement.

To run the receiver's host tests from the repository root:

```bash
python3 -m unittest discover -s Pi -p "test_*.py" -v
```
