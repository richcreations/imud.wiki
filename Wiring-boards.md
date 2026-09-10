# Breakout boards

What each board silkscreens, and which pad is the wire imud waits on. Read
**[Wiring](Wiring)** first for the Pi header pins and the general rules.

Every board here is a real product with a published pinout. Only one has been
run against imud — say so on your part's page if you run another, and correct
anything below that turns out to be wrong in the metal.

| | |
|---|---|
| **Verified on hardware** | SparkFun 9DoF SEN-19895 |
| **From the vendor's published pinout, not verified here** | everything else on this page |

---

## ISM330DHCX

### SparkFun 9DoF — SEN-19895

ISM330DHCX + MMC5983MA. imud's reference board, and it has
**[its own page](Wiring-SparkFun-9DoF)**.

### SparkFun 6DoF — SEN-19764, SEN-20176 (Micro)

| Silkscreen | What it is |
|---|---|
| `3.3V`, `GND` | power |
| `SDA`, `SCL` | I²C; `SDA` is also the SPI data input |
| `POCI` | SPI data output |
| `CS` | chip select |
| `INT1` | FIFO watermark — **`[imu] int_gpio`** |
| `INT2` | second interrupt; unused by imud |
| `SDX`/`PICOX`, `SCX` | auxiliary I²C, sensor-hub mode |

Default address `0x6B`. Jumpers follow the 9DoF's pattern: an I²C address/SPI
jumper (`0x6B`, `0x6A`, or **open both sides for SPI**), an I²C pull-up jumper,
an LED jumper and an `SCX`/`PICOX` jumper. The Micro breaks out one interrupt
rather than two.

No magnetometer — set `[mag] driver = "none"`, or pair it with one.

### Adafruit ISM330DHCX — 4502

| Silkscreen | What it is |
|---|---|
| `Vin`, `3Vo`, `GND` | power in, 3.3 V out, ground |
| `SCL`, `SDA` | I²C, level-shifted, with 10 kΩ pull-ups |
| `SCK`, `SDI`, `DO`, `CS` | SPI clock, in, out, chip select |
| `D0` | address jumper — open `0x6A`, bridged `0x6B` |
| `INT1` | FIFO watermark — **`[imu] int_gpio`** |
| `INT2` | second interrupt; unused by imud |
| `SCX`, `SDX`, `Aux CS` | sensor-hub pins |

Note the default is **`0x6A`** here, the opposite of the SparkFun boards.

### Adafruit ISM330DHCX + LIS3MDL — 4569 (FeatherWing)

Same pads as the LSM6DSOX + LIS3MDL below, with the ISM330DHCX in place of the
LSM6DSOX.

---

## LSM6DSO / LSM6DSOX

### Adafruit LSM6DSOX — 4438

Identical pad set to the Adafruit ISM330DHCX above: `Vin`/`3Vo`/`GND`,
`SCL`/`SDA`, `SCK`/`SDI`/`DO`/`CS`, `D0` for the address, `INT1`, `INT2`.
Default `0x6A`. Wire `INT1`.

### Adafruit LSM6DSOX + LIS3MDL — 4517 (breakout), 4565 (FeatherWing)

Two chips, four interrupt pads, and it matters which two you use:

| Silkscreen | Chip | Signals | imud |
|---|---|---|---|
| `INT1` | LSM6DSOX | FIFO watermark | **`[imu] int_gpio`** |
| `INT2` | LSM6DSOX | second interrupt | unused |
| `INTM` | LIS3MDL | field threshold | **not this one** |
| `DRDY` | LIS3MDL | data ready | **`[mag] int_gpio`** |

Address jumpers are `ADAG` (accel/gyro, `0x6A` → `0x6B`) and `ADM`
(magnetometer, `0x1C` → `0x1E`). SPI pads are on the FeatherWing only.

```ini
[imu]
driver = "lsm6dsox"
i2c_addr = 0x6A
int_gpio = 17          # INT1

[mag]
driver = "lis3mdl"
i2c_addr = 0x1C
int_gpio = 27          # DRDY, not INTM
```

---

## ICM-20948

### Adafruit — 4554

| Silkscreen | What it is |
|---|---|
| `VIN`, `1V8`, `GND` | power |
| `SCL`, `SDA` | I²C; also SPI clock and data-in |
| `SDO`, `CS` | SPI data out, chip select |
| `SDO`/`ADR` jumper | address: `0x69` default, bridged `0x68` |
| `INT` | the part's `INT1` — **`[imu] int_gpio`** |
| `AC`, `AD` | auxiliary I²C |
| `FS` | frame sync, unused by imud |

### SparkFun — DEV-15335

| Silkscreen | What it is |
|---|---|
| `VIN`, `GND` | power, 1.8–5.5 V |
| `DA`, `CL` | I²C data and clock |
| `AD0` | address select |
| `MOSI`, `MISO`, `SCLK`, `CS` | SPI |
| `ADA`, `ACL` | auxiliary I²C |
| `INT` | **`[imu] int_gpio`** |
| `FSYNC` | frame sync, unused |

Default `0x69` with the `ADR` jumper open. Closing it gives `0x68` **and
disables SPI**, so on this board the address and the transport are one choice.

Both boards carry the AK09916 compass on the host's auxiliary bus. Configure it
separately as `[mag] driver = "ak09916"`, `i2c_addr = 0x0C`, `int_gpio = 0` —
it has no external interrupt pin and imud polls it.

---

## ICM-42688-P

Neither Adafruit nor SparkFun makes a breakout for this part. What you will
actually buy is one of the cheap purple modules that fill eBay and AliExpress.

### The generic purple module

Unbranded, several vendors, one layout. The pads:

| Silkscreen | What it is |
|---|---|
| `3V3` (sometimes `VCC`) | power — 3.3 V, and these are usually unregulated |
| `GND` | ground |
| `SCL` | I²C clock, or SPI clock |
| `SDA` | I²C data, or SPI data in |
| `SDO` / `AD0` | address select on I²C — low `0x68`, high `0x69`; SPI data out |
| `CS` | chip select — **tie to 3V3 for I²C**, or the part stays in SPI mode |
| `INT` | the part's `INT1` — **`[imu] int_gpio`** |
| `FSY` | `INT2`/FSYNC, shared pin; unused by imud |

`CS` is the one that catches people: left floating, the part never answers on
I²C and the probe reads nothing.

These modules vary in what is fitted. Check for pull-ups before assuming
either way — the Pi's own 1.8 kΩ on BCM 2 and 3 normally carries a short run
regardless.

### Boards with a published schematic

Worth knowing about, because the purple modules have no documentation at all:

- **MIKROE 6DOF IMU 14 Click** — MIKROE-4237, resold by SparkFun as SEN-18783.
  A mikroBUS click board rather than a breadboard breakout, but the schematic
  is published. `INT1` goes to the mikroBUS INT pin, `INT2`/`FSYNC` to PWM.
- **TDK QCIoT-ICM42688P** — the vendor's own Pmod evaluation board, through
  the usual distributors.
- **LogicalEdges ICM-42688-P Ultra-Low Power IMU Breakout** — Tindie and
  Elecrow, with a Qwiic connector. No pinout published that I could find.

Whatever the board, the pin to find is **`INT1`** — the part's pin 4,
silkscreened `INT1` or `INT`. `INT2` shares its pin with `FSYNC` and is not
what imud uses.

---

## MPU-9250 / MPU-9255 / MPU-6500

Generic modules — GY-91 (which adds a BMP280), GY-9250, and a long tail of
clones. Pad names vary, but the set is consistent:

| Silkscreen | What it is |
|---|---|
| `VCC` (sometimes `3V3`) | power — check whether the board regulates 5 V |
| `GND` | ground |
| `SCL` / `SCK` | I²C clock, or SPI clock |
| `SDA` / `SDI` | I²C data, or SPI data in |
| `ADO` / `SAO` / `SDO` | address select on I²C (`0x68` low, `0x69` high); SPI data out |
| `NCS` | chip select — MPU-925x only |
| `CSB` | chip select for the BMP280, on a GY-91 |
| `INT` | data ready — **`[imu] int_gpio`** |
| `EDA`, `ECL` | auxiliary I²C |

These parts are I²C-only in imud: the AK8963 compass sits behind the host's
I²C bypass, which a SPI host cannot reach. `NCS` goes unused.

**Check what you actually received.** The MPU-9250 market is full of relabelled
MPU-6500s, which are six-axis and have no compass at all. If `imud-imutest`
reports the identity byte as `0x70`, that is what you have — switch to
`driver = "mpu6500"` and pair it with a separate magnetometer.

---

## LIS3MDL

### Adafruit — 4479

| Silkscreen | What it is |
|---|---|
| `Vin`, `3Vo`, `GND` | power |
| `SCL`, `SDA` | I²C; also SPI clock and data-in |
| `DO`/`AD1` | SPI data out, and the address jumper — open `0x1C`, closed `0x1E` |
| `CS` | chip select |
| `INT` | field threshold — **not this one** |
| `DRDY` | data ready — **`[mag] int_gpio`** |

Both output pads are broken out and only `DRDY` produces an edge imud waits
on. This is the single most common way to wire a magnetometer to imud and see
nothing.

---

## LIS2MDL

### Adafruit — 4488

| Silkscreen | What it is |
|---|---|
| `VIN`, `3Vo`, `GND` | power |
| `SCL`, `SDA` | I²C |
| `XSDO` | SPI data out — and the `INT/DRDY` output in I²C mode |
| `CS` | chip select |

Address is fixed at `0x1E`. On I²C, `XSDO` is the pad to wire to
`[mag] int_gpio`.

The part shares one pin between data-ready and SPI data-out, which is why imud
does not offer this driver on SPI: 4-wire SPI takes the pin, and the datasheet
says enabling it disables data-ready signalling altogether.

---

## MMC5983MA

### SparkFun Micro Magnetometer — SEN-19921

Qwiic, 0.75" × 0.30", address fixed at `0x30`. The interrupt and a ground are
broken out to plated holes on either side of the board — that interrupt is the
part's `INT`, active high, and is **`[mag] int_gpio`**. There is the usual I²C
pull-up jumper to cut when daisy-chaining or moving to SPI.

### SparkFun 9DoF — SEN-19895

Paired with an ISM330DHCX; **[its own page](Wiring-SparkFun-9DoF)**. The
magnetometer's interrupt is silkscreened `MINT` there.

---

## RM3100

### PNI RM3100 Breakout Board

PNI's own module, I²C and SPI both. The pin to wire is **`DRDY`**, which goes
high when a measurement completes and clears when the result registers are
read.

Address is `0x20`–`0x23` depending on the strapping pins. The part has no
SET/RESET coil, so `[mag] set_period_s` does nothing — and its three coils
plus ASIC mean the axis assignment is however you mounted it; imud's driver
assumes the manual's NED layout.

---

## Sources

SparkFun [9DoF SEN-19895][sf9], [6DoF ISM330DHCX][sf6],
[ICM-20948 DEV-15335][sf20], [Micro MMC5983MA][sfmm] hookup guides; Adafruit
[ST 9-DoF combo][ad9], [LSM6DSOX/ISM330DHCX][ad6], [ICM-20948][ad20],
[LIS3MDL][adl3] and [LIS2MDL][adl2] learn guides; the
[PNI RM3100 breakout][pni] user manual.

[sf9]: https://learn.sparkfun.com/tutorials/qwiic-9dof---ism330dhcx-mmc5983ma-hookup-guide/all
[sf6]: https://learn.sparkfun.com/tutorials/qwiic-6dof---ism330dhcx-hookup-guide/all
[sf20]: https://learn.sparkfun.com/tutorials/sparkfun-9dof-imu-icm-20948-breakout-hookup-guide/all
[sfmm]: https://learn.sparkfun.com/tutorials/qwiic-micro-magnetometer---mmc5983ma-hookup-guide/all
[ad9]: https://learn.adafruit.com/st-9-dof-combo/lsm6dsox-lis3mdl-pinouts
[ad6]: https://learn.adafruit.com/lsm6dsox-and-ism330dhc-6-dof-imu/pinouts
[ad20]: https://learn.adafruit.com/adafruit-tdk-invensense-icm-20948-9-dof-imu/pinouts
[adl3]: https://learn.adafruit.com/lis3mdl-triple-axis-magnetometer/pinouts
[adl2]: https://learn.adafruit.com/adafruit-lis2mdl-triple-axis-magnetometer/pinouts
[pni]: https://www.pnisensor.com/product/rm3100-breakout-board/
