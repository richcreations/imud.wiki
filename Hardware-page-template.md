# Hardware page template

Copy this into a new page named for your part — `Validating-LIS3MDL`,
`Validating-ICM-42688-P` — and fill it in. Delete any section that does not
apply rather than leaving it empty.

The [general process](Validating-a-driver) covers everything that is the same
for every part: stopping the daemon, the four phases, reading the result,
posting the report. **Do not repeat it here.** This page is only the things
that are specific to your board.

The [MPU-925x guide](https://github.com/richcreations/imud/blob/main/docs/validating-mpu925x.md)
is a filled-in example of all of this.

---

## What you need

Anything beyond the general list — a particular breakout revision, a level
shifter, a part that needs an external pull-up.

**Warn about relabelled parts if yours has that problem.** Boards sold as
MPU-9250 are very often MPU-6500s with no magnetometer at all. If your part
family has a common counterfeit or a near-identical sibling, say so here and
say how `probe()` reports it.

## Wiring

A table. Physical pin numbers are what a Pi pinout diagram prints; BCM numbers
are what goes in the config.

| Breakout pin | Pi header pin | Pi signal | Notes |
|---|---|---|---|
| `VCC` / `3V3` | pin 1 | 3.3 V | |
| `GND` | pin 6 | GND | |
| `SDA` | pin 3 | BCM 2 / SDA1 | |
| `SCL` | pin 5 | BCM 3 / SCL1 | |
| `INT` / `DRDY` | pin 11 | BCM 17 | optional; `int_gpio = 0` if omitted |
| address select | — | — | which level gives which address |

Cover, if they apply:

- **Voltage.** Is the die 3.3 V? Does the breakout carry a regulator and level
  shifting, so 5 V on `VCC` is safe? If you are not certain, say use 3.3 V —
  it works either way and cannot damage anything.
- **Pull-ups.** The Pi has 1.8 kΩ on BCM 2 and 3, and most breakouts add their
  own, so usually none are needed. Say if yours is an exception.
- **Interface select.** A pin that chooses I²C vs SPI, and which way it is
  pulled on the PCB.
- **Pins to leave alone.** Anything the driver does not use.

## Bus speed

Whether 100 kHz is enough, or the part needs 400 kHz. Work it out from the
sample-set size and the highest rate you intend to test, and show the
arithmetic — the next person will want to check it against their own rate.

## Which chip do you actually have

The identity register, its expected value, and how to read it by hand before
running anything. This is the fastest way to find out you have a different
part than the label claims.

## Configuration

A complete, pasteable config for this part — enough that someone can copy it,
change the address if they picked the other one, and run. Note anything the
part needs that others do not.

## Part-specific traps

The reason this page exists. Anything that will otherwise cost someone an hour:

- Does the magnetometer sit behind the IMU's I²C bypass? Then it is I²C-only,
  and needs its own `int_gpio = 0`.
- Does the part have a self-test or a factory-trim register the driver reads?
- Is there a documented erratum, or a behaviour the datasheet gets wrong?
- Does anything need a settling delay after configuration?

## What to expect in the report

Which checks apply to this part and which will `SKIP`. Especially: **a `SKIP`
is not a failure.** A part with no FIFO skips the FIFO checks; a wire you did
not connect skips the interrupt check. Neither blocks the experimental flag.

If you know a check that legitimately `WARN`s on this part for a physical
reason, say so — that is exactly the context that turns a puzzling report into
an explained one.
