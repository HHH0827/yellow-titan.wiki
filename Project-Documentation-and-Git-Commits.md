## Project Documentation and Git Commits

This section documents how to reproduce, run and verify the Yellow-Titan camera-based object sorting system. It includes the repository structure, software requirements, installation steps, demo procedure, testing evidence and Git commit progress.

The purpose of this section is to ensure that another user can understand the project structure, flash the required firmware, run the PC colour detection program, verify the communication pipeline and check the final system behaviour.

---

### 1. Repository Structure

The project repository is organised into separate folders for the ESP32-CAM firmware, PC vision program, XIAO BLE transmitter firmware, XIAO BLE receiver/servo firmware and documentation.

```text
Yellow-Titan/
├── ESP32_CameraWebServer/
│   ├── CameraWebServer.ino
│   └── board_config.h
│
├── Camera to PC/
│   ├── esp32_color_detect.py
│   └── kalman_filter.py
│
├── Xiao_BLE_TX/
│   ├── src/
│   │   └── main.c
│   ├── prj.conf
│   └── boards/
│
├── Xiao_BLE_RX/
│   ├── src/
│   │   └── main.c
│   ├── prj.conf
│   └── boards/
│
├── docs/
│   ├── block_diagram.png
│   ├── workflow.png
│   ├── wiring_diagram.png
│   ├── prototype_photo.jpg
│   └── test_results.md
│
├── pc_dashboard/
│   ├── dashboard.html
│   ├── requirement.txt
│   └── serial_dashboard.py
│
├── app.overlay
├── LIBRARIES.md
├── prj.conf
├── CMakeLists.txt
└── README.md

```

| Folder / File | Purpose |
|---|---|
| `ESP32_CameraWebServer/` | Contains the ESP32-CAM CameraWebServer firmware. The ESP32-CAM provides the HTTP `/capture` endpoint for image acquisition. |
| `Camera to PC/` | Contains the Python OpenCV colour detection program and the scalar Kalman Filter module. |
| `zephyr_tx/` | Contains the XIAO BLE transmitter firmware. It receives serial shell commands from the PC and broadcasts colour commands through BLE advertising. |
| `Xiao_BLE_TX/` | Contains the XIAO BLE receiver and servo control firmware. It scans BLE advertising packets and controls the servo motor using PWM. |
| `docs/` | Contains diagrams, photos, screenshots and testing evidence. |
| `README.md` | Provides the main project setup and usage instructions. |
| `Xiao_BLE_RX` | Main Zephyr receiver firmware. It handles BLE scanning, colour command decoding, servo PWM control, object counting, NVS flash storage, watchdog feeding, message queue processing and low-power sleep logic. |
| `pc_dashboard/` | PC-side dashboard used for real-time monitoring and visualisation, including system status, object counts, BLE / serial information and event logs. |
| `app.overlay` | DeviceTree overlay file used to configure board-specific hardware resources such as PWM output, LEDs and other peripherals. |
| `prj.conf` | Zephyr project configuration file. It enables required modules such as Bluetooth, logging, PWM, watchdog, flash storage and NVS. |
| `CMakeLists.txt` | Zephyr build configuration file. It defines the project and includes the source files for compilation. |

If the actual repository folder names are different, the folder names in this section should be updated to match the final repository structure.

---

### 2. Software and Hardware Requirements

#### Hardware

| Component | Purpose |
|---|---|
| ESP32-CAM | Camera sensing node. Captures JPEG frames and provides an HTTP `/capture` endpoint over Wi-Fi. |
| PC / Laptop | Base station for OpenCV colour detection, Kalman filtering, visualisation and serial command transmission. |
| XIAO BLE nRF52840 Transmitter | Receives serial shell commands from the PC and broadcasts colour commands using BLE advertising. |
| XIAO BLE nRF52840 Receiver / Servo Node | Receives BLE advertising packets and controls the servo motor. |
| Servo Motor | Sorting actuator. Rotates to different angles according to the detected colour. |
| Jumper Wires | Used for servo PWM, VCC and GND wiring. |
| Coloured Objects | Red, green and blue test objects for sorting. |

#### Software

| Software Tool | Purpose |
|---|---|
| Arduino IDE | Used to flash the ESP32-CAM CameraWebServer firmware. |
| ESP32 Arduino Board Package | Provides ESP32-CAM board support in Arduino IDE. |
| Python 3 | Runs the PC colour detection and command sender program. |
| OpenCV | Used for image decoding, BGR-to-HSV conversion, mask generation and visualisation. |
| NumPy | Used for image array and pixel data processing. |
| pyserial | Used to send serial shell commands from the PC to the XIAO BLE transmitter. |
| Zephyr RTOS / West | Used to build and flash the XIAO BLE transmitter and receiver firmware. |
| Git and GitHub | Used for version control, project wiki and progress tracking. |
| Receiver Serial Dashboard | Displays receiver-side status, colour command, object counts, servo information and event logs through a browser dashboard. |

Python dependencies:

```bash
pip install opencv-python numpy pyserial
```

---

### 3. System Communication Summary

The implemented communication pipeline is:

```text
ESP32-CAM
    ↓ Wi-Fi HTTP /capture
PC OpenCV Program
    ↓ USB Serial Shell Command
XIAO BLE Transmitter
    ↓ BLE Advertising Manufacturer Data
XIAO BLE Receiver / Servo Node
    ↓ PWM
Servo Motor
```

The current implementation does **not** use Bluetooth LE GATT between the PC and XIAO BLE. Instead, the PC sends a serial shell command such as `color r`, `color g`, `color b` or `color u` to the XIAO BLE transmitter. The transmitter then broadcasts the colour command using BLE advertising manufacturer data.

This design was selected because the transmitted message is very small. A single colour command can be represented by one character: `R`, `G`, `B` or `U`.

---

### 4. Installation and Setup Instructions

#### Step 1: Flash the ESP32-CAM Firmware

1. Open the ESP32-CAM CameraWebServer firmware in Arduino IDE.
2. Select the board as:

```text
AI Thinker ESP32-CAM
```

3. Enter the Wi-Fi SSID and password in the ESP32-CAM code.
4. Upload the firmware to the ESP32-CAM.
5. Open Serial Monitor at:

```text
115200 baud
```

6. Wait for the ESP32-CAM to connect to Wi-Fi.
7. Record the IP address printed in Serial Monitor, for example:

```text
Camera Ready! Use 'http://172.20.10.9' to connect
```

8. Open the following address in a browser to verify the camera server:

```text
http://<ESP32_IP>/
```

9. Open the `/capture` endpoint to verify single-frame capture:

```text
http://<ESP32_IP>/capture
```

The ESP32-CAM uses the `/capture` endpoint because the PC program processes images frame by frame.

---

#### Step 2: Run the PC Colour Detection Program

The PC program receives JPEG frames from the ESP32-CAM, detects object colour using OpenCV HSV thresholding, applies Kalman filtering and sends the final colour command to the XIAO BLE transmitter.

Example command:

```bash
python esp32_color_detect.py --url http://<ESP32_IP>/capture --threshold 15 --serial-port COM5
```

Example with the tested ESP32-CAM IP address:

```bash
python esp32_color_detect.py --url http://172.20.10.9/capture --threshold 15 --serial-port COM5
```

The program performs the following steps:

1. Requests a JPEG frame from the ESP32-CAM `/capture` endpoint.
2. Decodes the JPEG frame into an OpenCV BGR image.
3. Converts the image from BGR to HSV.
4. Applies HSV masks for red, green and blue.
5. Calculates the red, green and blue pixel percentages.
6. Applies one scalar Kalman Filter to each colour percentage.
7. Selects the colour with the highest filtered percentage if it exceeds the threshold.
8. Displays the result in the OpenCV preview window.
9. Sends a serial shell command to the XIAO BLE transmitter.

Serial command mapping:

| Final Decision | Serial Command |
|---|---|
| Red | `color r` |
| Green | `color g` |
| Blue | `color b` |
| Unknown | `color u` |

Important note:

Only one program can normally open a COM port at the same time. During the full demo, the Python program uses COM5 to send commands to the XIAO BLE transmitter. Therefore, Arduino Serial Monitor, PuTTY or other serial tools must be closed before running the Python program.

---

#### Step 3: Flash the XIAO BLE Transmitter Firmware

1. Build the Zephyr transmitter firmware using West.
2. Flash it to the XIAO BLE nRF52840 transmitter board.
3. Connect the XIAO BLE transmitter to the PC through USB.
4. The transmitter receives shell commands from the PC, for example:

```text
color r
color g
color b
color u
```

5. The transmitter converts the serial shell command into BLE advertising manufacturer data.

BLE manufacturer data format:

| Byte Field | Meaning |
|---|---|
| `[0..1]` | Manufacturer ID, little endian |
| `[2..5]` | Final project ID, little endian |
| `[6]` | Command type, `0xC1` means colour command |
| `[7]` | Colour command: `R`, `G`, `B` or `U` |
| `[8]` | Sequence number, incremented when a command is published |

The sequence number helps the receiver distinguish new commands from repeated advertising packets.

---

#### Step 4: Flash the XIAO BLE Receiver / Servo Firmware and Start the Receiver Dashboard

The XIAO BLE receiver / servo node is responsible for scanning BLE advertising packets from the transmitter, decoding the colour command, controlling the servo motor and sending receiver-side status information to the PC dashboard.

Before running the receiver firmware, connect the servo motor to the XIAO BLE receiver board as follows:

| Servo Wire | Connected To | Purpose |
|---|---|---|
| GND | XIAO BLE receiver GND | Provides a common ground reference for the servo and receiver board. |
| VCC | XIAO BLE receiver +5V | Provides power to the servo motor. |
| Signal | XIAO BLE receiver D1 | Receives the PWM control signal from the receiver firmware. |

The servo signal wire is connected to D1 because the receiver firmware uses this pin as the PWM output for servo angle control. The servo and receiver board must share the same ground so that the PWM signal has a correct reference voltage.


---

### 5. Full Demo Procedure

The final integrated demo should be performed in the following order:

1. Power on the ESP32-CAM.
2. Confirm the ESP32-CAM is connected to Wi-Fi.
3. Confirm the browser can open:

```text
http://<ESP32_IP>/
```

4. Confirm the single-frame endpoint works:

```text
http://<ESP32_IP>/capture
```

5. Connect the XIAO BLE transmitter to the PC.
6. Make sure the serial port is not opened by Arduino Serial Monitor or another serial tool.
7. Run the PC colour detection program:

```bash
python esp32_color_detect.py --url http://<ESP32_IP>/capture --threshold 15 --serial-port COM5
```

8. Connect and power the XIAO BLE receiver / servo node.

The servo motor should be connected to the receiver board before testing:

| Servo Wire | Connected To | Purpose |
|---|---|---|
| GND | XIAO BLE receiver GND | Common ground reference between the servo and receiver board |
| VCC | XIAO BLE receiver +5V | Provides power to the servo motor |
| Signal | XIAO BLE receiver D1 | Receives the PWM control signal from the receiver firmware |

The XIAO BLE receiver board should also be connected to the receiver-side PC using a USB cable. After the receiver firmware has been flashed, start the receiver dashboard from the terminal.

First, close any existing `screen` session that may still be using the serial port:

```bash
pkill screen
```

Go to the final project folder:

```
cd /Users/sunruimandepc/csse4011/firmware/finalproject
```
Check the available USB serial devices:

```
ls /dev/cu.usbmodem*
```

For the current receiver setup, the serial port is:

```
/dev/cu.usbmodem14101
```

Start the receiver dashboard:

```
python3 pc_dashboard/serial_dashboard.py --serial-port /dev/cu.usbmodem14101
```

If the dashboard starts successfully, the terminal should show:

```
Dashboard: http://127.0.0.1:8765/
Reading serial: /dev/cu.usbmodem14101 @ 115200
```

Copy the dashboard URL into a browser:

```
http://127.0.0.1:8765/
```

The dashboard should then display the receiver-side status, including received colour commands, object counts, servo-related information, BLE / serial status and event logs.

9. Place a red, green or blue object in front of the ESP32-CAM.
10. Check that the OpenCV window displays the correct colour.
11. Check that the Python terminal prints the decision and serial command status.
12. Check that the servo rotates to the corresponding sorting position.
13. Check that the receiver dashboard updates the received colour, object count and event log.
14. Repeat the test for red, green, blue and unknown objects.

Expected full workflow:

```text
Object placed
→ ESP32-CAM captures JPEG frame
→ PC detects colour using OpenCV HSV masks
→ Kalman Filter smooths colour percentages
→ Threshold classifier outputs red / green / blue / unknown
→ PC sends color r/g/b/u through USB serial
→ XIAO BLE transmitter broadcasts R/G/B/U using BLE advertising
→ XIAO BLE receiver decodes the command
→ Servo moves to the corresponding sorting position
→ Receiver updates object counters
→ Receiver sends serial status to dashboard
→ Dashboard displays colour, count, servo state and event log
```

---

###6. Debugging and Manual Test Instructions

#### ESP32-CAM Debugging

If the ESP32-CAM does not provide images:

| Problem | Possible Cause | Fix |
|---|---|---|
| No COM port appears | USB cable may only support charging | Use a data-capable USB cable |
| Wi-Fi keeps connecting | Wrong SSID/password or unsupported Wi-Fi | Use a 2.4 GHz hotspot |
| Browser cannot open camera IP | PC and ESP32-CAM are not on the same network | Connect both to the same hotspot |
| Python cannot read frames | ESP32-CAM IP address changed | Check Serial Monitor and update `--url` |
| Image processing is slow | Resolution too high | Use QVGA or lower resolution |

#### XIAO BLE Transmitter Manual Test

The XIAO BLE transmitter can be tested manually using a serial monitor.

Example input:

```text
uart:~$ color R
```

Expected output:

```text
color=R
[00:35:23.430,114] <inf> color_tx: Published color=R seq=119
```

Explanation:

| Output Line | Meaning |
|---|---|
| `uart:~$ color R` | User input in Zephyr shell |
| `color=R` | Shell response from `shell_print()` |
| `<inf> color_tx: Published color=R seq=119` | Zephyr log message showing that the BLE advertising payload was updated |

During full integration, the serial port is opened by the Python program. Therefore, the same COM port cannot be opened simultaneously in a separate serial monitor. For manual debugging, the Python program should be stopped first, then the serial monitor can be used to send commands manually.

---

### 7. Testing Evidence

The following test cases are used to verify the main project functions.

| Test Case | Expected Result | Current Result | Status |
|---|---|---|---|
| ESP32-CAM browser access | Browser opens the camera control page | Camera page opens successfully | Pass |
| ESP32-CAM `/capture` endpoint | PC receives a JPEG frame | Python receives and decodes frames | Pass |
| Red object detection | Classified as red | Red displayed in OpenCV window | Pass |
| Green object detection | Classified as green | Green displayed in OpenCV window | Pass |
| Blue object detection | Classified as blue | Blue displayed in OpenCV window | Pass |
| Unknown / background test | Classified as unknown | Unknown output when no colour exceeds threshold | Pass |
| Kalman filtering | Filtered percentages reduce frame-to-frame flicker | Raw and filtered percentages are printed in terminal | Pass |
| Serial command transmission | PC sends `color r/g/b/u` to XIAO BLE transmitter | Serial command is sent through COM port | Pass |
| XIAO BLE shell command handling | Shell receives and processes `color r/g/b/u` | Shell response and log output are observed | Pass |
| BLE advertising update | Colour byte and sequence number update correctly | Log shows `Published color=... seq=...` | Pass |
| Servo PWM control | Servo moves to corresponding sorting position | Servo moves to calibrated angle | Pass |
| Watchdog feature | Watchdog starts and feeds periodically | Watchdog start log is observed | Pass |
| Receiver dashboard startup | Dashboard opens at `http://127.0.0.1:8765/` and reads receiver serial data | Dashboard displays receiver status and logs | Pass |
| Receiver object counting | Counts update when valid colour commands are received | Red, green, blue, unknown and total counts increase correctly | Pass |
| NVS persistent storage | Counts survive receiver reset or power cycle | Stored counts are restored after restart | Pass |
| BLE receiver packet filtering | Receiver ignores unrelated BLE packets | Only valid project packets trigger servo movement | Pass |
| Low-power scan configuration | Receiver uses passive scanning and scan interval/window | Firmware uses passive scan settings | Pass |

If final testing results are available, the following table should be completed.

| Object Colour | Correct Trials | Total Trials | Accuracy |
|---|---:|---:|---:|
| Red | 7 | 10 | 70% |
| Green | 9 | 10 | 90% |
| Blue | 9 | 10 | 90% |
| Unknown | 10 | 10 | 100% |
| Overall | 35 | 40 | 87.5% |

Example target:

```text
Overall classification and sorting accuracy should be at least 80% under controlled lighting.
```

---

### 8. KPI Evaluation

| KPI | Success Criteria | Evidence / Verification Method |
|---|---|---|
| ESP32-CAM image capture | Stable `/capture` frames for at least 3 minutes | Browser and Python frame receiving test |
| Colour recognition | Red, green and blue objects classified with at least 80% accuracy | Repeated object classification trials |
| Kalman Filter stability | Reduced decision flicker compared with raw percentages | Raw and filtered percentages printed in terminal |
| Serial command transmission | PC sends `color r/g/b/u` within 1 second after classification | Python terminal shows command sent |
| BLE advertising command | XIAO BLE transmitter broadcasts correct `R/G/B/U` command | Shell log shows colour and sequence number |
| Servo control | Servo moves to correct calibrated position in at least 8 out of 10 trials | Physical servo movement test |
| Visualisation | OpenCV window displays colour result, bounding box, FPS and percentage | PC preview window screenshot |
| Full system integration | Complete pipeline succeeds in at least 8 out of 10 test objects | Final demo trial table |

---

### 9. Git Commit Progress

The Git commit history is used to show progressive development rather than a one-time final upload. The repository should contain meaningful commit messages from both team members where possible.

| Development Stage | Example Commit Description |
|---|---|
| Repository setup | Created Yellow-Titan repository and initial wiki structure |
| ESP32-CAM setup | Added ESP32-CAM CameraWebServer firmware and Wi-Fi capture test |
| Camera validation | Verified browser access and `/capture` endpoint |
| PC vision module | Added OpenCV HSV colour detection program |
| Kalman Filter | Added scalar Kalman Filter for colour percentage smoothing |
| Serial command sender | Added serial command output from PC to XIAO BLE transmitter |
| XIAO BLE transmitter | Added Zephyr shell command handler and BLE advertising manufacturer data |
| BLE protocol | Added manufacturer data payload with project ID, command type, colour byte and sequence number |
| BLE receiver | Added BLE passive scanning, manufacturer data parsing and packet filtering |
| Servo control | Added PWM-based servo motor control on the receiver node |
| Message queue | Added Zephyr message queue between BLE scan callback and motor control thread |
| Object counting | Added receiver-side red, green, blue, unknown and total object counters |
| NVS flash storage | Added persistent storage for sorting statistics using Zephyr NVS |
| Watchdog reliability | Added watchdog protection for receiver firmware reliability |
| Low-power considerations | Added passive BLE scanning, scan window configuration and sleep-based main loop |
| Receiver dashboard | Added serial dashboard for receiver status, object counts, servo information and event logs |
| Documentation | Updated wiki with system architecture, setup steps, receiver wiring, dashboard startup, KPI and testing results |
| Poster | Added final poster content and presentation materials |

Recommended commit message examples:

```text
Add ESP32-CAM CameraWebServer setup
Add PC OpenCV HSV colour detection
Add Kalman filter smoothing for colour percentages
Add serial command sender for XIAO BLE transmitter
Add Zephyr BLE advertising colour transmitter
Add BLE receiver scanning and packet filtering
Add PWM servo control on receiver node
Add receiver-side object counting
Add NVS flash storage for persistent sorting statistics
Add Zephyr message queue for receiver motor commands
Add watchdog protection for receiver reliability
Add receiver dashboard and serial monitoring
Update wiki with receiver setup and full demo procedure
Update poster figures and workflow diagram
```

---

### 10. Progress Evidence

The project wiki is updated progressively to show development progress. Evidence includes:

- System block diagram
- Software workflow diagrams
- ESP32-CAM browser screenshot
- OpenCV colour detection screenshot
- Serial shell command screenshot
- BLE advertising / receiver test result
- Servo wiring photo
- Final prototype photo
- Testing result table
- Final poster

Suggested evidence files:

```text
docs/esp32_cam_browser_test.png
docs/opencv_red_detection.png
docs/opencv_green_detection.png
docs/opencv_blue_detection.png
docs/xiao_ble_shell_log.png
docs/servo_wiring_photo.jpg
docs/final_prototype_photo.jpg
docs/test_results.md
```

---

### 11. Generative AI Tool Usage Acknowledgement

Generative AI was used to support idea generation, wording refinement, explanation of code structure, diagram planning and documentation drafting. The final implementation, testing, integration and project decisions were completed and verified by the team members.

Example acknowledgement:

```text
OpenAI ChatGPT was used for idea generation, code explanation, documentation wording refinement and poster content drafting. The final system implementation, testing and validation were performed by the project team.
```

---

### 12. Final Documentation Checklist

Before final submission, the repository and wiki should include:

- [ ] Public repository or public wiki link
- [ ] Clear long title and short title
- [ ] Team member names and roles
- [ ] Hardware architecture block diagram
- [ ] Software workflow diagram
- [ ] Sensor and actuator integration explanation
- [ ] Wireless communication design and message protocol diagram
- [ ] Algorithm scheme and Kalman Filter explanation
- [ ] Zephyr RTOS advanced libraries and kernel features
- [ ] Reliability and robustness features
- [ ] Installation and usage instructions
- [ ] Testing results and KPI evaluation
- [ ] Git commit progress
- [ ] Poster file
- [ ] References and acknowledgements
---