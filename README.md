# ESPHome Failsafe Add-on 🛡️

**Never leave a unit running when nobody can reach it.**
If your device loses its connection for too long, this add-on switches it off safely and restarts itself, so nothing is left running for days.

It plugs straight into [ginkage/MHI-AC-Ctrl-ESPHome](https://github.com/ginkage/MHI-AC-Ctrl-ESPHome) with a few lines of YAML. ✨

> 🚧 **Work in progress: not tested yet.**
> This hasn't been tested on real hardware, so please don't install it on your own unit yet.
> It's shared here to show the idea while it's being built. ⭐ Star or watch the repo to hear when it's ready.

## What it adds

### Failsafe auto-off

If the ESP stays cut off for too long, it turns the air conditioner **off**. This stops the unit from running for days when nobody can reach it.

1. Every **30 minutes** the ESP checks whether **WiFi is up *and* Home Assistant is connected**.
2. If either one is down, a **countdown** starts (**60 minutes** by default, adjustable).
3. If the connection comes back during the countdown, the countdown is cancelled and **nothing else happens**. The unit is not touched.
4. If it is still offline when the countdown ends and the unit is on, the unit is switched **OFF** and the ESP **restarts** to try to reconnect cleanly.

Worst case, the unit switches off about **90 minutes** after the connection drops (up to 30 minutes until the next check, plus the 60-minute countdown).
The IR remote keeps working the whole time.

It adds these entities to Home Assistant:

| Entity | Type | What it does |
|---|---|---|
| Failsafe auto-off | switch (config) | Turns the feature on or off. On by default. |
| Failsafe timeout | number (config) | Countdown length in minutes (5–720). |

> **Note:** the add-on sets `wifi.reboot_timeout` and `api.reboot_timeout` to `0s`. Normally ESPHome restarts the board after 15 minutes without a connection, which would cancel the countdown. Instead, the failsafe restarts the board itself once it has switched the unit off.

## Usage

1. Give your climate entity an `id`.
2. Add the package:

```yaml
external_components:
  - source: github://ginkage/MHI-AC-Ctrl-ESPHome@master
    components: [MhiAcCtrl]

packages:
  failsafe:
    url: https://github.com/azimakhtar/MHI-AC-Ctrl-ESPHome-Failsafe
    ref: main
    files:
      - path: packages/failsafe.yaml
        vars:
          climate_id: mhi_climate
          check_interval: 30min     # how often to check the connection
          failsafe_minutes: "60"    # countdown before switching off

climate:
  - platform: MhiAcCtrl
    id: mhi_climate
    name: "MHI Air Conditioner"
```

For a complete config, see [`examples/simple-with-failsafe.yaml`](examples/simple-with-failsafe.yaml).

## How it will be tested

This is the test plan being used during development:

1. For testing, set `check_interval: 1min` in your YAML, and set **Failsafe timeout** to 5 minutes in Home Assistant.
2. Turn the AC on.
3. Disconnect the device. You can either block it on your router or stop the ESPHome integration in Home Assistant.
4. Watch the logs over USB. You should see `countdown started`, then after 5 minutes `turning the air conditioner OFF and restarting`.
5. Repeat, but reconnect before the 5 minutes are up. You should see `countdown cancelled`, and the unit stays on.
6. Set `check_interval` back to `30min` when you are done.

## Status 🚧

Work in progress. The config passes ESPHome's validation, but it has **not been compiled or tested on a real unit yet**. Once it has been tested, this section will say so.

## Ideas / roadmap

- [ ] Optional "internet reachable" check (for example an HTTP request to a known URL)
- [ ] Optional "turn back on when the connection returns"
- [ ] Maximum runtime limit even while online

## Built on 🙌

Built on top of the brilliant work by:

- [absalom-muc/MHI-AC-Ctrl](https://github.com/absalom-muc/MHI-AC-Ctrl): protocol and core code
- [ginkage/MHI-AC-Ctrl-ESPHome](https://github.com/ginkage/MHI-AC-Ctrl-ESPHome): ESPHome component

For the full controller, head to their repo, and if you like it, show them some love via the donation links in their README. Your config loads their component straight from their repository; this add-on just adds the failsafe on top. It's an independent add-on, so please send questions about the failsafe here rather than to them.

## License

MIT, Copyright (c) 2026 Aziim. The example config is based on ginkage's `simple.yaml` (MIT, Copyright (c) 2019 absalom-muc). See [LICENSE](LICENSE).

Provided as-is under the MIT licence; use at your own risk.
