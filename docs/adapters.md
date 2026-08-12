# The adapter layer

The adapter is the one idea that lets this repo work on any controller. Everything
above it — the mode framework, Smart mode, the Sunrise logic, the demand advisor,
the hero, the completion report — is deliberately ignorant of your hardware. It
never calls `opensprinkler.*`, never toggles a valve, never knows an IP address.
It only ever talks to a small, fixed set of **contract entities**. The adapter is
the single file that implements those entities for your particular controller.

Install **exactly one adapter**. Two ship in [`../adapters/`](../adapters/):

- [`opensprinkler_adapter.yaml`](../adapters/opensprinkler_adapter.yaml) — the
  **reference** adapter, for [`vinteo/hass-opensprinkler`](https://github.com/vinteo/hass-opensprinkler).
- [`generic_switch_adapter.yaml`](../adapters/generic_switch_adapter.yaml) — a
  **controller-agnostic** adapter that actuates your own `switch.*` / `valve.*`
  entities one at a time (Zigbee valves, ESPHome relays, Rain Bird zones, Shelly/
  Sonoff, a pump plug — anything HA can turn on and off).

> With gratitude. This layer is a generalization of patterns we learned from the
> `vinteo/hass-opensprinkler` and `nielsfaber/scheduler-component` maintainers and
> the wider Home Assistant community, and it was genericized and documented with
> help from Claude (Anthropic). Thank you. It is given away freely (MIT), without
> warranty, and it is not perfect — it works reliably for us in daily use, but
> irrigation moves water and costs money, so please test with the water off first
> and treat safe operation as your responsibility.

---

## The contract

Every adapter MUST provide these entities, with these exact names, so the packages
above compose without edits.

| Entity | Kind | Provided by adapter | Meaning |
|---|---|---|---|
| `script.run_lawn_cycle` | script (hook) | ✅ | Run the **lawn** program's zones, in order, at their scheduled durations |
| `script.run_dripper_cycle` | script (hook) | ✅ | Run the **dripper** program's zones, in order |
| `script.stop_all_irrigation` | script (hook) | ✅ | Stop everything now |
| `switch.irrigation_enabled` | switch (gate) | ✅ | **ON = the system may water.** Master kill switch |
| `binary_sensor.irrigation_rain_delay` | binary_sensor (gate) | ✅ | **ON = skip / rain delay active.** Do not water |
| `binary_sensor.irrigation_any_zone_running` | binary_sensor (status) | ✅ | ON while any zone is actually watering |
| `input_datetime.irrigation_lawn_start` | input_datetime | ✅ (stamped) | Set to `now()` when a lawn run starts |
| `input_datetime.irrigation_dripper_start` | input_datetime | ✅ (stamped) | Set to `now()` when a dripper run starts |
| `input_text.irrigation_active_plan` | input_text | ✅ (written) | JSON `{"<zone_slug>": <planned_minutes>}` for the running cycle |

That's the whole interface. "lawn" and "dripper" are just two example programs — a
fast lawn program and a slower drip program — kept concrete so the docs read
clearly. Rename or duplicate them for your own programs.

### The two rules every hook must follow

1. **Self-enforce both gates, first.** `run_lawn_cycle` and `run_dripper_cycle`
   must abort at the top if `switch.irrigation_enabled` is off, or if
   `binary_sensor.irrigation_rain_delay` is on. The decision layer trusts the
   adapter to be the last line of defense — a schedule, a button, or a future
   integration can all call the hook, and every path must be safe. (We learned the
   hard way to gate rain delay *in HA*: OpenSprinkler's run-once endpoint treats
   itself as a manual override and ignores the firmware rain delay, so the device
   alone would not stop us.)

2. **Leave the bookkeeping the completion report expects.** At the start of a run,
   stamp the program's `input_datetime.irrigation_<program>_start` to `now()` and
   write `input_text.irrigation_active_plan` with the plan JSON. The completion
   report reads those to verify planned vs actual and to announce the run.

---

## Writing your own adapter

If neither shipped adapter fits, copy the generic one and change how it actuates.
A checklist:

1. **Provide the two gates.**
   - `switch.irrigation_enabled` must be a `switch`. If your "enabled" state lives
     in an `input_boolean`, wrap it in a template switch (the generic adapter does
     exactly this). If your controller already exposes an enable switch, mirror it
     (the OpenSprinkler adapter does exactly this).
   - `binary_sensor.irrigation_rain_delay` is a template binary_sensor. Point it at
     whatever "it's wet / rain expected" signal you have — a rain-accumulation
     sensor, a weather condition, or a manual skip toggle. If you have none, a
     constant `false` is fine (the master gate still protects you).

2. **Provide `binary_sensor.irrigation_any_zone_running`** — usually an OR across
   your zones' running/`on` states. The completion report and the optional
   controller-reboot package both depend on it.

3. **Write the three hooks.** Start each cycle hook with the two gate checks, then
   the start-time stamp and the plan JSON, then your actuation:
   - **Batching controllers** (OpenSprinkler and similar) can hand the whole
     sequence off in one call — see `opensprinkler.run_once` in the reference
     adapter, which takes a positional seconds-per-station list.
   - **Plain switches/valves** run sequentially: for each zone, turn it on, wait
     the duration, turn it off, then the next. The generic adapter's `repeat /
     for_each` loop is a ready template. For `valve.*` entities swap
     `homeassistant.turn_on` / `turn_off` for `valve.open_valve` /
     `valve.close_valve`.

4. **Keep your hardware specifics inside the adapter.** Zone slugs, station
   indices, entity ids, IPs — none of that should ever appear above the adapter.
   That is what keeps the rest of the repo portable.

A minimal hook skeleton:

```yaml
run_lawn_cycle:
  alias: Run Lawn Cycle
  sequence:
    - if:
        - condition: state
          entity_id: switch.irrigation_enabled
          state: "off"
      then: [ { stop: "Irrigation disabled" } ]
    - if:
        - condition: state
          entity_id: binary_sensor.irrigation_rain_delay
          state: "on"
      then: [ { stop: "Rain delay active" } ]
    - action: input_text.set_value
      target: { entity_id: input_text.irrigation_active_plan }
      data: { value: '{"zone_a": 15, "zone_b": 10}' }
    - action: input_datetime.set_datetime
      target: { entity_id: input_datetime.irrigation_lawn_start }
      data: { datetime: "{{ now().strftime('%Y-%m-%d %H:%M:%S') }}" }
    # ...your actuation here...
```

---

## OpenSprinkler controller reliability (the ESP8266 freeze + smart-plug reboot)

This is specific to OpenSprinkler 3.x and offered humbly, from our own experience —
not a criticism of a project we rely on and are grateful for.

In our setup, the OpenSprinkler 3.x controller is ESP8266-based, and it tends to
**freeze roughly once a day**: it stops responding to the HA integration until it
is power-cycled. We could not find a firmware fix, so we work *around* it — exactly
in the spirit of the rest of this repo, which fixes nothing underlying and instead
adds resilience on top.

What has worked reliably for us: put a **smart plug on the controller's power
supply** and power-cycle it once a day in the small hours (off → wait ~15 seconds →
on). The one hard rule is **never cut power while a zone is running**, or you can
strand a valve open (or a pump on) for the controller's boot time.

We ship this as an optional, ships-disabled package:
[`../packages/irrigation_controller_reboot.yaml`](../packages/irrigation_controller_reboot.yaml).
It is gated on `binary_sensor.irrigation_any_zone_running` (and re-checks
immediately before cutting power), runs at a quiet default hour (03:30), targets a
placeholder `switch.YOUR_CONTROLLER_PLUG`, and stays off until you opt in via
`input_boolean.irrigation_controller_reboot_enabled`. Most other controllers do not
need any of this — treat it as OpenSprinkler-3.x first aid, not a general
requirement.
