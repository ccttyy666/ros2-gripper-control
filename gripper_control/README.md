# Gripper Control — ROS 2 Serial Interface

A lightweight ROS 2 Python package for controlling an Arduino-based robotic gripper through serial communication. It provides a ROS-to-serial bridge, a keyboard-operated graphical interface, state feedback, acknowledgement handling, and CSV event logging. The package can also be integrated with external teleoperation or robotic manipulation nodes through standard ROS 2 topics.

**Author:** Tingyu Chen · NearLab · Politecnico di Milano  
**Documentation date:** 2026-12-04  
**Package version:** 0.0.1

## 1. Features

- Binary gripper commands: `OPEN` and `CLOSE`.
- ROS 2 communication using `std_msgs/msg/String`.
- Serial communication with an Arduino-based controller.
- Automatic serial reconnection and initial state synchronization.
- Command acknowledgement, mismatch detection, and timeout handling.
- Single outstanding command to prevent overlapping requests.
- Tkinter keyboard GUI with state visualization.
- CSV logging of startup and acknowledged command events.

## 2. System Architecture

```mermaid
flowchart LR
    GUI[Keyboard GUI] -->|/gripper/command| BR[Serial bridge]
    EXT[External ROS 2 controller] -->|/gripper/command| BR
    BR -->|OPEN / CLOSE / STATUS| MCU[Arduino controller]
    MCU -->|READY / STATUS / ACK| BR
    BR -->|/gripper/state| GUI
    BR -->|/gripper/event| GUI
    BR --> CSV[CSV event log]
```

The Arduino firmware and actuator hardware are external to this package. The bridge reports the state received from the microcontroller; it does not independently measure the physical gripper position or grasping force.

## 3. Package Structure

```text
gripper_control/
├── gripper_control/
│   ├── __init__.py
│   ├── serial_node.py
│   └── keyboard_node.py
├── resource/
│   └── gripper_control
├── package.xml
├── setup.cfg
├── setup.py
└── README.md
```

Backup files (`*.bak`) and generated Python bytecode (`__pycache__/`) are omitted from this recommended repository layout.

## 4. Requirements

Recommended environment: Ubuntu 22.04 and ROS 2 Humble. This is a suggested setup, not a verified compatibility matrix.

- ROS 2 with `rclpy` and `std_msgs`
- `ament_python`, `colcon`, and Python 3
- PySerial (`python3-serial`)
- Tkinter (`python3-tk`, required for the keyboard GUI)
- Arduino-compatible controller running firmware implementing the serial protocol in Section 8
- A serial connection and appropriate device permissions

Install the additional Python dependencies on Ubuntu:

```bash
sudo apt update
sudo apt install python3-serial python3-tk
```

## 5. Installation

Place the `gripper_control` package in the `src` directory of a ROS 2 workspace:

```bash
source /opt/ros/humble/setup.bash
mkdir -p ~/gripper_ws/src
```

Copy or extract the package into `~/gripper_ws/src/gripper_control`, ensuring that `package.xml` is directly inside that directory. Then build:

```bash
cd ~/gripper_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install --packages-select gripper_control
source install/setup.bash
```

### Serial device configuration

Identify the device after connecting the controller:

```bash
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null
ls -l /dev/serial/by-id/ 2>/dev/null
```

If serial access is denied on Ubuntu, check the device ownership and, where appropriate, add your account to the `dialout` group:

```bash
sudo usermod -aG dialout "$USER"
```

Log out and log back in for the group membership to take effect. A stable `/dev/serial/by-id/` path can be used instead of a changing device number.

## 6. Running the Package

### Terminal 1 — Serial bridge

```bash
source ~/gripper_ws/install/setup.bash
ros2 run gripper_control serial_node
```

To override the serial device and communication parameters:

```bash
ros2 run gripper_control serial_node --ros-args \
  -p port:=/dev/ttyACM0 \
  -p baudrate:=115200 \
  -p ack_timeout_sec:=2.0 \
  -p log_file:="$HOME/gripper_log.csv"
```

Use the actual device path and the baud rate configured in the firmware.

### Terminal 2 — Keyboard GUI

```bash
source ~/gripper_ws/install/setup.bash
ros2 run gripper_control keyboard_node
```

With the GUI window focused, press **Space** to toggle the gripper between open and closed states. Commands are disabled while the displayed state is `UNKNOWN` or the GUI is waiting for an acknowledgement.

| Display | Meaning |
|---|---|
| `OPEN` (green) | Controller reports the gripper is open |
| `CLOSED` (red) | Controller reports the gripper is closed |
| `UNKNOWN` (orange) | State has not been established or the serial connection failed |
| `ACK TIMEOUT` (red) | Acknowledgement was not received before the timeout; a subsequent state update may replace this display |

### Direct ROS 2 control

The GUI is optional. Any ROS 2 node can publish the command topic.

Open:

```bash
ros2 topic pub --once /gripper/command std_msgs/msg/String "{data: 'OPEN'}"
```

Close:

```bash
ros2 topic pub --once /gripper/command std_msgs/msg/String "{data: 'CLOSE'}"
```

Monitor state and events in separate terminals:

```bash
ros2 topic echo /gripper/state --qos-durability transient_local
ros2 topic echo /gripper/event
```

## 7. ROS 2 Interfaces

### Nodes

| Executable | ROS 2 node name | Responsibility |
|---|---|---|
| `serial_node` | `/gripper_serial_node` | Serial communication, command handling, feedback and logging |
| `keyboard_node` | `/gripper_keyboard_node` | Keyboard input, command publication and state display |

### Topics

All topics use `std_msgs/msg/String`.

| Topic | Serial bridge | Keyboard GUI | Values |
|---|---|---|---|
| `/gripper/command` | Subscriber | Publisher | `OPEN`, `CLOSE` |
| `/gripper/state` | Publisher | Subscriber | `OPEN`, `CLOSED`, `UNKNOWN` |
| `/gripper/event` | Publisher | Subscriber | `STARTUP`, `COMMAND_ACK`, `ACK_MISMATCH`, `ACK_TIMEOUT`, `SERIAL_ERROR` |

The state topic uses reliable, transient-local QoS with a history depth of 1. The bridge also republishes its last reported state every second. Command and event interfaces use the default QoS settings with depth 10.

### Serial node parameters

| Parameter | Default | Description |
|---|---|---|
| `port` | `/dev/ttyUSB0` | Serial device path |
| `baudrate` | `115200` | Serial baud rate |
| `ack_timeout_sec` | `2.0` | Command acknowledgement timeout in seconds |
| `log_file` | `~/gripper_log.csv` | CSV log path |

Parameters are read at node startup. Runtime parameter changes are not implemented.

## 8. Serial Communication Protocol

The host sends ASCII commands terminated by a newline (`\n`):

| Command | Purpose |
|---|---|
| `OPEN` | Request opening |
| `CLOSE` | Request closing |
| `STATUS` | Request a state snapshot |

The bridge expects newline-terminated, comma-separated responses with three fields:

```text
<KIND>,<STATE>,<ANGLE>\n
```

- `KIND`: `READY`, `STATUS`, or `ACK`.
- `STATE`: `OPEN` or `CLOSED`.
- `ANGLE`: integer-formatted value supplied by firmware.

Illustrative responses (angle values are examples, not hardware settings):

```text
READY,CLOSED,0
STATUS,CLOSED,0
ACK,OPEN,90
```

The bridge validates the response format and integer angle field. The angle is logged for applicable events but is not published as a separate ROS 2 topic. The package does not define the mechanical angle range, angle units, actuator type, or Arduino pin mapping.

### Command execution sequence

```mermaid
sequenceDiagram
    participant C as ROS 2 command source
    participant B as Serial bridge
    participant A as Arduino firmware
    C->>B: OPEN
    B->>A: OPEN
    alt Matching acknowledgement
        A-->>B: ACK,OPEN,angle
        B-->>C: State OPEN / COMMAND_ACK
    else Mismatched acknowledgement
        A-->>B: ACK,CLOSED,angle
        B-->>C: State CLOSED / ACK_MISMATCH
    else Acknowledgement timeout
        B-->>C: ACK_TIMEOUT
        B->>A: STATUS
        A-->>B: STATUS,state,angle
        B-->>C: Reported state
    end
```

The bridge rejects unsupported commands and commands received while disconnected or while another command is pending. A `STATUS` response updates the reported state but does not complete a pending command. An `ACK` clears the pending command even when the reported state does not match the request.

### Timing and reconnection

| Setting | Value |
|---|---|
| Serial polling interval | 30 ms |
| GUI ROS processing interval | 30 ms |
| State republishing interval | 1 s |
| Serial reconnection attempt interval | 2 s |
| Status request interval while awaiting initial connection | 1 s |
| Serial read timeout | Non-blocking (0 s) |
| Serial write timeout | 0.2 s |

On a serial read/write failure, the bridge clears pending commands, sets the state to `UNKNOWN`, publishes `SERIAL_ERROR`, and attempts to reconnect. On an acknowledgement timeout, it clears the pending command and requests a fresh state snapshot. It does not automatically retry the motion command.

## 9. Data Logging

The default CSV file is `~/gripper_log.csv`. Records are appended and flushed immediately.

```csv
timestamp,state,target_angle,event
```

The CSV records `STARTUP`, `COMMAND_ACK`, and `ACK_MISMATCH` events. Timestamps use local system time with millisecond precision. `target_angle` contains the angle field reported by the firmware, not an independently measured angle. `ACK_TIMEOUT` and `SERIAL_ERROR` are published on the event topic but are not written to the CSV by the current implementation.

## 10. Integration with Robot Teleoperation

A higher-level controller can publish `OPEN` or `CLOSE` to `/gripper/command` and subscribe to `/gripper/state` and `/gripper/event` to coordinate grasping with robot motion. No dependency on a specific robotic arm is required by this package.

For data collection, record the ROS topics alongside the robot and camera streams, for example:

```bash
ros2 bag record /gripper/command /gripper/state /gripper/event
```

The CSV log alone is not a complete record of all commands and failure events.

## 11. Troubleshooting

| Problem | Suggested check |
|---|---|
| Serial connection failed | Check the device path, cable, permissions and whether another process owns the port. |
| State remains `UNKNOWN` | Check baud rate, firmware response format and newline termination. Opening the serial port alone does not establish a valid controller state. |
| `ACK_TIMEOUT` | Check whether the firmware sends an `ACK` within the configured timeout. Inspect the reported state before issuing further motion commands. |
| `ACK_MISMATCH` | Compare the requested and reported states; inspect the firmware and actuator. |
| GUI does not start | Install `python3-tk` and ensure a graphical display is available. |
| Command rejected | Verify that a valid controller state has been received and no previous command is pending. |

## 12. Current Limitations and Safety

- Arduino firmware is not included in the supplied package.
- Control is binary; continuous position, velocity, force and grasp-force control are not implemented.
- There is no independent physical position verification, emergency-stop interface, or force-limit enforcement in this package.
- There is no continuous firmware heartbeat after connection; repeated state publications may reflect stale data if the firmware becomes unresponsive without a serial error.
- Commands have no unique transaction ID; delayed acknowledgements cannot always be attributed to the correct request.
- Multiple command sources should be coordinated externally; command rejection does not emit a dedicated rejection event.
- Validate firmware behavior, mechanical limits, and hardware safety before operating the gripper on a robot or near tissue.

