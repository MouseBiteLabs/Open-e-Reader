# AGB-PEC-01

This is the circuit board that was taken from an American e-Reader.

## Bill of Materials (BOM)

| Reference Designator | Value          | Footprint                        | Description                   |
| -------------------- | -------------- | -------------------------------- | ----------------------------- |
| C1                   | 330 uF         | 8mm x 6.9mm                      | Capacitor (ALEL)              |
| C2                   | 1000 uF        | 8mm x 6.9mm                      | Capacitor (ALEL)              |
| C3                   | Unpopulated    | 0402                             | Capacitor (MLCC)              |
| C4-C11               | 0.18uF (approx)| 0402                             | Capacitor (MLCC)              |
| C12                  | 1 uF           | 0603                             | Capacitor (MLCC)              |
| C13                  | 15 uF          | 0603                             | Capacitor (MLCC)              |
| C14                  | 10 uF          | 0805                             | Capacitor (MLCC)              |
| C15                  | Unpopulated    | 0805                             | Capacitor (MLCC)              |
| D1                   | ?              | SC-82                            | Diode Array                   |
| D2                   | ?              | SOD-123                          | Diode                         |
| J1                   | 23-pin FFC     | 23-pin FFC                       | 23-pin FFC                    |
| JP1, JP3, JP5        | SHORT          | 0402                             | Jumper                        |
| JP2, JP4             | OPEN           | 0402                             | Jumper                        |
| Q1                   | NMOS           | SOT-89-3                         | Transistor (NFET)             |
| Q2                   | SSM6L05FU      | SOT-363                          | Dual Transistors (NFET, PFET) |
| Q3                   | Unpopulated    | SOT-23                           | Transistor (PFET?)            |
| R1, R2               | 10             | 0402                             | Resistor                      |
| R3                   | 22             | 0402                             | Resistor                      |
| R4                   | 10k            | 0402                             | Resistor                      |
| R5                   | 47k            | 0402                             | Resistor                      |
| R6-R10               | 100k           | 0402                             | Resistor                      |
| R11-R13              | Unpopulated    | 0402                             | Resistor                      |
| U1                   | MX23L3206-12B  | TSOP-II-44                       | Mask ROM                      |
| U2                   | 39VF512        | TSOP-I-32 (12.4m x 8mm)          | Flash Memory (512K)           |
| U3                   | Y39            | LQFP-100                         | e-Reader PGA                  |
| U4                   | NCP500         | SOT-23-5                         | LDO                           |

### Notes about BOM

- Ceramic capacitor values were measured with a Fluke multimeter in capacitance mode. C4-C11 ranged in values between 0.16 uF and 0.19 uF, so I assumed they were all chosen as a standard value of 0.18 uF. They are decoupling capacitors, so the value probably does not need to be too precise.
- C3, C15, and R11-R13 are all unpopulated, so values are unavailable.
- Q3 is unpopulated, but is assumed to have been a PMOS FET based on the schematic.
- Markings on D1 point to ISS391, however the datasheet shows opposite polarity to the part that is populated on the board.
