# Reference

## Hardware for the LED wallclock

Only the physical LED clock needs hardware — the
[Docker version](#docker--no-led-hardware-needed) runs anywhere Docker
runs, on any network that carries PTP.

- Raspberry Pi (tested on 3/4/5; Pi 5 works since `rpi-rgb-led-matrix`
  gained its RP1 backend — `install.sh` always builds the current
  library)
- RGB LED matrix compatible with `rpi-rgb-led-matrix`:
  - [Adafruit RGB Matrix HAT](https://www.adafruit.com/product/2345)
  - 2 × [HUB75 LED panel 32×64](https://www.waveshare.com/RGB-Matrix-P3-64x32.htm) (32×128 total)
- Ethernet on a PTP-capable network (grandmaster or PTP-enabled switch)

### Matrix options

To override the matrix defaults, put any
[`--led-*` flag](https://github.com/hzeller/rpi-rgb-led-matrix#changing-parameters-via-command-line-flags)
in `/etc/default/ptp-wallclock` (kept when `install.sh` is re-run),
then restart the service:

```bash
LED_FLAGS="--led-limit-refresh=120 --led-no-busy-waiting"
```

### Reducing flicker (Pi 4 and older)

First rule out undervoltage, which shows up as brief blanks followed by
a few seconds of flicker: `vcgencmd get_throttled` should print
`throttled=0x0`. If it doesn't, power the Pi from its own USB supply
instead of through the HAT.

By default the Adafruit HAT's LED pulses are timed in software, which
can cause visible flicker. A small
[hardware mod](https://github.com/hzeller/rpi-rgb-led-matrix#improving-flicker-hardware-patch)
lets the Pi's PWM hardware time them instead:

1. With the power off, solder a jumper between GPIO 4 and GPIO 18 on
   the HAT
2. Set `dtparam=audio=off` in `/boot/firmware/config.txt` (onboard
   audio uses the same PWM hardware)
3. Set `LED_FLAGS="--led-gpio-mapping=adafruit-hat-pwm"` in
   `/etc/default/ptp-wallclock`
4. Reboot

**Not compatible with GNSS PPS on GPIO 18**, the `install.sh --gnss`
default: the jumper puts the panel signal on that pin. Do not stack a
GNSS HAT that outputs PPS there. Wire PPS to a free pin instead and
install with, for example, `sudo GNSS_PPS_GPIO=25 ./install.sh --gnss`.

## Docker — no LED hardware needed

The clock runs headless in a container: same PTP client, same web
interface, and the LED panel is replaced by a fullscreen browser clock
at `http://<host>:8319/clock` — glowing digits in the configured color,
date, grandmaster status line and the GM alerts. Click the page for
fullscreen; brightness and blackout from the settings page apply here
too.

<p align="center"><img src="../browser-clock.png" alt="Fullscreen browser clock with grandmaster status line" width="800" height="auto"/></p>

Images are on Docker Hub as
[`gemini2350/ptp-wallclock`](https://hub.docker.com/r/gemini2350/ptp-wallclock)
(built by CI from this repo):

```bash
docker run -d --network host --restart unless-stopped \
    -v ptp-wallclock:/var/lib/ptp-wallclock \
    --name ptp-wallclock gemini2350/ptp-wallclock
```

- `--network host` is required for the PTP multicast on UDP 319/320
  (works on Linux hosts; Docker Desktop on macOS/Windows does not pass
  host multicast through)
- interface auto-detection joins every IPv4 interface; pin one with
  `-e PTP_WALLCLOCK_IFACE=eth0` or in the web UI (the volume keeps
  settings)
- hardware timestamping inside the container needs
  `--cap-add NET_ADMIN --device /dev/ptp0` (commented lines in
  `docker-compose.yml`); GNSS mode additionally
  `--device /dev/serial0 --device /dev/pps0`
- build it yourself with `docker build -t ptp-wallclock .`

## Web Interface

The settings page shows the current PTP time as a live, smoothly
ticking clock with all nine fractional digits. The fractional digits —
LED and browser alike — use a per-position speed ladder: the tenths
digit is real, and every further digit visibly changes faster than the
one before. The true values change far too fast for any display, so the
fast digits are synthesized; what you see is ordered acceleration
instead of uniform flicker.

**Display settings** — color picker, brightness slider (instant),
one-click blackout (PTP keeps running), 180° rotation (live), and the
**clock lines** list: per line a time zone (UTC, TAI, or any IANA zone —
a world clock like `New York / Zurich / Tokyo` is just three lines), a
style (digital 24h/12h, Unix timestamp, binary BCD, flip clock, DCF77
telegram, live PTP stats) and an optional label (`%Z` = zone
abbreviation). Optional **precision colors** tint the millisecond,
microsecond and nanosecond digit groups separately (three own color
pickers; contributed by @sonicepk) — on the LED matrix and in the
browser clocks. One line is static, several alternate every 4 seconds,
PTP-second aligned. Optional second line: date (`DD.MM.YYYY`, ISO 8601
or `MM/DD/YYYY`), grandmaster ID, priorities & clock quality. The
browser clock follows the same list (pixel styles fall back to
digital).

Before the first sync the LED panel shows `--:--:--` plus the current
startup stage (link / listening / syncing, GNSS state) instead of
staying blank.

**PTP settings** — protocol profile (v2 / gPTP / v1, applied live),
domain (auto-detect or fixed), network interface (auto = all IPv4
interfaces, hotplug-aware; or pinned), and three watchdogs:

- **Acceptable grandmasters** — comma-separated identity list; an
  elected GM not on the list raises a persistent red
  `! UNACCEPTED GM !` on matrix, browser clock and settings page
  (empty = any GM is fine)
- **Grandmaster change notification** — `! NEW GM !` in red for 10 s
  plus a browser notification (needs notification permission; on plain
  HTTP some browsers only show the in-page banner)
- **Offset warning threshold (ns)** — a sync deviating more than this
  from the smoothed offset (or, in GNSS mode, the network master
  deviating from GNSS) raises `! OFFSET +12.3us !` for 10 s

**Status panel** — everything decoded from the Announce messages
(identity, priorities, class/accuracy/variance, steps removed, time
source), the grandmaster vendor resolved offline from its OUI, TAI−UTC,
measured mean path delay, the active timestamping mode and the running
build revision. A separate table lists every master visible in the
domain with the elected one marked — handy for watching a failover.

**PTP analysis** — charts of the last 5 minutes on a true time axis:
sync PDV, path-delay samples, message rates per second, and (with GNSS)
the time error against GPS. Percentile autoscaling keeps the µs range
readable across master switches; ⓘ buttons explain each chart with
reference values. Click a chart (or *large view*) for the fullscreen
`/analysis` page; *reset* clears the history. The same live figures are
available on the matrix as the `PTP stats` clock-line style.

<p align="center"><img src="../browser-clock2.png" alt="Browser clock showing the red NEW GM alert after a grandmaster change" width="800" height="auto"/></p>

## Configuration file

Settings persist as `key=value` pairs in
`/var/lib/ptp-wallclock/ptp-wallclock.conf` (installed) or
`ptp-wallclock.conf` in the working directory (override with
`PTP_WALLCLOCK_CONF`). Two keys are file-only (restart required):

| Key         | Default | Meaning                                    |
|-------------|---------|--------------------------------------------|
| `http_port` | `8319`  | Port of the web interface                  |
| `hwts`      | `1`     | Try PTP hardware timestamping, `0` = never |

## Protocol profiles

The **Protocol profile** setting selects what the clock listens to —
switching applies immediately (fresh election, no restart):

- **PTPv2** (default): IEEE 1588 over UDP multicast, end-to-end delay
  mechanism
- **gPTP — IEEE 802.1AS / AVB / Milan**: the same v2 messages in raw
  Ethernet frames (EtherType 0x88F7, transportSpecific 1) with the
  peer-delay mechanism; the clock answers incoming Pdelay_Req — a
  silent neighbor would be declared !asCapable and cut off by 802.1AS
  bridges. Linux only (raw socket); works in Docker with
  `--network host`
- **PTPv1 — IEEE 1588-2002**: the historic format on the same UDP
  ports. No Announce in v1 — the Sync carries the dataset, mapped onto
  the modern UI (stratum → clockClass, `GPS`/`ATOM` → time source);
  the UTC timescale is converted to TAI

With master mode enabled, the grandmaster transmits on whichever
profile is selected: v2 Announce + two-step Sync at 1 Hz; gPTP Announce
with path-trace TLV at 1 Hz and Sync/Follow_Up every 125 ms (the
802.1AS default — AVB endpoints time out on slower Syncs); v1 two-step
Sync/Follow_Up at 1 Hz with the dataset in the Sync. Delay/Pdelay
requests are answered on all profiles.

## Privileged ports (why sudo?)

PTP uses UDP ports 319/320, which are privileged on Linux. The systemd
service starts as root, binds the ports and initializes the GPIO, then
the matrix library drops privileges to `daemon` by itself. For manual
runs use `sudo ./ptp-clock`, or grant the capability once:

```bash
sudo setcap cap_net_bind_service+ep ./ptp-clock
./ptp-clock
```

If binding fails, the program exits with exactly this hint.

## Open Issues

- Hardware timestamping is probed once at startup; after changing the
  interface setting, restart the service to re-probe.
