# imud wiki

**imud** is a general-purpose IMU daemon for Linux — "gpsd for IMUs". It reads
an inertial sensor and a magnetometer, fuses them into an attitude estimate,
and publishes that to any number of consumers over open protocols.

---

## The documentation is in the repository, not here

This wiki deliberately does **not** copy the manual. The docs ship *with* each
release — as man pages, as `info imud`, in `/usr/share/doc/`, and in the source
tarball — so what you read matches the version you are running. A wiki page
cannot do that: it shows whatever was edited last, which is the wrong answer
for anyone not on the newest release.

Parts of the manual are also generated from the source (the 154 config keys and
the driver table), so a copy here would go stale silently.

**Start here instead:**

| | |
|---|---|
| [Manual](https://github.com/richcreations/imud/blob/main/docs/manual.md) | install, configuration reference, drivers, calibration, output streams, troubleshooting |
| [README](https://github.com/richcreations/imud/blob/main/README.md) | what imud is, and a quick start |
| [INSTALL](https://github.com/richcreations/imud/blob/main/INSTALL) | building from source |
| [Capture & replay](https://github.com/richcreations/imud/blob/main/docs/capture.md) | the black box, and replaying a recording through the filter |
| [Supported parts](https://github.com/richcreations/imud/blob/main/docs/datasheets.md) | which sensors, and which are still experimental |
| [Client library](https://github.com/richcreations/imud/blob/main/lib/README.md) | consuming the stream from C or Python |
| [Roadmap](https://github.com/richcreations/imud/blob/main/docs/ROADMAP.md) | where the project is going |

Bridges have their own docs — [Signal K][sk], [MQTT][mq], [InfluxDB][ix],
[MAVLink][mv], [Prometheus][pr].

[sk]: https://github.com/richcreations/imud/tree/main/docs/imud-signalk
[mq]: https://github.com/richcreations/imud/tree/main/docs/imud-mqtt
[ix]: https://github.com/richcreations/imud/tree/main/docs/imud-influxdb
[mv]: https://github.com/richcreations/imud/tree/main/docs/imud-mavlink
[pr]: https://github.com/richcreations/imud/tree/main/docs/imud-prometheus

If you installed from the apt repository, the same manual is already on your
machine: `info imud`, `man 8 imud`, `man 5 imud.conf`.

---

## What this wiki is for

The things a release should *not* pin:

- **[FAQ](FAQ)** — the questions that come up repeatedly, and the traps that
  look like bugs.
- **[Wiring](Wiring)** and **[breakout boards](Wiring-boards)** — which header
  pin, which pad on your board, and which of a part's output pins is the one
  imud waits on. Benefits from photos and from being edited when someone learns
  something, neither of which suits a versioned document.
- **Your own install notes.** If you get imud running on hardware nobody has
  tried, a page here is welcome and does not need a pull request.

Anything that describes what the software *does* belongs in the manual, where
it is checked against the code and ships with the release.

---

## Getting a sensor supported

Nine of imud's eleven supported parts ship marked **experimental**: their
register maps are checked against the datasheets and their encode/decode is
unit-tested against a mock bus, but they have never run against the physical
part.

Clearing that flag needs one person with the hardware, about ten minutes, and
`imud-imutest --all`, which writes a Markdown report to attach to an issue.
The [validation guide](Validating-a-driver) covers the process, with a page
for each experimental part.

That is the main way the supported-parts list grows.
