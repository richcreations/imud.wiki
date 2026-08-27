# FAQ

Things that look like bugs and are not, and things that are easy to hit. The
manual is the reference; this is the shortlist.

---

### Heading drifts slowly while pitch and roll stay rock solid

The magnetometer is uncalibrated, so every mag sample is marked invalid, the
filter's magnetic update never runs, and heading is **dead-reckoned from the
gyro**. It looks entirely plausible while it walks — measured on a static
bench, 220° in 24 minutes, with pitch and roll holding to a tenth of a degree.

`imud-status` says so explicitly under Attitude. The fix is `imud-cal mag`.

Note the `Calibration: mag no` line is a statement about whether a *file*
exists; what you usually want to know is whether the reading can be believed,
which is the annotation next to the heading itself.

### `imud-status` says "connect: Permission denied"

Device and socket access is governed by the **`imud` group**. Add yourself and
log back in:

```sh
sudo usermod -aG imud "$USER"
```

Or run it with `sudo`. Group membership only takes effect on a new login.

### It works when I run it by hand but not under systemd

The unit ships with `DevicePolicy=closed` and an explicit allow-list. The
shipped list covers `/dev/i2c-1`, `/dev/i2c-3`, `/dev/spidev0.0`,
`/dev/spidev0.1`, `/dev/gpiochip0` and `/dev/gpiochip4`. Anything else — SPI1
through SPI6, for instance — needs its own `DeviceAllow=` line in a drop-in.

`systemd-analyze verify` will **not** catch this; it only bites at device-open
time.

### Can I put captures on a USB drive or an SSD?

Not by only changing `[capture] dir`. The unit runs with
`ProtectSystem=strict` and `ReadWritePaths=/var/lib/imud /var/log`, so systemd
makes the rest of the filesystem read-only for the daemon — the write fails
even with correct ownership.

You need both: a directory the `imud` user owns, and a drop-in adding it to the
allow-list.

```sh
sudo mkdir -p /mnt/storage/imud && sudo chown imud:imud /mnt/storage/imud
sudo mkdir -p /etc/systemd/system/imud.service.d
printf '[Service]\nReadWritePaths=/mnt/storage/imud\n' \
  | sudo tee /etc/systemd/system/imud.service.d/capture.conf
sudo systemctl daemon-reload && sudo systemctl restart imud
```

`ReadWritePaths` in a drop-in **appends**, so `/var/lib/imud` and `/var/log`
stay writable — which matters, because losing them breaks the PID file and
logging.

### `/dev/gpiochip4` disappeared after an upgrade, on a Pi 5

Pi OS aliases the header chip to its old name with a udev rule guarded by
`test ! -c /dev/gpiochip4`. That guard oscillates: any
`udevadm trigger --subsystem-match=gpio` deletes the symlink when it exists and
recreates it when it does not.

Re-trigger or reboot to get it back — and prefer `gpiochip0`, which is the real
device. Run `gpiodetect` and use the chip labelled `pinctrl-rp1`.

### The magnetometer runs slower than I configured it

Two common causes, in order of likelihood:

1. **No interrupt line.** Without `int_gpio` the reader polls on a timer, and
   that cadence — not your `odr_hz` — sets the delivered rate.
2. **A slow SPI clock on a shared controller.** Setting `[imu] spi_speed_hz`
   below 2.5 MHz while the magnetometer shares the same SPI controller stops it
   measuring: the part answers SPI perfectly and its product ID reads back, but
   continuous mode stops. The daemon warns at startup when it sees that
   combination. Use `0` — each part's declared maximum — unless you have a
   reason not to.

### Rates report as 333.3 rather than 333

That is the tool being precise. Rates are carried in milli-Hz, and no part runs
a whole-Hz ladder: the ST 6-axis chain is 6664/2ⁿ, so its bottom rung is
13.016 Hz where the datasheet prints "12.5". `odr_hz` accepts a fractional
rate — write the exact rung.

### A check says `SKIP` — did something break?

No. A `SKIP` means the check cannot apply: a FIFO check on a part with no FIFO,
an interrupt check on a wire you did not connect, `spin.dip` without a position
configured. None of them block clearing a driver's experimental flag.

A `WARN` does not block anything either — it means a number was out of band but
has a plausible physical explanation, and asks a human to look.
