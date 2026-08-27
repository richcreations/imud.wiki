# Validating a driver on your hardware

Nine of imud's eleven supported parts ship marked **experimental**. Their
register maps are checked against the vendor datasheets and their encode/decode
paths are covered by tests against a mock bus — but they have never run against
the physical part. The daemon says so at startup.

(Eleven parts, eleven configurable driver names over nine experimental
drivers: `lsm6dso`/`lsm6dsox` and `mpu9250`/`mpu9255` are each one driver
answering to two part numbers.)

Clearing that flag takes one person with the hardware, about ten minutes, and
`imud-imutest`, which exercises the whole driver contract and writes a Markdown
report to attach to an issue. **A code review cannot clear the flag; only a
report from real silicon can.**

This page is the process, which is the same for every part. The wiring, the
I²C address and the part-specific traps live on a per-part page — see
[MPU-925x](https://github.com/richcreations/imud/blob/main/docs/validating-mpu925x.md)
for a worked example, and [Hardware page template](Hardware-page-template) if
you are writing up a new one.

---

## What you need

- **A Raspberry Pi** with the 40-pin header, running Raspberry Pi OS or Debian,
  arm64 or armhf.
- **The breakout and jumper wires.** Longer is better — 30 cm or so lets you
  turn the board well clear of the Pi during the magnetometer spin.
- **Something to mount the board to.** Two phases ask you to stand it on each
  of its four edges and turn it by hand. A scrap of wood or a small cardboard
  box with the board taped to it beats balancing a bare PCB.
- **A level, solid, non-magnetic surface.** A wooden table is ideal. A steel
  bench, a desk with a steel frame, or anywhere near speakers, motors or a
  switching supply will give you a magnetically cluttered spin phase and
  warnings that are about the room rather than the part.
- **About ten minutes** of hands-on time.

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

---

## Run it

```sh
cd ~
imud-imutest --all
```

Four phases. The first needs nothing from you; the other three are guided and
tell you what to do as they go.

| Phase | What it does | What you do |
|---|---|---|
| `--passive` | probe, reset timing, register snapshot around `init()`, measured output rate, FIFO depth and overflow recovery, sequence integrity, noise floor, stuck-axis detection | nothing — leave the board still and level |
| `--faces` | accelerometer sign and axis remap | stand the board on each of its six faces when asked |
| `--gyro` | gyro scale and sign | turn the board through a commanded angle |
| `--spin` | magnetometer, and whether the mag and gyro agree on which way is which | turn the board smoothly through a full circle, well away from the Pi and any metal |

`--spin` is the only check that establishes **mag/gyro frame agreement**, so it
is worth doing properly even though it is the fiddliest.

If you did not wire the interrupt line, set `int_gpio = 0` and one check
(`imu.drdy.edges`) is skipped. The report is still valid.

---

## Read the result

The tool prints a digest and writes the full report to the current directory,
named for the driver and the time. Every check is graded `PASS`, `FAIL`,
`WARN`, `SKIP` or `INFO`, and each prints its threshold inline — nobody needs
the source to know what a check asserted.

A **`WARN` never blocks anything.** It means a number was out of band but has a
plausible physical explanation — an unlevel table, a board that moved, magnetic
clutter — and asks a human to look.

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
reached anyone's boat, and the report contains what is needed to fix it. Please
post it.

---

## Post the report

Open an issue: <https://github.com/richcreations/imud/issues/new>

Title it something like `imutest report: <driver> on <board> (<OS>)`. Attach
the report file or paste it into the body — it is already Markdown and renders
as-is.

Alongside it, please include:

- **The board** — vendor, model, and a link or photo. Relabelled parts are
  common enough that knowing which boards produce clean reports is genuinely
  useful to the next person.
- **`WHO_AM_I`** — the identity byte you read, on the record next to the result.
- **Anything odd during the run** — a face you had to skip, a wobbly table, a
  fan or motor nearby. Context turns a puzzling `WARN` into an explained one.

---

## If it goes wrong

**The part does not answer `probe()`.** Check wiring first, then the address —
most breakouts have an address-select pin, and the driver has to be told which
one you chose. A part that answers at neither address is usually wired to the
wrong header pins.

**It is not the chip you bought.** Relabelling is common; `probe()` reads the
identity register and names what it actually found. That is worth reporting on
its own.

**Everything passes but the spin phase is a mess.** Almost always the room
rather than the part — move away from steel, speakers, motors and supplies, and
keep the board clear of the Pi itself.

**Permission errors on the device or GPIO.** Add yourself to the `imud` group
(and log back in), or run the tool with `sudo`. On a Pi 5, note that the GPIO
chip's name has moved between OS versions — `gpiodetect` lists what yours calls
the header chip, and it goes in `[device] gpio_chip`.
