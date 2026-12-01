# Architecture

> Conceptual and unvalidated. See the status label in the [README](../README.md).

## Two layers

**Architecture (philosophy).** A treatment system that continuously measures what tissue is doing and adapts, rather than executing a fixed plan and verifying afterward. Distributed probes act as both sensors and actuators.

**Reference concept (testable proposal).** A network of needle-scale ultrasound phased-array probes that treats by cavitation and uses the same cavitation as its primary feedback signal.

The architecture should survive if components change. The reference concept gives people something concrete to critique, simulate, or build.

## Why two levels of array

A conventional phased array is one compact aperture, such as a probe on the skin. This concept has two levels:

1. **Micro-elements along or around each needle.** Each needle is itself a small phased array.
2. **Several needles arranged around the target.** Together they form a distributed (sparse) aperture.

The second level brings issues the first does not: grating lobes, and a need to know each needle's position to a fraction of a wavelength.

## Per-probe components

| Component | Role |
|---|---|
| Micro-transducer elements (e.g., PMUT/CMUT) | Transmit therapeutic pulses; possibly imaging pulses |
| Receive elements | Listen for echoes |
| Impedance electrodes | Electrical tissue measurement as a model input |
| Temperature sensor | Thermal safety and thermal-dose tracking |
| Cavitation hydrophone | Detect and help localize cavitation |

A possible first-generation sketch (illustrative only): 1-2 mm diameter, 16-128 micro-elements per needle.

## Design tradeoffs

- **Invasiveness vs. path length.** Interstitial access gives up the non-invasive character of external systems in exchange for shorter acoustic paths and closer feedback.
- **Element size vs. power.** Smaller elements steer and focus better, but each delivers less acoustic power. Cavitation thresholds in tissue are commonly cited as requiring high peak negative pressures (verify); micro-machined elements are generally strong at imaging-level output.
- **Channel count vs. complexity.** More elements allow finer control but require more wiring and computation in a 1-2 mm device.
- **Packaging vs. flexibility.** The device may need to navigate anatomy while holding many elements and sensors.
- **Local vs. focal cavitation.** See [local-vs-focal-modes.md](local-vs-focal-modes.md).

## Where the idea may be distinctive

The feedback concept alone is not new (closed-loop thermal ablation, passive cavitation mapping, and aberration correction all exist). The potentially distinctive combination is:

1. Internal, distributed geometry (probes around or inside the target).
2. Probes that are simultaneously sensors and actuators.
3. Cavitation itself as the closed-loop feedback signal.
4. Impedance sensing fused into the model.

This needs to be tested against the literature. See [prior-art.md](prior-art.md).
