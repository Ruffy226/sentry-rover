# Sentry Rover (Cy)

Autonomous mecanum wheel robot with face tracking, voice control, and personality.

## Overview

A Raspberry Pi Zero 2W-powered robot with:
- **Omnidirectional movement** via 4 mecanum wheels
- **Face tracking** with pan/tilt camera mount
- **Voice control** with dual wake words (Home Assistant + robot commands)
- **Personality** via TFT display "face" and TTS responses

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Pi Zero 2W (Brain)                      │
│  • Vision (OpenCV face tracking)                           │
│  • Intent routing (HA vs robot commands)                   │
│  • TFT display (Cy's face)                                 │
└──────────┬──────────────────────────────┬──────────────────┘
           │ UART                         │ USB
           ▼                              ▼
┌──────────────────────┐      ┌──────────────────────────┐
│   ESP32-S3 (Motors)  │      │  ReSpeaker + XIAO ESP32  │
│  • 4x motor control  │      │  • 2-mic array           │
│  • 2x servo control  │      │  • Wake word detection   │
└──────────────────────┘      └──────────────────────────┘
```

## Hardware

- **Chassis:** MC100 Mecanum (170mm × 150mm)
- **Brain:** Raspberry Pi Zero 2W
- **Motor Controller:** ESP32-S3
- **Voice:** ReSpeaker Lite (XIAO ESP32S3 + XMOS XU316)
- **Display:** 2.8" TFT SPI (ILI9341)
- **Camera:** Pi Zero Camera (8MP)
- **Power:** 4S 18650 (14.8V) + XL4015 buck converter

## Voice Commands

| Wake Word | Routes To | Example |
|-----------|-----------|---------|
| "Neo" or "Cy" | Robot control | "go check the bedroom" |
| "Home Assistant" | HA API | "turn on kitchen lights" |

## Project Structure

```
sentry-rover/
├── hardware/
│   ├── cad/           # OpenSCAD files
│   └── wiring/        # Diagrams, pinouts
├── firmware/
│   ├── esp32-motors/  # Motor controller code
│   └── respeaker/     # Voice/audio code
├── software/
│   ├── pi-brain/      # Main Python code
│   │   ├── vision/    # OpenCV, face tracking
│   │   ├── voice/     # Wake words, intent
│   │   └── tft/       # Display animations
│   └── configs/       # YAML/JSON configs
├── docs/
│   └── project-notes.md
└── parts/             # Parts list and checklists
```

## Status

🚧 **Phase 0: Basic Robot** (in progress)
- [x] Parts ordered
- [ ] Chassis measurements
- [ ] 3D printed platform
- [ ] Power system wiring
- [ ] Motor controller firmware
- [ ] Face tracking
- [ ] Voice integration

## License

MIT
