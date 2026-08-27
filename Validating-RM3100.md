# Validating the PNI RM3100

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the PNI RM3100 specifics.

## At a glance

| | |
|---|---|
| `driver` | `rm3100` |
| I²C address | 0x20 – 0x23 (two address-select pins) |
| Identity register | `0x36` — a *revision* register with no fixed value; `probe()` accepts anything that is not `0x00` or `0xFF` |
| Transport | I²C or SPI |
| Rates | 1.2 – 600 Hz |
| FIFO | n/a |
| Timestamp | n/a |

## Configuration

```ini
[mag]
driver         = "rm3100"
i2c_addr       = 0x20
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 100
set_period_s   = 0.0             # no degauss coil on this part
```

## Part-specific notes

- **Magneto-inductive, not AMR.** There is no SET/RESET coil, so
  `set_period_s` does nothing on this part — leave it at 0. `imud-imutest
  --degauss` will decline it for the same reason.
- **The top two rungs cost resolution.** Cycle count sets both gain and the
  rate ceiling, and the driver drops it from 200 to 100 above 150 Hz, and to
  50 above 300 Hz. If you are comparing noise figures across rates, that is
  why the floor moves.
- **Axis assignment is your wiring.** This is three separate coils plus an
  ASIC rather than a monolithic die, and the driver assumes the layout in PNI's
  manual. If `--spin` reports a frame disagreement, check how the coils are
  physically oriented on your board before assuming the driver is wrong — this
  is the one part where that is genuinely likely.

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
