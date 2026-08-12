# VPD / weather demand advisor

*Package: [`packages/irrigation_demand_advisor.yaml`](../packages/irrigation_demand_advisor.yaml)*

The demand advisor is a single, read-only sensor — `sensor.watering_advice` —
that looks at today's weather and suggests, in plain English, how much watering
the lawn is likely to want:

> **Water AM + PM** · **Sunrise only** · **Hold**

Those three verdicts line up with the lawn schedule modes, so it's a nudge toward
a mode choice. It is **decision support, not an actuator** — it never opens a
valve and never changes a mode by itself. Read it on a dashboard, or wire it to
mode selection later if you want to close that loop yourself.

This is what worked for us. Offered humbly — treat the numbers as a starting
point and tune them to your own lawn and climate.

## VPD as a water-demand proxy

Vapor-pressure deficit (**VPD**) measures how much *more* moisture the air could
hold — essentially the **drying power** of the air. It's a better predictor of
plant water demand than temperature alone:

- **High VPD = thirsty air.** Dry, warm air pulls water out of leaves and soil
  faster (this is *evapotranspiration*). The lawn dries sooner, so it wants water
  sooner.
- **Low VPD = slow drying.** Cool, humid, dewy conditions hold moisture in, so
  you can often skip a top-up.

VPD isn't something your hardware reports directly — it's **calculated** from a
temperature and a humidity reading you almost certainly already have. Build
`sensor.outdoor_vpd` with **[`examples/vpd_sensor.yaml`](../examples/vpd_sensor.yaml)**
first; that sensor reports kPa, and this advisor converts kPa → inHg internally
(factor `0.2953`) for the bands below.

## The points model

Higher score = drier, thirstier conditions. Rain is shown for context but not
scored (the rain-delay gate handles "it's wet out").

| Signal | Bands | Points |
| --- | --- | --- |
| **VPD** (inHg) | ≤ 0.37 | 0 |
| | ≤ 0.59 | 1 |
| | ≤ 0.74 | 2 |
| | > 0.74 | 3 |
| **Temp max** (°F) | < 80 | 0 |
| | < 88 | 1 |
| | < 95 | 2 |
| | ≥ 95 | 3 |
| **Humidity** | < 25 % | +1 |

**Demand label:** score ≤ 1 → Low · ≤ 3 → Moderate · ≤ 5 → High · ≥ 6 → Very high.

### Verdict

| Condition | Verdict | Suggested mode |
| --- | --- | --- |
| Rain delay active | **Hold** | Something's already holding water |
| score ≥ 4 | **Water AM + PM** | `Sunrise + Schedule` (combo) |
| score 2–3 | **Sunrise only** | `Sunrise` |
| score < 2 | **Hold** | Cool/damp — skip an extra watering |

These cut points are what suited our lawn and our climate. Yours will differ —
watch `sensor.watering_advice` against how the grass actually behaves for a week
or two, then nudge the thresholds. There's no universal "right" number here.

## Inputs (all placeholders — point them at your sensors)

| Placeholder | What it is |
| --- | --- |
| `sensor.outdoor_vpd` | VPD in kPa, from [`examples/vpd_sensor.yaml`](../examples/vpd_sensor.yaml) |
| `sensor.YOUR_OUTDOOR_TEMPERATURE` | Outdoor air temperature (°F) |
| `sensor.YOUR_OUTDOOR_HUMIDITY` | Outdoor relative humidity (%) |
| `sensor.YOUR_RAIN_24H` | Rain in the last 24 h (inches) — shown, not scored |
| `binary_sensor.irrigation_rain_delay` | Shared rain-delay gate (from your adapter) |

> **Units.** The bands assume °F and inches. If your sensors are metric, either
> convert at the sensor or adjust the numeric cut points in the package to
> °C / mm.

## What the sensor exposes

`sensor.watering_advice` — state is one of *Water AM + PM* / *Sunrise only* /
*Hold*. Attributes:

- `demand` — Low / Moderate / High / Very high
- `vpd_kpa`, `vpd_inhg` — VPD in both units
- `temp_max_f`, `humidity_pct`, `rain_24h_in` — the raw signals
- `headline` — a one-line, human recommendation
- `color` — a hex color for a dashboard chip

A simple entity or markdown card that shows `headline` plus the discrete
attributes reads nicely; `color` gives you a chip that shifts blue → green →
yellow → red as demand climbs.

## Depends on

- `sensor.outdoor_vpd` from [`examples/vpd_sensor.yaml`](../examples/vpd_sensor.yaml)
  — **never** assume a VPD sensor exists; build it from temperature + humidity.
- Your own temperature, humidity, and 24-hour rain sensors.
- `binary_sensor.irrigation_rain_delay` from your [adapter](adapters.md).

No adapter *script* is called — the advisor is pure read-only decision support
and works with any controller, or none.

---

Given away freely under the MIT license, with no warranty. It works reliably for
us in daily use, but it's not perfect, and irrigation decisions affect water and
cost — **you are responsible for testing and for safe operation.**

With sincere thanks to the [Home Assistant](https://www.home-assistant.io/)
community, the [`nielsfaber/scheduler-component`](https://github.com/nielsfaber/scheduler-component)
and [`vinteo/hass-opensprinkler`](https://github.com/vinteo/hass-opensprinkler)
maintainers, and to Claude and Anthropic, who helped design, genericize, and
document this repo.
