# Smart Mode

Smart mode waters on **soil-moisture demand** instead of on a clock. It watches
your soil, and when the driest sensor in a program's zone dries past a threshold
you set, it schedules a single watering for a sensible hour of the day — unless
the soil recovers first. It also quietly learns how fast your soil dries so it
can tell you roughly *when* the next watering will land.

This mode builds on a lot of shared community work — the Home Assistant folks,
the `vinteo/hass-opensprinkler` integration we developed against, and the
`nielsfaber/scheduler-component`. It was genericized and written up with Claude's
help. It is given away freely, with no warranty, and it is not perfect. It has
worked well in our own yard, but irrigation moves water and costs money — please
test it with the water off first. What follows is what worked for us; you may
need to adjust it for your soil, sensors, and climate.

Package: [`packages/irrigation_smart_mode.yaml`](../packages/irrigation_smart_mode.yaml).
Two example programs ship with it: **lawn** and **dripper**. Rename or duplicate
them for your own zones.

---

## What you need first

Smart mode is a decision layer — it decides *whether* and *when* to water, then
hands the actual watering to an **adapter**. Before it can do anything you need:

1. **An adapter** providing the hooks `script.run_lawn_cycle` /
   `script.run_dripper_cycle` and the two gate entities
   `switch.irrigation_enabled` and `binary_sensor.irrigation_rain_delay`. Smart
   mode only ever calls the hooks; it never talks to a controller directly. See
   [`docs/adapters.md`](adapters.md).
2. **The modes package**, which defines `input_select.<prog>_schedule_mode`.
   Smart mode is completely inert unless that selector is set to `Smart`.
3. **Your own soil moisture sensors.** Out of the box the sensor lists are
   placeholders, so `sensor.<prog>_soil_moisture_min` reads `unavailable` and
   nothing can water. That is deliberate — the package cannot open a valve until
   you list real sensors.

---

## Why the *driest* sensor governs (min, not average)

Every sensor in a program's zone shares **one watering action** — one valve, in
our setup. So the zone needs water as soon as **any single probe** is dry, not
when the average is dry. If you averaged, a soggy corner near a downspout could
mask a parched patch in full sun, and that patch would suffer.

So `sensor.<prog>_soil_moisture_min` takes the **minimum** across the sensors you
list. Unavailable probes are filtered out first (`select('is_number')`), so one
dead sensor can't break the reading — and if *none* of the listed sensors report
a number, the whole sensor goes `unavailable`, which is what keeps Smart mode
safely idle until you configure it.

`binary_sensor.<prog>_needs_water` is simply: is that minimum below your
threshold (`input_number.<prog>_water_below_threshold`)?

---

## The lifecycle: arm → track → cancel → run

Smart mode doesn't water the instant the soil dips. It **arms** a pending
watering and waits for a chosen hour, giving rain or hand-watering a chance to
make the watering unnecessary. Four stages, all handled by
`<prog>_smart_monitor` and `<prog>_smart_run`:

- **ARM** — the driest sensor first drops below the threshold. The monitor sets
  `input_boolean.<prog>_smart_armed` on and records the current reading as the
  *trough* in `input_number.<prog>_smart_armed_low`. A watering is now pending.
- **TRACK** — while armed, if the soil dries further, the monitor lowers the
  recorded trough to the new low. This is the reference point for deciding
  whether the soil has genuinely recovered.
- **CANCEL** — while armed, if the driest sensor climbs **10 points above the
  trough** (rain fell, or you watered by hand), the monitor disarms. No watering
  needed — the soil already recovered.
- **RUN** — at `input_datetime.<prog>_smart_check_time` (default 13:00), if the
  program is still armed, `<prog>_smart_run` calls the adapter hook to run the
  cycle, then disarms.

Everything above is gated on `input_select.<prog>_schedule_mode == 'Smart'`, and
on the driest reading being valid (`>= 0`). When the min sensor is `unavailable`,
the reading resolves to `-1` and nothing ever arms — the ship-safe default.

The check time exists so you get **one deliberate watering at a good hour**
rather than a twitchy reaction to every fluctuation. Watching soil continuously
but firing at a set time is the whole point: it smooths out sensor noise and
lets a passing rain shower cancel the run.

---

## The drying-rate learner

Knowing the soil is *currently* wet enough is useful; knowing *when* it will
next cross the threshold is better. The learner estimates that by tracking how
fast your soil dries.

`<prog>_smart_learn_rate` samples `sensor.<prog>_soil_moisture_min` every six
hours. When moisture has **fallen** since the last sample, it converts that drop
into a rate in **percent per day** and folds it into an exponential moving
average:

```
new_rate = 0.75 × old_rate + 0.25 × observed_rate     (clamped to 0.1–50 %/day)
```

Rises are **ignored** — a jump upward means rain or watering, not drying, and
would poison the estimate. Only genuine dry-downs (both samples valid, at least
~3.6 h apart, moisture down by more than 0.3 points) feed the average.

A few things worth knowing:

- **It learns in every mode.** The learner only *reads* sensors; it never
  waters. Running it all the time means the rate is already warm the moment you
  switch a program to Smart.
- **It seeds mild and tightens.** A fresh install starts at about **4 %/day** (a
  gentle guess) and converges on your soil's real behaviour over a few dry-down
  cycles.
- **It follows the season.** Because it's a rolling average, the rate drifts up
  in hot, windy, high-demand weather and back down when things cool — no manual
  retuning.

Combined with the current driest reading and your threshold, that rate is what
lets the companion `sensor.<prog>_next_run` estimate a date for the next Smart
watering. Early on the estimate is rough; give it a few cycles and it settles.

> A gentle note on VPD: if you also run the demand advisor, remember VPD is a
> *calculated* proxy for how thirsty the air is (evapotranspiration) — high VPD
> pulls water out of soil and plants faster, so you water sooner. It is computed
> from temperature and humidity, never read from a sensor directly. See
> [`examples/vpd_sensor.yaml`](../examples/vpd_sensor.yaml).

---

## Entities at a glance

Per program (`<prog>` = `lawn` or `dripper`):

| Entity | Role |
| --- | --- |
| `input_number.<prog>_water_below_threshold` | Water when the driest sensor falls below this |
| `sensor.<prog>_soil_moisture_min` | Minimum across **your** soil sensors (edit the lists) |
| `binary_sensor.<prog>_needs_water` | ON when min < threshold |
| `input_boolean.<prog>_smart_armed` | A watering is pending |
| `input_number.<prog>_smart_armed_low` | Lowest reading seen since arming (the trough) |
| `input_datetime.<prog>_smart_check_time` | When an armed watering runs (default 13:00) |
| `input_number.<prog>_smart_dry_rate` | Learned drying rate, %/day |
| `input_number.<prog>_smart_last_sample`, `input_datetime.<prog>_smart_sample_at` | Learner bookkeeping |

Adapter hooks it calls (never a controller service): `script.run_lawn_cycle`,
`script.run_dripper_cycle`.

---

## Tuning notes (what worked for us)

- Start with the water **off**. Set a program to Smart, set a threshold, and
  watch `sensor.<prog>_soil_moisture_min`, `binary_sensor.<prog>_needs_water`,
  and `input_boolean.<prog>_smart_armed` for a day or two before you trust it.
- Pick the threshold empirically — watch the driest reading against how the soil
  actually feels for a week, then set the "water below" value a little above the
  point where plants start to stress.
- The 10-point recovery margin that cancels a pending watering worked well for
  us; if your sensors are noisy you may want more, if they're steady, less. It
  lives in the `<prog>_smart_monitor` automation.
- The learned rate needs a few dry-down cycles to settle. If it looks off early
  on, that's expected — it improves.
