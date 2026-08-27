# Validating the TDK ICM-20948

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the TDK ICM-20948 specifics.

## At a glance

| | |
|---|---|
| `driver` | `icm20948` |
| I²C address | 0x68 or 0x69 (address-select pin) |
| Identity register | `0x00` = `0xEA` |
| Transport | **I²C only** |
| Rates | 225 – 1125 Hz |
| FIFO | yes |
| Timestamp | no hardware timestamp — samples are stamped from the host clock |

## Configuration

```ini
[imu]
driver         = "icm20948"
i2c_addr       = 0x68
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 225
accel_g        = 8
gyro_dps       = 2000
fifo_wm        = 32
```

**Magnetometer.** Carries an **AK09916** magnetometer on the same die, reached through the IMU's I²C master. Configure it as a separate `[mag]` with `driver = "ak09916"` at `0x0C`, `int_gpio = 0` (no external interrupt pin), and 10–100 Hz.

## Part-specific notes

- **The whole board is I²C-only.** The compass sits behind the IMU's I²C
  bypass, which is an I²C mechanism, so neither part can run on SPI. The driver
  refuses `bus = "spi"` by name at startup.
- **`0x0C` will not appear in `i2cdetect`** until the IMU driver opens the
  bypass. That is expected.
- **The rate ladder is unusual** — 225, 281.25, 375, 562.5, 1125 Hz and so on,
  from the part's own divider. Write the exact rung; `odr_hz` takes a fraction.
- **No hardware timestamp**, so `imu.chipts.*` checks will SKIP. That is not a
  failure — it is the part not having a chip timer.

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
