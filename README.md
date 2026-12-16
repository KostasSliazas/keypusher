# KeyPusher ⌨️

A lightweight keyboard visualizer built with Qt. KeyPusher displays your keystrokes in a movable desktop overlay, making it useful for tutorials, presentations, screen recordings and demonstrations.

## Features

- Global keyboard detection
- Lightweight Qt-based desktop application
- Movable on-screen overlay
- Adjustable window opacity
- Adjustable background opacity
- Configurable appearance through Properties
- Persistent settings
- Designed for Linux desktops

## Screenshots

![KeyPusher](img/screenshots.png)
![KeyPusher](img/screenshots1.png)

## Requirements

- Linux
- Qt 6
- C++ compiler
- CMake or Qt-compatible build environment

Tested on **Kubuntu 26.04 LTS**.

## Keyboard Permissions

KeyPusher requires access to Linux input devices to detect global keyboard events.

Depending on your system configuration, additional permissions may be required.

KeyPusher uses a separate privileged keyboard helper to handle keyboard access without running the entire application as root.

## Always on Top

If you want KeyPusher to remain visible above other windows, Kubuntu allows you to enable **Keep Above Others** from the window title bar context menu.

This is particularly useful when recording your desktop or demonstrating keyboard shortcuts.

## Configuration

KeyPusher provides configurable appearance settings, including:

- Window opacity
- Background opacity
- Display preferences

Settings are saved automatically and restored when the application starts.

## License

See the repository for license information.

## Author

Created by Kostas Šliažas.
