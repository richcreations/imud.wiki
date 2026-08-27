# Validating the ST LSM6DSO / LSM6DSOX

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the ST LSM6DSO / LSM6DSOX specifics.

## At a glance

| | |
|---|---|
| `driver` | `lsm6dso` or `lsm6dsox` |
| I²C address | 0x6A or 0x6B (SA0 pin) |
| Identity register | `0x0F` = `0x6C` (LSM6DSO) or `0x6D` (LSM6DSOX) |
| Transport | I²C or SPI |
| Rates | 13.016 – 6664 Hz |
| FIFO | yes |
| Timestamp | yes — FIFO plus a hardware timestamp |

## Configuration

```ini
[imu]
driver         = "lsm6dso"
i2c_addr       = 0x6A
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 833
accel_g        = 8
gyro_dps       = 2000
fifo_wm        = 32
```

**Magnetometer.** None on this part. Pair it with any supported magnetometer.

## Part-specific notes

- **This is a near-clone of the ISM330DHCX**, which is imud's validated
  reference IMU and shares this driver's structure. That makes it the most
  likely of the experimental parts to pass first time — and the most useful to
  confirm, because a difference here says something real about the family.
- **LSM6DSOX is the same die with an ML core**, and uses the same driver. Only
  the identity byte differs; set `driver` to match the part you have or the
  probe will tell you which it found.
- **The top rungs (3332 and 6664 Hz) need SPI.** I²C at 400 kHz cannot carry
  that FIFO drain — that is what the SPI transport exists for.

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
