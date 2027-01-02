# Four-switch buck-boost converter
 
A non-inverting DC-DC converter with an adjustable output above or below its input, built around the Analog Devices LT8390 and designed in Altium Designer.
 
> **Status: preliminary.** The schematic is in progress. Nothing has been simulated, built or measured yet.
 
## Target specifications
 
| Parameter | Target |
|---|---|
| Input voltage | 5-12 V DC |
| Output voltage | 3-15 V DC, adjustable |
| Output current | Smaller of 1 A and 10 W / Vout |
| Output power | 10 W maximum |
| Switching frequency | 300 kHz |
| Efficiency (9 V in, 12 V out, 0.5 A) | at least 85% |
| Output ripple | under 100 mV peak-to-peak, 20 MHz bandwidth |
| Load step (proposed) | 25-75% of rated current at 1 A/us: within 5%, recovers to 2% in under 500 us |
| Component temperature (proposed) | case at most 85 C at 25 C ambient, full load, 30 minutes |
 
## Design summary
 
- Power stage: 4 x SiSA88DN N-channel MOSFETs, 15 uH inductor, 12 mOhm inductor sense resistor
- Output voltage: Vout = 1.00 V x (1 + 100k / (6.98k + RV1)), about 2.76 to 15.3 V
- Output current limit: about 1 A (0.1 Ohm shunt)
- Undervoltage lockout: on near 4.6 V, off near 4.3 V
 
## Known limitations
 
- The 10 W limit is not enforced by hardware above 10 V output.
- No reverse input polarity protection.
- Compensation (27k, 4.7 nF, 100 pF) is an untuned starting point.
 
## Open items
- [ ] LTspice simulation
- [ ] Verify footprints, lay out PCB, run DRC
- [ ] Order and bench test
 
## First power-up (hardware)
 
Start from a bench supply at 5 V with a 100-200 mA current limit, no load, and RV1 at 50k (lowest output). Check INTVCC (about 5 V) and VOUT before raising the limit.
