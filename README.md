# 🏎️ Autonomous Car Simulation — Unreal Engine 4.26
A **Digital Twin** application developed in **Unreal Engine 4.26** simulating an autonomous *Formula Student*-style vehicle driving around a 3D circuit. The vehicle autonomously navigates the track, detecting and avoiding both static and dynamic obstacles using a simulated LIDAR sensor.



https://github.com/user-attachments/assets/06b92b66-8215-41d0-ab68-2e545a09a31a


## 🛣️ The Track
The circuit is generated using **Splines** to allow quick adjustments to the track layout:
- **Boundaries:** Traffic cones are automatically placed at a fixed distance from the center of the spline to keep the vehicle within the track limits.
- **Surface:** The road surface uses a custom mesh with a dedicated asphalt-like material.
- **Obstacles & Challenges:**
  - **Dynamic Obstacles:** Moving elements that oscillate along a fixed axis.
  - **Speed Bump:** An elevation change to test the vehicle's suspension and physics stability.
  - **Maze:** A section made up of static obstacles that the vehicle must autonomously navigate.

## 🚗 The Vehicle (Car)

The vehicle is based on the **Unreal Engine Vehicle Template**, keeping its physics system (suspension, drivetrain, and driving dynamics), while replacing the chassis with a **custom 3D model** in *Formula Student* style sourced online.

## 🧠 Autonomous Driving Logic (Movement Logic)

Navigation is driven by a **simulated LIDAR** system implemented via Unreal Engine's `LineTraceByChannel` function. The rays perform a continuous frontal scan covering a field of view from **-90° to +90°** relative to the vehicle's heading.

### Longitudinal Control (Throttle & Brake)
Speed is regulated by analyzing the free frontal distance within a **-30° to +30°** cone and computing the **Time-to-Collision (TTC)** against two constant thresholds (T<sub>min</sub> and T<sub>max</sub>):

| State | Condition (Time-to-Collision) | Vehicle Behavior |
| :--- | :--- | :--- |
| **Full Gas** | TTC > T<sub>max</sub> | Full throttle (`Throttle = 1.0`). |
| **Lift** | T<sub>min</sub> ≤ TTC ≤ T<sub>max</sub> | Partial throttle modulation to gradually reduce speed. |
| **Braking** | TTC < T<sub>min</sub> | Active braking (`Brake = 1.0`) to prevent collision. |

### Lateral Control (Steering)
The steering controller evaluates the free lateral distance on the **left** and **right** sides in real time, steering the vehicle toward the side with more available space. The steering angle is smoothed to avoid abrupt corrections and ensure a smooth trajectory.

---

## 📊 HUD & Telemetry
During the simulation, the on-screen interface displays in real time:
- **On-Board Camera:** A fixed nose-mounted camera view.
- **Telemetry Data:** Current speed, steering angle, throttle level, and brake pressure.
