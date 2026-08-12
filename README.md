# ha-smart-irrigation

**Waters your garden only when it actually needs it, rather than on a fixed timer.** You set the rules;
it decides when to run and for how long. It works with **OpenSprinkler, Rain Bird, Zigbee valves,
ESPHome relays, or plain switches**, because the decision-making is kept separate from the hardware.

In plain terms, it can:

- **Water on demand** — run only when your soil-moisture sensors say the ground is genuinely dry, and
  even *learn how fast your soil dries* so it can predict the next watering.
- **Water at the best moment** — finish right at sunrise (cool, so less is lost to evaporation), and
  shift with the season on its own — no reprogramming as the days change.
- **Skip when it's pointless** — hold off after rain, and read the weather to judge how thirsty the
  plants really are today.
- **Or keep it simple** — plain fixed schedules or "every N days," if that's all you want — with a
  built-in guarantee that two modes can never accidentally double-water.

What sets this apart from a typical home setup: **none of it runs on a fixed timer.** Every watering
decision comes from real measurements — your own soil-moisture sensors, plus a live weather reading of
how fast things are drying out — and it even learns how quickly *your* particular soil dries, so it can
anticipate the next watering. Watering on a schedule is common; letting the soil's actual condition and
the current weather make the call, and adapt on their own through the seasons, is not. That
responsiveness is the whole point of it.

Under the hood it is a **decision layer**: it determines *when and how* to water, then hands the actual
"open the valves" task to a small **adapter**, so the same decision logic runs on any controller.

Everything here is shared humbly, in the hope it saves someone else the many seasons of tuning it took
us. It builds ON TOP of excellent community work — the [`nielsfaber/scheduler-component`](https://github.com/nielsfaber/scheduler-component)
(for schedule mode), the [`vinteo/hass-opensprinkler`](https://github.com/vinteo/hass-opensprinkler)
integration (our reference controller), and Home Assistant itself. Thank you to those maintainers and
communities. 🙏

> **This is not a controller integration.** You keep using whatever already turns your valves on
> (OpenSprinkler, etc.). This repo is the *decision-making* layer that sits above it and calls it
> through an adapter. If anything here conflicts with your controller integration's guidance, follow
> theirs.

> **It is not perfect, it is free, and you use it at your own risk.** Given away under the
> [MIT license](LICENSE) with **no warranty**. To be clear, it is *my own config layer* that is
> imperfect and still evolving — not your controller or its integration. Where it accommodates a
> real-world quirk (for example, an older controller that occasionally benefits from a power-cycle),
> that is just working with reality, not a criticism of anyone's hardware. It runs reliably in daily
> use. Irrigation moves water and costs money: **test every part with the water physically off first**,
> and you are responsible for safe operation. Expect to adapt it to your own controller, sensors, and
> yard rather than dropping it in untouched.

---

## The one idea that makes it work anywhere: the adapter

The decision layer **never calls your controller directly.** It only ever calls three **adapter
hooks**:

- `script.run_lawn_cycle` — water the "lawn" program's zones
- `script.run_dripper_cycle` — water the "dripper" (slow drip) program's zones
- `script.stop_all_irrigation` — stop everything

…plus two gate entities the adapter provides: `switch.irrigation_enabled` and
`binary_sensor.irrigation_rain_delay`. Install **one adapter** that implements those for your hardware,
and every mode, the Smart logic, and the demand advisor above it just work.

Two adapters ship in [`adapters/`](adapters/): an **OpenSprinkler reference adapter** and a **generic
switch/valve adapter** you point at your own `switch.*` / `valve.*` entities. Writing one for another
controller is a few lines — see [`docs/adapters.md`](docs/adapters.md).

## What's in here

Everything past the base is an optional layer — add any, all, or none.

### The base

| Layer | File | What it gives you | Depends on |
|---|---|---|---|
| **Adapter** | [`adapters/`](adapters/) | The hooks that actuate your hardware (OpenSprinkler or generic switches/valves) | Your controller |
| **Modes framework** | [`packages/irrigation_modes.yaml`](packages/irrigation_modes.yaml) | Per-program mode selector — **Schedule / Sunrise / Interval / Smart / Off** — with **guaranteed mutual exclusion** so two mechanisms can never double-water. Plus a mode-aware "next run" sensor. | An adapter (+ Scheduler component only if you use Schedule mode) |

### Optional layers

| Layer | File | What it adds | Depends on |
|---|---|---|---|
| **Smart mode** | [`packages/irrigation_smart_mode.yaml`](packages/irrigation_smart_mode.yaml) | Waters on real **soil-moisture demand** (driest sensor governs), with arm→track→cancel→run hysteresis, **and a drying-rate learner** that learns how fast your soil dries and predicts the next watering | Base + your soil sensors |
| **Sunrise mode** | [`packages/irrigation_sunrise_mode.yaml`](packages/irrigation_sunrise_mode.yaml) | Watering that **finishes *at* sunrise** (coolest, lowest-evaporation moment) and drifts with the season automatically; plus a combo "sunrise + evening" mode | Base |
| **Demand advisor** | [`packages/irrigation_demand_advisor.yaml`](packages/irrigation_demand_advisor.yaml) | A plain-English *"should I water today, and how much?"* readout (Water AM+PM / Sunrise only / Hold) based on how thirsty the weather is — it reads temperature, humidity, rain, and a simple "how fast things dry" measure (VPD — see below) | A VPD sensor (see below) |
| **Situation + history** | [`packages/irrigation_situation.yaml`](packages/irrigation_situation.yaml) | A glanceable "what's happening now" hero, a measured-runtime completion report, and a stuck-proof per-zone run log | Base |
| **Controller reboot** | [`packages/irrigation_controller_reboot.yaml`](packages/irrigation_controller_reboot.yaml) | *(OpenSprinkler 3.x only)* a scheduled smart-plug power-cycle to work around the ESP8266 controller freezing ~once a day — guarded so it never cuts power mid-run | A smart plug on the controller |
| *Prerequisite for the advisor* | [`examples/vpd_sensor.yaml`](examples/vpd_sensor.yaml) | A drop-in template sensor that **calculates VPD** from temperature + humidity (VPD isn't a sensor you own — you compute it) | A temp + humidity sensor |

**For most people the value is the base** — the modes framework with real mutual exclusion is the hard
part to get right, and it's controller-agnostic.

## What we run (honest baseline)

Observations from one install, not a recommendation. Your setup will differ.

| Component | Version / model |
|---|---|
| Controller | OpenSprinkler v3.4 AC (ESP8266-based) |
| Controller integration | `vinteo/hass-opensprinkler` (HACS) |
| Schedule mode | `nielsfaber/scheduler-component` (HACS) — only needed for Schedule mode |
| Home Assistant | 2026.x |
| Soil moisture | 900 MHz soil probes (any HA moisture sensor works) |

A known quirk worth repeating: **the ESP8266-based OpenSprinkler 3.x controller freezes for us roughly
once a day.** A smart plug that power-cycles it on a schedule (guarded so it never cuts power while a
zone is running) has made it reliable — see [`docs/adapters.md`](docs/adapters.md) and the optional
[`irrigation_controller_reboot.yaml`](packages/irrigation_controller_reboot.yaml). This is our
experience with that hardware, not a knock on it.

## Quick start (base)

1. Make sure packages are enabled in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. Install **one adapter** from [`adapters/`](adapters/) into `config/packages/` and edit its zone list
   to match your controller/valves.
3. Install [`packages/irrigation_modes.yaml`](packages/irrigation_modes.yaml).
4. Restart Home Assistant. Set `input_select.lawn_schedule_mode` / `dripper_schedule_mode` and go.
5. Add optional layers (Smart, Sunrise, the demand advisor, etc.) as you like — each file's header
   lists its own steps and what to edit.

## Documentation

- **[docs/adapters.md](docs/adapters.md)** — the adapter contract, writing one for any controller, and
  the OpenSprinkler smart-plug reboot workaround.
- **[docs/modes.md](docs/modes.md)** — the modes and *why mutual exclusion matters* (no double-watering).
- **[docs/smart-mode.md](docs/smart-mode.md)** — soil-moisture Smart mode + the drying-rate learner.
- **[docs/sunrise-mode.md](docs/sunrise-mode.md)** — finish-at-sunrise watering.
- **[docs/demand-advisor.md](docs/demand-advisor.md)** — the VPD/weather demand model.
- **[docs/vpd-and-et.md](docs/vpd-and-et.md)** — what VPD is, why it tracks plant water demand
  (evapotranspiration), and how to calculate it (you don't own a VPD sensor — you compute one).

## Acknowledgments

- **[nielsfaber/scheduler-component](https://github.com/nielsfaber/scheduler-component)** and
  **[vinteo/hass-opensprinkler](https://github.com/vinteo/hass-opensprinkler)** — the schedule engine and
  reference controller integration this builds on. Thank you.
- **The Home Assistant community** — for the platform, the templating engine, and years of shared wisdom.
- **Claude and Anthropic** — this repository was designed, genericized, and documented with the help of
  Claude. It wouldn't exist in this form without that assistance.

## Contributing & disclaimer

Issues and PRs welcome — especially adapters for other controllers (Rain Bird, B-hyve, Zigbee valves,
ESPHome) and reports from other soil-sensor setups.

Provided as-is under the [MIT license](LICENSE), **use entirely at your own risk.** This config layer is
imperfect and still evolving (the controller and its integration are not the issue). Irrigation uses
water and electricity and can
flood or run dry if misconfigured — **test with the water shut off first**, start with short durations,
and watch the first few real cycles. Nothing here overrides the safety guidance from your controller's
manufacturer or integration maintainers.
