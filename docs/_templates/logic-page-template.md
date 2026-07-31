# <CONTROL NAME> Control

<!--
  HOW TO USE THIS TEMPLATE
  1. Copy this file into the docs/logic/ folder.
  2. Rename it, e.g. cab-blower-control.md
  3. Replace every <PLACEHOLDER> with real content.
  4. Add a line for the new page in mkdocs.yml under "nav:".
  5. Save/commit -> the site rebuilds itself.
  Tip: paste this whole file into GitHub Copilot / Microsoft Copilot along with the
  Simulink export and ask it to fill in the sections. Then YOU verify every number.
-->

!!! abstract "Purpose"
    <One or two sentences: what this control does and why it exists.>

---

## Inputs

| Signal | Description | Typical source |
|--------|-------------|----------------|
| <input 1> | <description> | <sensor / bus> |
| <input 2> | <description> | <sensor / bus> |

## Outputs

| Signal | Description |
|--------|-------------|
| <output 1> | <description> |
| <output 2> | <description> |

---

## Logic Overview (plain English)

<Walk through the control sequence step by step, the way you'd explain it to a new engineer.>

1. <Step 1>
2. <Step 2>
3. <Step 3>

---

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> Off
    Off --> Normal: <enable condition>
    Normal --> Protection: <protection condition>
    Protection --> Normal: <recovery condition>
    Normal --> Fault: <fault condition>
    Fault --> Off: <reset condition>
```

---

## Engineering Rationale (why these numbers)

- **<threshold / hysteresis>** — <why it was chosen>
- **<protection limit>** — <what it protects and why>

---

## Simulink Mapping

| Documentation section | Simulink subsystem | Signal bus | Calibration(s) |
|-----------------------|--------------------|------------|----------------|
| <section> | `<subsystem path>` | `<bus name>` | `<cal names>` |

---

## Key Calibrations

| Parameter | Description | Units | Default |
|-----------|-------------|-------|---------|
| `<PARAM>` | <description> | <units> | <value> |

---

## Failure Modes

| Fault | Effect | System response |
|-------|--------|-----------------|
| <sensor failure> | <effect> | <response> |
| <actuator failure> | <effect> | <response> |
| <communication fault> | <effect> | <response> |

## Test Cases

!!! example "TC-01 — <name>"
    **Given** <precondition> · **When** <action> · **Then** <expected behavior>.
