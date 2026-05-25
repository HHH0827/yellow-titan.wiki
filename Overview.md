# Yellow-Titan: Camera-based Object Sorting System

**Long Title:** Camera-based Object Sorting System Using ESP32-CAM, XIAO BLE nRF52840, OpenCV, Kalman Filtering and Zephyr-based Servo Control  
**Short Title:** Yellow-Titan  
**Team Members:** Yuehe Hao, Ruiman Sun  

---

## 1. Introduction and Scenario

This project develops a small-scale camera-based object sorting system using an ESP32-CAM module, a PC base station, a XIAO BLE nRF52840 development board and a servo motor.

The ESP32-CAM captures images of coloured objects placed in the sorting area and provides JPEG frames to the PC through a Wi-Fi HTTP `/capture` endpoint. The PC applies OpenCV-based HSV colour recognition to calculate the red, green and blue pixel percentages. A scalar Kalman Filter is then used to smooth noisy colour measurements before a 15% threshold classifier determines whether the object is red, green, blue or unknown.

The classification result is sent from the PC to the local XIAO BLE transmitter through USB serial. The XIAO BLE board runs Zephyr RTOS and broadcasts the colour command using BLE advertising manufacturer data. The receiver/servo node scans the BLE advertising packet and controls the servo motor using PWM signals.

---

## 2. System Overview

The system consists of four main parts:

1. **ESP32-CAM Camera Node**  
   Captures JPEG images and provides an HTTP `/capture` endpoint over Wi-Fi.

2. **PC Base Station**  
   Reads camera frames from the ESP32-CAM, performs OpenCV HSV colour detection, applies Kalman Filter smoothing and threshold classification, updates the dashboard and sends colour commands to the local XIAO BLE transmitter through USB serial.

3. **XIAO BLE Transmitter Node**  
   Runs Zephyr RTOS. It receives serial shell commands such as `color r`, `color g`, `color b` and `color u`, then broadcasts the command using BLE advertising manufacturer data.

4. **XIAO BLE Receiver / Servo Node**  
   Scans BLE advertising packets, decodes and filters the colour command, controls the servo motor using PWM, updates object counts, stores sorting statistics using NVS flash storage, and outputs receiver status to the PC dashboard.

Overall workflow:

**Object placed in sorting area → ESP32-CAM `/capture` frame → PC OpenCV detection → Kalman Filter smoothing → threshold decision → USB serial command → BLE advertising command → servo control → object sorted into bin → dashboard updated.**

---

## 3. Hardware Architecture

```mermaid
flowchart LR
    A["ESP32-CAM<br/>Camera Capture<br/>HTTP /capture Endpoint"] -->|Wi-Fi HTTP JPEG Frame| B["PC Base Station<br/>OpenCV HSV Detection<br/>Kalman Filter<br/>Dashboard"]
    B -->|USB Serial COM5<br/>color r/g/b/u| C["XIAO BLE TX<br/>Zephyr RTOS<br/>BLE Advertising"]
    C -->|BLE Advertising<br/>Manufacturer Data R/G/B/U| D["XIAO BLE RX / Servo Node<br/>Zephyr RTOS<br/>PWM Servo Control"]
    D -->|PWM Signal| E["Servo Motor<br/>Sorting Gate"]
```

---

## 4. Software Implementation

### 4.1 ESP32-CAM Flow

```mermaid
flowchart TD
    A["Start ESP32-CAM"] --> B["Connect to Wi-Fi"]
    B --> C["Initialise Camera Module"]
    C --> D["Start HTTP Camera Server"]
    D --> E["Provide /capture JPEG Endpoint"]
    E --> F["PC Requests Frames"]
```

### 4.2 PC Base Station Flow

```mermaid
flowchart TD
    A["Start PC Program"] --> B["Request JPEG Frame from ESP32-CAM /capture"]
    B --> C["Decode Frame with OpenCV"]
    C --> D["Convert BGR to HSV"]
    D --> E["Apply Red / Green / Blue HSV Masks"]
    E --> F["Calculate Colour Pixel Percentages"]
    F --> G["Apply Scalar Kalman Filter"]
    G --> H["Apply 15 Percent Threshold Classifier"]
    H --> I["Update Dashboard and Object Count"]
    I --> J["Send Serial Command to XIAO BLE TX"]
    J --> B
```

### 4.3 XIAO BLE Transmitter Flow

```mermaid
flowchart TD
    A["Start Zephyr RTOS"] --> B["Initialise Bluetooth"]
    B --> C["Start BLE Advertising"]
    C --> D["Initialise Zephyr Shell over Serial"]
    D --> E["Wait for Serial Command"]
    E --> F{"Command Received?"}
    F -- "color r" --> G["Update BLE Payload to R"]
    F -- "color g" --> H["Update BLE Payload to G"]
    F -- "color b" --> I["Update BLE Payload to B"]
    F -- "color u" --> J["Update BLE Payload to U"]
    G --> K["Update BLE Advertising Manufacturer Data"]
    H --> K
    I --> K
    J --> K
    K --> E
```

### 4.4 XIAO BLE Receiver / Servo Flow

```mermaid
flowchart TD
    A["Start Zephyr RTOS"] --> B["Initialise BLE Scanner"]
    B --> C["Initialise PWM for Servo"]
    C --> D["Scan BLE Advertising Packets"]
    D --> E{"Colour Command?"}
    E -- R --> F["Move Servo to Red Bin Angle"]
    E -- G --> G["Move Servo to Green Bin Angle"]
    E -- B --> H["Move Servo to Blue Bin Angle"]
    E -- U --> I["Move Servo to Reject / Neutral Angle"]
    F --> D
    G --> D
    H --> D
    I --> D
```

---

## 5. Sensor and Actuator Integration

### 5.1 Sensor Integration

The main sensor used in this project is the ESP32-CAM image sensor. It captures image frames of objects placed in the sorting area.

The camera data is used to extract:

- Object colour
- Red, green and blue pixel percentages
- Filtered colour confidence
- Classification result

The PC receives JPEG frames from the ESP32-CAM using the HTTP `/capture` endpoint:

```text
http://172.20.10.9/capture
```

### 5.2 Actuator Integration

The main actuator is the servo motor connected to the receiver/servo node. The receiver board controls the servo motor using PWM signals generated under Zephyr RTOS.

| Detected Colour | Command | Servo Angle | Sorting Direction |
|---|---|---:|---|
| Red | `R` | 0° | Left |
| Green | `G` | 60° | Centre |
| Blue | `B` | 120° | Right |
| Unknown | `U` | 180° | Reject / Neutral |

---
## 6. Zephyr RTOS Advanced Libraries and Kernel Features Used

The XIAO BLE nRF52840 nodes in this project run Zephyr RTOS. Zephyr is used for Bluetooth communication, serial command handling, real-time actuator control, debugging, reliability protection, persistent storage, memory optimisation and low-power operation.

This project uses several Zephyr RTOS features to improve communication reliability and embedded resource usage. In the final receiver / servo firmware, NVS flash storage is used to store sorting statistics persistently, including the red, green, blue, unknown and total object counts. This means the counting result is not lost immediately after a reset or power cycle.

The project does not use `nano-pb` or memory paging because the transmitted command payload is very small. The final colour decision is represented by a single command character: `R`, `G`, `B` or `U`. Instead of using complex message serialisation or large dynamic data structures, the firmware uses a compact BLE manufacturer-data payload, fixed-size counters, a small message queue and conditional hardware initialisation to keep the embedded implementation lightweight.

---

### 6.1 Zephyr Features Summary

| Zephyr Feature | Type | Use in This Project |
|---|---|---|
| Zephyr Bluetooth Host Stack | Advanced communication library | Initialises Bluetooth and supports BLE advertising communication. |
| BLE Advertising API | Bluetooth communication feature | Broadcasts compact colour commands using BLE manufacturer data. |
| BLE Manufacturer Data | BLE payload mechanism | Encodes manufacturer ID, project ID, command type, colour command and sequence number. |
| Zephyr Shell Subsystem | System library | Receives serial shell commands from the PC, such as `color r`, `color g`, `color b` and `color u`. |
| Zephyr Logging Subsystem | Debugging library | Prints Bluetooth status, published colour command, sequence number and watchdog status. |
| Zephyr Atomic API | Kernel synchronisation feature | Safely manages shared state flags such as Bluetooth ready state, advertising running state and watchdog ready state. |
| Zephyr Watchdog Driver | Reliability driver | Provides a hardware watchdog mechanism to reset the node if the firmware becomes unresponsive. |
| Zephyr Kernel Thread | Advanced kernel feature | Runs a dedicated watchdog feed thread independently from the main Bluetooth and shell logic. |
| `k_msleep()` | Kernel timing API | Suspends the watchdog feed thread between feed operations without busy-waiting. |
| Zephyr PWM Driver | Hardware driver API | Used on the receiver/servo node to generate PWM signals for servo motor angle control. |
| Zephyr GPIO Driver | Hardware driver API | Used for status LEDs and debugging. |
| DeviceTree / Overlay Configuration | Hardware abstraction feature | Configures board-specific PWM and GPIO pins for the XIAO BLE nRF52840. |
| Zephyr Byteorder Utilities | System utility library | Packs manufacturer ID and project ID into the BLE advertising payload in little-endian format. |
| NVS Flash Storage | File System | Used on the receiver node to store red, green, blue, unknown and total sorting counts in flash memory. This allows the object statistics to remain available after reset or power loss. |
| Flash Map / Flash Device API | Storage Driver | Used to access the selected flash device for NVS storage. The firmware configures the flash offset, sector size and sector count before mounting NVS. |
| Message Queue | Kernel | Used to pass the received colour command from the BLE scan callback to the motor control thread. This keeps BLE packet processing short and separates communication from actuator control. |
| Compact BLE Manufacturer Data Payload | Memory Optimisation | Uses a small payload containing manufacturer ID, project ID, command type, colour and sequence number instead of long strings or complex serialisation. This reduces memory and processing overhead. |
| Fixed-size Data Structures | Memory Optimisation | Uses simple data types such as `char`, `uint8_t` and `uint32_t` for colour commands, sequence numbers and object counters. This avoids dynamic memory allocation and keeps RAM usage predictable. |
| Passive BLE Scanning | Low Power/Bluetooth | The receiver listens for BLE advertising packets without requesting extra scan response data. This reduces unnecessary BLE communication overhead. |
| Scan Interval and Scan Window Configuration | Low Power/Bluetooth | The receiver does not scan continuously at full duty cycle. The configured scan interval and scan window help reduce radio activity while still detecting colour advertisements. |

---

### 6.2 Zephyr Bluetooth Advertising and Manufacturer Data

The XIAO BLE transmitter uses Zephyr Bluetooth APIs to broadcast colour commands using BLE advertising manufacturer data.

The transmitter does not use Bluetooth LE GATT in the current implementation. BLE advertising is sufficient because the receiver only needs to receive a short colour command and does not require a persistent connection.

The BLE manufacturer data payload contains:

| Byte Field | Meaning |
|---|---|
| `[0..1]` | Manufacturer ID, little endian |
| `[2..5]` | Final project ID, little endian |
| `[6]` | Command type, where `0xC1` means colour command |
| `[7]` | Colour command: `R`, `G`, `B` or `U` |
| `[8]` | Sequence number |

The colour command mapping is:

| Command | Meaning |
|---|---|
| `R` | Red object |
| `G` | Green object |
| `B` | Blue object |
| `U` | Unknown / reject |

The sequence number is incremented whenever a colour command is published. This helps the receiver distinguish a new command from repeated advertising packets.

The advertising design is lightweight and suitable for this project because the transmitted message is small, low-latency and does not require a continuous BLE connection.

---

### 6.3 Zephyr Shell Subsystem

The Zephyr Shell subsystem is used on the XIAO BLE transmitter node to receive serial commands from the PC.

After the PC detects the object colour, the Python colour detection program converts the decision into a shell command:

| PC Decision | Serial Shell Command |
|---|---|
| Red | `color r` |
| Green | `color g` |
| Blue | `color b` |
| Unknown | `color u` |

The transmitter firmware registers shell commands such as:

```c
SHELL_CMD_REGISTER(color, NULL, "Publish color command: color r|g|b|u", cmd_color);
SHELL_CMD_REGISTER(adv, NULL, "Advertising control: adv s|p", cmd_adv);
```

The `color` command updates the BLE manufacturer data payload.  
The `adv` command is used for manual debugging and can start or stop BLE advertising.

Example manual test:

```text
uart:~$ color R
color=R
[00:35:23.430,114] <inf> color_tx: Published color=R seq=119
```

In this output:

| Output | Meaning |
|---|---|
| `uart:~$ color R` | User input in Zephyr shell |
| `color=R` | Shell response printed by `shell_print()` |
| `<inf> color_tx: Published color=R seq=119` | Zephyr log message showing that the BLE payload was updated |

During full system integration, the same serial port is opened by the Python program. Therefore, the serial monitor cannot be opened at the same time. Manual shell testing is performed after stopping the Python program.

---

### 6.4 Zephyr Logging Subsystem

The Zephyr Logging subsystem is used to print internal system status, warning and error messages.

Examples include:

```text
Published color=R seq=119
Watchdog started: timeout=4000ms feed_interval=1000ms
Advertising update failed, restarting advertising
Bluetooth init failed
```

Logging is different from `shell_print()`.

| Output Method | Purpose |
|---|---|
| `shell_print()` | Responds to a user command in the Zephyr shell |
| `LOG_INF()` | Prints normal system-level information |
| `LOG_WRN()` | Prints warning messages |
| `LOG_ERR()` | Prints error messages |

The logging subsystem is useful for debugging because it provides timestamps, log levels and module names.

Example:

```text
[00:35:23.430,114] <inf> color_tx: Published color=R seq=119
```

This means that at approximately 35 minutes and 23.430 seconds after system startup, the `color_tx` module printed an information-level log showing that colour `R` was published with sequence number 119.

---

### 6.5 Zephyr Atomic API

The Zephyr Atomic API is used to manage shared state flags safely.

In the XIAO BLE transmitter firmware, atomic variables are used for:

| Atomic Variable | Meaning |
|---|---|
| `bt_ready` | Indicates whether Bluetooth has been initialised successfully |
| `adv_running` | Indicates whether BLE advertising is currently running |
| `watchdog_ready` | Indicates whether the watchdog has been configured successfully |

Example usage:

```c
static atomic_t bt_ready = ATOMIC_INIT(0);
static atomic_t adv_running = ATOMIC_INIT(0);
static atomic_t watchdog_ready = ATOMIC_INIT(0);

atomic_set(&bt_ready, 1);

if (atomic_get(&adv_running)) {
    return 0;
}
```

The `&` symbol passes the address of the atomic variable to the Zephyr atomic function. The program is not checking the address itself; it gives the function access to the variable so that the value can be read or updated safely.

The Atomic API is used because these state variables may be accessed by different execution contexts, including:

- the `main()` function;
- shell command handlers;
- BLE advertising control functions;
- the watchdog feed thread.

Using `atomic_set()` and `atomic_get()` is safer than using normal integer variables for shared state management.

---

### 6.6 Zephyr Watchdog Driver

The Zephyr Watchdog Driver is used as a reliability feature on the XIAO BLE transmitter node.

The watchdog is configured with:

| Parameter | Value | Meaning |
|---|---:|---|
| `WDT_TIMEOUT_MS` | 4000 ms | If the watchdog is not fed within 4 seconds, the system can reset. |
| `WDT_FEED_INTERVAL_MS` | 1000 ms | The watchdog feed thread feeds the watchdog every 1 second. |
| `WDT_FLAG_RESET_SOC` | Enabled | If the watchdog times out, the whole SoC is reset. |

The watchdog setup process is:

1. Check whether the watchdog device exists in Zephyr DeviceTree.
2. Check whether the watchdog device is ready.
3. Install a watchdog timeout configuration.
4. Start the watchdog.
5. Set `watchdog_ready` to 1 if setup succeeds.

Example watchdog configuration:

```c
struct wdt_timeout_cfg wdt_config = {
    .window = {
        .min = 0U,
        .max = WDT_TIMEOUT_MS,
    },
    .callback = NULL,
    .flags = WDT_FLAG_RESET_SOC,
};

wdt_channel_id = wdt_install_timeout(wdt, &wdt_config);
ret = wdt_setup(wdt, WDT_OPT_PAUSE_HALTED_BY_DBG);
```

The purpose of the watchdog is to improve robustness during long demonstrations. If the firmware becomes unresponsive and the watchdog is no longer fed, the nRF52840 can reset automatically instead of remaining permanently blocked.

This helps satisfy the project reliability requirement because the embedded transmitter node has a self-recovery mechanism.

A limitation is that the current watchdog feed thread feeds the watchdog as long as the thread is running. This protects against system-level hangs, but it may not detect all application-level failures. A possible future improvement is to feed the watchdog only when critical health checks pass, such as Bluetooth being ready and BLE advertising running correctly.

---

### 6.7 Zephyr Kernel Thread

A dedicated Zephyr kernel thread is used to feed the watchdog periodically.

Example:

```c
K_THREAD_DEFINE(watchdog_thread_id, 1024, watchdog_feed_thread,
    NULL, NULL, NULL, 7, 0, 0);
```

This creates a separate thread called `watchdog_thread_id`.

| Parameter | Meaning |
|---|---|
| `watchdog_thread_id` | Thread identifier |
| `1024` | Stack size in bytes |
| `watchdog_feed_thread` | Function executed by the thread |
| `NULL, NULL, NULL` | Thread arguments |
| `7` | Thread priority |
| `0` | Thread options |
| `0` | Start delay, meaning the thread starts immediately |

This demonstrates the use of Zephyr RTOS threading rather than a simple single-loop bare-metal program.

The watchdog feed thread runs independently from the Bluetooth advertising and shell command logic. This improves the structure of the firmware because reliability monitoring is separated from command handling.

---

### 6.8 `k_msleep()`

The `k_msleep()` function is a Zephyr kernel timing API.

It is used in the watchdog feed thread to sleep between watchdog feed operations:

```c
while (true) {
    if (atomic_get(&watchdog_ready) && wdt_channel_id >= 0) {
        wdt_feed(wdt, wdt_channel_id);
    }

    k_msleep(WDT_FEED_INTERVAL_MS);
}
```

In this project:

```text
k_msleep(1000)
```

means the watchdog feed thread sleeps for 1 second after each feed operation.

This is different from a busy-wait delay. While the watchdog thread is sleeping, the Zephyr scheduler can run other tasks, such as Bluetooth processing, shell command handling and logging. Therefore, `k_msleep()` is more suitable for RTOS-based firmware than a blocking busy-wait loop.

---

### 6.9 Zephyr PWM Driver and DeviceTree Overlay

The receiver/servo node uses the Zephyr PWM driver to generate servo control signals.

The servo motor is controlled by PWM pulses. Different pulse widths correspond to different servo angles. The receiver node maps the received colour command to a calibrated servo position.

Example mapping:

| Command | Servo Action |
|---|---|
| `R` | Move to red bin position |
| `G` | Move to green bin position |
| `B` | Move to blue bin position |
| `U` | Move to neutral or reject position |

The DeviceTree overlay is used to configure the board-specific PWM pin and other hardware resources. This allows the servo control firmware to use Zephyr hardware abstraction instead of hard-coding all hardware configuration directly in application code.

---

### 6.10 NVS Flash Storage for Persistent Sorting Counts

The receiver / servo node uses Zephyr NVS flash storage to save object sorting statistics. In the final firmware, the receiver maintains five counters:

| Stored Value | Meaning |
|---|---|
| `red_count` | Number of red objects sorted |
| `green_count` | Number of green objects sorted |
| `blue_count` | Number of blue objects sorted |
| `unknown_count` | Number of unknown / rejected objects |
| `total_count` | Total number of processed objects |

These counters are assigned fixed NVS IDs:

```c
#define NVS_ID_RED_COUNT     1
#define NVS_ID_GREEN_COUNT   2
#define NVS_ID_BLUE_COUNT    3
#define NVS_ID_UNKNOWN_COUNT 4
#define NVS_ID_TOTAL_COUNT   5
```

During startup, the firmware initialises the flash device, configures the NVS offset, sector size and sector count, then mounts the NVS file system.

```
fs.flash_device = DEVICE_DT_GET(STORAGE_NODE);
fs.offset = 0xFA000;
fs.sector_size = NVS_SECTOR_SIZE;
fs.sector_count = NVS_SECTOR_COUNT;

ret = nvs_mount(&fs);
```

After NVS is mounted, the firmware reads the previous stored counts from flash. When a valid colour command is processed, the corresponding counter is increased and the updated values are written back to flash.
This improves the project because the object count is no longer only stored in RAM. If the receiver board resets during testing, the previous sorting statistics can still be recovered.

---

### 6.11 Memory Optimisation Features

The firmware is designed to keep memory usage small because the XIAO BLE nRF52840 is an embedded device with limited RAM and flash resources. Several implementation choices were made to reduce unnecessary memory overhead.

First, the BLE command payload is compact. Instead of sending long text strings, JSON messages or protocol-buffer messages, the system only sends a short manufacturer-data payload:

| Field | Size | Purpose |
|---|---:|---|
| Manufacturer ID | 2 bytes | Identifies the project manufacturer data |
| Project ID | 4 bytes | Filters packets belonging to this project |
| Command type | 1 byte | Identifies the packet as a colour command |
| Colour command | 1 byte | `R`, `G`, `B` or `U` |
| Sequence number | 1 byte | Detects repeated advertising packets |

This makes the BLE communication lightweight and avoids extra parsing or serialisation memory cost.

Second, the receiver stores the colour command as a single `char` instead of a string. The motor control message queue also stores only one character per message:

```c
K_MSGQ_DEFINE(color_msgq, sizeof(char), COLOR_MSGQ_MAX_MSGS, 4);
```

---

### 6.12 Low Power Considerations

Although this project is mainly designed for functional demonstration rather than battery-powered deployment, the firmware still includes several low-power considerations.

The receiver uses passive BLE scanning:

```c
.type = BT_LE_SCAN_TYPE_PASSIVE,
.options = 0,
.interval = 0x00A0,
.window = 0x0030,
```

---

### 6.13 Why These Features Are Suitable for This Project

The project uses a lightweight command protocol. The camera and OpenCV pipeline run on the PC, while the XIAO BLE nodes only need to transmit and receive a short colour command.

Therefore:

- BLE advertising manufacturer data is sufficient for broadcasting `R`, `G`, `B` and `U`.
- The Zephyr Shell subsystem is suitable for receiving PC serial commands during integration and debugging.
- The Logging subsystem provides clear runtime evidence during testing.
- The Atomic API provides safer shared state management.
- The Watchdog Driver improves reliability during long demonstrations.
- The Kernel Thread and `k_msleep()` demonstrate RTOS-based periodic task design.
- The PWM driver and DeviceTree overlay support servo control in a structured Zephyr way.

Overall, these Zephyr RTOS features make the embedded firmware more structured, reliable and suitable for real-time communication and actuator control than a simple bare-metal polling implementation.

---

## 7. Dashboard Design

The PC dashboard visualises the system state in real time. It displays:


1. Current detected colour
2. Final classification result
3. Servo angle
4. Object count, including `red_count`, `green_count`, `blue_count` and `unknown_count`
5. BLE / serial command status
6. Event log, including timestamp, detected colour and servo action

---

## 8. Algorithm Scheme

### 8.1 Colour Recognition Algorithm

The project uses an HSV thresholding and Kalman Filter based colour classification algorithm.

1. The PC reads a JPEG frame from the ESP32-CAM `/capture` endpoint.
2. OpenCV decodes the image and converts it from BGR to HSV.
3. HSV masks are applied for red, green and blue.
4. The percentage of red, green and blue pixels is calculated.
5. A scalar Kalman Filter is applied to each colour percentage to reduce frame-to-frame noise.
6. A 15% threshold classifier is applied to the filtered values:
   - `red` if filtered red percentage > 15%
   - `green` if filtered green percentage > 15%
   - `blue` if filtered blue percentage > 15%
   - `unknown` otherwise
7. The final decision is sent as a sorting command.

### 8.2 Kalman Filter

The Kalman Filter is used to smooth noisy colour percentage measurements from the camera. Since lighting changes and camera noise can cause the measured colour percentage to jump between frames, the Kalman Filter provides a more stable estimate.

The project uses one scalar Kalman Filter for each colour:

| Filter | Measurement |
|---|---|
| Red filter | Red pixel percentage |
| Green filter | Green pixel percentage |
| Blue filter | Blue pixel percentage |

The Kalman Filter module is implemented in:

```text
kalman_filter.py
```

The colour detection program imports and uses it in:

```text
esp32_color_detect.py
```

### 8.3 Threshold Classifier

After Kalman filtering, the largest filtered colour percentage is compared with a threshold.

| Condition | Classification |
|---|---|
| filtered red > 15% | Red |
| filtered green > 15% | Green |
| filtered blue > 15% | Blue |
| none above 15% | Unknown |

### 8.4 Decision Logic

| Detected Colour | Serial Command | BLE Payload | Servo Angle |
|---|---|---|---:|
| Red | `color r` | `R` | 0° |
| Green | `color g` | `G` | 60° |
| Blue | `color b` | `B` | 120° |
| Unknown | `color u` | `U` | 180° |

---

## 9. DIKW Pyramid Abstraction

| DIKW Layer | Project Mapping |
|---|---|
| Data | Raw ESP32-CAM JPEG frames, raw HSV mask pixel counts, serial command bytes, BLE advertising payloads and servo status |
| Information | Red/green/blue percentages, Kalman-filtered colour confidence, detected colour, object count and current servo angle |
| Knowledge | The system maps colour classification to sorting action and servo angle |
| Wisdom | The system automatically sorts objects into bins and provides monitoring information for system improvement |

Scenario:

A coloured object is placed in front of the ESP32-CAM. The raw camera frame is collected as data. The PC processes the frame into colour percentage information. The Kalman Filter and threshold classifier transform that information into a sorting decision. The receiver board uses the decision to actuate the servo, completing an automatic object sorting action.

---

## 10. Zephyr RTOS Features

The current XIAO BLE transmitter implementation uses the following Zephyr RTOS features:

| Zephyr Feature | Use in This Project |
|---|---|
| Zephyr Bluetooth Advertising | Broadcasts colour commands using BLE manufacturer data |
| Manufacturer Data Payload | Encodes project ID, command type, colour command and sequence number |
| Zephyr Shell Subsystem | Receives serial commands from the PC, such as `color r` |
| Zephyr Logging Subsystem | Logs transmitted colour command and BLE advertising status |
| Zephyr Atomic API | Manages Bluetooth ready state and advertising state safely |
| Zephyr Byteorder Utilities | Packs project ID and manufacturer ID into the BLE payload |
| PWM driver | Used on the receiver/servo node to generate servo control signals |
| GPIO driver | Used for status LEDs and debugging |
| DeviceTree overlay | Used on the servo node to configure PWM/GPIO pins |
| Zephyr Watchdog Driver | Used on the XIAO BLE transmitter node as a reliability feature. The watchdog is configured with a 4-second timeout and fed every 1 second by a dedicated Zephyr thread. If the firmware becomes unresponsive, the watchdog can reset the nRF52840 automatically. |
| Zephyr Kernel Thread | A dedicated watchdog feed thread is created using `K_THREAD_DEFINE()` to periodically call `wdt_feed()`. |
| NVS Flash Storage | Used on the receiver / servo node to store object sorting counts persistently in flash. The red, green, blue, unknown and total counts can be restored after reset. |
| Zephyr Message Queue | Used to pass colour commands from the BLE scan callback to the motor control thread. This keeps BLE packet processing short and separates communication from actuator control. |
| Memory Optimisation | The firmware uses a compact 9-byte BLE manufacturer-data payload, single-character colour commands, fixed-size counters and a small message queue instead of dynamic memory or large data structures. |
| Low Power Considerations | The receiver uses passive BLE scanning, a configured scan interval/window and `k_msleep()` instead of busy-waiting to reduce unnecessary CPU and radio activity. |

The project does not use Bluetooth LE GATT in the current implementation because the command message is very small. BLE advertising manufacturer data is sufficient for broadcasting simple colour commands.

---

## 11. Deliverables and KPIs

| Deliverable | KPI |
|---|---|
| ESP32-CAM image capture | ESP32-CAM provides stable `/capture` frames to the PC for at least 3 minutes without disconnection, server crash, or camera initialization failure|
| Colour recognition | Red, green and blue objects are classified with at least 80% accuracy under controlled lighting |
| Kalman Filter stability | Filtered colour percentages reduce frame-to-frame decision flicker compared with raw percentages |
| Serial command transmission | The PC sends `color r/g/b/u` to the XIAO BLE transmitter within 1 second after classification |
| BLE advertising command | The XIAO BLE transmitter broadcasts the correct `R/G/B/U` command payload |
| Servo control | The servo rotates to the correct target angle in at least 8 out of 10 trials |
| Dashboard visualisation | The dashboard updates colour, count and servo status within 2 second |
| Full system integration | The complete pipeline from image capture to servo movement succeeds in at least 8 out of 10 test objects |

---

## 12. Team Member Roles

Yuehe Hao

Responsible for:

- ESP32-CAM image stream working
- Basic OpenCV colour detection working
- BLE communication test between PC and XIAO BLE
- Integration between ESP32-CAM image input, PC recognition and XIAO BLE transmitter

Ruiman Sun

Responsible for:

- XIAO BLE receiver and servo control firmware
- BLE colour command decoding and packet filtering
- PWM-based servo sorting control
- Receiver-side object counting and dashboard display
- NVS flash storage for persistent sorting statistics

---

## 13. Timeline

| Week | Task | Responsible Member |
|---|---|---|
| Week 9 | Finalise architecture, topic description and equipment list | All |
| Week 10 | ESP32-CAM image stream working | Yuehe Hao |
| Week 10 | Basic OpenCV colour detection working | Yuehe Hao |
| Week 10 | XIAO BLE Zephyr PWM servo control working | Ruiman Sun |
| Week 10 | BLE communication test between PC and XIAO BLE | Yuehe Hao |
| Week 11 | Add Kalman Filter and threshold decision logic | Yuehe Hao |
| Week 11 | Milestone demo: image capture, colour detection, BLE command and servo movement | All |
| Week 12 | Dashboard, object counting and event logging | Ruiman Sun |
| Week 12 | Improve colour detection stability and tune HSV thresholds | Yuehe Hao |
| Week 13 | Final integration, poster, wiki update and final demo testing | All |

---
## 14. Reliability and Robustness

This project includes both reliability mechanisms and robustness mechanisms. Reliability focuses on keeping the embedded node recoverable during long demonstrations, while robustness focuses on handling noisy measurements, invalid commands and unstable communication conditions.

### 14.1 Reliability Mechanisms

#### Hardware Watchdog

The XIAO BLE transmitter firmware includes a hardware watchdog timer using the Zephyr Watchdog Driver. The watchdog is configured with a 4-second timeout and is fed every 1 second by a dedicated Zephyr kernel thread.

If the transmitter firmware becomes stuck and the watchdog is no longer fed within the timeout window, the nRF52840 can automatically reset. This prevents the transmitter node from remaining permanently blocked during the demo.

| Watchdog Parameter | Value | Purpose |
|---|---:|---|
| Watchdog timeout | 4000 ms | Reset the node if the watchdog is not fed in time |
| Feed interval | 1000 ms | Feed the watchdog periodically during normal operation |
| Reset mode | Reset SoC | Recover the embedded node from firmware lock-up |

#### BLE Advertising Recovery

The BLE advertising update function includes a recovery mechanism. If updating the advertising payload fails, the firmware stops advertising and restarts it before continuing.

This improves reliability when repeated colour commands are transmitted during a long demonstration.

---

### 14.2 Robustness Mechanisms

#### Kalman Filter Smoothing

The raw red, green and blue colour percentages can fluctuate because of lighting changes, reflections and camera noise. The PC program applies one scalar Kalman Filter to each colour percentage to reduce frame-to-frame flicker.

This makes the final colour decision more stable than using raw percentages directly.

#### Threshold-Based Classification

The colour decision is only accepted if the largest filtered colour percentage is above the selected threshold. This reduces false positives caused by small background regions or weak colour noise.

If no colour is above the threshold, the system outputs `unknown`.

#### Unknown-Colour Fallback

The `unknown` result is used as a safe fallback when the system is not confident about the object colour. This prevents the system from forcing an incorrect red, green or blue sorting action.

#### Serial Command Validation

The XIAO BLE transmitter only accepts valid colour commands: `r`, `g`, `b` and `u`. Invalid inputs are rejected by the shell command handler. This prevents unexpected serial input from corrupting the BLE command payload.

#### Serial Send Rate Limiting

The PC program does not send a serial command on every frame. It sends a command only when the colour decision changes or when the send interval has passed. This reduces unnecessary serial traffic and avoids repeatedly triggering the receiver.

---

### 14.3 Limitations and Future Improvements

The current watchdog mainly protects against system-level firmware hangs. Since the watchdog is fed by a dedicated thread, it may not detect all application-level failures. For example, if BLE advertising fails but the watchdog thread is still running, the watchdog may still be fed.

A future improvement is to feed the watchdog only when critical health checks pass, such as:

- Bluetooth is ready;
- BLE advertising is running;
- valid colour commands are being processed;
- the receiver has recently received a valid sequence number.

Another future improvement is to add a receiver-side command timeout. If the receiver does not receive a new valid BLE command for a certain period, the servo can automatically return to a neutral or reject position. This would prevent stale colour commands from causing incorrect sorting actions.

---

## 15. Risks and Backup Plan

| Risk | Backup Plan |
|---|---|
| ESP32-CAM image stream is unstable | Use `/capture` still-image endpoint instead of continuous MJPEG stream |
| ESP32-CAM IP address changes | Check Serial Monitor for the new IP and update the PC program URL |
| Colour recognition is affected by lighting | Use fixed lighting, fixed camera position, HSV tuning and Kalman filtering |
| Kalman Filter responds too slowly to colour changes | Increase process noise `Q` or lower measurement noise `R` |
| BLE communication is unstable | Use short BLE advertising manufacturer-data payloads instead of long messages |
| Serial port COM5 is occupied | Close Arduino Serial Monitor or other serial tools before running the PC program |
| Servo motor jitters or lacks power | Use an external 5V power supply and connect common ground with the XIAO BLE board |
| Full physical sorting structure is not ready | Demonstrate correct servo angle control first, then improve the mechanical sorting gate |

---

## 16. Project Documentation and Git Commits

This section documents how to reproduce, run and verify the Yellow-Titan camera-based object sorting system. It includes the repository structure, software requirements, installation steps, demo procedure, testing evidence and Git commit progress.

The purpose of this section is to ensure that another user can understand the project structure, flash the required firmware, run the PC colour detection program, verify the communication pipeline and check the final system behaviour.

---

### 16.1 Repository Structure

The project repository is organised into separate folders for the ESP32-CAM firmware, PC vision program, XIAO BLE transmitter firmware, XIAO BLE receiver/servo firmware and documentation.

```text
Yellow-Titan/
├── esp32-cam/
│   ├── CameraWebServer.ino
│   └── board_config.h
│
├── pc/
│   ├── esp32_color_detect.py
│   └── kalman_filter.py
│
├── zephyr_tx/
│   ├── src/
│   │   └── main.c
│   ├── prj.conf
│   └── boards/
│
├── zephyr_rx_servo/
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
├── src/
│   └── main.c
│
├── pc_dashboard/
│   ├── dashboard.html
│   ├── requirement.txt
│   └── serial_dashboard.py
│
├── app.overlay
├── prj.conf
├── CMakeLists.txt
└── README.md

```

| Folder / File | Purpose |
|---|---|
| `esp32-cam/` | Contains the ESP32-CAM CameraWebServer firmware. The ESP32-CAM provides the HTTP `/capture` endpoint for image acquisition. |
| `pc/` | Contains the Python OpenCV colour detection program and the scalar Kalman Filter module. |
| `zephyr_tx/` | Contains the XIAO BLE transmitter firmware. It receives serial shell commands from the PC and broadcasts colour commands through BLE advertising. |
| `zephyr_rx_servo/` | Contains the XIAO BLE receiver and servo control firmware. It scans BLE advertising packets and controls the servo motor using PWM. |
| `docs/` | Contains diagrams, photos, screenshots and testing evidence. |
| `README.md` | Provides the main project setup and usage instructions. |
| `src/main.c` | Main Zephyr receiver firmware. It handles BLE scanning, colour command decoding, servo PWM control, object counting, NVS flash storage, watchdog feeding, message queue processing and low-power sleep logic. |
| `pc_dashboard/` | PC-side dashboard used for real-time monitoring and visualisation, including system status, object counts, BLE / serial information and event logs. |
| `app.overlay` | DeviceTree overlay file used to configure board-specific hardware resources such as PWM output, LEDs and other peripherals. |
| `prj.conf` | Zephyr project configuration file. It enables required modules such as Bluetooth, logging, PWM, watchdog, flash storage and NVS. |
| `CMakeLists.txt` | Zephyr build configuration file. It defines the project and includes the source files for compilation. |

If the actual repository folder names are different, the folder names in this section should be updated to match the final repository structure.

---

### 16.2 Software and Hardware Requirements

#### Hardware

| Component | Purpose |
|---|---|
| ESP32-CAM | Camera sensing node. Captures JPEG frames and provides an HTTP `/capture` endpoint over Wi-Fi. |
| PC / Laptop | Base station for OpenCV colour detection, Kalman filtering, visualisation and serial command transmission. |
| XIAO BLE nRF52840 Transmitter | Receives serial shell commands from the PC and broadcasts colour commands using BLE advertising. |
| XIAO BLE nRF52840 Receiver / Servo Node | Receives BLE advertising packets and controls the servo motor. |
| Servo Motor | Sorting actuator. Rotates to different angles according to the detected colour. |
| External 5V Power Supply | Provides stable power for the servo motor. |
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

### 16.3 System Communication Summary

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

### 16.4 Installation and Setup Instructions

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

### 16.5 Full Demo Procedure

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

### 16.6 Debugging and Manual Test Instructions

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

### 16.7 Testing Evidence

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
| Red |  | 10 |  |
| Green |  | 10 |  |
| Blue |  | 10 |  |
| Unknown |  | 10 |  |
| Overall |  | 40 |  |

Example target:

```text
Overall classification and sorting accuracy should be at least 80% under controlled lighting.
```

---

### 16.8 KPI Evaluation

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

### 16.9 Git Commit Progress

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

### 16.10 Progress Evidence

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

### 16.11 Generative AI Tool Usage Acknowledgement

Generative AI was used to support idea generation, wording refinement, explanation of code structure, diagram planning and documentation drafting. The final implementation, testing, integration and project decisions were completed and verified by the team members.

Example acknowledgement:

```text
OpenAI ChatGPT was used for idea generation, code explanation, documentation wording refinement and poster content drafting. The final system implementation, testing and validation were performed by the project team.
```

---

### 16.12 Final Documentation Checklist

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