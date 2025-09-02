Welcome to the Landmark-based-Localization-for-Indoor-Delivery-Robot wiki!
# Tutorial: Landmark-based-Localization-for-Indoor-Delivery-Robot

This project enables an indoor delivery robot, based on a Pioneer P3-DX, to **navigate autonomously** to specific rooms using **visual landmarks** (text and color) for **localization**. The system uses **ROS middleware** for communication between different components, including sensor data processing (camera for OCR/color, sonar for obstacles) and navigation logic, all configurable and runnable within a **Docker environment** and controllable via a **simple QT user interface**.


## Visual Overview

```mermaid
flowchart TD
    A0["ROS Middleware
"]
    A1["ROSARIA Interface
"]
    A2["Robot Model & Simulation
"]
    A3["Landmark Perception (Camera & OCR/Color)
"]
    A4["Sonar Perception
"]
    A5["Localization & Navigation Logic
"]
    A6["User Interface (QT App)
"]
    A7["Docker Environment
"]
    A6 -- "Initiates Task (via ROS)" --> A0
    A3 -- "Publishes Data" --> A0
    A4 -- "Publishes Data" --> A0
    A0 -- "Provides Sensor Data" --> A5
    A5 -- "Publishes Motor Commands" --> A0
    A0 -- "Communicates Via" --> A1
    A1 -- "Communicates Via" --> A0
    A2 -- "Uses for Simulation I/O" --> A0
    A7 -- "Hosts System" --> A0
```

## Chapters

1. [Docker Environment
](01_docker_environment_.md)
2. [User Interface (QT App)
](02_user_interface__qt_app__.md)
3. [Robot Model & Simulation
](03_robot_model___simulation_.md)
4. [ROS Middleware
](04_ros_middleware_.md)
5. [Localization & Navigation Logic
](05_localization___navigation_logic_.md)
6. [Landmark Perception (Camera & OCR/Color)
](06_landmark_perception__camera___ocr_color__.md)
7. [Sonar Perception
](07_sonar_perception_.md)
8. [ROSARIA Interface
](08_rosaria_interface_.md)