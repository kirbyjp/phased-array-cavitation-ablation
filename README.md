# Phased-Array Cavitation Ablation

### A Closed-Loop, Distributed Interstitial Architecture for Cavitation-Based Tissue Destruction

> **Status: conceptual brainstorm. Unvalidated. Not medical advice.**
> Nothing in this repository has been built, simulated, tested, or reviewed by clinicians or domain experts. Statements about prior art and physical parameters are written from general knowledge and have **not** yet been checked against the literature (see [`docs/prior-art.md`](docs/prior-art.md)). This project is not affiliated with any company or research group, including those associated with histotripsy.

---

## Abstract

Most tissue-destruction therapies follow a fixed sequence: **estimate the target, treat, verify afterward.** This project explores a different philosophy: a treatment system that **continuously measures what the tissue is doing while it treats it, and adapts.**

We describe a two-layer concept.

**1. The architecture (the philosophy).**
A closed-loop interstitial treatment architecture in which distributed probes act as both sensors and actuators, continuously localizing and controlling tissue disruption, rather than executing a fixed plan and verifying later.

**2. The reference concept (the testable proposal).**
A network of needle-scale ultrasound probes placed in or around a target region. Each probe combines micro-transducer elements (e.g., PMUT/CMUT), receive channels, impedance electrodes, temperature sensing, and a cavitation hydrophone. The probes destroy tissue mechanically through cavitation and use that same cavitation as the feedback signal ("beacon") that steers the next pulse. The control philosophy is analogous to adaptive optics in astronomy: measure the distortion, correct the wavefront, measure again.

The architecture is the idea. The reference concept is one implementation, chosen to give the community something concrete to critique, simulate, or build.

**The central open question:** can cavitation be localized accurately enough, and quickly enough, to serve as the primary steering signal in a stable feedback loop, using elements small enough to fit in a needle?

### Likely Contribution

> The novelty, if any exists after literature review, is expected to arise from the control architecture and sensor-fusion strategy rather than from any individual component technology.

The components (micro-machined transducers, impedance sensing, passive cavitation detection, phased-array beamforming) each have existing research or clinical lineages. What this project proposes to examine is how they are combined: distributed interstitial probes that are both sensors and actuators, closed around a loop in which cavitation is the feedback signal. Sensor inputs may be evaluated according to estimated reliability, signal quality, treatment stage, and consistency with other observations. Adaptive sensor weighting is an established sensor-fusion technique; the research question is whether such methods improve control of a closed-loop interstitial cavitation system. The weighting mechanism itself should be considered part of the control architecture rather than a fixed property of any individual sensor.

---

## Motivation

External focused-ultrasound approaches (such as histotripsy) must project very high pressures through skin, fat, muscle, and other tissue to reach a deep target. That requires large apertures and has to contend with aberration along the path.

Interstitial tools (RF, microwave, laser, cryoablation, ultrasonic aspirators) already put the instrument next to or inside the target, but, as generally understood, they have limits this concept might address:

- **Heat-sink effects** near large vessels for thermal methods.
- **Limited zone shaping**, with roughly ellipsoidal ablation zones and overlapping placements.
- **Limited real-time feedback** on what is actually being destroyed.
- **Collateral thermal injury** to adjacent structures.

The hypothesis: *a distributed, sensor-fused, interstitial cavitation system might offer better zone control and verification in some niche.* It does not need to beat every existing technology, only to do something better somewhere.

---

## Reference Concept

### Hardware

```
          Needle Array

        N1      N2

      N3   TARGET   N4

        N5      N6
```

Each needle contains:

- Ultrasound transmit elements (micro-transducer array)
- Ultrasound receive elements
- Electrical impedance electrodes
- Temperature sensor
- Cavitation microphone / hydrophone

Illustrative first-generation target (not optimized, not validated):

| Parameter | Sketch value |
|---|---|
| Needle diameter | 1-2 mm |
| Micro-transducer count per needle | 16-128 |
| Integrated impedance sensing | Yes |
| Receive mode | Yes |
| Controller | Real-time feedback |

### Control Loop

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

**Key insight:** instead of asking *"where do we think the tumor is?"*, ask *"where is cavitation actually occurring?"* The cavitation signal becomes a guidance beacon, and the tissue itself reports whether the focus is correct.

See [`docs/control-loop.md`](docs/control-loop.md) for secondary feedback rules.

---

## Two Operating Modes

1. **Local cavitation:** cavitation forms at or near the probe surface. Simple, and the mission becomes "put a smart destruction tool inside the target." But it destroys only a thin shell around the probe, risks eroding the probe itself, and is vulnerable to shielding.
2. **Focal (remote) cavitation:** multiple probes converge on a focus some distance from any one needle, acting as a distributed (sparse) aperture. This is where steering and closed-loop control matter most, but it brings grating lobes and requires precise knowledge of each probe's position.

The closed-loop idea applies to both. See [`docs/local-vs-focal-modes.md`](docs/local-vs-focal-modes.md).

---

## Core vs. Extensions

**Core (what this project would defend):**
- Distributed interstitial probes acting as sensors *and* actuators
- Cavitation as both destruction mechanism and feedback signal
- Continuous model update between pulses
- Impedance and acoustic data fused into the tissue model

**Extensions (what this project would explore):**
- Aspiration of liquefied material (locate, fragment, aspirate, verify)
- Tissue sampling
- Multi-focus and moving-focus "painting" of a volume
- Scaling the architecture across lesion sizes

See [`docs/extensions.md`](docs/extensions.md).

---

## Research Questions

Known difficulties are framed as testable questions rather than verdicts. The headline ones:

1. Can cavitation location be reconstructed accurately enough, in real time, to be the primary steering signal?
2. Can needle-scale elements deliver enough pressure to cross the cavitation threshold where needed?
3. Can a distributed array create useful cavitation patterns and shape zones better than existing methods?
4. Is the feedback loop stable at achievable latency?
5. Can a probe survive near-field cavitation?

The full list of 12 is in [`docs/research-questions.md`](docs/research-questions.md).

---

## Documentation

| Document | Contents |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Two-layer framing, components, design tradeoffs |
| [`docs/control-loop.md`](docs/control-loop.md) | The loop, secondary feedback rules, stability concerns |
| [`docs/adaptive-optics-analogy.md`](docs/adaptive-optics-analogy.md) | The astronomy analogy and where it breaks down |
| [`docs/local-vs-focal-modes.md`](docs/local-vs-focal-modes.md) | Two operating modes compared |
| [`docs/research-questions.md`](docs/research-questions.md) | Testable questions |
| [`docs/prior-art.md`](docs/prior-art.md) | Preliminary, unverified prior-art map |
| [`docs/extensions.md`](docs/extensions.md) | Aspiration, sampling, multi-focus painting |
| [`simulation/`](simulation/) | Placeholder for a future toy control-loop model |

## Possible Roadmap

1. Prior-art literature pass to ground and correct the table.
2. Toy control-loop simulation: does cavitation-based steering converge in a simplified medium?
3. Sparse-aperture analysis: grating lobes and position-error sensitivity.
4. Pressure-budget estimate: can needle-scale arrays plausibly reach threshold?
5. Expert review from biomedical ultrasound and interventional radiology perspectives.

## Contributing

Critique is the most valuable contribution. Corrections to the prior-art table, pointers to relevant papers, and challenges to the physics are all welcome (open an issue or pull request). Please keep the status label honest: if something is unverified, say so.

## Disclaimer

This is a conceptual exploration for discussion only. It is not a medical device design, not clinical guidance, and not validated in any way. It must not be used to guide any treatment or experimentation on people or animals.
