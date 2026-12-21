# The measurement instrument

With a GNSS receiver the wallclock can *be* the PTP grandmaster instead
of just displaying one — and measure your existing grandmaster against
GPS. It needs two signals:

- **NMEA** on a serial port (which second it is) — default
  `/dev/serial0`, 9600 baud
- **PPS** (exactly when the second starts) — default `/dev/pps0` via
  GPIO. GPIO timestamps carry the kernel's interrupt latency
  (µs-class); the clock compensates with a kernel-measured
  PHC↔REALTIME translation and a spike gate. On boards whose NIC
  exposes the SYNC_IN pin (CM4/CM5 on an IO board — the Pi 5 Model B
  does not), pick `phc` as the PPS device instead: the pulse is then
  hardware-timestamped by the PHC itself — see
  [the precision build](#the-precision-build-hardware-pps-capture-on-a-cm5)

Example receiver: the Waveshare MAX-M8Q GNSS HAT (PPS on GPIO 18 out of
the box, stacks under the LED matrix HAT without pin conflicts, unless
the LED HAT has the [flicker mod](reference.md#reducing-flicker-pi-4-and-older),
which uses GPIO 18). Both
device fields in the UI are dropdowns listing what exists on the
system. OS preparation is one command, then a reboot (automatic when
something changed):

```bash
sudo ./install.sh --gnss
```

It enables the serial port on the good PL011 UART (`disable-bt`), loads
the `pps-gpio` overlay (GPIO 18, override with `GNSS_PPS_GPIO=nn`),
removes the serial login console, and installs `pps-tools` — all
idempotent with `.wallclock.bak` backups. Verify with
`sudo ppstest /dev/pps0` and `timeout 3 cat /dev/serial0`.

For the last microsecond on the GPIO path, `sudo ./install.sh
--gnss-tune` installs a boot-time service that sets the `performance`
governor and pins the PPS interrupt to a quiet CPU — and re-check the
**GNSS PPS offset** calibration after tuning changes, the latency floor
moves with it. Calibration is one click: **Set from current time
error** folds the measured mean time error into the offset and
re-centers the chart on zero (needs GNSS lock and a comparison master
with ≥30 Syncs).

Activation is deliberately two-staged:

1. **Use a GNSS receiver** — slave only (default): the clock runs on
   GNSS time and *measures* the network grandmaster against it, but
   never transmits PTP. Safe on any network.
2. **Master mode** — a separate, explicitly confirmed switch: only with
   it does the clock join the BMCA and, if it wins, send Announce/Sync
   — other PTP devices may then synchronize to it.

What you get:

- Each PPS pulse is paired with its RMC sentence into a time sample
  (u-blox qErr sawtooth correction applied automatically when
  available); the display runs directly on GNSS time, and the GNSS
  panel shows fix, satellites with per-satellite signal bars, HDOP,
  PPS age and the live **servo residual** — how tightly the clock
  follows GPS
- If a **better** grandmaster announces, the clock stays passive and
  measures it: the **Time Error** chart shows your grandmaster against
  GPS truth per Sync (path delay subtracted). The **GNSS PPS offset**
  (ns) calibrates out antenna cable delay (≈5 ns/m) and receiver bias
- If it wins the election, it transmits on the selected profile:
  v2 Announce + two-step Sync at 1 Hz with Delay_Resp; gPTP Announce
  with path-trace TLV and Sync every 125 ms; v1 two-step Sync carrying
  the dataset (stratum 1, `GPS`). clockClass 6 when locked, 5 minutes
  of clockClass 7 holdover after losing GNSS
- clockClass 6 usually beats everything on a lab network: set
  priority1 higher than your real grandmaster's if you only want the
  measurement, lower if you want it to take over

TAI − UTC (37 s since 2017) is a setting: NMEA carries UTC, PTP runs on
TAI, and the offset is announced to clients. `install.sh` installs a
udev rule + group so device reopening works after the privilege drop.

## The precision build: hardware PPS capture on a CM5

The GPIO PPS path is limited by interrupt latency (µs-class, and on a
CM5 additionally by slow MDIO clock translation). This build removes
all of it: the GNSS pulse goes into the Ethernet PHY's SYNC pin and is
captured by the **same hardware clock that timestamps the PTP
packets** — no interrupt, no clock translation. Measured on the
reference build: time-error band ≈ ±200 ns against a commercial
grandmaster (servo residual tens of ns RMS, qErr-corrected).

### Parts

| Part | Note |
|---|---|
| Raspberry Pi Compute Module 5 | any variant (Lite boots from microSD). The CM5's BCM54210PE PHY carries the IEEE-1588 engine with the SYNC pin — the Pi 5 Model B does **not** expose that pin; no soldering helps there |
| Waveshare CM5-IO-BASE-B | carrier with NIC; exposes the CM5's `Ethernet_SYNC_OUT` (edge pin 18) on solder pad row H3. Alternatives: CM5-NANO-A (pad H1-1), CM5-NANO-B (H5-1), official CM5IO board (J2 pin 6 — its silkscreen wrongly says 9) |
| Waveshare MAX-M8Q GNSS HAT | NMEA on serial0, PPS on GPIO 18, stacking header, backup battery |
| Active GPS antenna (SMA) | powered by the HAT through the coax; a window sill is usually enough |
| ~10 cm thin wire | one signal wire; ground is shared through the 40-pin stack |
| optional: the LED matrix HAT | the measurement variant also works headless via the web UI |

### The solder bridge (on the GNSS HAT)

The HAT's edge header P1 (`3V3 VCC 5V 5V GND RXD TXD INT SDA SCL PPS`)
carries the timepulse on its **PPS** pin — but behind a TXS0108 level
shifter powered from the **VCC** pin, which expects an external host
to supply its logic voltage. Stacked on a Pi, nothing does. So:

- bridge **3V3 ↔ VCC** (the two adjacent pins at the end of P1)
- careful: VCC's *other* neighbour is 5V — bridging that one instead
  pushes 5 V pulses toward the PHY. Verify with a meter afterwards:
  VCC against GND must read 3.3 V, and the PPS pin must hop 0↔3.3 V
  once a second (only with a GNSS fix — no fix, no pulse, no PPS LED)

### The wire

- from P1 **PPS** on the GNSS HAT
- to the **left pad of the H3 row** on the underside of the
  CM5-IO-BASE-B: the three-pad row inside the "IO-VREF" silkscreen
  box, labelled `RUN … GL-EN`. Left pad (next to "RUN") = SYNC input,
  middle pad = GND
- **stay away from the right pad (GL-EN)** — shorting it to ground
  powers the whole module off
- keep the wire short (<15 cm); no extra ground wire needed

### Solder-free variant

With the official Raspberry Pi CM5 IO Board instead of the Waveshare
carrier, nothing needs soldering:

- the SYNC signal sits on the **populated J2 header, pin 6** (count the
  pins — the numbers printed on the silkscreen next to J2 are
  misleading; the perout test below confirms the right pin before you
  connect anything): a female-female Dupont wire from the GNSS HAT's
  P1 **PPS** pin is all the wiring
- the HAT-side bridge is still required — it powers the HAT's level
  shifter and is independent of the carrier board. If your HAT's P1
  header is populated, a standard 2.54 mm **jumper cap across
  3V3↔VCC** replaces the solder bridge; if P1 is bare pads, it is the
  one solder joint of the build
- the official board is larger and pricier; electrically the result is
  identical (same CM5 PHY, same pin)

### Verify before soldering

Confirm that the pad really is the PHY's 1588 pin. The CM5 has *two*
PTP clocks (RP1 MAC + PHY); the PHY is the one named `bcm_phy_ptp`
(usually `/dev/ptp0`, and `ethtool -T eth0` should already name its
index as the timestamp provider). `testptp` comes from the kernel tree:

```bash
curl -sL https://raw.githubusercontent.com/raspberrypi/linux/rpi-6.12.y/tools/testing/selftests/ptp/testptp.c -o testptp.c && gcc -O2 -o testptp testptp.c
```

```bash
grep . /sys/class/ptp/ptp*/clock_name
sudo ./testptp -d /dev/ptp0 -L 0,2 && sudo ./testptp -d /dev/ptp0 -p 1000000000
```

The pad now toggles once per second (multimeter against the middle GND
pad). Stop with `sudo ./testptp -d /dev/ptp0 -p 0`.

### Verify after soldering

Confirm that pulses arrive in the PHC (stop the wallclock service
first — it holds the pin):

```bash
sudo systemctl stop ptp-wallclock
sudo ./testptp -d /dev/ptp0 -L 0,1 && sudo ./testptp -d /dev/ptp0 -e 5
sudo systemctl start ptp-wallclock
```

Five events, exactly one second apart. Then pick `phc` as the **PPS
device** on the settings page and restart the service: the GNSS status
line shows "PPS hardware-stamped by the PHC" plus the live servo
residual, and the u-blox qErr sawtooth correction engages
automatically. Finally set the **GNSS PPS offset** to 0 and, once the
time-error chart has settled, click **Set from current time error**.

## Accuracy

At startup the clock probes the interface for PTP hardware timestamping
(`ETHTOOL_GET_TS_INFO`). With a PHC — Pi 5 (RP1) and CM4/CM5 have one,
Pi 3/4 do not — Sync arrival (t2) comes from the hardware RX timestamp,
the Delay_Req send time (t3) from the hardware TX timestamp on the
error queue, and the displayed time is derived from the PHC itself,
eliminating user-space scheduling jitter from the measurements. The
status panel shows the active mode, e.g. `hardware (eth0 via
/dev/ptp0)`. Without a PHC, packets are timestamped in user space and
accuracy is sub-millisecond — plenty for a wall clock, but then it is a
visualization, not a reference.

The clock is disciplined by a small **PI servo** that estimates offset
*and* the oscillator's frequency error (shown as "Clock drift"): a
crystal's ppm error no longer causes a standing lag, and displayed time
runs frequency-corrected between samples. Path-delay measurements are
computed leg by leg against the same servo model, so oscillator drift
between Sync and Delay exchange cancels instead of appearing as delay
variation. Note that LED refresh and browser rendering add their own
few milliseconds — hardware timestamping makes the *measurements*
honest, not the photons faster.
