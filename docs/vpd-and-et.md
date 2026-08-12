# VPD — the "how thirsty is the air" number (and how to calculate it)

> **The short version:** VPD is a simple measure of **how fast water evaporates right now** — how
> "thirsty" the air is. Warm and dry means high (things dry quickly); cool and damp means low (things dry
> slowly). That is all you need to know to use this repo. You do not own a VPD sensor — you **calculate**
> one from a temperature and a humidity reading (there is a copy-paste file for that: see
> [how to make a VPD sensor](#how-to-make-a-vpd-sensor)). The remainder of this page explains the "why,"
> for those interested.

The demand advisor in this repo decides whether your garden needs water partly from **VPD** (its full
name is *vapor-pressure deficit*, but the plain idea above is all that matters). This page explains what
it is, why it's a good stand-in for how much water your plants are losing, and how to make the sensor.

## The problem with a fixed watering clock

"Water every morning for 10 minutes" is right for exactly one stretch of weather. A cool, humid week and
a hot, dry week pull wildly different amounts of water out of your soil and plants, but a fixed schedule
treats them the same — so you over-water in spring and under-water in a heat wave. What you actually want
to track is **how fast water is leaving the system**, and adjust to it.

## What VPD is

VPD is the gap between how much water vapor the air *could* hold at its current temperature and how much
it *actually* holds:

```
SVP (saturation vapor pressure, kPa) = 0.61078 * e^( (17.27 * T) / (T + 237.3) )   # T in °C
AVP (actual vapor pressure, kPa)     = SVP * (RH / 100)                            # RH = relative humidity %
VPD (kPa)                            = SVP - AVP = SVP * (1 - RH/100)
```

- **High VPD** = warm and/or dry air that is "thirsty" — it pulls water out of leaves and soil quickly.
- **Low VPD** = cool and/or humid air near saturation — very little evaporative pull; dew may even form.

Because it's built from *both* temperature and humidity, VPD tracks drying far better than temperature
alone: 30 °C at 30 % humidity is punishing; 30 °C at 90 % humidity is muggy but gentle on plants. VPD
tells those apart; a thermometer doesn't.

## Why VPD tracks *plant water demand* (evapotranspiration)

Plants lose water through their leaves (transpiration), and soil loses it from the surface (evaporation).
Together that's **evapotranspiration (ET)** — the water your irrigation has to replace. The rate of ET is
driven largely by the same evaporative pull VPD measures: the thirstier the air, the faster plants and
soil give up water, the sooner the ground dries out.

So VPD is a cheap, physics-based stand-in for "how much water demand is the weather placing on my garden
right now" — and, crucially, it **self-adjusts across the day and across the seasons** with no
rescheduling from you. The same demand threshold that says "water twice today" in a dry August heat wave
naturally says "hold off" on a cool, damp October morning.

> VPD is a *proxy*, not a full ET model. It ignores wind and solar radiation, which also drive ET. For
> home watering it's a very useful signal, especially paired with a rain check and soil-moisture Smart
> mode. If you want a rigorous ET number, look into a Penman-Monteith / ET₀ calculation — but that's more
> sensors and more math than most gardens need.

## Rough feel for the numbers

These are ballpark; calibrate to your own climate and plants by watching the value against how your soil
actually behaves for a week or two:

| VPD (kPa) | Air | Water demand |
|---|---|---|
| < 0.4 | very humid, near dew | low — hold |
| ~0.8–1.2 | moderate | normal |
| > 1.5 | hot and dry | high — water sooner / more |

The [demand advisor](demand-advisor.md) bins VPD into points and combines it with temperature, humidity,
and a rain check to produce a plain-English recommendation. You can wire that recommendation to your mode
choice, or just read it and decide yourself.

## How to make a VPD sensor

Home Assistant has no built-in VPD sensor, so you compute one from a temperature and a relative-humidity
reading you almost certainly already have (a weather-station integration, a BME280/SHT sensor, a Zigbee
temp/humidity puck, etc.). A ready-to-use template sensor is in this repo:

**[`examples/vpd_sensor.yaml`](../examples/vpd_sensor.yaml)** — edit the two sensor names, handle °F vs
°C, drop it in `config/packages/`, reload templates. It produces `sensor.outdoor_vpd` in kPa, which the
demand advisor reads.

If you have several temp/humidity spots, you can average a few VPD values into one smoother number; a
single sensor is perfectly fine to start.
