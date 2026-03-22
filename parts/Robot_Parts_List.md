# Sentry Rover - Final Parts List

**Date:** March 11, 2026
**Goal:** Indoor sentry robot with pan/tilt camera head, LIDAR upgrade path
**Status:** Parts ordered ✅

---

## Already Owned

- Raspberry Pi Zero 2W (brain)
- ESP32-S3 (servo/motor controller)
- 2.8" TFT SPI Display (ILI9341, 240x320 color)

---

## Ordered Parts

| Part | Price | Source |
|------|-------|--------|
| MC100 4WD Mecanum Chassis (metal frame, 4 motors, 60mm mecanum wheels) | $29.59 | Amazon |
| BOJACK L298N Motor Driver (4-pack) | $9.99 | Amazon |
| Mini Pan-Tilt Kit (assembled with micro servos) | ~$14 | Amazon (XiaoR Geek Store) |
| Arducam 8MP Camera for Pi Zero (includes Pi Zero cable) | $12.99 | Amazon |
| JESSINIE 4-Cell 18650 Battery Box (2S2P) | $9.95 | Amazon |
| JESSINIE Type-C 2S Charger (5-pack) | $9.95 | Amazon |
| Anmbest 2S BMS Protection Board (5-pack) | $8.99 | Amazon |
| Seloky LM2596 Buck Converter (5-pack) | $7.99 | Amazon |
| **Subtotal** | **$103.45** | |

---

## Still Needed

| Part | Price | Notes |
|------|-------|-------|
| 4x 18650 Batteries (flat top, 3000mAh+) | ~$15 | Samsung/LG recommended |

---

## Total: ~$118-120

---

## Power System (7.4V 2S2P)

```
4x 18650 (2S2P, 7.4V) → Anmbest 2S BMS → LM2596 Buck → 5V rail
                                          ↓
                           ┌──────────────┼──────────────┐
                           ↓              ↓              ↓
                        Pi Zero       ESP32-S3      L298N x2
                        (brain)       (servos)      (4 motors)
```

**Charging:** JESSINIE Type-C 2S Charger board — plug in USB-C to charge

---

## Architecture

```
4x 18650 (7.4V) → BMS → Buck → 5V rail
                              ↓
              ┌───────────────┼───────────────┐
              ↓               ↓               ↓
           Pi Zero         ESP32-S3      L298N x2
           (brain)         (servos)      (4 motors)
              │               │               │
              │               │               │
         2.8" TFT         Pan/Tilt       Mecanum
         (face UI)        Camera         Wheels
              │
              └──────── UART ─┘
                   (commands)
```

---

## Display Wiring (2.8" TFT SPI → Pi Zero)

| TFT Pin | Pi Zero GPIO | Function |
|---------|--------------|----------|
| VCC | 3.3V or 5V | Power |
| GND | GND | Ground |
| CS | GPIO8 (CE0) | Chip Select |
| RESET | GPIO25 | Reset |
| DC | GPIO24 | Data/Command |
| MOSI | GPIO10 | SPI Data |
| SCLK | GPIO11 | SPI Clock |
| LED | 3.3V | Backlight |

---

## Motor Wiring (L298N → ESP32-S3)

**Each L298N controls 2 motors. For 4 mecanum wheels:**

| L298N #1 | ESP32 GPIO | Motor |
|----------|------------|-------|
| IN1 | GPIO26 | Front Left |
| IN2 | GPIO27 | Front Left |
| IN3 | GPIO14 | Rear Left |
| IN4 | GPIO12 | Rear Left |
| ENA | GPIO33 | Front Left PWM |
| ENB | GPIO32 | Rear Left PWM |

| L298N #2 | ESP32 GPIO | Motor |
|----------|------------|-------|
| IN1 | GPIO5 | Front Right |
| IN2 | GPIO4 | Front Right |
| IN3 | GPIO6 | Rear Right |
| IN4 | GPIO7 | Rear Right |
| ENA | GPIO15 | Front Right PWM |
| ENB | GPIO16 | Rear Right PWM |

**Note:** Avoid strapping pins (GPIO0, 2, 8, 9, 12) for motor control.

---

## Power Wiring

**Battery → BMS → Buck Converter:**

1. **Battery Box (2S2P):** Wire cells in 2S2P configuration
   - Two cells in series = 7.4V
   - Two of these pairs in parallel = double capacity

2. **BMS Connections:**
   - B+ → Battery positive
   - B- → Battery negative
   - BM → Midpoint between cells (for balancing)
   - P+ → Output positive (to buck converter)
   - P- → Output negative

3. **Buck Converter:**
   - IN+ → BMS P+ (7.4V)
   - IN- → BMS P-
   - OUT+ → 5V rail (adjust potentiometer for 5.0V)
   - OUT- → Ground

4. **Charger Board:**
   - Connect to battery (parallel to BMS input)
   - USB-C input for charging

---

## Phase Plan

**Phase 0:** Pan/tilt head + camera + basic drive
- Face tracking with OpenCV on Pi Zero
- ESP32-S3 controls servos and motors
- 2.8" TFT shows animated face / status
- Basic remote control via web interface

**Phase 1:** Add LIDAR
- RPLIDAR A1 (~$100) via USB to Pi Zero
- Basic SLAM and room mapping
- Will hit RAM limits with complex maps

**Phase 2:** Brain upgrade
- Swap Pi Zero 2W → Pi 4 (4GB)
- Full ROS2 / Nav2 support
- Visual SLAM + heavier models

---

## Future Upgrades

| Item | Price | Purpose |
|------|-------|---------|
| RPLIDAR A1 | ~$100 | SLAM mapping |
| MPU-6050 IMU | ~$3 | Robot orientation |
| Pi 4 (4GB) | ~$55 | Brain upgrade |
| RPLIDAR C1 | ~$130 | Solid-state LIDAR (newer) |

---

## Reference Projects

- Face tracking pan/tilt: https://pyimagesearch.com/2019/04/01/pan-tilt-face-tracking-with-a-raspberry-pi-and-opencv/
- Animated robot face: https://github.com/hopkira/spi_animate
- ILI9341 TFT on Raspberry Pi: https://learn.adafruit.com/user-space-spi-tft-python-linux-adafruit-2-4-tft
- Mecanum wheel control: https://www.hackster.io/controlling-a-mecanum-wheel-robot

---

## Battery Sourcing (Important!)

**⚠️ Avoid Amazon for 18650s** — flooded with fake/rewrapped cells

**Trusted sources:**

| Seller | Link | Price |
|--------|------|-------|
| **18650 Battery Store** ⭐ | https://www.18650batterystore.com/products/samsung-30q | $3.25/cell |
| IMR Batteries | https://imrbatteries.com/products/samsung-30q-18650-3000mah-15a-battery | ~$4-5/cell |
| Illumn | https://illumn.com/18650-samsung-3000mah-inr18650-30q-high-discharge-flat-top.html | ~$4/cell |

**Buy:** 4x **Samsung INR18650-30Q** flat top
- **18650 Battery Store:** 4x = ~$13 + shipping ✅ Best deal
- **Get FLAT TOP** (not button top) for JESSINIE battery holder

**Recommended brands/models:**
- Samsung 25R, 30Q, 35E
- LG HG2, MJ1
- Sony/Murata VTC5A, VTC6
- Molicel P26A, P28A

**Avoid:**
- Unknown brands (UltraFire, TrustFire, SkyWolfEye, etc.)
- "9900mAh" or "30000mAh" claims (real max is ~3600mAh)
- Sellers with few reviews
- Any cell claiming more than 3600mAh

---

## Notes

- All charger/BMS/buck parts came in multi-packs — extras for future projects
- Flat top 18650 batteries required for JESSINIE battery box
- MC100 chassis includes 4x TT motors and 60mm mecanum wheels
- Total extras from multi-packs: 4x L298N, 4x charger boards, 4x BMS, 4x buck converters
