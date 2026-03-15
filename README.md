# 📷 Raspberry Pi Surveillance & NAS

> 🔒 **Source code is private.** This repository is a project showcase only. For inquiries, visit [my portfolio](https://geosta-engineer.github.io/gs-portfolio/) or contact giorgos.stavaras@gmail.com

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.x-000000?style=flat-square&logo=flask&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Zero%20W-A22846?style=flat-square&logo=raspberry-pi&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-2.6-EA7E20?style=flat-square&logo=openvpn&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Debian-FCC624?style=flat-square&logo=linux&logoColor=black)

## Overview

A lean, self-hosted surveillance and NAS solution running entirely on a Raspberry Pi Zero W. OpenCV handles real-time motion detection and triggers local video recording to an attached USB drive. A lightweight Flask web server streams the live camera feed and provides a file browser for recorded footage. Remote access from anywhere is secured through an OpenVPN tunnel, removing the need for port forwarding or cloud services.

## Tech Stack

- **Python 3.11** — core application logic and automation scripts
- **OpenCV 4** — camera capture, motion detection, frame processing
- **Raspberry Pi Zero W** — ARM11 single-board computer, headless deployment
- **Flask 3** — live MJPEG stream endpoint and NAS file browser UI
- **OpenVPN 2.6** — encrypted remote access without public IP exposure
- **Linux (Debian/Bookworm)** — OS with systemd service management

## Key Features

- Live camera stream via browser-accessible web interface (MJPEG)
- Local recording storage to USB drive with automatic date-based folders
- Background subtraction motion detection with configurable sensitivity
- Remote VPN access — view footage and live stream from anywhere securely
- Systemd service for automatic start on boot and crash recovery
- Minimal resource footprint — runs on 512 MB RAM of Pi Zero W

## Architecture

```
┌─────────────────────────────────────────┐
│          Raspberry Pi Zero W            │
│                                         │
│  ┌─────────┐     ┌────────────────────┐ │
│  │  Camera │────▶│  OpenCV Pipeline   │ │
│  │ (CSI/USB│     │  - capture frames  │ │
│  └─────────┘     │  - motion detect   │ │
│                  │  - encode H.264     │ │
│                  └──────────┬─────────┘ │
│                             │           │
│              ┌──────────────┼─────────┐ │
│              │              │         │ │
│              ▼              ▼         │ │
│       ┌────────────┐  ┌──────────┐   │ │
│       │ USB Storage│  │  Flask   │   │ │
│       │ /recordings│  │ :5000    │   │ │
│       └────────────┘  └──────────┘   │ │
│                            │         │ │
│                       OpenVPN tun0   │ │
└────────────────────────────┼─────────┘ │
                             │
                    ┌────────▼────────┐
                    │  Remote Browser │
                    │  (VPN Client)   │
                    └─────────────────┘
```

## 📬 Contact

Built by [Giorgos Stavaras](https://geosta-engineer.github.io/gs-portfolio/)
