<div align="center">

![Pet Robot — Arduino Robotics](banner.svg)

[![Live on Vercel](https://img.shields.io/badge/Live_on-Vercel-142B48?style=for-the-badge&logo=vercel)](https://pet-robot.vercel.app)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![Bluetooth](https://img.shields.io/badge/Bluetooth-3455DB?style=for-the-badge&logo=bluetooth&logoColor=white)
![I2C](https://img.shields.io/badge/I2C-FFBF36?style=for-the-badge&logoColor=142B48)

**A wheeled Arduino companion that follows movement, avoids obstacles, and wags its tail when touched.**

[Watch the demo](https://pet-robot.vercel.app/#demo) · [Project report](Final%20Progress/Final%20Progress.docx) · [Arduino sketches](Final%20Progress/Codes)

</div>

## Robot design

| Assembled chassis | Underside |
| :---: | :---: |
| ![Front view showing the ultrasonic sensor and controller](Images/Screenshot%202025-02-20%20092318.png) | ![Underside showing the wheels and battery pack](Images/Screenshot%202025-02-20%20092806.png) |

Two Arduino boards communicate over I2C. The [motor controller](Final%20Progress/Codes/Master/master/master.ino) receives Bluetooth commands and drives the wheels. The [sensor controller](Final%20Progress/Codes/Slave/slave/slave.ino) reads the sensors and operates the head, tail, and buzzer.

## Bluetooth controls

Send a single character from a Bluetooth terminal to select a mode.

| Key | Mode | Behavior |
| :---: | :--- | :--- |
| `1` | Manual | Use `U` for forward, `D` for reverse, `L` and `R` to turn, and `S` to stop. |
| `2` | Obstacle avoidance | The robot stops and turns right when it detects an obstacle within 15 cm. |
| `3` | Follow | Infrared sensors guide steering while the ultrasonic sensor measures distance. |

In manual mode, send `H` to sound the buzzer and `P` to silence it.

## Hardware setup

1. Follow the [project report](Final%20Progress/Final%20Progress.docx) for components and wiring.
2. Open both sketches in [Arduino IDE](https://www.arduino.cc/en/software/). Install **Servo** through Library Manager and use the board package’s **Wire** library.
3. In `master.ino`, rename the pin declaration `RightMotorForwar_d` to `RightMotorForward` before compiling.
4. Select the board and port for each controller, then upload its corresponding sketch. Pair the Bluetooth module with your phone or computer. The sketches use 9600 baud.
