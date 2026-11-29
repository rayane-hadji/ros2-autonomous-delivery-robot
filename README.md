# Project 8: ROS 2 Based Autonomous Mobile Robot — Master's Degree Graduation Project

This project is a complete Autonomous Mobile Robot (AMR) system built as a **Master's Degree graduation project** using **ROS 2 Humble**. The robot is designed for autonomous delivery, capable of mapping, navigation, obstacle avoidance, zone-based delivery tasks, and remote monitoring via Telegram and n8n webhooks.

---

## How the Robot Works

The robot operates as an integrated system combining hardware, embedded control, simulation, and cloud/web connectivity:

**1. Mechanical Design & Simulation**
- The robot chassis and mechanical parts were designed in **FreeCAD and URDF/Xacro (XML-Based Robot Description)** and tested in **Gazebo Classic** simulation.
- URDF/xacro files define the robot model, including sensors (LiDAR, camera, depth camera, GPS, IMU) and actuators.

**2. ROS 2 Core System**
- **ROS 2 Humble** serves as the middleware running on both the robot (via Raspberry Pi) and the desktop workstation.
- **SLAM Toolbox** builds maps of the environment while the robot moves.
- **Navigation 2 (Nav2)** plans collision-free paths to target delivery zones.
- **RViz2** visualizes the robot's pose, sensor data, map, and navigation goals in real time.

**3. Embedded Control (ESP32-S3)**
- The low-level hardware runs on an **ESP32-S3** microcontroller.
- **PID control** regulates motor speed for smooth, accurate movement.
- `robot_pid.ino` is the main Arduino sketch, with `final_code_pid/` and `final_correct_pid/` containing refined PID implementations.
- `esp32s3_rviz2/` bridges the ESP32-S3 data with RViz2 for visualization.

**4. Robot Intelligence & Autonomy**
- `move_to_zone.py` handles zone-based delivery navigation — the robot drives to specific delivery zones autonomously.
- `ros_web_bridge.py` connects ROS 2 to web interfaces.
- `n8n.launch.py` and related nodes integrate **n8n workflow automation** for event triggers and external service connections.
- **Telegram bot** integration enables remote monitoring, status updates, and command sending to the robot.
- **AI classification agent** works with the Telegram bot and n8n to process commands and generate ROS 2 commands.

**5. Raspberry Pi 5 Onboard Computer**
- A Dockerized **ROS 2 Humble** image runs on the Raspberry Pi (see `raspberry_pi5/computer_image_robot-main/`).
- The Pi acts as the onboard computer, processing sensor data and running navigation.
- `raspberry_pi5/my_bot-simulation-main/` contains simulation launch files, URDF/xacro descriptions, config files, and worlds configured for the Raspberry Pi environment.

**6. Wireless Control & Monitoring**
- Joystick-based manual control is supported for testing and override.
- A full system test video demonstrates end-to-end operation from mapping to delivery.

---

## Folder Structure

### documentation/
Project documentation and design files:
- `Development_of_a_ROS_2_Based_Autonomous_Mobile_Robot.pdf` — Full project thesis/report
- `Circuit Schematic.png` — Electrical circuit schematic
- `Electrical Architecture.png` — Electrical system architecture diagram
- `Flowchart of the autonomous robot delivery workflow.png` — Delivery workflow flowchart
- `n8n workflow coupling the Telegram bot the AI classification agent and the ROS2 command generator.png` — n8n + Telegram + AI + ROS 2 integration diagram

### esp32_S3/
Real hardware implementation on ESP32-S3 microcontroller:
- `robot_delivery-realisation ESP32_S3-main/` — ESP32-S3 based robot code
  - `robot_pid.ino` — Main Arduino sketch with PID control
  - `final_code_pid/` — Final PID code
  - `final_correct_pid/` — Corrected PID code
  - `esp32s3_rviz2/` — RViz2 integration files

### media/
Demo videos and images:
- `Mapping.mp4` — SLAM mapping demonstration
- `Navigation Test_1.mp4` — Navigation test 1
- `Navigation Test_2.mp4` — Navigation test 2
- `Test of the whole system.mp4` — Full system test
- `Wireless Joystick Robot Control Test.mp4` — Joystick control test
- `Model_FreeCADtested in Gazibo Classic.jpg` — FreeCAD model tested in Gazebo Classic
- `Fully assembled differential-drive mobile robot prototype.png` — Physical robot prototype photo
- `Real-world indoor delivery environment showing the zones.png` — Real delivery environment with marked zones

### raspberry_pi5/
Raspberry Pi robot image and simulation configuration:
- `computer_image_robot-main/` — Docker image for Raspberry Pi with ROS 2 Humble base
  - `desktop_version_humble/` — Desktop version configuration
    - `Dockerfile`, `entrypoint.sh`, `bashrc`, `my_config.yaml`
- `my_bot-simulation-main/` — MyBot simulation package with launch files, URDF/xacro descriptions, config files, and worlds

### simulation/
ROS 2 simulation packages (Gazebo + RViz):
- `delivery_robot-Simulation only/` — Delivery robot simulation package with Gazebo worlds, launch files, URDF/xacro descriptions, and configuration files

---

## Tools & Technologies Used

- **ROS 2 Humble** — Robot Operating System framework
- **Gazebo Classic** — Robot simulation environment
- **RViz2** — 3D visualization
- **Navigation 2 (Nav2)** — Autonomous path planning and obstacle avoidance
- **SLAM Toolbox** — Simultaneous Localization and Mapping
- **ESP32-S3** — Real hardware microcontroller with PID motor control
- **Raspberry Pi5** — Dockerized ROS 2 Humble onboard computer
- **FreeCAD** — 3D mechanical design
- **PID Control** — Motor speed regulation
- **n8n** — Workflow automation and webhook integration
- **Telegram Bot** — Remote monitoring and control
- **AI Classification Agent** — Command processing and ROS 2 command generation

---

## Author
**Hadji Rayane**

---

## Note: 
None of the FreeCAD models were tested in a real-world implementation because there was insufficient time to manufacture and assemble the robot. Three robot models were developed in simulation; however, only two were used in the navigation experiments. The FreeCAD-derived model exhibited navigation issues, so the experiments were conducted using the URDF-based robot models. One of these URDF models was also connected to a realistic physical robot for validation purposes.