# Lighting and Solar-Shading Control: BMS Strategies on Home Hardware (Design Stage)

**Lighting control and façade/solar-shading control written as BMS strategies and implemented on existing home equipment: occupancy- and daylight-driven lighting, time schedules and scenes on the lighting systems, and motorised blinds that manage solar gain in coordination with heating and cooling, so the blinds help the HVAC rather than fighting it.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-lighting%20%26%20shading-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **Lighting:** occupancy (BLE presence + motion), daylight (lux sensors), time schedules and scenes; vacancy timeouts and minimum light levels.
> - **Shading:** motorised blinds driven by sun position, solar gain, room temperature and the HVAC mode. Close against **summer** gain when cooling or overheating; open for **winter** gain when heating; never fight the occupant (manual override with a timeout).
> - **Coordination:** a heating/cooling/shading interlock: no cooling with blinds open to full sun; no heating while solar gain is overheating the room.
> - **Kit already in place:** smart lighting on several local APIs, motorised blinds (local hub API), BLE presence, lux sensors.

**Portfolio position:** Automation level · lighting and façade control. Inputs from: [BLE presence](https://github.com/the-control-cabinet/esp32-ble-presence-network) · [Evohome zones](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) · [aircon](https://github.com/the-control-cabinet/localtuya-portable-aircon-dp-map). Rules shared with: [FDD](https://github.com/the-control-cabinet/fdd-rules-heating-plant) · [sequence of operation](https://github.com/the-control-cabinet/heating-sequence-of-operation)

---

## Status at a glance

| Item | Status |
|---|---|
| Lighting strategy rules | 📐 Drafted ([doc 01](docs/01-lighting-strategy.md)) |
| Solar-shading strategy rules | 📐 Drafted ([doc 02](docs/02-shading-strategy.md)) |
| Interlocks with heating and cooling; test plan | 📐 Drafted ([doc 03](docs/03-interlocks-and-tests.md)) |
| Kit in place: smart lighting, motorised blinds (local hub API), BLE room presence, lux sensors | ✅ Live |
| Window/façade register; first two rooms on occupancy + daylight; shading in shadow mode | ⏳ To do |

## Why treat lights and blinds as BMS

In commercial buildings, lighting and façade control are part of the energy strategy: lights follow occupancy and daylight, and blinds manage solar gain so the heating and cooling plant doesn't fight the sun. The house has the same ingredients (dimmable lighting, motorised blinds, room-level presence, lux sensors, heating zones and portable aircon), so the same strategies can be written, interlocked and tested.

## How the decisions connect

```mermaid
flowchart LR
    PR["BLE room presence<br/>+ motion"] --> L["Lighting logic"]
    LX["Lux sensors"] --> L
    SC["Schedules / scenes"] --> L
    SUN["Sun azimuth / elevation"] --> SH["Shading logic"]
    FO["Façade orientation<br/>(window register)"] --> SH
    RT["Room temp + setpoint<br/>(Evohome)"] --> SH
    HV["HVAC mode<br/>(heating / cooling)"] --> SH
    SH <-->|"interlocks"| HC["Heating / cooling"]
    L --> LT["Lights"]
    SH --> BL["Blinds"]
```

## Lighting rules

| Function | Rule (draft) |
|---|---|
| Occupancy on | Presence AND lux below threshold → lights on at scene level |
| Vacancy off | No presence for 10 min (rooms) / 2 min (circulation) → fade off |
| Daylight harvesting | Dim as measured lux rises (where dimmable) |
| Schedules | Night mode (low level in circulation); holiday mode (presence simulation) |
| Manual override | Respected for a timeout (e.g. 2 h), then back to automatic |

## Shading rules

| Condition | Blind action |
|---|---|
| Cooling season, sun on the façade, room above comfort | Close or angle against direct sun |
| Heating season, sun on the façade, room below setpoint | Open: free solar gain |
| Night, heating season | Close: less heat loss through the glazing |
| Glare (occupied, low sun) | Partial close |
| Wind / storm warning | Raise or retract per manufacturer guidance |
| Manual override | Hold for a timeout, then return to automatic |

## Interlocks

| Interlock | Rule |
|---|---|
| Cooling vs open blinds | When the aircon is cooling a room in full sun, close its blinds first |
| Heating vs solar gain | If solar gain has the room > 1 °C above setpoint, don't call for heat |
| Occupant comfort | Never close blinds fully on an occupied room without a glare or overheat reason |

These match clause 3.10 of the [sequence of operation](https://github.com/the-control-cabinet/heating-sequence-of-operation) (a room heats **or** cools, never both) and FDD rule F11 (simultaneous heating and cooling).

## Tests

| Test | Pass when |
|---|---|
| Occupancy on/off | Lights follow presence within 30 s / the timeout |
| Daylight | Lights stay off when lux is above threshold |
| Summer gain | Blinds close with sun + cooling + over-temperature |
| Winter gain | Blinds open with sun + heating + under setpoint |
| Override | A manual action holds for its timeout |

## Design decisions

- **Shadow mode for shading first:** the logic records what it would do for a few weeks on one sun-facing room before it moves a blind.
- **Never fight the occupant:** every automatic action yields to a manual one for a timeout.
- **Presence from BLE rooms + motion:** BLE gives room-level presence where motion sensors miss still occupants.

## Documents

| Doc | Contents |
|---|---|
| [01 Lighting strategy](docs/01-lighting-strategy.md) | Occupancy, daylight, schedules, scenes |
| [02 Solar-shading strategy](docs/02-shading-strategy.md) | Sun position, gain, HVAC coordination |
| [03 Interlocks and tests](docs/03-interlocks-and-tests.md) | HVAC coordination and functional tests |

## Roadmap
- [ ] Window/façade orientation register
- [ ] Lighting occupancy + daylight on 2 rooms
- [ ] Shading rules on one sun-facing room (shadow mode first)
- [ ] HVAC coordination interlocks
- [ ] Energy and comfort comparison

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Lighting control | Occupancy, daylight harvesting, schedules, overrides |
| Façade/shading control | Sun-position and gain-based blind control |
| HVAC coordination | Shading/heating/cooling interlocks |
| Commissioning | Functional tests per strategy |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet/the-control-cabinet). MIT Licence.*
