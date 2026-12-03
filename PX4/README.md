# PX4 — Saolatek SAOLAH743

PX4 port for the SAOLAH743 flight controller (STM32H743VIT6, 2 MB flash).

## Contents

| Path | Description |
|---|---|
| `build-guided.md` | How to build the firmware from source |
| `flash-guided.md` | How to flash the firmware to the board |
| `SOURCE.md` | Pins the upstream commit and lists our changes (used for releases) |
| `boards/saolah743/h743/` | PX4 board port (24 files) |
| `patches/upstream-changes.patch` | Change to apply to 1 original PX4 file (DPS310 driver) |
| `LICENSE` | BSD 3-Clause |

## Prebuilt firmware

If you don't want to build it yourself, download it from **[Releases](../../../releases)** — pick a tag with the `PX4-` prefix.

Each release contains:

| File | When to use it |
|---|---|
| `*_factory.hex` / `.bin` | **New/blank board** — bootloader and firmware combined, flash once and it runs |
| `*.px4` | Board **already has** the PX4 bootloader — update through QGroundControl |
| `saolah743_h743_bootloader.bin` | Flash the bootloader on its own |

Pick the archive by vehicle type (from release `PX4-v0.0.6`; rover and
underwater vehicle are new in that release):

| Archive | Vehicle | Build target | Flash used |
|---|---|---|---|
| `px4.zip` | Multicopter | `saolah743_h743` | 89 % |
| `px4-vtol.zip` | VTOL (standard, tiltrotor, tailsitter) | `saolah743_h743_vtol` | 96 % |
| `px4-plane.zip` | Fixed-wing | `saolah743_h743_plane` | 88 % |
| `px4-rover.zip` | Rover (Ackermann, differential, mecanum) | `saolah743_h743_rover` | 85 % |
| `px4-uuv.zip` | Underwater vehicle | `saolah743_h743_uuv` | 83 % |

File names carry the variant: `saolah743_h743_<default|vtol|plane|rover|uuv>*`.

The board has no depth sensor. The `uuv` firmware includes the MS5837 driver
(for example the Blue Robotics Bar30) for a sensor on the external I2C bus;
PX4 does not start it by itself, so add `ms5837 -X start` to
`/etc/extras.txt` on the microSD card.

Each firmware works with both barometers: the DPS368 has the same register map
and Product ID as the DPS310, so the PX4 DPS310 driver handles both.

The IMU **does not need to be chosen** — the firmware detects BMI088/BMI270 at boot, so the same firmware works on 1-IMU and 2-IMU boards.

## Identifiers

| | |
|---|---|
| Board ID | `6130` (bootloader and firmware must match) |
| USB VID:PID | `0x1209:0x7743` |
| Bootloader | `0x08000000`, 128 KiB |
| Firmware | `0x08020000`, up to 1792 KiB |
| Parameters | sector 15, `0x081E0000` |

## License

PX4-Autopilot uses **BSD 3-Clause**. This port is a derivative work and is therefore also BSD 3-Clause — see [LICENSE](LICENSE). Files keep the original PX4 Development Team copyright lines.

> Note: this differs from ArduPilot/Betaflight/INAV in this repository (all **GPLv3**). Do not copy code between the two — GPL code that ends up in the `PX4/` directory would force this whole port to become GPLv3.
