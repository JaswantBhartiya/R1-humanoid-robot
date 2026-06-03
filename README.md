# R1 Humanoid Robot Platform

R1 is an advanced, open-source humanoid robotics platform featuring a distributed intelligence setup. The system isolates low-level real-time actuation on embedded microcontrollers from high-level spatial perception and kinematic loops running on ROS 2 Jazzy and OpenCV.

<p align="center">
  <img src="assets/R1_demo.gif" width="650" alt="R1 Humanoid Robot Demo">
</p>


## ⚡ System Architecture

The R1 platform splits computational tasks into two core layers to guarantee both deterministic motor control and high-frequency sensor processing:

* **High-Level Brain:** ROS 2 Jazzy execution workspace handling real-time OpenCV tracking nodes, spatial pose estimation ($X,Y,Z$ target vectors), and inverse kinematics calculations.
* **Low-Level Actuation:** Dedicated microcontroller firmware processing serialized joint matrices to coordinate multi-servo PWM signal updates smoothly across hardware timers.
<br>

---
<br>

## 📁 Repository Structure

This repository separates physical blueprints and embedded firmware from the primary ROS 2 computational packages:

```yaml
.
├── assets/
│   └── R1_demo.gif            # Visual execution and motion tracking demo
│   
├── config/
│   └── motor_limits.yaml      # Multi-joint hardware constraints and servo trim profiles
│   
├── docs/
│   ├── hardware.md            # Complete Bill of Materials (BOM) and power distribution schematics
│   └── kinematics.md          # Theoretical background (DH parameters & coordinate systems)
│   
├── firmware/
│   └── R1_esp32_firmware/     # Low-level micro-ROS or serial joint driver codebase
│   
├── src/
│   └── R1_vision_control/     # High-level ROS 2 Jazzy computational nodes and OpenCV modules
│   
├── .gitignore
├── LICENSE
└── README.md                  # Main documentation portal
```
<br><br>
## 🛠️ Getting Started & Deployment
### Prerequisites

* Ubuntu 24.04 LTS (Noble Numbat)

* ROS 2 Jazzy Jalisco (Desktop or Base installation)

* OpenCV 4.x with Python 3 bindings

### 1. Low-Level Firmware Setup

Navigate to the firmware directory and flash the core servo controller configuration to your microcontroller board:
```Bash
cd firmware/R1_esp32_firmware

# Compile and upload via your preferred embedded toolchain (e.g., PlatformIO or Arduino CLI)
pio run --target upload
```
### 2. High-Level Workspace Compilation

Clone the repository, download any missing software dependencies automatically using rosdep, and compile the workspace modules:
``` Bash
# Navigate to your repository root
cd src/
rosdep install --from-paths . --ignore-src -r -y
colcon build --symlink-install
```

### 3. Execution Loop

Source your freshly compiled workspace and launch the master orchestration file to bring up the vision pipelines and the hardware communication bridges simultaneously:
```Bash
source install/setup.bash
ros2 launch R1_vision_control R1_master.launch.py
```
