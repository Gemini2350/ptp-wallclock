# ptp-wallclock

[![Docker](https://github.com/Gemini2350/ptp-wallclock/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/Gemini2350/ptp-wallclock/actions/workflows/docker-publish.yml)
[![Docker Hub](https://img.shields.io/docker/pulls/gemini2350/ptp-wallclock)](https://hub.docker.com/r/gemini2350/ptp-wallclock)

<p align="center"><img src="./clock2.png" alt="High-precision LED wall clock showing 19:05:37.23269755" width="800" height="auto"/></p>

**An open-source measurement instrument for PTPv1, PTPv2 and gPTP
(IEEE 802.1AS).**

It started as an LED wall clock that makes PTP time *visible* — and
grew into a GNSS-disciplined reference that measures your grandmaster
against GPS truth with a **±200 ns** error band, and can be the
grandmaster itself on all three profiles. Shown live at the Chaos
Computer Club talk
[Excuse me, what precise time is It?](https://media.ccc.de/v/39c3-excuse-me-what-precise-time-is-it).

## What it does

- **Measures your grandmaster.** With a GNSS receiver (and its pulse
  captured directly in the NIC's PTP hardware clock) it charts the
  time error of the network grandmaster against GPS, per Sync.
- **Speaks all three profiles.** PTPv2 (IEEE 1588), gPTP
  (IEEE 802.1AS — AVB, Milan) and PTPv1 (IEEE 1588-2002), switchable
  live — receive always, transmit in the explicitly enabled master
  mode (clockClass 6, GPS).
- **Shows the time.** LED matrix wall clock and glowing browser clock,
  nine fractional digits, world-clock lines, red alerts for
  grandmaster changes and offset violations.
- **Explains itself.** Web UI with the decoded grandmaster data, every
  visible master, and live charts: sync PDV, path delay, message
  rates, time error vs GPS.

From the reference build (CM5 + GNSS HAT), measuring a commercial
grandmaster for weeks, around the clock:

<p align="center"><img src="./gnss-status.png" alt="GNSS status: locked, 12 sats used, servo residual ±46 ns RMS, time error +42 ns over 1.8 million Syncs" width="700" height="auto"/></p>

<p align="center"><img src="./web-settings.png" alt="Web interface: live PTP clock, status panel, BMCA master list, and the analysis charts including time error vs GNSS" width="640" height="auto"/></p>

## Quick start

On a Raspberry Pi (builds everything, installs a systemd service):

```bash
git clone https://github.com/Gemini2350/ptp-wallclock.git
cd ptp-wallclock
sudo ./install.sh
```

With a GNSS receiver: `sudo ./install.sh --gnss` instead.
Web interface: `http://<pi-address>:8319`.

No hardware at all — run it headless in Docker, anywhere PTP reaches:

```bash
docker compose up -d
```

## The three builds

| Build | Hardware | What you get |
|---|---|---|
| **Docker / headless** | none | browser clock + full analysis web UI |
| **LED wallclock** | Raspberry Pi + RGB matrix | the wall clock itself |
| **Measurement instrument** | CM5 + GNSS HAT, one wire, one bridge | grandmaster + GPS-truth measurement, ±200 ns |

## Documentation

- **[The measurement instrument](docs/measurement.md)** — GNSS setup,
  the two-staged grandmaster mode, one-click calibration, and the
  precision build: parts list, the one wire, the one solder bridge
  (or the solder-free variant), and how to verify each step
- **[Reference](docs/reference.md)** — web interface, Docker details,
  configuration file, protocol profiles, LED hardware, why sudo
