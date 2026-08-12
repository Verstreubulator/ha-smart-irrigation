# Modes — the scheduling router

*Part of [ha-smart-irrigation](../README.md). Package: [`packages/irrigation_modes.yaml`](../packages/irrigation_modes.yaml).*

This is the layer that decides **how** each watering program gets scheduled, and
guarantees that only one scheduler is ever in charge of a program at a time.
It's small on purpose. Everything clever about *when to water* lives in the
Smart and demand-advisor layers; this file just routes.

A quick, honest note before anything else: this was extracted from a real home
setup and genericized so others could use it. It works well for us in daily use,
but it is not perfect and comes with **no warranty** (MIT, given away freely).
Irrigation moves water and costs money — please **test with the water off first**
and treat it as a starting point you'll adjust, not a finished product. Huge
thanks to the Home Assistant community, to Niels Faber and the
[`nielsfaber/scheduler-component`](https://github.com/nielsfaber/scheduler-component)
maintainers (whose day-of-week UI powers Schedule mode), to the
[`vinteo/hass-opensprinkler`](https://github.com/vinteo/hass-opensprinkler)
maintainers (our reference controller), and to Claude / Anthropic, which helped
genericize and document all of this.

---

## The single source of truth

Each **program** owns one selector, and that selector alone decides how it runs:

- `input_select.lawn_schedule_mode`
- `input_select.dripper_schedule_mode`

"lawn" and "dripper" are just the two example programs shipped here — a faster
turf program and a slower drip program — because two concrete names make the
docs and mutual-exclusion story easy to follow. Rename or duplicate them for
your own programs; the pattern is identical.

Change the selector and everything downstream reacts: the sync automation flips
the relevant switches, the interval/smart automations self-gate on it, and
`sensor.<prog>_next_run` re-reads it within a minute (usually instantly).

---

## The modes

| Mode | lawn | dripper | What drives the watering | Needs |
|---|:---:|:---:|---|---|
| **Schedule** | ✅ | ✅ | The Scheduler Component's day-of-week schedules. Their `switch.schedule_*` entities are forced **ON** in this mode and **OFF** in every other. | HACS [Scheduler Component](https://github.com/nielsfaber/scheduler-component) *(optional — only for this mode)* |
| **Interval** | ✅ | ✅ | Fires at `input_datetime.<prog>_schedule_time`, runs the cycle only if `<prog>_interval_days` have elapsed since `<prog>_last_watered`. | *this package* |
| **Sunrise** | ✅ | — | Runs on selected weekdays, starting early enough to **finish at sunrise**. | `irrigation_sunrise.yaml` *(separate package)* |
| **Sunrise + Schedule** | ✅ | — | The Sunrise run **plus** a second evening run on the same days. | `irrigation_sunrise.yaml` |
| **Smart** | ✅ | ✅ | Moisture-driven: arms when the driest sensor drops below a threshold, waters at a check time unless the soil recovers first. | `irrigation_smart.yaml` *(separate package)* |
| **Off** | ✅ | ✅ | Nothing automatic — manual only. | *this package* |

Drippers deliberately have no Sunrise option: a slow drip program has no reason
to anchor to sunrise. Add it if your setup wants it — the mechanism is generic.

This package fully owns **Schedule**, **Interval**, and **Off**. It only
*references* Sunrise and Smart, defensively — install those two packages to light
those modes up. Without them, selecting Sunrise or Smart is harmless: the
next-run readout simply says `Sunrise mode (needs Sunrise package)` /
`Smart mode (needs Smart package)` and nothing waters.

### Universal modes, in detail

**Schedule.** Use the Scheduler card on your dashboard to build day-of-week
watering schedules whose action is `script.run_lawn_cycle` (or
`script.run_dripper_cycle`). That's the only wiring detail that matters — the
sync/guard/next-run logic *finds* your schedules by that action, so you can add,
edit, and delete them freely and nothing here needs updating. The Scheduler
Component is optional and only needed for this mode.

**Interval.** "Water every N days." Set the interval
(`input_number.<prog>_interval_days`), the time of day
(`input_datetime.<prog>_schedule_time`), and let it run. It fires daily at that
time and only actually waters when enough days have passed since
`input_datetime.<prog>_last_watered`, which it stamps on each run. This mode is
self-contained — no external component required.

**Off.** Exactly what it says. Manual runs still work (call the adapter's cycle
script yourself, or from a dashboard button); nothing schedules them.

---

## Why mutual exclusion matters

The failure mode this package exists to prevent is **double-watering**: two
schedulers each deciding it's their turn and running the same zones twice in a
day. On real hardware that wastes water, can flood a bed, and quietly runs up a
bill. So the rule is strict — **exactly one scheduler drives a program at a
time**, chosen by that program's selector.

The interval and smart automations enforce their own half by self-gating: each
checks `input_select.<prog>_schedule_mode` and does nothing unless it's the
active mode. That leaves **Schedule** mode, which is driven by external
`switch.schedule_*` entities the Scheduler Component owns. Those need active
management, and two automations provide it:

### `sprinkler_schedule_mode_sync` — the primary enforcer

Triggers on any mode change and at Home Assistant start. For each program it:

1. Finds that program's Scheduler switches **dynamically** — it scans
   `switch.schedule_*` and keeps the ones whose first action's `service` is
   `script.run_lawn_cycle` (or `script.run_dripper_cycle`). Nothing is
   hardcoded, so rebuilding a schedule from the dashboard can't break it.
2. Turns those switches **ON** if the program is in `Schedule` mode, **OFF**
   otherwise. That single step is what actually swaps a program between
   schedulers: switch to Interval and its weekday schedules go dark; switch back
   to Schedule and they light up again.
3. Clears a stale `input_boolean.<prog>_smart_armed` when the program leaves
   Smart, so a pending moisture-driven watering can't fire after you've changed
   your mind. (Guarded on the flag existing, so it's a no-op if the Smart
   package isn't installed.)

### `sprinkler_schedule_guard` — the safety net

`sync` handles the moment of change, but someone can still walk over to the
Scheduler card and manually re-enable a schedule for a program that's *not* in
Schedule mode. So once a minute, `guard` scans for exactly that — any
`switch.schedule_*` that is ON but belongs (by the same dynamic action match) to
a program not currently in Schedule mode — and turns it back OFF. It never
touches Schedule-mode programs; `sync` owns those.

Together: `sync` reacts instantly to intent, `guard` continuously cleans up
drift. The result is a system where you can flip modes freely and trust that only
the mode you chose is ever driving the water.

> **Why per-minute polling?** Scheduler switches can be toggled from the UI at
> any time, and there's no single event to subscribe to. A cheap once-a-minute
> sweep is a pragmatic, boring safety net. In our experience it's been reliable;
> if the once-a-minute cadence bothers you, widen the `time_pattern`.

---

## The next-run readout

`sensor.lawn_next_run` and `sensor.dripper_next_run` answer "when does this water
next?" in plain words, recomputed every minute and on every relevant change so
they follow a mode switch live:

- **Schedule** → the earliest `next_trigger` among that program's enabled
  Scheduler switches (the Scheduler Component exposes it as an attribute).
- **Interval** → the next start-time on or after
  `last_watered + interval_days`.
- **Off** → `No automatic runs (Off)`.
- **Smart** → read from the Smart package's entities when installed (armed → the
  next check time; otherwise an adaptive `(est.)` from the learned drying rate);
  if the package is absent, `Smart mode (needs Smart package)`.
- **Sunrise / Sunrise + Schedule** → the finish-at-sunrise math is coupled to
  your zone runtimes, so the Sunrise package owns it and publishes
  `sensor.lawn_sunrise_next_run`; this sensor simply surfaces that value, or
  shows `Sunrise mode (needs Sunrise package)` when absent.

---

## The adapter contract (what this layer calls)

This layer never talks to a specific controller. It calls two **adapter hooks**,
and reads two **gate entities** the adapter also provides. Install exactly one
adapter (see [`docs/adapters.md`](adapters.md)); it maps these onto your real
hardware.

| Hook / gate | Provided by the adapter | Used here for |
|---|---|---|
| `script.run_lawn_cycle` | runs the lawn program's zones in order | Interval + Schedule + Smart actuation |
| `script.run_dripper_cycle` | runs the dripper program's zones in order | Interval + Schedule + Smart actuation |
| `switch.irrigation_enabled` | master on/off (the cycle scripts abort if off) | enforced **inside** the hooks |
| `binary_sensor.irrigation_rain_delay` | rain/skip signal (the scripts abort if on) | enforced **inside** the hooks |

Because the gates are enforced *inside* the cycle scripts, the mode automations
here don't re-check them — they just ask the adapter to run a cycle, and trust
the adapter to refuse when it shouldn't water.

---

## Entities this package defines

**Selectors** — `input_select.lawn_schedule_mode`,
`input_select.dripper_schedule_mode`.

**Interval helpers** — `input_number.{lawn,dripper}_interval_days`,
`input_datetime.{lawn,dripper}_schedule_time`,
`input_datetime.{lawn,dripper}_last_watered`.

**Sensors** — `sensor.lawn_next_run`, `sensor.dripper_next_run`.

**Automations** — `lawn_interval_watering`, `dripper_interval_watering`,
`sprinkler_schedule_mode_sync`, `sprinkler_schedule_guard`.

It **references but does not define** (install the matching package to use):
`input_boolean.{lawn,dripper}_smart_armed`,
`input_datetime.{lawn,dripper}_smart_check_time`,
`sensor.{lawn,dripper}_soil_moisture_min`,
`input_number.{lawn,dripper}_water_below_threshold`,
`input_number.{lawn,dripper}_smart_dry_rate` (Smart package), and
`sensor.lawn_sunrise_next_run` (Sunrise package). All are read with safe
defaults, so this package loads and runs fine on its own.
