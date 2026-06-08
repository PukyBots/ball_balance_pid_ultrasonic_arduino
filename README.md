# ⚖️ Ball Balancing System using PID Control and Ultrasonic Sensor

A PID-based ball balancing system built using an **Arduino Uno**, **Ultrasonic Sensor**, and **Servo Motor**. The system continuously measures the ball's position and automatically adjusts a lever angle to maintain the ball at a desired distance.

The target distance can be set through the Arduino application, and a PID controller ensures stable and accurate positioning of the ball.

<p align="center">
  <img src="images/output.gif" width="600" height="400">
</p>


---

## 📸 Project Overview

This project demonstrates closed-loop control using a PID algorithm.

An ultrasonic sensor measures the distance of the ball from a reference point. The Arduino processes this distance, compares it with the desired setpoint, and adjusts a servo-driven lever to move the ball toward the target position.

<p align="center">
  <img src="images/hardware.jpeg" width="600" height="400">
</p>


---

## 🎯 Features

- Real-time ball position measurement
- PID-based closed-loop control
- Adjustable target distance (setpoint)
- Servo-controlled balancing lever
- Arduino Uno based implementation
- Continuous feedback and correction
- Stable ball positioning

---

## 🛠 Hardware Used

| Component | Quantity |
|------------|-----------|
| Arduino Uno | 1 |
| Ultrasonic Sensor (HC-SR04) | 1 |
| Servo Motor | 1 |
| Ball | 1 |
| Balancing Lever/Beam | 1 |
| Jumper Wires | As Required |
| Power Supply | 1 |


<p align="center">
  <img src="images/conn.png" width="600" height="400">
</p>


---

## ⚙️ Working Principle

1. Ultrasonic sensor measures the ball position.
2. Arduino reads the measured distance.
3. Desired distance (setpoint) is provided through the Arduino application.
4. PID controller calculates the error:

```text
Error = Setpoint - Measured Distance
```

5. PID output determines the required servo angle.
6. Servo tilts the balancing lever.
7. Ball moves toward the target position.
8. Process repeats continuously for stable control.

---

## 📡 System Architecture

```text
          Setpoint
              │
              ▼
      Arduino Application
              │
              ▼
         Arduino Uno
              │
              ▼
      PID Controller
              │
              ▼
         Servo Motor
              │
              ▼
       Balancing Lever
              │
              ▼
            Ball
              │
              ▼
      Ultrasonic Sensor
              │
              └──────── Feedback ────────► Arduino Uno
```

---

## 🔌 Wiring Connections

### Ultrasonic Sensor

| HC-SR04 | Arduino Uno |
|----------|-------------|
| VCC | 5V |
| GND | GND |
| TRIG | Digital Pin |
| ECHO | Digital Pin |

### Servo Motor

| Servo | Arduino Uno |
|--------|-------------|
| VCC | 5V |
| GND | GND |
| Signal | PWM Pin |

---

## 🧠 PID Control

The ball balancing system uses a **PID (Proportional–Integral–Derivative) Controller** to maintain the ball at a user-defined target position on the beam.

The ultrasonic sensor continuously measures the ball's distance from the sensor. This measured position is compared with the target position selected through the web interface. The difference between these two values is called the **error**.

```text
Error = Current Position - Target Position
```

The PID controller continuously calculates corrective actions based on this error and adjusts the servo motor angle to tilt the beam accordingly.

---

### Proportional (P)

The proportional term responds to the current error.

```text
P = Kp × Error
```

- Large error produces a large correction.
- Small error produces a small correction.
- Provides the primary force required to move the ball toward the target.

**Role in this project:**

When the ball is far from the desired position, the proportional term quickly tilts the beam to drive the ball toward the target location.

---

### Integral (I)

The integral term accumulates past errors over time.

```text
I = Ki × Σ(Error)
```

- Eliminates residual error.
- Corrects small offsets that remain after the proportional response.
- Improves long-term accuracy.

**Role in this project:**

If the ball settles slightly away from the desired position, the integral term gradually adjusts the beam until the ball reaches the exact target location.

---

### Derivative (D)

The derivative term predicts future error by measuring how rapidly the error is changing.

```text
D = Kd × Rate of Change of Error
```

- Acts as a damping force.
- Reduces overshoot.
- Improves stability.
- Smooths the overall system response.

**Role in this project:**

As the ball approaches the target position, the derivative term slows down the correction to prevent the ball from overshooting and oscillating around the setpoint.

---

### PID Output

The final control signal is the sum of all three terms:

```text
Output = P + I + D
```

This output is converted into a servo angle that determines the tilt of the beam.

```text
PID Output
      ↓
Servo Angle
      ↓
Beam Tilt
      ↓
Ball Movement
```

---

### Why PID Control is Required

Without PID control:

- The ball would overshoot the target position.
- Continuous oscillations would occur.
- The system would be unstable.
- Accurate positioning would be difficult.

With PID control:

- The ball reaches the target smoothly.
- Overshoot is minimized.
- Oscillations are reduced.
- Stable positioning is achieved.
- The system automatically compensates for disturbances.


This closed-loop feedback mechanism enables accurate and stable ball balancing using an Arduino Uno, an ultrasonic sensor, and a servo motor.


<p align="center">
  <img src="images/target.jpeg" width="600" height="400">
</p>


---

## 📊 Control Loop

```text
Measure Distance
       │
       ▼
Calculate Error
       │
       ▼
Compute PID Output
       │
       ▼
Move Servo
       │
       ▼
Move Ball
       │
       ▼
Measure Distance Again
```

---

## 🚀 Applications

- Control Systems Education
- PID Controller Demonstration
- Robotics Learning
- Embedded Systems Projects
- Automation Experiments
- Mechatronics Laboratories

---

## 📂 Project Structure

```text
ball_balance_pid_ultrasonic_arduino/
│
├── ball_balance_pid.ino
├── README.md
├── images/
│   ├── setup.jpg
│   ├── wiring.jpg
│   └── demo.gif
└── docs/
    └── circuit_diagram.png
```

---


## 🔮 Future Improvements

- LCD Display Integration
- Bluetooth Setpoint Control
- Mobile App Interface
- Data Logging
- Graphical Monitoring Dashboard
- Auto PID Tuning
- Machine Learning Based Control

---

## 👨‍💻 Author

**Pulkit Garg**

PID-Based Ball Balancing System using Arduino Uno, Ultrasonic Sensor, and Servo Motor. Contributions made by Yenepoya students Akash and Abhimanyu K