# Validating the TDK ICM-42688-P

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the TDK ICM-42688-P specifics.

## At a glance

| | |
|---|---|
| `driver` | `icm42688p` |
| I²C address | 0x68 or 0x69 (address-select pin) |
| Identity register | `0x75` = `0x47` |
| Transport | I²C or SPI |
| Rates | 12.5 – 32000 Hz |
| FIFO | yes |
| Timestamp | yes — FIFO plus a hardware timestamp |

## Configuration

```ini
[imu]
driver         = "icm42688p"
i2c_addr       = 0x68
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 1000
accel_g        = 8
gyro_dps       = 2000
fifo_wm        = 32
```

**Magnetometer.** None on this part. Pair it with any supported magnetometer, or run IMU-only with `[mag] driver = "none"`.

## Part-specific notes

- **The top two rungs will not run on a Pi.** 16000 and 32000 Hz are real
  rates on the silicon and the driver advertises them, but the host cannot
  drain the FIFO fast enough. Test at 8000 Hz or below unless you are
  deliberately probing that ceiling.
- **Above a few hundred Hz you need SPI**, or I²C at 400 kHz and modest rates.
  This part has the best noise floor imud supports, so it is worth testing on
  SPI if your board exposes it.

## What to expect in the report

A `SKIP` is not a failure. Checks that cannot apply to this part — a FIFO check
on a part with no FIFO, an interrupt check on a wire you did not connect,
`spin.dip` without a position set — skip and do not block the flag.

If a check `FAIL`s, that is a real finding and exactly what this exercise is
for. Post it.

## After you run it

Post the report per [the general process](Validating-a-driver), then **please
update this page** with what you learned: the breakout you used, how it was
wired, anything the datasheet does not say. That is the part nobody can write
without the hardware in front of them.
