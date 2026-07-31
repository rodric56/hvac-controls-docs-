# How to use this site

## The one-minute version

1. Use the **left menu** to pick a control (e.g., Condenser Fan Control).
2. Read **Purpose** and **Logic Overview** — that's usually enough to get the idea.
3. Look at the **State Diagram** to see how the control moves between modes.
4. Check **Key Calibrations** if you need actual threshold values.
5. Use the **search box** (top-right) to jump straight to a signal name or term.

## How every page is organized

Every control page follows the exact same template, so once you learn one page, you know
them all:

| Section | Answers the question |
|---------|----------------------|
| Purpose | What does this control do? |
| Inputs / Outputs | What signals go in and out? |
| Logic Overview | What is the control actually doing, step by step? |
| State Diagram | How does it move between startup / normal / fault? |
| Engineering Rationale | Why were these numbers chosen? |
| Simulink Mapping | Where is this in the model? |
| Key Calibrations | What can be tuned, and what are the defaults? |
| Failure Modes | What happens when a sensor/actuator fails? |
| Test Cases | How do I validate it? |

## The colored boxes

!!! note
    Extra context or a helpful reference.

!!! warning
    A protection limit or safety-relevant behavior — read carefully.

!!! example
    A concrete scenario showing the logic in action.
