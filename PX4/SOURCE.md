# SOURCE — PX4 SAOLAH743

This file states what the released firmware was built from, so that anyone
can reproduce the exact binaries. **Include this file in every release.**

## Upstream

```
Project: PX4-Autopilot
URL:     https://github.com/PX4/PX4-Autopilot
Commit:  efd05431e8426d5a788ad814946bfba2f5da893e
Date:    2026-04-26
```

You must use **exactly this commit**. Writing "PX4 v1.17" is not enough — it
does not identify a unique source tree.

## Saolatek changes

### Added

| Path in the PX4 tree | Source in this repository |
|---|---|
| `boards/saolah743/h743/` | `PX4/boards/saolah743/h743/` |

### Changes to original PX4 files

Apply `PX4/patches/upstream-changes.patch`, which touches 1 file:

| File | Change |
|---|---|
| `src/drivers/barometer/dps310/DPS310.cpp` | Retry the Product ID read up to 5 times (a single failed I2C read leaves `buf = 0`, which looks exactly like "Product_ID mismatch" at boot); count `comm errors` when `read()` fails instead of swallowing it silently |

The build variants are `default.px4board` plus an overlay: `vtol.px4board`
enables the fixed-wing, VTOL and airspeed modules; `plane.px4board` enables
the fixed-wing and airspeed modules and disables the multicopter ones.

The DPS368 barometer uses the same DPS310 driver (identical register map and
Product ID), so there is no separate DPS368 driver or build variant.

## Rebuilding

```bash
git clone https://github.com/PX4/PX4-Autopilot.git
cd PX4-Autopilot
git checkout efd05431e8426d5a788ad814946bfba2f5da893e
git submodule update --init --recursive

PYXIS=/path/to/pyxis
cp -r "$PYXIS/PX4/boards/saolah743" boards/
git apply "$PYXIS/PX4/patches/upstream-changes.patch"

make saolah743_h743            # multicopter firmware (DPS310 and DPS368)
make saolah743_h743_vtol       # VTOL firmware
make saolah743_h743_plane      # fixed-wing firmware
make saolah743_h743_bootloader # bootloader
```

Combine the factory image (bootloader + firmware in one file):

```bash
python3 - <<'EOF'
bl  = open('boards/saolah743/h743/extras/saolah743_h743_bootloader.bin','rb').read()
app = open('build/saolah743_h743_default/saolah743_h743_default.bin','rb').read()
open('factory.bin','wb').write(bl + b'\xff'*(0x20000-len(bl)) + app)
EOF
arm-none-eabi-objcopy -I binary -O ihex --change-addresses 0x08000000 \
  factory.bin factory.hex
```

## Checksums of the release files

Release [`PX4-v0.0.5`](../../../releases/tag/PX4-v0.0.5), built 2026-11-30 with
`arm-none-eabi-gcc` 13.2.1. It has three archives. `px4.zip` (multicopter) is
the same file as in `PX4-v0.0.4`; its source differs from this release only by
the two added variant files.

```
MD5                               Bytes     File
fb6b71deac9c62b9c94133128315d3a0  20793354   px4.zip
b3acaed81d82a3cf85712a55ec3a07ff  22614411   px4-vtol.zip
840ec8408f2cfc45e23ad0285bb51f7b  19925599   px4-plane.zip
```

All three archives carry the same bootloader and `LICENSE`:

```
MD5                               Bytes     File
b4162ff93dec633a0a60d2c065400f59     40944   saolah743_h743_bootloader.bin
```

### Multicopter (`px4.zip`)

```
MD5                               Bytes     File
a3164cd432afe7235d304b4e482afc16   1767376   saolah743_h743_default_factory.bin
f32407fed37eb0fec825525d68ff0ed8   4971238   saolah743_h743_default_factory.hex
bbaa82bcfc2122ecd38c1d50a0eea3b7   1548186   saolah743_h743_default.px4
d143f9a6d65202616b4384527d365568   1636304   saolah743_h743_default.bin
9bd1c89ed0b1547ed92b7292ead6244e  38479648   saolah743_h743_default.elf
```

### VTOL (`px4-vtol.zip`)

```
MD5                               Bytes     File
27e6ab89d9ba71832cb0ac83c756fbac   1884900   saolah743_h743_vtol_factory.bin
4eff4289e5849feae57a6495a5ce854d   5301818   saolah743_h743_vtol_factory.hex
929172d3691aef83f7ff62681a6eafe8   1669674   saolah743_h743_vtol.px4
8b5bbe8d607709c5208c9e6894ae4c48   1753828   saolah743_h743_vtol.bin
62b73c136ad98ab80148da7be4fcdc95  41632084   saolah743_h743_vtol.elf
```

### Fixed-wing (`px4-plane.zip`)

```
MD5                               Bytes     File
a741da6b40bbe79e8827c934b2ebdc77   1741360   saolah743_h743_plane_factory.bin
3f26bf29391c0025f96fcf880de70e1b   4898068   saolah743_h743_plane_factory.hex
8c98d2255523e4c81db09b59dead7f13   1535722   saolah743_h743_plane.px4
7396063aa454e2c6ac0368b142880765   1610288   saolah743_h743_plane.bin
bedf85d78327e05df48d75d338aee769  36878308   saolah743_h743_plane.elf
```

After downloading, run `md5sum <file>` and compare.

> [!WARNING]
> These builds have not been tested on hardware or flown.

## License

PX4-Autopilot: **BSD 3-Clause**. Derived files keep the PX4 Development Team
copyright lines. See `PX4/LICENSE`.
