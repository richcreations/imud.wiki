# Wiring a sensor

Six wires on I²C, seven on SPI, and one of them — the interrupt — is the one
people get wrong, because a part often has more than one output pin and only
one of them is what imud waits on.

This page is the host side and the per-part pin. **[Per-board pages](Wiring-boards)**
carry the pad names as they are actually silkscreened, which is what you read
when the board is in front of you.

---

## The Raspberry Pi header

Physical pin numbers are what a pinout diagram prints; BCM numbers are what
goes in `imud.conf`.

| Sensor side | Pi header pin | BCM | Key in `imud.conf` |
|---|---|---|---|
| `VIN` / `3V3` | 1 | — | — |
| `GND` | 6 (or any GND) | — | — |
| `SDA` | 3 | 2 | `[device] i2c_bus` |
| `SCL` | 5 | 3 | `[device] i2c_bus` |
| IMU interrupt | 11 | 17 | `[imu] int_gpio` |
| magnetometer interrupt | 13 | 27 | `[mag] int_gpio` |

On SPI the two data wires become four, and the address is replaced by a chip
select per part:

| Sensor side | Pi header pin | BCM | Key in `imud.conf` |
|---|---|---|---|
| `SCK` / `SCL` / `SPC` | 23 | 11 | — |
| `SDI` / `MOSI` / `SDA` | 19 | 10 | — |
| `SDO` / `MISO` / `POCI` | 21 | 9 | — |
| IMU `CS` | 24 (CE0) | 8 | `[imu] spi_dev = "/dev/spidev0.0"` |
| magnetometer `CS` | 26 (CE1) | 7 | `[mag] spi_dev = "/dev/spidev0.1"` |

Power, ground and both interrupt wires are unchanged between the two. Enable
the bus you are using first — `dtparam=i2c_arm=on` or `dtparam=spi=on` in
`/boot/firmware/config.txt`, or `raspi-config` → Interface Options.

**Two parts cannot share a chip select.** They can share everything else, and
a SPI IMU alongside an I²C magnetometer is a legal rig — the `[imu]` and
`[mag]` sections are independent.

---

## Which pin is the interrupt

imud waits for a **rising edge** meaning "there is data": a FIFO watermark on
the IMU, a finished conversion on the magnetometer. A part's other output pins
signal other things and will never wake the reader.

| Driver | Pin on the part | Signals |
|---|---|---|
| `ism330dhcx`, `lsm6dso`, `lsm6dsox` | `INT1` | FIFO watermark |
| `icm20948`, `icm42688p` | `INT1` | data ready / FIFO threshold |
| `mpu6500`, `mpu9250`, `mpu9255` | `INT` | raw data ready |
| `mmc5983ma` | `INT` | measurement done |
| `lis3mdl` | `DRDY` | data ready |
| `lis2mdl` | `INT/DRDY` | data ready |
| `rm3100` | `DRDY` | measurement complete |
| `ak09916`, `ak8963` | none | polled behind the host IMU's I²C bypass |

**The LIS3MDL is the trap.** It breaks out `INT` *and* `DRDY`. `INT` fires on a
field threshold, which imud never configures, so a board wired that way shows
no edges at all and falls back to polling. Wire `DRDY`.

**`INT2` is never the answer** on the parts that have one. imud routes
everything to the first interrupt.

The wire is optional. Set `int_gpio = 0` and the reader polls on a timer
instead — you lose sub-millisecond sample timing and one `imud-imutest` check,
and nothing else.

---

## Voltage and pull-ups

**3.3 V.** Every part imud supports is a 3.3 V die and the Pi's GPIO is not
5 V tolerant. Most breakouts carry a regulator and level shifting and will
accept 5 V on `VIN`, but 3.3 V works on all of them and cannot damage
anything, so use it unless you have a reason not to.

**You will not need to add pull-up resistors.** The Pi has 1.8 kΩ on BCM 2 and
3, and most breakouts add their own.

**You may need to remove them.** Moving a board from I²C to SPI leaves those
I²C pull-ups sitting on what are now the clock and data lines. Boards that
expect this give you a solder jumper to cut — SparkFun labels it the I²C
pull-up jumper, and on the [9DoF](Wiring-SparkFun-9DoF) the address jumper has
to be opened as well before the part will talk SPI at all.

---

## Checking it

```sh
i2cdetect -y 1          # the part's address should appear
gpioinfo | grep GPIO17  # the line should be free, not held
```

`0x0C` never appearing is expected on an AK09916 or AK8963: they are visible
only once the host IMU opens its I²C bypass.

Then run `imud-imutest --all` ([the process](Validating-a-driver)). Its
`imu.drdy.edges` check is the one that tells you the interrupt wire is real.
