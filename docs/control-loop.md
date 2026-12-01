# Control Loop

> Conceptual and unvalidated.

## Primary loop

```
Measure Impedance
      ↓
Build / Update Tissue Model
      ↓
Calculate Phase Delays and Amplitudes
      ↓
Deliver Ultrasound Pulse
      ↓
Detect Cavitation
      ↓
Receive Echoes
      ↓
Update Model
      ↓
Next Pulse
```

## Key insight

Rather than asking *"where do we think the tumor is?"*, ask *"where is cavitation actually occurring?"* Fire a low-power pulse, listen, estimate where cavitation is forming, adjust phases, fire again. The tissue reports whether focusing is correct, so the system does not depend on a perfect tissue model.

The cavitation signal can act as both a **calibration signal** and a **guidance beacon**.

## Secondary feedback rules

| Observation | Response |
|---|---|
| Cavitation drifts from target | Shift phase, adjust power, re-focus |
| Impedance changes | Recalculate tissue map |
| Temperature rises too quickly | Back off power |
| Echoes indicate tissue structure has collapsed | Update target geometry |

## Software-defined acoustic probe

Instead of asking "where should I point the beam?", the controller asks: *given all measurements, what phase and amplitude should every element use for the next pulse?* This resembles a miniature phased-array radar.

## Concerns to analyze

- **Localization accuracy.** Can cavitation position be reconstructed well enough from receiver data?
- **Latency and stability.** Delay between measurement and correction, plus model error, could destabilize the loop.
- **Feedback interference.** A dense bubble cloud can scatter, shield, or mask the signals the receivers are trying to hear. The actuator and the sensor channel may interfere.
- **Changing medium.** Bubbles, liquefied tissue, and fluid motion change the acoustic properties the model assumes.
- **Safety limits.** Thermal dose and pressure limits need to be enforced independent of the adaptive logic.

See [research-questions.md](research-questions.md).
