# Sentry Rover Project

**Started:** March 11, 2026
**Status:** Phase 0 — Parts ordered, awaiting delivery

---

## Quick Stats

| Metric | Value |
|--------|-------|
| **Total spent** | ~$103 (parts) + ~$15 (batteries) |
| **Runtime estimate** | 3-4 hours active, 8+ hours standby |
| **AI capability** | Face tracking (Phase 0) → Visual SLAM (Phase 2) |
| **Movement** | Omnidirectional (mecanum wheels) |

---

## Architecture (4S Configuration)

```
4x 18650 (14.8V) → 4S BMS → XL4015 Buck → 5V rail
     │                │                        │
     │                ├─→ L298N x2 (motors) ───┤
     │                │                        │
     │                └─→ HV Servos (pan/tilt) │
     │                                         │
     └─→ USB-C Charger Module ─────────────────┘
                                              ↓
                              ┌───────────────┴───────────────┐
                              ↓                               ↓
                           Pi Zero                        ESP32-S3
                           (brain)                        (UART bridge)
                              │
                         2.8" TFT
                         (face UI)
```

**Voltage Distribution:**
- **14.8V rail:** Direct to motors (via L298N), HV servos
- **5V rail:** Pi Zero 2W, ESP32-S3, TFT display

---

## Components

### Already Owned
- Raspberry Pi Zero 2W
- ESP32-S3 (generic dev board)
- 2.8" TFT SPI Display (ILI9341)

### Ordered (Mar 12, 2026)
- Jumper wire kit (120pcs Dupont F-F, M-F, M-M) — ~$8 ✅

### Ordered (Mar 19, 2026) - AliExpress
- XL4015 5A Buck Converter (enhanced) — ~$2.50
- 4S BMS boards (multi-pack) — ~$3
- USB-C 4S Charger Module (5V → 16.8V) — ~$3-4
- DC connectors, boost converters, misc — ~$5

### Ordered (Mar 19, 2026) - Amazon
- JESSINIE 4-Cell DIY Battery Box (configurable series/parallel) — ~$5-7

### Ordered (Mar 19, 2026) - 18650batterystore.com
- 4x Samsung 30Q 18650 batteries (flat top) — ~$15 ✅

### Still Needed
- MC100 Mecanum Chassis — $29.59
- BOJACK L298N Motor Driver (4-pack) — $9.99
- Elechawk Pan Tilt Servo Mount Bracket (2 sets, metal) — ~$12-15
- Arducam 8MP Camera (Pi Zero) — $12.99
- HV Servos for pan/tilt (JX PDI-6221MG or similar) — ~$15-20

**Subtotal remaining: ~$80-90**

### Power Distribution (Needed)
- Power distribution board or terminal strip for managing 5V/14.8V rails
- XT30 or XT60 connectors for battery disconnect
- **Fuses & holders:**
  - Main battery fuse: 10A blade fuse + holder (protects entire system)
  - 5V rail fuse: 3A blade fuse + holder (protects Pi, ESP32, TFT)
  - Motor fuse: 5A blade fuse + holder (optional, per L298N or combined)

---

## Phase Plan

### Phase 0: Basic Robot (Current)
- Pan/tilt head with camera
- Face tracking (OpenCV Haar cascades, ~10-15 FPS)
- Basic drive control via UART
- 2.8" TFT animated face/status display
- Color tracking, motion detection

### Phase 1: Add LIDAR (~$100)
- RPLIDAR A1 via USB
- Basic 2D SLAM on Pi Zero (Hector SLAM or GMapping)
- Room mapping and simple navigation
- RAM limits will show need for upgrade

### Phase 2: Brain Upgrade (~$180)
- Swap Pi Zero 2W → Pi 5 (4GB)
- Add AI HAT+ (Hailo-8L, 13 TOPS)
- Visual SLAM (ORB-SLAM2/3)
- Real-time object detection (30+ FPS)
- ROS2 Navigation stack

---

## Key Decisions

### Battery Configuration
- **4S (14.8V nominal)** — Higher voltage rail, buck converter steps down to 5V
- Same runtime as 2S2P (44Wh either way) but better voltage distribution
- Motors run at 14.8V through L298N (~12V after drop) — check motor ratings
- HV servos run direct from 14.8V

### Battery Cells
- **Samsung 30Q flat top from 18650batterystore.com** (~$15 for 4) ✅ Ordered
- NOT Amazon — too many fakes
- Avoid any cell claiming >3600mAh (fake)

### AI/Brain
- Pi 5 + AI HAT+ preferred over Jetson Nano
- Better ecosystem, lower power, more support
- 13 TOPS is plenty for robotics

### Audio (Future)
- ReSpeaker 2-Mics Pi HAT (~$15)
- Voice commands, TTS, sound effects

### Mapping
- LIDAR is the practical path to real mapping
- Visual SLAM needs Pi 5 upgrade

---

## Communication

### UART (Pi Zero ↔ ESP32-S3)
- **Baud rate:** 115200
- **Pins:** Pi GPIO14/15 (TXD0/RXD0) ↔ ESP32 GPIO44/43

### Command Examples
```
MFL:200;     # Front Left motor at 200
MFR:-200;    # Front Right reverse
S1:90;       # Servo 1 to 90°
ALL:0;       # All stop
```

### Mecanum Movement
| Action | Command Pattern |
|--------|-----------------|
| Forward | All motors same direction |
| Strafe left | FrontL + RearR forward, others reverse |
| Rotate CW | Left motors forward, right reverse |
| Stop | ALL:0; |

---

## AI Vision Capabilities

### Phase 0 (Pi Zero 2W)
| Capability | Method | FPS |
|------------|--------|-----|
| Face detection | OpenCV Haar | 10-15 |
| Face tracking | OpenCV + pan/tilt | 10 |
| Color tracking | HSV filtering | 20+ |
| Motion detection | Frame diff | 15+ |
| Object detection | MobileNet SSD (320px) | 5-10 |

### Phase 2 (Pi 5 + AI HAT+)
| Capability | FPS |
|------------|-----|
| Object detection (YOLOv8) | 30+ |
| Face detection | 60+ |
| Pose estimation | 20+ |
| Visual SLAM | Real-time |

---

## Alternative Hardware Considered

| Option | Verdict |
|--------|---------|
| Jetson Nano | Discontinued, worse value than Pi 5 + AI HAT+ |
| Orange Pi 5 | Good value, less support, can use Hailo directly in M.2 |
| Orange Pi Zero 3 | 4GB RAM option attractive, but Pi ecosystem better |
| Pi 4 | Fine, but Pi 5 is faster and same price |
| 2S2P battery | Switched to 4S — same energy, better voltage for motors |
| 4-cell power bank | Decided on 4S with separate BMS/charger for control |

---

## Files

- **Detailed parts list:** SMB share `Robot_Parts_List.md`
- **Wiring diagrams:** In SMB file
- **Project updates:** This file

---

## Personality & Moods

**Name:** Cy (after ISU Cyclones mascot)

### Display Expressions (TFT face)
- **Idle:** Slow blink, dim eyes, "sleepy"
- **Scanning:** Eyes tracking left/right, alert expression
- **Face detected:** Happy/excited — eyes light up, maybe bounce
- **Low battery:** Sad eyes, slow movements, "grumpy"
- **Patrol mode:** Focused, determined expression

### Behavior Quirks
- **Patrol mode:** Deliberate movements, scanning head
- **Excited:** Quick movements when it sees a familiar face
- **Grumpy:** Slow/reluctant movements when battery < 20%
- **Curious:** Tilt head when detecting motion

### Voice (Future - Phase 1+)
- ReSpeaker 2-Mics Pi HAT (~$15)
- TTS greetings: "Cy online!", "Patrolling now"
- Sound effects: R2-D2 style beeps for status
- Announce low battery: "Getting tired, boss"

---

## Future Additions

### Multi-Robot Communication (Phase 2+)
- **ESP-NOW** — Built-in ESP32 protocol for direct robot-to-robot communication
- No WiFi/router needed, <10ms latency, ~200m range
- Use cases: coordinated patrol, relay surveillance, swarm behavior, "play tag"
- If building second Cy, they can talk directly via ESP-NOW, relay to Pi brains via UART

### Sensors
- **HC-SR501 PIR sensor** (~$2-3 each) — Motion detection for wake-from-sleep, battery savings.
  - **Recommended:** 3 sensors — front (room entry), up (faces leaning over, pets), rear (behind)
  - Enables 360° awareness + proximity detection
  - Triggers deep sleep mode when idle
- **HC-SR04 ultrasonic sensors** (~$3 each, 5-pack ~$5) — Close-range obstacle detection, stair/drop-off sensing, backup for LIDAR blind spots. Add 1-2 for Phase 1+ autonomous navigation.
- **MPU-6050 IMU** (~$3) — Orientation sensing, tilt detection

### Camera Upgrade
- **Pi Camera Module 3** (autofocus) — Better for Phase 2 dynamic tracking

---

## Notes

- All charger/BMS/buck parts came in multi-packs — extras for future projects
- MC100 chassis at $29.59 was a good deal (often $45-55)
