# Research Questions

> Each known difficulty is framed as a testable question rather than a verdict. These define the research agenda.

| # | Question | Why it matters |
|---|---|---|
| 1 | Can cavitation location be reconstructed accurately enough, in real time, to be the primary steering signal? | If yes, the rest is largely engineering. |
| 2 | Can needle-scale elements deliver enough pressure to cross the cavitation threshold where needed? | Intrinsic-threshold cavitation in tissue is commonly cited as requiring very high peak negative pressure (order of tens of MPa; **verify**). Micro-machined elements are generally strong at imaging-level output. |
| 3 | Can a distributed array create useful cavitation patterns, and can zones be shaped more precisely than with existing methods? | The main potential advantage. |
| 4 | Can impedance data measurably improve targeting? | Impedance is a distinguishing input to the model. |
| 5 | Does a mechanical mechanism behave better than thermal methods near blood vessels? | Heat-sink effects are a known thermal limitation. |
| 6 | Can probe geometry be calibrated to a fraction of a wavelength? | Required for coherent focusing from a sparse aperture. |
| 7 | Is the feedback loop stable at achievable latency? | Delays and model error could destabilize control. |
| 8 | Can receivers hear the cavitation cloud while the cloud is shielding or masking them? | Actuator and feedback channel may interfere. |
| 9 | Can a probe survive near-field cavitation? | Bubble collapse erodes surfaces; probes contain delicate parts. |
| 10 | Can collateral damage to nearby vessels, ducts, and healthy tissue be bounded? | External focusing has a well-defined focal zone; this must be replaced by something. |
| 11 | Can this much function be packaged in a flexible 1-2 mm device? | Wiring, channel count, and mechanical flexibility compete for space. |
| 12 | (Extension) If aspiration is added, how is cell seeding along the needle tract controlled, and how does fluid motion affect the acoustic signals? | Safety and feedback-quality question. |

## Suggested ordering

Questions 1 and 2 are the likely go/no-go gates: if cavitation cannot be localized well enough, or needle-scale elements cannot reach threshold at all, the reference concept fails even if the broader architecture remains interesting. Questions 6-8 determine whether a closed loop is practically achievable.
