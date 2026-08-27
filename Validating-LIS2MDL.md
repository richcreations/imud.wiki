# Validating the ST LIS2MDL

> **Status: experimental.** This part has never been run against imud on real
> silicon. If you have one, you would be the first — and the report is what
> clears the flag for everyone.

Read **[the general process](Validating-a-driver)** first: what you need,
wiring, stopping the daemon, running the phases, reading the result and posting
it. That page is the same for every part. This one is the ST LIS2MDL specifics.

## At a glance

| | |
|---|---|
| `driver` | `lis2mdl` |
| I²C address | 0x1E (fixed) |
| Identity register | `0x4F` = `0x40` |
| Transport | **I²C only** — see below |
| Rates | 10 – 100 Hz |
| FIFO | n/a |
| Timestamp | n/a |

## Configuration

```ini
[mag]
driver         = "lis2mdl"
i2c_addr       = 0x1E
int_gpio       = 17              # 0 if you did not wire the interrupt
odr_hz         = 100
set_period_s   = 0.0             # no degauss coil on this part
```

## Part-specific notes

- **SPI is not available**, and the reason is worth knowing before you wire
  anything: this part's SPI defaults to **three wires**, and switching it to
  4-wire mode (CFG_REG_C bit 2) disables the data-ready line the driver reads.
  Supporting it needs either half-duplex SPI in the bus layer or a polled read
  path — both change how the part is read, not just how it is addressed. Run
  it on I²C.
- **Fixed ±50 gauss**, which is a much wider range than Earth's ~0.5 G. Expect
  a coarser quantisation than the LIS3MDL shows.
- The LIS3MDL's successor, so if you have both, reports on each are more useful
  than a report on either.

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
