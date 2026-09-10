# SparkFun 9DoF IMU Breakout — SEN-19895

ISM330DHCX + MMC5983MA on one board. This is imud's reference pair: both
drivers are validated against it, and it is the board the project's own bench
runs, on I²C and on SPI.

Read **[Wiring](Wiring)** first for the Pi header pins. This page is the board.

## The pads

| Silkscreen | What it is |
|---|---|
| `3V3`, `GND` | power |
| `SDA`, `SCL` | I²C — and `SDA` doubles as the SPI data input |
| `POCI` | SPI data output (peripheral out, controller in) |
| `ACS` | chip select, ISM330DHCX |
| `MCS` | chip select, MMC5983MA |
| `INT1` | ISM330DHCX FIFO watermark — **this is `[imu] int_gpio`** |
| `INT2` | ISM330DHCX second interrupt; imud does not use it |
| `MINT` | MMC5983MA measurement done — **this is `[mag] int_gpio`** |
| `SDX`, `SCX` | the ISM330DHCX's auxiliary I²C, for sensor-hub mode |

`MINT` is the one to note: the datasheet calls that pin `INT`, and the driver
table in the manual says `INT`, but the board silkscreens it `MINT` because
`INT1` and `INT2` next to it belong to the other chip.

There is a Qwiic connector on each side. It carries power and I²C only — the
interrupt wires are yours either way, so the 0.1" header gets used in practice.

## Jumpers

| Jumper | Default | Cut / open it to |
|---|---|---|
| I²C address / SPI | closed, I²C at `0x6B` | cut the power side and close the ground side for `0x6A`; **open both to switch the board to SPI** |
| I²C pull-up | closed | remove the pull-ups — daisy-chaining Qwiic, or moving to SPI |
| LED | closed | kill the power LED |
| `SCX`/`SDX` | closed | free the auxiliary I²C for sensor-hub mode |

The address/SPI jumper is the one that catches people: the board does not do
SPI until it is opened, and the symptom before that is a probe that reads
nothing sensible.

## On I²C

```ini
[device]
i2c_bus  = "/dev/i2c-1"

[imu]
driver   = "ism330dhcx"
i2c_addr = 0x6B
int_gpio = 17            # INT1 → pin 11

[mag]
driver   = "mmc5983ma"
i2c_addr = 0x30
int_gpio = 27            # MINT → pin 13
```

Six wires plus two interrupts: `3V3`→1, `GND`→6, `SDA`→3, `SCL`→5,
`INT1`→11, `MINT`→13.

## On SPI

Open the address/SPI jumper, cut the I²C pull-up jumper, then:

```ini
[imu]
driver   = "ism330dhcx"
bus      = "spi"
spi_dev  = "/dev/spidev0.0"   # ACS → CE0, pin 24
int_gpio = 17

[mag]
driver   = "mmc5983ma"
bus      = "spi"
spi_dev  = "/dev/spidev0.1"   # MCS → CE1, pin 26
int_gpio = 27
```

`SDA`→19 (MOSI), `POCI`→21 (MISO), `SCL`→23 (SCLK), `ACS`→24, `MCS`→26, and
power, ground and both interrupts as before. `i2c_addr` is unused on SPI: the
chip select does the addressing.

SPI is what makes the ISM330DHCX's top rates reachable — 6664 Hz needs it, and
I²C at 400 kHz cannot carry that FIFO drain.

**Do not drop `[imu] spi_speed_hz` below 2.5 MHz while the MMC5983MA shares the
controller.** The magnetometer stops measuring. Leave it at `0`, which means
each driver's datasheet maximum.

## The Z axis

The two dies face opposite ways: the ISM330DHCX's Z reads top-to-bottom, the
MMC5983MA's bottom-to-top. SparkFun marks this with a **"MAG -Z"** dot on the
underside. imud's `mmc5983ma` driver already flips it — this is here so the dot
does not look like a fault, and so nobody corrects for it twice.

## Source

Pad and jumper names from SparkFun's
[hookup guide](https://learn.sparkfun.com/tutorials/qwiic-9dof---ism330dhcx-mmc5983ma-hookup-guide/all).
Both configurations above are what the project's bench Pi runs.
