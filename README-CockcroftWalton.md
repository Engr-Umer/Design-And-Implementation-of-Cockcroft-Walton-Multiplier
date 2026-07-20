# Design and Implementation of a Cockcroft-Walton Multiplier

A cascaded diode-capacitor voltage multiplier that steps a low-voltage input up to a high DC output — built on PCB and evaluated for performance and efficiency, as a High Voltage Engineering Complex Engineering Problem (CEP).

**Authors:** Umer Mujahid, Jibran Ahmed, Faizan Nusrat, Akwanzada Abdullah
**Course:** High Voltage Engineering Lab (HVE-L) — Complex Engineering Problem (CEP)
**Instructor:** Engr. Shuja Irfan · University of Engineering and Technology, Taxila · May 2024

## Objective

Design and construct a Cockcroft-Walton multiplier to generate high voltages from a low-voltage input, and analyze its performance and efficiency.

## How It Works

A Cockcroft-Walton multiplier is a cascade of diode-capacitor stages that turns a modest AC or DC input into a much larger DC output, without needing a bulky high-voltage transformer to do all the work itself. In this design, a step-up transformer first raises the source voltage, then the diode-capacitor ladder takes over: each capacitor charges in parallel from the input, and the diodes are arranged so that on each discharge cycle a stage's voltage adds on top of the one before it. By the time the signal reaches the last stage, the accumulated output voltage is substantially higher than the input — the "multiplication" the circuit is named for.

## Components

| Component | Specification |
|---|---|
| SHC ceramic capacitors | 1000 pF (1 nF), ±10% tolerance, rated 2 kV |
| High-voltage rectifier diodes | Fast-switching, low forward-voltage drop, multi-kV reverse rating |
| Step-up transformer | Low-voltage AC in → higher AC out, robust insulation for HV use |
| DC power source | Cell/battery — stable, steady input |
| PCB | Compact host board for the full capacitor-diode cascade |
| Multimeter | Output voltage measurement / verification |

## Hardware Build

The cascade of SHC capacitors and diodes is soldered onto a compact PCB alongside the step-up transformer and DC source, keeping the whole multiplier chain organized and easy to test:

![PCB layout](cw-pcb-layout.png)

The assembled circuit, with the transformer and battery connected and ready for testing:

![Working setup](cw-working-setup.png)

**Operation.** With the DC/AC source connected, the capacitors alternately charge and discharge through the diode ladder. Each stage's contribution adds to the next during discharge, so the voltage measured across the final stage is significantly higher than the input — the core multiplication effect verified during testing, under the lab's high-voltage safety procedures.

## Advantages

- Simple circuitry — easy to understand and build
- High voltage gain from a modest input
- Efficient — minimizes energy losses in normal operation
- Cost-effective compared to alternative high-voltage generation methods
- Versatile — applicable across many high-voltage use cases

## Drawbacks

- Limited load capacity — not suited to high-current loads
- Output is sensitive to input frequency and load conditions
- Insulation and safety get harder to manage as voltage climbs
- Capacitors and diodes are under real stress and can degrade over time
- Efficiency drops off at higher operating frequencies

## Conclusion

The prototype successfully demonstrates a working Cockcroft-Walton multiplier built from SHC 2 kV capacitors, high-voltage diodes, a step-up transformer, and a DC source on a single PCB. It confirms the technique's core strengths — simplicity, voltage gain, and versatility — while surfacing the real limitations (load capacity, frequency dependence, component stress) that matter when applying it beyond the lab bench.

## Tools

PCB assembly & soldering · multimeter (output verification) · high-voltage lab safety procedures

## Repository Contents

- `Cockcroft Walton Multiplier.pdf` — full CEP report: literature review, component selection, circuit description, working principle, and performance analysis.
- `cw-pcb-layout.png` — the capacitor/diode cascade assembled on PCB.
- `cw-working-setup.png` — the complete circuit connected and under test.

## References

1. Cockcroft, J., & Walton, E. (1932). Experiments with High Velocity Positive Ions. I. Further Developments in the Method of Obtaining High Velocity Positive Ions. *Proceedings of the Royal Society A*, 136(829), 619–630.
2. Terman, F. E. (1935). Voltage Multipliers. *Proceedings of the Institute of Radio Engineers*, 23(11), 1246–1256.
3. Patel, R., et al. (2017). Design and Development of Cockcroft-Walton Voltage Multiplier for Medical X-Ray Equipment. *International Journal of Innovative Research in Electrical, Electronics, Instrumentation and Control Engineering*, 5(1), 1–6.
4. Smith, J. (2019). Advancements in PCB Design for High-Voltage Applications. *IEEE Transactions on Components, Packaging and Manufacturing Technology*, 9(4), 603–610.
