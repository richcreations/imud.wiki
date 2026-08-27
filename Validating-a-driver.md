# Validating a driver on your hardware

Nine of imud's eleven supported parts ship marked **experimental**. Their
register maps are checked against the vendor datasheets and their encode/decode
paths are covered by tests against a mock bus — but they have never run against
the physical part. The daemon says so at startup.

Clearing that flag takes one person with the hardware, about ten minutes, and
`imud-imutest`, which exercises the whole driver contract and writes a Markdown
report to attach to an issue. **A code review cannot clear the flag; only a
report from real silicon can.**

This page is the process, which is the same for every part. Your part's
address, identity register, rates and traps are on its own page below.

---

## Pick your part

### Inertial

| Part | `driver` | Transport | Status |
|---|---|---|---|
| ST ISM330DHCX | `ism330dhcx` | I²C or SPI | **validated** — imud's reference IMU |
| [ST LSM6DSO / LSM6DSOX](Validating-LSM6DSO) | `lsm6dso`, `lsm6dsox` | I²C or SPI | experimental |
| [TDK ICM-42688-P](Validating-ICM-42688-P) | `icm42688p` | I²C or SPI | experimental |
| [TDK ICM-20948](Validating-ICM-20948) | `icm20948` | I²C only | experimental — carries an AK09916 |
| [TDK MPU-9250 / MPU-9255](Validating-MPU-925x) | `mpu9250`, `mpu9255` | I²C only | experimental — carries an AK8963 |

### Magnetometers

| Part | `driver` | Transport | Status |
|---|---|---|---|
| MEMSIC MMC5983MA | `mmc5983ma` | I²C or SPI | **validated** — imud's reference magnetometer |
| [ST LIS3MDL](Validating-LIS3MDL) | `lis3mdl` | I²C or SPI | experimental |
| [ST LIS2MDL](Validating-LIS2MDL) | `lis2mdl` | I²C only | experimental |
| [PNI RM3100](Validating-RM3100) | `rm3100` | I²C or SPI | experimental |
| AKM AK09916 | `ak09916` | I²C only | experimental — see [ICM-20948](Validating-ICM-20948) |
| AKM AK8963 | `ak8963` | I²C only | experimental — see [MPU-925x](Validating-MPU-925x) |

The two AKM compasses have no page of their own because they are not standalone
parts: each sits on its host IMU's die and is reached through that host's I²C
bypass. Validate them together with the host.

**Adding a part imud does not support yet?** The driver comes first — see the
driver-writing guide in the manual — and then it gets a page here.

---

## Transport traps

Three parts say **I²C only**, and it is the silicon, not imud:

- **AK09916 and AK8963 have no SPI port at all.** They are reached through the
  host IMU's I²C *bypass*, which is an I²C mechanism — so the whole board is
  I²C-only, host included. The driver refuses `bus = "spi"` by name at startup.
  Their address (`0x0C`) is also **invisible to `i2cdetect`** until the host
  driver opens the bypass. Both are expected, neither is a fault.
- **LIS2MDL's SPI defaults to three wires**, and 4-wire mode disables the
  data-ready line the driver reads.

## What you need

- **A Raspberry Pi** with the 40-pin header, running Raspberry Pi OS or Debian,
  arm64 or armhf.
- **The breakout and jumper wires.** Longer is better — 30 cm or so lets you
  turn the board well clear of the Pi during the magnetometer spin.
- **Something to mount the board to.** Two phases ask you to stand it on each
  of its six faces and turn it by hand. A scrap of wood or a small cardboard
  box with the board taped to it beats balancing a bare PCB.
- **A level, solid, non-magnetic surface.** A wooden table is ideal. A steel
  bench, a desk with a steel frame, or anywhere near speakers, motors or a
  switching supply gives you a cluttered spin phase and warnings that are about
  the room rather than the part.
- **About ten minutes** of hands-on time.

## Wiring

Six wires for an I²C part. Physical pin numbers are what a Pi pinout diagram
prints; BCM numbers go in the config.

| Breakout | Pi header pin | Pi signal | Notes |
|---|---|---|---|
| `VCC` / `3V3` | pin 1 | 3.3 V | see below |
| `GND` | pin 6 | GND | any GND pin |
| `SDA` | pin 3 | BCM 2 / SDA1 | |
| `SCL` | pin 5 | BCM 3 / SCL1 | |
| `INT` / `DRDY` | pin 11 | BCM 17 | optional — see below |
| address select | — | — | which level picks which address |

**Voltage.** Every part imud supports is a 3.3 V die, and the Pi's I²C lines
are **not** 5 V tolerant. Most breakouts carry a regulator and level shifting
and will accept 5 V on `VCC`, but if you are not certain yours does, use 3.3 V.
It works either way and cannot damage anything.

**Pull-ups.** None needed — the Pi has 1.8 kΩ on BCM 2 and 3, and most
breakouts add their own.

**The interrupt wire is optional but worth doing.** Without it one check
(`imu.drdy.edges`) is skipped and the reader falls back to a polling timer. The
report is still valid and can still clear the flag — it just covers one less
thing, and you lose sub-millisecond sample timing, which matters for camera
correlation and not for marine navigation. If you skip the wire, set
`int_gpio = 0`.

## Bus speed

100 kHz is the default and is not always enough. A 6-axis sample-set is 12
bytes, so a part at 1000 Hz needs 12 kB/s before overhead, and I²C overhead is
roughly double. Anything above a few hundred Hz wants 400 kHz:

```ini
# /boot/firmware/config.txt
dtparam=i2c_arm=on,i2c_arm_baudrate=400000
```

Reboot after changing it. The fastest rungs on the ST IMUs and the ICM-42688-P
cannot be carried by I²C at all — that is what SPI is for.

## Check which chip you actually have

Do this before spending ten minutes turning a board over. Read the identity
register from your part's page:

```sh
sudo apt install -y i2c-tools
i2cdetect -y 1                    # which addresses answer
i2cget -y 1 0x68 0x75             # e.g. MPU-925x WHO_AM_I
```

**Relabelling is common.** Boards sold as MPU-9250 are very often MPU-6500s,
which read `0x70` and have no magnetometer at all. `probe()` detects this and
names it, so you find out in the first second rather than after the whole run.
Please report it anyway — knowing which listings ship which silicon is useful
to the next person.

## Configure

Edit `/etc/imud/imud.conf`. Replace `[device]`, `[imu]` and `[mag]`; leave
every other section alone — `imud-imutest` reads the driver directly, so
fusion, output and mount settings do not affect it. Your part's page has a
pasteable block.

Three values are worth choosing deliberately whatever the part:

- **`odr_hz`** must be on your part's grid. It takes a fractional rate, so
  write the exact rung — `333.333`, not `333` — and expect `imu.odr` to report
  the exact figure back. A rung reading 333.3 is the tool being precise, not
  the chip being off. imud's shipped default of 833 Hz is on the ST grid and on
  no other part's, so elsewhere it will round.
- **`fifo_wm`** wants to sit well under the FIFO's capacity so the depth check
  can watch the queue grow.
- **`accel_g` / `gyro_dps`** are only a starting point; the test sweeps every
  advertised full-scale range itself.

**GPIO chip name.** It moved between kernel releases, so ask rather than guess:

```sh
sudo apt install -y gpiod
gpiodetect
```

Use the chip labelled `pinctrl-rp1` on a Pi 5, `pinctrl-bcm2711` on a Pi 4. If
`int_gpio = 0`, none of this matters.

**Optional: set your position** and `spin.dip` grades instead of skipping. It
checks the magnetometer's vertical axis sign against your hemisphere, so two
decimal places is plenty:

```ini
[position]
lat_deg = 47.6                   # +N / -S
lon_deg = -122.3                 # +E / -W
```

---

## Stop the daemon first

`imud` and `imud-imutest` open the same device and drain the same FIFO, so run
together each sees roughly half the samples: the measured rate reads low and
the sequence-gap check fails for a reason that has nothing to do with the
driver.

```sh
sudo systemctl stop imud
```

The tool refuses to start if it can reach a running daemon. **Please don't
reach for `--force`** — a report produced that way cannot clear the flag,
because the numbers in it are not measuring what they claim to.

## Run it

```sh
cd ~
imud-imutest --all
```

| Phase | What it does | What you do |
|---|---|---|
| `--passive` | probe, reset timing, register snapshot around `init()`, measured rate, FIFO depth and overflow recovery, sequence integrity, noise floor, stuck-axis detection | nothing — leave it still and level |
| `--faces` | accelerometer sign and axis remap | stand the board on each of its six faces when asked |
| `--gyro` | gyro scale and sign | turn the board through a commanded angle |
| `--spin` | magnetometer, and whether mag and gyro agree on which way is which | turn smoothly through a full circle, clear of the Pi and any metal |

`--spin` is the only check establishing **mag/gyro frame agreement**, so it is
worth doing properly even though it is the fiddliest. A single phase can be
re-run while diagnosing (`imud-imutest --faces`), but only a complete `--all`
run with no failures can clear the flag.

## Read the result

The tool prints a digest and writes the full report to the current directory as
`imud-imutest-<driver>-<date>-<time>.md`. Every check is graded `PASS`, `FAIL`,
`WARN`, `SKIP` or `INFO`, and each prints its threshold inline — nobody needs
the source to know what a check asserted.

A **`WARN` never blocks anything.** It means a number was out of band but has a
plausible physical explanation — an unlevel table, a board that moved, magnetic
clutter — and asks a human to look.

A **`SKIP` is not a failure either.** A part with no FIFO skips the FIFO
checks; a wire you did not connect skips the interrupt check; `spin.dip` skips
without a position. None of those block the flag.

| Exit code | Meaning |
|---|---|
| 0 | everything passed |
| 2 | at least one check **failed** |
| 3 | warnings only |
| 1 | usage, config or I/O error — nothing was measured |
| 130 | you aborted it |

The last lines of the digest say plainly whether the report supports clearing
the experimental flag, and if not, which check stood in the way.

**A `FAIL` is a good outcome too.** It means you found a real defect before it
reached anyone's boat, and the report contains what is needed to fix it.

## Post the report

Open an issue: <https://github.com/richcreations/imud/issues/new>

Title it like `imutest report: <driver> on <board> (<OS>)`. Attach the report
or paste it in — it is already Markdown and renders as-is. Alongside it:

- **The board** — vendor, model, and a link or photo.
- **The identity byte** you read, on the record next to the result.
- **Whether you wired the interrupt**, since that decides which checks ran.
- **Anything odd during the run** — a face you had to skip, a wobbly table, a
  fan or motor nearby. Context turns a puzzling `WARN` into an explained one.

Then please update your part's page here with anything you learned about
wiring that board. That is the part nobody can write without the hardware.

---

## Troubleshooting

| Symptom | What it means |
|---|---|
| `imud appears to be running` | Stop it. Don't use `--force`; the FIFO would be shared and the timing figures meaningless. |
| `probe() failed` | Wrong address, wrong driver, or nothing on the bus. Check `i2cdetect -y 1` against your part's page. |
| identity byte reads `0x70` on an MPU-925x | A relabelled MPU-6500 — 6-axis, no magnetometer. Worth an issue with the vendor and listing. |
| identity reads the *other* part's value | Switch `driver` to what the message names. |
| `0x0C` never appears in `i2cdetect` | Expected on AK09916/AK8963 — visible only once the host IMU opens the I²C bypass. |
| `this driver has no SPI support — use bus = "i2c"` | You set `bus = "spi"` on an I²C-only part. See the transport traps above. |
| `imu.drdy.edges`: no edges | The interrupt wire is not connected or is on another pin. Fix the wiring, or set `int_gpio = 0` and re-run — the report stays valid. |
| `GPIO is held by another process` | The daemon is still running, or a previous run is stuck. |
| `GPIO chip not found` | Wrong `gpio_chip`. Run `gpiodetect` and use the `pinctrl-*` chip for your Pi. |
| Permission denied on `/dev/i2c-1` | `sudo usermod -aG i2c,gpio "$USER"`, then log out and back in. |
| Many `WARN`s on noise or gravity | The bench moved. Solid, level, non-magnetic surface, and don't lean on the table. |
| `spin` warnings | Magnetic clutter. Move away from steel, motors, speakers, and the Pi itself. |
| Measured rate reads low | Usually the daemon still running, or I²C at 100 kHz when the rate needs 400 kHz. |
