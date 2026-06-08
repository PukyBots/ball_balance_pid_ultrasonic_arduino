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

The controller uses three components:

### Proportional (P)

Responds to the current error.

```text
P = Kp × Error
```

### Integral (I)

Accumulates past errors.

```text
I = Ki × Σ(Error)
```

### Derivative (D)

Predicts future error trends.

```text
D = Kd × Rate of Change of Error
```

### PID Output

```text
Output = P + I + D
```

The PID output is converted into a servo angle that adjusts the beam position.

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