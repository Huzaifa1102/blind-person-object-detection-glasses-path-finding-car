# Intelligent follower robot prototype

This repository contains Python vision/simulation code and ESP32/Arduino firmware for a person-following and obstacle-awareness prototype. The repository currently includes a PyQt5 simulation, a YOLO/DeepSORT webcam pipeline, and separate sketches for the camera, glasses sensor, and robot/LiDAR controller. The simulation is desktop-only and does not control real hardware.

## Python simulation

Use Python 3.10 or newer. Install the packages from [`requirements.txt`](requirements.txt), then run:

```bash
python Simulation.py
```

The simulation requires a working desktop display and webcam. On first run, Ultralytics may download the `yolov8n.pt` model. Audio output depends on the operating system's speech engine. To use without a speaker, disable audio in the simulation UI/code where supported.

## Firmware setup

1. Open the appropriate `.ino` sketch in Arduino IDE and select the matching ESP32 board/core.
2. Copy `secrets.example.h` to `secrets.h`, then enter Wi-Fi credentials in the local copy. All three network-connected sketches use this local header, and `secrets.h` is ignored by Git.
3. Install the board/library dependencies required by each sketch, check pin assignments against the actual wiring, and flash one component at a time.
4. Use the serial monitor to inspect startup messages and confirm the local stream address.

Do not commit real network credentials. Hardware pin maps and sensor assumptions are project-specific; verify them before powering the robot.

## Repository map

- `Simulation.py` — PyQt5 environment, robot state logic, sensors, and webcam vision thread.
- `Model.py` — computer-vision/model helpers.
- `Camera.ino` — ESP32-CAM MJPEG stream.
- `Glasses.ino` — wearable ultrasonic sensor sketch.
- `RCLidar.ino` — robot motor/LiDAR sketch.
- `secrets.example.h` — safe template for local camera Wi-Fi configuration.

## Limitations

This is an academic prototype, not a certified assistive device. Simulated sensors and camera detections do not establish safe real-world navigation. Test in a controlled environment with a human supervisor; do not rely on the prototype as a mobility aid.
