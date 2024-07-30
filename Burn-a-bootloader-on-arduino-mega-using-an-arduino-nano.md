Burning a bootloader onto an Arduino Mega using an Arduino Nano involves setting up the Nano as an ISP (In-System Programmer) and using it to program the Mega. Here’s a step-by-step guide:

### Materials Needed:
- Arduino Nano
- Arduino Mega
- Jumper wires
- USB cable

### Steps:

1. **Set up the Arduino Nano as an ISP:**

   1. Connect the Arduino Nano to your computer using the USB cable.
   2. Open the Arduino IDE.
   3. Select the correct board and port for the Arduino Nano:
      - Go to `Tools > Board > Arduino Nano`.
      - Go to `Tools > Processor > ATmega328P` (or ATmega328P (Old Bootloader) if you have an older Nano).
      - Go to `Tools > Port` and select the appropriate port.
   4. Open the `ArduinoISP` sketch:
      - Go to `File > Examples > 11.ArduinoISP > ArduinoISP`.
   5. Upload the `ArduinoISP` sketch to the Nano:
      - Click the Upload button (right arrow icon).

2. **Wiring the Nano to the Mega:**
   
   Use the following connections to wire the Arduino Nano to the Arduino Mega:
   
   ```
   Nano     |  Mega
   ---------|--------
   D10      |  RESET
   D11      |  MOSI (D51)
   D12      |  MISO (D50)
   D13      |  SCK  (D52)
   GND      |  GND
   5V       |  5V
   ```

   **Connections in detail:**

   - **Nano D10** to **Mega RESET**
   - **Nano D11** to **Mega MOSI (Pin 51)**
   - **Nano D12** to **Mega MISO (Pin 50)**
   - **Nano D13** to **Mega SCK (Pin 52)**
   - **Nano GND** to **Mega GND**
   - **Nano 5V** to **Mega 5V**
   - 10µF capacitor on the **Nano** between **Nano RESET** and **Nano GND**


3. **Burn the Bootloader:**

   1. In the Arduino IDE, go to `Tools > Board` and select `Arduino Mega or Mega 2560`.
   2. In the Arduino IDE, go to `Tools > Programmer` and select `Arduino as ISP`.
   3. Burn the bootloader:
      - Go to `Tools > Burn Bootloader`.

### Troubleshooting Tips:
- Ensure that all connections are correct and secure.
- Make sure the Arduino Nano is functioning correctly as an ISP (you can test this by using it to program another Arduino if needed).
- If you get errors, double-check that you have selected the correct board and processor options in the Arduino IDE.

By following these steps, you should be able to successfully burn the bootloader onto your Arduino Mega using the Arduino Nano as an ISP.

See also [https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/)
Especially the part where a capacitor is needed on the nano between reset and gnd is interesting because without it uploading does not seem to work most of the times