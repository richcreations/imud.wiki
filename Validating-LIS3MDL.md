# Validating the ST LIS3MDL

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the ST LIS3MDL specifics.

## At a glance

| | |
|---|---|
| `driver` | `lis3mdl` |
| I²C address | 0x1C or 0x1E (address-select pin) |
| Identity register | `0x0F` = `0x3D` |
| Transport | I²C or SPI |
| Rates | 1.25 – 155 Hz |
| FIFO | n/a — magnetometers have no FIFO in imud's driver contract |
| Timestamp | n/a |

## Configuration

```ini
[mag]
driver         = "lis3mdl"
i2c_addr       = 0x1C
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 100
set_period_s   = 0.0             # no degauss coil on this part
```

## Part-specific notes

- **±4 gauss, fixed.** The driver does not expose the other full-scale
  ranges; Earth's field is around 0.5 G, so this is the right one.
- **The part's 300 / 560 / 1000 Hz modes are deliberately not offered.** They
  require a lower-performance setting on the axis conversion, which trades
  noise for speed in a way that is wrong for attitude. 155 Hz is the top rung
  imud will program.
- A popular standalone magnetometer, so a clean report here is worth a lot to
  people pairing it with an ST IMU.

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
