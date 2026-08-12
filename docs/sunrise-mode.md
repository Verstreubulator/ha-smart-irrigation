# Sunrise mode (lawn)

*Package: [`packages/irrigation_sunrise_mode.yaml`](../packages/irrigation_sunrise_mode.yaml)*

Sunrise mode is a small scheduling layer for the **lawn** program. Rather than
watering at a fixed clock time, it makes the lawn cycle **finish at sunrise**.

This is what worked well for us. It's not the only right way to schedule
irrigation — it's one approach, offered humbly, that you may want to adapt.

## Why finish at sunrise

Watering just before first light tends to put more water where you want it:

- **Cool and still.** In the pre-dawn hours the air is at its coolest and calmest,
  so less water evaporates off the grass and blows away before it soaks in. More
  of what you apply reaches the roots.
- **Low evaporative demand.** The "drying power" of the air (see the
  [demand advisor](demand-advisor.md) for the VPD idea) is at its daily low
  overnight, so the soil holds onto the water longer.
- **Leaves dry by day.** Finishing right at sunrise means the blades get the
  morning to dry off, which many people find gentler on turf than watering at
  night and leaving it wet for hours.
- **It drifts with the season, on its own.** Sunrise moves earlier in spring and
  later in fall. Because the schedule anchors to the sun instead of the clock,
  the finish time follows that drift automatically — there's nothing to
  reprogram twice a year.

We keep this **lawn only** on purpose. Drip zones want deep, infrequent watering
and don't care about dew or evaporation the way turf does, so the dripper mode
list has no Sunrise option.

## How the start time is computed

The whole thing rests on one number: **how long your full lawn cycle takes**,
start to finish (`input_number.lawn_total_cycle_minutes`, or an optional sensor —
see below). The automation simply works backwards from the day's sunrise:

```
start = sunrise − lawn_total_cycle_minutes
```

Under the hood, a lightweight automation (`lawn_sunrise_watering`) checks once a
minute. Almost every check costs nothing because it short-circuits the moment it
sees the mode isn't Sunrise. When the mode *is* Sunrise (or Sunrise + Schedule),
it also confirms:

1. today's weekday toggle (`input_boolean.lawn_sunrise_mon`..`_sun`) is **on**;
2. it hasn't already run today (a date-guard on
   `input_datetime.lawn_sunrise_last_run`, which survives restarts so a reboot
   mid-window won't cause a second run); and
3. the current time has reached `sunrise − total cycle minutes`.

When all four line up, it calls the adapter hook `script.run_lawn_cycle` and
stamps the date-guard. A per-minute check is used (instead of a "sunrise minus an
offset" trigger) because the offset is *dynamic* — it depends on your cycle
length — and sunrise itself drifts daily, which a static offset can't express.

> **Why a per-minute automation is safe here:** it does almost no work on any
> minute where the mode isn't Sunrise, and the `run_lawn_cycle` hook re-checks
> the master switch and rain-delay before it opens a valve. If a rain delay is
> active, nothing waters even if the timing lines up.

### Setting the total cycle length

Two ways — pick one:

- **By hand (the shipped default).** Set `input_number.lawn_total_cycle_minutes`
  to the sum of your lawn zone run-times. If your lawn program is
  `6 + 6 + 8 + 6 + 10 + 8` minutes, set it to `44`. Add a minute or two of slack
  if your controller inserts a delay between stations. If you change your zone
  run-times, update this number to match.
- **Automatically.** If your adapter exposes a per-zone duration helper for each
  lawn station, you can compute the total from those instead of maintaining the
  slider. The package ships a commented-out template sensor
  (`sensor.lawn_total_cycle_length_minutes`) for exactly this — uncomment it,
  list your duration entities, and the automation will prefer it over the slider.

It ships safe: the total defaults to `0` and your adapter's master switch
defaults to off, so dropping the package in changes nothing until you configure
it. **Test with the water off first** and confirm the cycle *would* start at the
right time before you arm it for real.

## Sunrise + Schedule (the combo mode)

`Sunrise + Schedule` keeps the pre-sunrise cycle and adds a **second, evening**
cycle at `input_datetime.lawn_evening_time` (default 17:00), on the *same*
selected weekdays. Reach for it on hot, thirsty stretches when a single morning
soak won't carry the lawn through the afternoon — the
[demand advisor](demand-advisor.md) is there to help you decide when that's the
case.

> **Don't double up.** The combo mode waters the lawn *unconditionally* on the
> selected evenings. If you also run some *other* evening top-up — an optional
> hot-day supplemental cycle, say — the two can fire on top of each other and
> over-water. Pick one evening source and leave the other off.

## Entities this package adds

| Entity | Purpose |
| --- | --- |
| `input_boolean.lawn_sunrise_mon` … `_sun` | Per-weekday on/off toggles |
| `input_number.lawn_total_cycle_minutes` | Full lawn cycle length (minutes); ships at 0 |
| `input_datetime.lawn_sunrise_last_run` | Once-a-day / restart-safe guard |
| `input_datetime.lawn_evening_time` | Combo-mode evening watering time (17:00) |
| `automation` `lawn_sunrise_watering` | Fires the pre-sunrise cycle |
| `automation` `lawn_evening_watering` | Fires the combo-mode evening cycle |

## Depends on

- An **adapter** providing `script.run_lawn_cycle`, `switch.irrigation_enabled`,
  and `binary_sensor.irrigation_rain_delay` (see [adapters](adapters.md)).
- The mode selector `input_select.lawn_schedule_mode` (from the base decision
  layer) with `Sunrise` and `Sunrise + Schedule` among its options.
- The built-in **Sun** integration (`sun.sun`), enabled by default.

---

Given away freely under the MIT license, with no warranty. It works reliably for
us in daily use, but it's not perfect and irrigation controls water and cost
money — **you are responsible for testing it (run with the water off first) and
for safe operation.**

With sincere thanks to the [Home Assistant](https://www.home-assistant.io/)
community, the [`nielsfaber/scheduler-component`](https://github.com/nielsfaber/scheduler-component)
and [`vinteo/hass-opensprinkler`](https://github.com/vinteo/hass-opensprinkler)
maintainers whose work this builds on, and to Claude and Anthropic, who helped
design, genericize, and document this repo.
