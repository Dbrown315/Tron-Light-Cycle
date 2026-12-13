# Credits

## Clemson ECE 4960 Team 9

- David Brown developed the Pico controller firmware and integrated BLE input with the Pi and game.
- Emmanuel Nwokedi developed the game engine, matrix rendering, and graphical interface.
- Cooper Johnson worked on the enclosures, wiring, and power.
- Justin Guthrie tracked project progress and tested the hardware.

## Adapted example and technical references

- **Tim Cocks for Adafruit Industries.** [`single_panel_simpletest.py`](https://github.com/adafruit/Adafruit_Blinka_Raspberry_Pi5_Piomatter/blob/main/examples/single_panel_simpletest.py) is the source for the adapted [matrix color test](Matrix/color_test.py). Adafruit's [PioMatter setup guide](https://learn.adafruit.com/rgb-matrix-panels-with-raspberry-pi-5/raspberry-pi-5-setup) is the source for the installation steps and PIO rule in [`Matrix/virtual.sh`](Matrix/virtual.sh). The guide's framebuffer and panel setup also informed the [text test](Matrix/label_test.py) and [game renderer](Matrix/Game/matrix_renderer.py). The color test retains the original MIT attribution.
- **Bleak contributors.** The [Bleak documentation](https://bleak.readthedocs.io/en/latest/) guided the scanning, connections, and notifications in the [Pi receiver](Pi/ble_receiver.py).
- **Proto Bioengineering.** The [Bleak Python examples](https://github.com/protobioengineering/bleak-python-examples) were used as references for asynchronous scanning and connection tasks in the [Pi receiver](Pi/ble_receiver.py).
- **MicroPython contributors.** The controller firmware uses the MicroPython [Bluetooth](https://docs.micropython.org/en/latest/library/bluetooth.html) and [GPIO](https://docs.micropython.org/en/latest/library/machine.Pin.html) APIs for [BLE](Pico/controller/ble_controller.py) and [button input](Pico/controller/buttons.py).

## Libraries used

| Library | Use in this project |
| --- | --- |
| [Adafruit Blinka](https://github.com/adafruit/Adafruit_Blinka) and [PioMatter](https://github.com/adafruit/Adafruit_Blinka_Raspberry_Pi5_Piomatter) | Pi 5 matrix setup and HUB75 output |
| [Bleak](https://github.com/hbldh/bleak) | BLE scanning, connections, and input notifications on the Pi |
| [Pygame](https://www.pygame.org/) | LCD interface, keyboard input, and desktop simulator |
| [NumPy](https://numpy.org/) | RGB frame buffers for the matrix and preview |
| [Pillow](https://python-pillow.org/) | Shapes and text in the older matrix test scripts |

## MIT notice for the adapted Adafruit example

Copyright (c) 2025 Tim Cocks for Adafruit Industries

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
