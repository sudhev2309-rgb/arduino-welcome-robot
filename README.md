
# 🤖 OPSTA BOT — ESP32 Wi-Fi Controlled Robot

A Wi-Fi-controlled robotics project built using the **ESP32**, an asynchronous web server, and a WS2812B RGB LED strip. OPSTA BOT provides a browser-based control panel for robot movement, LED color selection, brightness adjustment, and lighting effects — without requiring a separate mobile application.

## 🚀 Features

- 📶 **Wi-Fi Access Point:** ESP32 creates its own Wi-Fi network.
- 🎮 **Web-Based Robot Control:** Control movement through a responsive browser interface.
- ⬆️ **Forward Movement:** Move the robot forward.
- ⬇️ **Backward Movement:** Move the robot backward.
- ⬅️ **Left Turn:** Turn the robot left.
- ➡️ **Right Turn:** Turn the robot right.
- 🛑 **Stop Control:** Stop the motors.
- 🌈 **RGB LED Control:** Control a 24-pixel WS2812B LED strip.
- 🎨 **Custom LED Colors:** Select colors using a color picker or preset colors.
- 💡 **Brightness Control:** Adjust LED brightness from 0 to 255.
- ✨ **Multiple LED Effects:** Solid, rainbow, chase, pulse, and off.
- 📱 **Responsive Interface:** Access the control panel from a phone, tablet, or computer.
- ⚡ **Asynchronous Web Server:** Handle HTTP requests using ESPAsyncWebServer.

## 🛠️ Hardware Requirements

| Component | Purpose |
|---|---|
| ESP32 development board | Main controller and Wi-Fi communication |
| Motor driver module | Controls motor direction and speed |
| DC gear motors | Robot movement |
| Robot chassis and wheels | Mechanical structure |
| WS2812B RGB LED strip | Programmable lighting |
| External motor power supply | Supplies power to the motors |
| Jumper wires | Electrical connections |

**Note:** The exact motor driver, motor specifications, and power supply ratings depend on your hardware setup.

## 🔌 Pin Connections

### Motor Control Pins

| ESP32 GPIO | Code Variable | Function |
|---|---|---|
| GPIO 23 | `r_pwm1` | Motor channel 1 right PWM input |
| GPIO 22 | `l_pwm1` | Motor channel 1 left PWM input |
| GPIO 33 | `r_pwm2` | Motor channel 2 right PWM input |
| GPIO 32 | `l_pwm2` | Motor channel 2 left PWM input |

### RGB LED Connection

| ESP32 GPIO | WS2812B Connection |
|---|---|
| GPIO 15 | LED data input |
| 5V / suitable supply | LED power |
| GND | Common ground |

**Important:** Connect the ESP32 ground, motor driver ground, and LED power supply ground together. Use a suitable external supply for the motors and LED strip. Do not power motors directly from ESP32 GPIO pins.

## 📚 Software Requirements

- Arduino IDE
- ESP32 board support package
- ESP32-compatible `WiFi.h` library
- `AsyncTCP` library
- `ESPAsyncWebServer` library
- `FastLED` library

### Library Installation

1. Open Arduino IDE.
2. Go to **Sketch → Include Library → Manage Libraries**.
3. Search for and install `FastLED`.
4. Install compatible versions of `AsyncTCP` and `ESPAsyncWebServer`.
5. Ensure ESP32 board support is installed through Boards Manager.

`WiFi.h` is included with the ESP32 Arduino core.

## 📡 Wi-Fi Configuration

The ESP32 starts its own Wi-Fi Access Point using the settings in the source code.

| Setting | Value |
|---|---|
| Network name (SSID) | `OPSTA-BOT` |
| Default password | `opsta1234` |
| Web server port | `80` |
| Network mode | Wi-Fi Access Point |

### How to Connect

1. Upload the program to your ESP32.
2. Open the Serial Monitor and set the baud rate to **9600**.
3. Reset the ESP32 if necessary.
4. Find the `OPSTA-BOT` Wi-Fi network on your phone or computer.
5. Connect using the configured password.
6. Read the AP IP address printed in the Serial Monitor.
7. Open a browser and enter that IP address.
8. Use the OPSTA BOT control panel to operate the robot.

The ESP32 normally uses `192.168.4.1` as its SoftAP address by default, unless configured otherwise.

## 🎮 Robot Movement Controls

The web interface sends HTTP requests to the ESP32 when a movement button is pressed.

| Control | Request | Action |
|---|---|---|
| ⬆️ Forward | `/move?direction=forward` | Move forward |
| ⬇️ Backward | `/move?direction=backward` | Move backward |
| ⬅️ Left | `/move?direction=left` | Turn left |
| ➡️ Right | `/move?direction=right` | Turn right |
| 🛑 Stop | `/move?direction=stop` | Stop all motor outputs |

The motor outputs use a PWM value of `100` for the active direction and `0` for the inactive direction. The exact movement depends on the motor wiring and driver configuration.

The interface also requests a stop when the user releases a movement button or moves the pointer away from it.

## 🌈 RGB LED Lighting System

The project uses a **24-pixel WS2812B LED strip** controlled by the FastLED library.

### Available Lighting Effects

| Effect | Description |
|---|---|
| Solid | Displays the selected color |
| Rainbow | Displays a moving rainbow pattern |
| Chase | Creates a moving light effect |
| Pulse | Varies brightness using a pulsing animation |
| Off | Turns off the LEDs |

### Color Selection

The interface provides a color picker and preset colors:

- Blue
- Red
- Green
- White
- Orange
- Magenta
- Cyan
- Yellow

### Brightness

Brightness can be adjusted from `0` to `255`.

The selected color, brightness, and effect are sent to the ESP32 using HTTP requests.

## 🌐 Web Server Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | Loads the robot control interface |
| `/move?direction=forward` | Controls forward movement |
| `/move?direction=backward` | Controls backward movement |
| `/move?direction=left` | Controls left movement |
| `/move?direction=right` | Controls right movement |
| `/move?direction=stop` | Stops the motors |
| `/led?r=0&g=0&b=255` | Sets the RGB color |
| `/brightness?val=128` | Sets LED brightness |
| `/effect?name=rainbow` | Selects an LED effect |

The RGB values and effect names can be changed through the web interface.

## ⚙️ How It Works

1. The ESP32 initializes the motor output pins.
2. FastLED initializes the WS2812B LED strip.
3. The ESP32 creates the `OPSTA-BOT` Wi-Fi network.
4. The asynchronous web server starts on port 80.
5. A connected browser loads the robot control interface.
6. Movement button presses send HTTP requests to the `/move` endpoint.
7. The ESP32 changes the motor driver PWM outputs according to the requested direction.
8. LED controls send color, brightness, and effect settings to the ESP32.
9. The main loop updates the LED animation approximately every 30 milliseconds.

## 🧰 Troubleshooting

### ESP32 Wi-Fi Network Is Not Visible

- Confirm that the ESP32 has powered on correctly.
- Check the Serial Monitor for the `AP started!` message.
- Restart the ESP32 and search for `OPSTA-BOT` again.

### Web Interface Does Not Open

- Connect to the ESP32's Wi-Fi network.
- Check the AP IP address in the Serial Monitor.
- Enter the IP address directly into the browser's address bar.
- Confirm that the ESPAsyncWebServer dependencies are installed correctly.

### Motors Do Not Move

- Check motor driver wiring and the motor power supply.
- Verify the GPIO connections against the pin table.
- Confirm that the motor driver supports the connected motors.
- Check that all grounds are connected together.
- If a direction is reversed, check the motor wiring and driver configuration.

### RGB LEDs Do Not Light Up

- Verify the WS2812B data input is connected to GPIO 15.
- Confirm the LED strip power supply and ground connections.
- Check the strip's data direction.
- Ensure that the strip is compatible with the configured LED type and color order.

### Pulse Effect Does Not Behave as Expected

The current pulse implementation sets the FastLED brightness dynamically. The global brightness setting is applied by the other effects, so brightness behavior may differ between pulse mode and the remaining effects.

## 🔒 Security Notes

- The default Wi-Fi password is defined in the source code.
- Change the default password before using the robot in a shared environment.
- The current HTTP control endpoints do not implement authentication.
- Use the robot on a trusted local network and avoid exposing its control interface to the public internet.

## 🔧 Possible Future Improvements

- Add adjustable motor speed control.
- Add a physical emergency-stop switch.
- Add motor status and battery-voltage monitoring.
- Add a connection-status indicator.
- Add obstacle detection using ultrasonic sensors.
- Add an automatic movement mode.
- Add a configurable Wi-Fi setup page.
- Add authentication for web controls.
- Improve motor control timing and safety behavior.

## 📂 Project Structure

```text
OPSTA-BOT/
├── OPSTA-BOT.ino
└── README.md
```

The `.ino` filename is an example. Replace it with the actual filename of your Arduino sketch.

## 👨‍💻 Project Information

**Project Name:** OPSTA BOT  
**Platform:** ESP32  
**Programming Language:** C++ (Arduino framework)  
**Communication:** Wi-Fi Access Point and HTTP  
**Web Server:** ESPAsyncWebServer  
**LED Library:** FastLED  
**LED Type:** WS2812B RGB  
**LED Count:** 24

## 📄 License

This project is provided for educational and personal robotics development. Add a specific open-source license, such as the MIT License, if you intend to publish the project for reuse by others.

---

**OPSTA BOT — Build, Connect, Control.** 🤖
