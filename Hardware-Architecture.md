---

# ⚡ **Hardware Architecture**
This section details the physical and electronic design of the Smart Sumo Robot.

---

## 🧱 Components
* Arduino IDE
* Arduino Uno Microcontroller
* Adafruit 1.0 L293D Motor Driver
* TCRT5000 3-Channel Line Sensor
* 1 Ultrasonic Distance Sensor
* 1 Ultrasonic Distance Sensor Bracket
* 2 3.7V 18650 Li-ion Batteries
* 2-Cell Battery Holder
* 2 SGM 500RPM 6V Geared DC Motor with Wheels
* 2 SGM Motor Bracket
* Caster Wheel
* Laser Cut Acrylic
* 3M Nuts, Bolts, Spacers

---

## 🔋 System Diagram
```
BAT 2S → Switch → Fuse ──+─> L293D MOTOR VIN ──> SGM DC Motors
                        |
                        +─> 5V Buck ──> Arduino UNO ──> TCRT5000 & Ultrasonic
Signal: Arduino PWM → L293D inputs
GND common
```

---

## ⚙️ Power Flow
* Motors: 7.4 V battery is okay for 6V motors; expect slightly higher speed. Use proper fuse and bulk capacitance on motor VIN to handle surge.
* Sensors and MCU: Battery → buck → 5V → Arduino & sensors.
* Noise & filtering: Add decoupling caps on sensor power lines and ferrite bead on motor supply lines if sensor readings become noisy.

---

## ⚠️ Notes
- Always power off the robot before rewiring.  
- Use a dedicated switch for safe operation.  
- Keep sensor cables short to reduce noise interference.