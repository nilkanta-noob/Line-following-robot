# ESP32 Line Follower Robot
Ytube video link - https://youtu.be/_3mNJxwf98w?si=NTy5YIVcowmv3FVP

This project is an 8-sensor line follower robot built using an ESP32, an RLS08 sensor array, and a TB6612FNG motor driver. The robot follows a black line using a PD (Proportional-Derivative) control algorithm, detects sharp 90° turns, and attempts to recover automatically if the line is lost.

---

## Features

* 8-channel analog line sensing
* PD-based line following
* Automatic recovery when the line is lost
* Detection of left and right 90° turns
* Differential drive control using a TB6612FNG motor driver
* PWM-based speed control with ESP32

---

## Components Used

| Component                   | Quantity |
| --------------------------- | -------- |
| ESP32 DevKit V1             | 1        |
| RLS08 8-Channel Line Sensor | 1        |
| TB6612FNG Motor Driver      | 1        |
| N20 6V 600 RPM Gear Motors  | 2        |
| Wheels                      | 2        |
| Caster Wheel                | 1        |
| 18650 Li-ion Cells          | 2        |
| 2S BMS                      | 1        |
| XL4015 Buck Converter       | 1        |
| Chassis                     | 1        |

---

## Pin Connections

### RLS08 Sensor Array

| Sensor | ESP32 GPIO |
| ------ | ---------- |
| S1     | GPIO 36    |
| S2     | GPIO 39    |
| S3     | GPIO 34    |
| S4     | GPIO 35    |
| S5     | GPIO 32    |
| S6     | GPIO 33    |
| S7     | GPIO 25    |
| S8     | GPIO 26    |

### TB6612FNG Motor Driver

#### Left Motor

| Driver Pin | ESP32 GPIO |
| ---------- | ---------- |
| BIN1       | GPIO 21    |
| BIN2       | GPIO 22    |
| PWMB       | GPIO 23    |

#### Right Motor

| Driver Pin | ESP32 GPIO |
| ---------- | ---------- |
| AIN1       | GPIO 13    |
| AIN2       | GPIO 14    |
| PWMA       | GPIO 27    |

---

## How It Works

The robot continuously reads all eight sensors and determines the position of the black line.

* If the line is towards the left, the robot slows down the left motor and speeds up the right motor.
* If the line is towards the right, the opposite happens.
* If all sensors lose the line, the robot pivots in the last known direction to find it again.
* If the outer sensors detect a junction, the robot performs a 90° turn.

The PD controller helps the robot follow the line smoothly by reducing oscillations and improving response time.

---

## Control Algorithm

Position is calculated using the active sensors:

```cpp id="6e1drf"
position = sum_of_active_sensor_indices / number_of_active_sensors;
```

Error is calculated as:

```cpp id="e0n7iw"
error = position - 3.5;
```

Correction:

```cpp id="g0l4w5"
correction =
(Kp * error) +
(Kd * derivative);
```

Motor speeds:

```cpp id="0ws1f8"
leftPWM  = baseSpeed + correction;
rightPWM = baseSpeed - correction;
```

---

## Parameters Used


baseSpeed = 180
turnSpeed = 180

Kp = 18.0
Kd = 35.0

BLACK_THRESHOLD = 800
PWM Frequency = 20 kHz
PWM Resolution = 8 bits


These values may need to be adjusted depending on the track, sensor height, motor speed, and battery voltage.

## Possible Improvements

* PID control with integral term
* Dynamic speed adjustment on curves
* Automatic sensor calibration
* Maze-solving algorithms
* Intersection counting and path planning
* Wireless parameter tuning using Bluetooth or Wi-Fi

---

## Concepts Used

* Embedded Systems Programming
* Analog Sensor Processing
* PWM Motor Control
* Differential Drive Robotics
* Proportional-Derivative Control
* Real-Time Decision Making
* Line Following and Junction Detection

---

## Author

Nilkanta

B.Tech, Computer Science and Engineering (IoT and Cybersecurity)

Interested in Embedded Systems, Robotics, Control Systems, and IoT Development.
