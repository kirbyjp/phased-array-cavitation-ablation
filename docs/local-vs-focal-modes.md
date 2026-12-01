# Local vs. Focal Cavitation Modes

> Conceptual and unvalidated.

The concept splits into two operating modes that should be analyzed separately. The closed-loop idea applies to both.

| | Local mode | Focal (remote) mode |
|---|---|---|
| Where cavitation forms | At or near the probe surface | At a focus some distance from the probes |
| Mission | Put a smart destruction tool inside the target | Steer a focus within the target volume using multiple probes |
| Role of the loop | Control how far from the probe cavitation occurs and how it spreads | Keep the focus on target and update it as tissue changes |
| Pressure demand | Cavitation threshold must be reached at the probe | Threshold must be reached at the focus from converging beams |
| Main advantage | Simpler physics; no long acoustic path | Treats a volume without repositioning needles |
| Main risks | Thin shell of destruction; probe erosion; shielding; feedback masking | Grating lobes; need for sub-wavelength position knowledge; calibration; near-field cavitation at the needles instead of the focus |
| Closest prior art | Ultrasonic aspirators (near-field cavitation at a tip) | External histotripsy; focused ultrasound with aberration correction |

## Notes

- **Local mode is not a failure mode.** If the mission is an intelligent destruction tool inside the target, cavitation near the probe is close to the intended mechanism. But a surface-only mechanism treats a small radius, so covering a tumor volume means repositioning the probe or moving cavitation away from the surface.
- **Device erosion.** Bubble collapse near a surface damages that surface. Probes with delicate micro-transducers, electrodes, and sensors are a poor fit for the collapse zone.
- **Shielding.** A dense bubble cloud can block energy and mask receivers in both modes.
- **Collateral damage.** External focusing gives a well-defined focal zone. Interstitial approaches need another way to keep destruction from reaching adjacent vessels, ducts, and healthy tissue.
- **Hybrid operation** may be possible: local mode near the probes and focal mode deeper in the volume.
