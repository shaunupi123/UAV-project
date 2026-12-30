# UAV Project

A Raspberry Pi-based UAV platform containing the flight-side software, a C++ desktop control client, electronics schematics, and mechanical files.

The project provides Wi-Fi communication between a ground station and the aircraft, telemetry monitoring, camera access, controller input, servo control, GPS support, and battery monitoring.

## Repository layout

- `drone software/` - C++ application running on the UAV, including communication, peripheral management, and telemetry.
- `desktop client/` - C++/GTK3 ground-control application for control, telemetry, and camera display.
- `board/` - KiCad schematics and PCB design for the UAV electronics.
- `stl files/` - Mechanical models for project components.
- `photos/` - Images of the assembled aircraft and board.
- `protocol specification.pdf` / `protocol specification.tex` - Communication protocol documentation.
- `documentation_archived/` - Archived reports, presentations, and supporting material.

## Features

- Ground-control interface built with GTK3 and Glade
- Game-controller input on Linux
- Wi-Fi-based telemetry and control protocol
- Servo control through PCA9685
- GPS integration
- WT901 inertial sensor support
- INA226 battery-current and voltage monitoring
- OpenCV and GStreamer-related camera support
- Custom KiCad PCB for power management, servo driving, and GPS

## Protocol

The message and data formats used between the desktop client and the UAV are described in [`protocol specification.pdf`](./protocol%20specification.pdf). The protocol definitions are also maintained in the client and drone source directories.

## Building

Both applications use CMake and C++17.

### Desktop client

The desktop client depends on:

- CMake and a C++ compiler
- GTKMM 3.0
- OpenCV
- cpr
- osmgpsmap
- nlohmann-json
- Boost
- X11
- pthreads

Build from the project root:

```sh
cmake -S "desktop client" -B build-desktop
cmake --build build-desktop
```

### Drone software

The drone application is intended to run on a Raspberry Pi and depends on:

- CMake and a C++ compiler
- WiringPi
- pthreads
- WT901B, INA226, and PCA9685 hardware libraries

Build from the project root:

```sh
cmake -S "drone software" -B build-drone
cmake --build build-drone
```

Hardware access and network configuration are required for runtime operation. Review the INI configuration files under `configuration/` in both applications before deployment.

## Hardware

The KiCad project in `board/` contains PCB designs for:

- Power management
- Servo driving
- GPS module integration
- Supporting UAV electronics

The BOM is located in `board/bom/`.

## Media

### UAV

![whole plane](./photos/whole_plane.jpg)

![body detail](./photos/body.jpg)

### Board

![board](./photos/board.png)

## Third-party components

- [WT901B library](https://github.com/havrak/Raspberry-JY901-Serial-I2C)
- [INA226 library](https://github.com/havrak/raspberry-pi-ina226)
- [PCA9685 library](https://github.com/havrak/PCA9685-rpi)
- [inih](https://github.com/benhoyt/inih)
- GTK3/GTKMM
- OpenCV
- GStreamer
- cpr
- fmt
- WiringPi
- nlohmann-json
- OpenStreetMap GPS Map

## Credits

Desktop client textures originate from [marek-cel/QFlightinstruments](https://github.com/marek-cel/QFlightinstruments).
