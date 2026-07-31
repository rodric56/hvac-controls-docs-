# HVAC Control Logic Documentation

Welcome. This site translates the Caterpillar HVAC **Simulink control library** into plain
engineering language, so any engineer can understand *what* a control does, *why* it exists,
and *how* it behaves — **without opening Simulink**.

!!! tip "Who this is for"
    Mechanical engineers · System engineers · Test engineers · New team members ·
    Product validation teams.

## What you'll find here

Each HVAC control bus / library sub-section has its own page, structured the same way every
time so you always know where to look:

- **Purpose** — what the control does, in one or two sentences
- **Inputs / Outputs** — the signals that go in and come out
- **Logic Overview** — a plain-English walkthrough of the control sequence
- **State Diagram** — a picture of startup, normal, protection, and fault modes
- **Engineering Rationale** — *why* the thresholds and hysteresis values were chosen
- **Simulink Mapping** — which subsystem, bus, and calibration each section maps back to
- **Key Calibrations** — the tunable parameters, with units and defaults
- **Failure Modes** — sensor, pressure, communication, and actuator faults
- **Test Cases** — expected behavior for validation

## Rollout status

| Phase | Sub-section | Status |
|------:|-------------|--------|
| 1 | Condenser Fan Control | 🟢 Example complete |
| 2 | Electric Resistive Heater Control | ⚪ Draft stub |
| 3 | Auto Temperature Control | ⚪ Draft stub |
| 4 | Cab Blower Control | ⚪ Draft stub |
| 5 | Cab Air Quality | ⚪ Draft stub |
| 6 | Cab Waste Heat Control | ⚪ Draft stub |
| 7 | Compressor Control | ⚪ Draft stub |
| 8 | Operator Controls | ⚪ Draft stub |

> **New to this site?** Read [How to use this site](how-to-read.md) first, then jump into
> [Condenser Fan Control](logic/condenser-fan-control.md) to see the target quality bar.
