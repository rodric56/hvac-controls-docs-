# Condenser Fan Control

!!! abstract "Purpose"
    Controls condenser fan operation to maintain appropriate refrigerant-side heat rejection
    and to keep system high-side pressure within safe limits. The fan speed is scheduled
    against measured discharge (high-side) pressure, and the fan is reversed to protect the
    system when discharge pressure climbs too high or to clear debris.

---

## Inputs

| Signal | Description | Typical source |
|--------|-------------|----------------|
| Discharge (high-side) pressure | Refrigerant pressure on the compressor discharge side | Pressure sensor |
| Ambient temperature | Outside air temperature | Temperature sensor |
| Compressor speed / enable | Whether the compressor is running | HVAC library |
| Fan speed feedback | Actual fan speed / health | Fan controller |

## Outputs

| Signal | Description |
|--------|-------------|
| Fan speed command (%) | Commanded condenser fan speed |
| Fan direction command | Forward (cooling) or reverse (protection / debris clear) |
| Diagnostic status | Health of the fan control loop |
| Fault flags | Trips raised (e.g., high-side pressure trip) |

---

## Logic Overview (plain English)

The condenser fan does **not** run continuously. Its job is to reject just enough heat to
hold the high side at a healthy pressure:

1. **Startup guard.** The fan does not start when it is too cold or the pressure is too low —
   specifically **at or below 0 °C**, or **at or below ~193 kPa** discharge pressure. There is
   nothing to reject yet, so running the fan would waste energy and could over-cool the head.
2. **Normal operation.** Once running, fan speed is scheduled against discharge pressure. At
   low pressure the fan idles near **35 %**; as discharge pressure rises the fan ramps up
   toward **90 %** to reject more heat (see the calibration curve below).
3. **High-pressure response (reverse to protect).** If discharge pressure stays elevated, the
   fan is **reversed** to shed load and protect the system:
     - **≥ 2103 kPa for ≥ 15 min →** reverse for 1 minute.
     - **≥ 2413 kPa for ≥ 15 min →** reverse for 1 minute *and record*.
     - **≥ 2799 kPa →** reverse and record for system protection (approaching relief).
4. **Protection trips.** Independent limits protect the compressor and refrigerant:
     - **Low suction pressure trip at ~34.5 kPa (5 psig)** to prevent loss of lubrication.
     - **High discharge pressure protection at ~2799 kPa (406 psig)** to prevent refrigerant relief.

!!! warning "Safety-relevant"
    The high-discharge and low-suction limits exist to protect hardware and refrigerant, not
    comfort. Do not relax these without a DFMEA / change-control review.

---

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> Inhibited
    Inhibited --> Running: Ambient > 0 C AND Pdisch > ~193 kPa AND compressor running
    Running --> Inhibited: compressor off / pressure below start threshold

    state Running {
        [*] --> LowSpeed
        LowSpeed --> HighSpeed: discharge pressure rising
        HighSpeed --> LowSpeed: discharge pressure falling
    }

    Running --> Reverse: Pdisch >= 2103 kPa for 15 min (or >= 2799 kPa immediately)
    Reverse --> Running: 1 min reverse complete / pressure recovered

    Running --> Trip: Pdisch >= 2799 kPa OR suction <= 34.5 kPa
    Trip --> Inhibited: fault latched / operator action
    Trip --> [*]
```

---

## Engineering Rationale (why these numbers)

- **35 % floor / 90 % ceiling.** A minimum speed keeps airflow and bearing health without
  over-cooling at light load; capping near 90 % reserves headroom and limits noise/power.
- **0 °C and ~193 kPa start inhibit.** Below these there is negligible heat to reject; running
  the fan wastes power and can drive the head sub-cool too far.
- **15-minute debounce before reverse.** Prevents nuisance reversals from short pressure
  spikes (e.g., transient high load) while still protecting against sustained high pressure.
- **Tiered reverse thresholds (2103 / 2413 / 2799 kPa).** Graduated response — nudge, then
  nudge-and-log, then hard protect — so the system self-corrects before hitting relief.
- **2799 kPa (406 psig) hard limit.** Set below the refrigerant relief point to prevent
  venting; **34.5 kPa (5 psig)** suction floor protects compressor lubrication.

---

## Simulink Mapping

> Fill these in from the model so a reader can trace any statement back to the source.

| Documentation section | Simulink subsystem | Signal bus | Calibration(s) |
|-----------------------|--------------------|------------|----------------|
| Fan speed schedule | `Condenser_Fan_Control/SpeedSchedule` *(example)* | `cond_fan_bus` *(example)* | `CFAN_Pdisch_BP`, `CFAN_Speed_TBL` |
| Start inhibit | `Condenser_Fan_Control/StartInhibit` *(example)* | `cond_fan_bus` | `CFAN_Start_Pmin`, `CFAN_Start_Tmin` |
| Reverse / protection | `Condenser_Fan_Control/ReverseLogic` *(example)* | `cond_fan_bus` | `CFAN_Rev_Phi_1..3`, `CFAN_Rev_Debounce` |

---

## Key Calibrations

| Parameter | Description | Units | Default |
|-----------|-------------|-------|---------|
| `CFAN_Start_Pmin` | Min discharge pressure to allow fan start | kPa | ~193 |
| `CFAN_Start_Tmin` | Min ambient temperature to allow fan start | °C | 0 |
| `CFAN_Speed_Min` | Minimum commanded fan speed | % | 35 |
| `CFAN_Speed_Max` | Maximum commanded fan speed | % | 90 |
| `CFAN_Rev_Phi_1` | Reverse threshold (15-min debounce) | kPa | 2103 |
| `CFAN_Rev_Phi_2` | Reverse-and-record threshold (15-min) | kPa | 2413 |
| `CFAN_Rev_Phi_3` | Immediate reverse / protect threshold | kPa | 2799 |
| `HP_Trip` | High discharge pressure trip | kPa | 2799 |
| `LP_Trip` | Low suction pressure trip | kPa | 34.5 |

*(Fan speed vs. discharge pressure breakpoints — example curve: 193 kPa → 35 %, 1034 kPa → 35 %,
1724 kPa → 90 %, 2827 kPa → 90 %.)*

---

## Failure Modes

| Fault | Effect | System response |
|-------|--------|-----------------|
| Discharge pressure sensor fault | Loss of pressure feedback for scheduling | Command safe default fan speed; raise diagnostic |
| High-side pressure fault | Sustained over-pressure | Reverse per tiered thresholds; trip at HP limit |
| Fan actuator failure | No / incorrect airflow | Loss of heat rejection; compressor may be limited/disabled |
| Communication fault (datalink) | Unknown fan/pressure state | Fail-safe default; annunciate |

## Test Cases

!!! example "TC-01 — Start inhibit at cold/low pressure"
    **Given** ambient ≤ 0 °C **or** discharge ≤ 193 kPa · **When** compressor enabled ·
    **Then** fan command = 0 % (no start).

!!! example "TC-02 — Speed schedule ramp"
    **Given** fan running · **When** discharge pressure rises from ~1034 kPa toward ~1724 kPa ·
    **Then** fan command ramps from 35 % toward 90 %.

!!! example "TC-03 — Sustained high-pressure reverse"
    **Given** discharge ≥ 2103 kPa held for 15 min · **Then** fan reverses for 1 min, then
    returns to forward if pressure has recovered.

!!! example "TC-04 — Hard protection trip"
    **Given** discharge ≥ 2799 kPa **or** suction ≤ 34.5 kPa · **Then** protection trip is
    raised and logged.

---

*Source values consolidated from the internal HVAC control system reference materials. Confirm
each number against the current released calibration before using for validation.*
