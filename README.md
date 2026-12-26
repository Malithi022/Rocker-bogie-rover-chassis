# 6WD Rocker-Bogie Rover Chassis with 4-Wheel Ackermann Steering

A 6-wheeled rough-terrain mobile exploration platform featuring an un-sprung rocker-bogie suspension system, top-mounted mechanical differential bar, and independent 4-wheel Ackermann steering. Designed in SolidWorks with analytical validation for motor torque, scrub torque, and power distribution.

![Rover Isometric View](rover_isometric.png)

---

## 📌 Technical Specifications

| Parameter | Value | Design Context |
| :--- | :--- | :--- |
| **Gross Vehicle Mass ($m$)** | 10.0 kg | Structural frame + electronics + payload |
| **Dimensions ($L \times W \times H$)** | $0.60 \times 0.40 \times 0.45\text{ m}$ | Box-structure payload envelope |
| **Wheelbase ($l_{wb}$)** | 0.515 m | Front-to-rear axle center-to-center distance |
| **Wheel Tread ($T$)** | 0.315 m | Center-to-center distance between lateral wheels |
| **Wheel Diameter ($d$) / Radius ($r$)** | $0.085\text{ m} \ / \ 0.0425\text{ m}$ | High-traction treaded rubber tires |
| **Target Linear Speed ($v$)** | $0.5\text{ m/s}$ | Low-speed high-torque operation |
| **Rated Wheel Speed ($\omega$)** | 11.76 rad/s (~110–112 RPM) | Direct output speed from drive gearmotors |
| **Max Design Incline ($\theta$)** | $25^\circ$ | Extreme rocky surface grade capability |
| **Rolling Resistance ($\mu_{roll}$)** | 0.03 | Coarse gravel / rocky debris terrain |
| **Ground Scrub Friction ($\mu_{s}$)** | 0.8 | Static scrub torque estimation surface |

---

## ⚙️ Mechanical Architecture

![Suspension Assembly](suspension_assembly.png)

### 1. Rocker-Bogie Suspension Kinematics
* **Linkage Dimensions:** Rocker length $l_r = 0.340\text{ m}$, Bogie length $l_b = 0.170\text{ m}$ ($l_r = 2 \cdot l_b$). Central pivot height $h_w = 0.222\text{ m}$.
* **Passive Obstacle Climbing:** Does not rely on springs or shock absorbers. Weight is passively equalized over all 6 wheels to maintain continuous surface traction across uneven vertical obstacles.
* **Overhead Differential Bar:** A top-mounted balancing link connects the left and right rocker assemblies. Pitch deflection on one side induces equal and opposite displacement on the other, stabilizing chassis attitude without internal gear trains.

### 2. Four-Wheel Independent Ackermann Steering
To eliminate lateral wheel scrub during cornering, both front and rear axle pairs steer independently according to Ackermann geometry:

$$\tan \alpha_i = \frac{l_{wb} / 2}{r_{path} - T / 2} \quad \Big| \quad \tan \alpha_o = \frac{l_{wb} / 2}{r_{path} + T / 2}$$

For a design path radius $r_{path} = 1.0\text{ m}$:
* **Inner Wheel Angle ($\alpha_i$):** $16.99^\circ$
* **Centerline Angle ($\alpha$):** $14.44^\circ$
* **Outer Wheel Angle ($\alpha_o$):** $12.54^\circ$

---

## ⚡ Powertrain & Electrical Design

![Rover Control Circuit](circuit_diagram.png)

### Sizing & Torque Calculations
* **Drive Motors (6x):**
  * Normal force per wheel on $25^\circ$ incline: $W_{wheel} = 14.82\text{ N}$
  * Continuous total drive torque: $\tau_{total} = \tau_{roll} + \tau_{incline} + \tau_{accelerate} = 1.916\text{ Nm}$
  * Required torque per wheel: $\tau_m = 4.26\text{ Nm}$ (with $10:1$ reduction and $\eta_d = 0.75$)
  * **Motor Specification:** DC Gearmotors with rated stall torque of **$6.4\text{ to }8.5\text{ Nm}$** and continuous peak power $\approx 6.3\text{ W}$ each.
* **Steering Actuators (4x):**
  * Stationary scrub torque: $\tau_{scrub} = 0.504\text{ Nm}$
  * Total peak steering torque: $\tau_{steering} = 0.797\text{ Nm} \approx 0.8\text{ Nm}$
  * **Actuator Specification:** RDS3225 / 25 kg·cm high-torque digital metal-gear servos.
* **Power Supply:**
  * Total peak mechanical/electrical load: $P_{total} = (6 \times 6.3\text{ W}) + (4 \times 9.7\text{ W}) = 76.6\text{ W}$
  * System Current Draw at 12V: $I = \frac{76.6\text{ W}}{12\text{ V}} = 6.38\text{ A}$
  * **Battery Pack:** 3S LiPo battery (11.1V–12.6V), minimum capacity **$7.0\text{ Ah}$** for $>1\text{ hour}$ continuous field autonomy.
  * Step-down regulation: 12V-to-6V 8A synchronous buck converter dedicated to the digital servo bus.

---

## 🎛️ Control & Build Guide

The firmware runs on an Arduino Mega 2560 and takes single-character commands over USB serial or `Serial3` (pins 18/19, for a Bluetooth module), both at 9600 baud.

| Command | Action |
| :--- | :--- |
| `F` / `B` | Drive forward / backward, wheels centred |
| `L` / `R` | Turn left / right with fixed Ackermann angles (17° inner, 13° outer) |
| `S` | Stop and centre the wheels |

### Wiring
| Wheel | H-bridge IN1, IN2 |
| :--- | :--- |
| Front left | 10, 11 |
| Middle left | 7, 6 |
| Rear left | 9, 8 |
| Front right | 13, 12 |
| Middle right | 4, 5 |
| Rear right | 2, 3 |

Steering servo signals: front left 28, front right 29, rear left 30, rear right 31. Power the servos from the 6 V buck converter, and connect its ground to the Arduino and motor driver grounds.

### Upload and test
1. Open `firmware/arduino_rover_controller/arduino_rover_controller.ino` in the Arduino IDE.
2. Select **Arduino Mega 2560** and upload.
3. With the wheels off the ground, open the Serial Monitor at 9600 baud and send `F`, `L`, `R`, `S`.

The rover keeps moving until it receives `S`.

---

## 👤 Author
**Malithi Elangasinha**  
Mechatronics Engineering Graduate, Uva Wellassa University of Sri Lanka  
* LinkedIn: [Malithi Elangasinha](https://www.linkedin.com/in/malithi01)  
* Email: melangasinha01@gmail.com
