Preliminary Datasheet
Subject to change without notice

[logo: Wolfspeed.]

HAB900C33LM4
3300 V, 900 A, Silicon Carbide, Half-Bridge Module

V<sub>DS</sub> 3300 V
R<sub>DS(0n)</sub>

2 m�

<figure type="DIAGRAM">DC+
G1
S1
AC
NTC
G2
S2
-t°
DC-</figure>

Typical Applications

* Solar & Wind-Power Infrastructure

* Grid-Scale Energy Storage

* Rail Traction

* Heavy-Duty E-Mobility: Transportation and Mining
* Marine and Aerospace Propulsion

System Benefits

* Increased System Efficiency due to Low Switching &
Conduction Losses of SiC

* Improved Power Cycling Capabilities for Increased
System Lifetime

* Enhanced Durability and Reduced System Cost

* Enables Two-level Conversion for 2000 V or Greater
DC Systems

Maximum Parameters (Verified by Design)

<table><tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr><tr><td>Drain-Source Voltage</td><td>V<sub>DS</sub></td><td></td><td></td><td>3300</td><td rowspan="3">V</td><td></td><td></td></tr><tr><td>Voltage, Gate-Source Maximum Value</td><td>V<sub>GS(max)</sub></td><td>-10</td><td></td><td>23</td><td>Transient</td><td rowspan="2">Note 1 Fig. 16</td></tr><tr><td>Gate-Source Voltage, Recommended</td><td>V<sub>GS(op)</sub></td><td></td><td>-5/+18</td><td></td><td>Static</td></tr><tr><td rowspan="2">DC Continuous Drain Current</td><td rowspan="2">I<sub>D</sub></td><td></td><td></td><td>1200</td><td rowspan="4">A</td><td>V<sub>GS</sub> = 18 V, T<sub>C</sub> = 25 °C, T<sub>vJ</sub> ≤ 175 °C</td><td rowspan="4">Notes 2, 3, 4 Fig. 11</td></tr><tr><td></td><td>908</td><td></td><td>V<sub>GS</sub> = 18 V, T<sub>C</sub> = 90 °C, T<sub>vJ</sub> ≤ 175 °C</td></tr><tr><td>DC Source-Drain Current (Body Diode)</td><td>I<sub>SD(BD)</sub></td><td></td><td>876</td><td></td><td>V<sub>GS</sub> = -5 V, T<sub>C</sub> = 90 °C, T<sub>vJ</sub> ≤ 175 °C</td></tr><tr><td>Pulsed Drain-Source Current</td><td>I<sub>DM</sub></td><td></td><td></td><td>3600</td><td>t<sub>Pmax</sub> limited by T<sub>vJmax</sub> V<sub>GS</sub> = 18 V, T<sub>C</sub> = 25 °C</td></tr><tr><td>Power Dissipation</td><td>P<sub>D</sub></td><td></td><td>7282</td><td></td><td>W</td><td>T<sub>C</sub> = 25 °C, T<sub>vJ</sub> ≤ 175 °C</td><td>Note 5 Fig. 12</td></tr><tr><td>Virtual Junction Temperature</td><td>T<sub>vJ(op)</sub></td><td>-55</td><td></td><td>175</td><td>°C</td><td></td><td></td></tr></table>

Note (1): Recommended turn-on gate voltage is 18 V with ±5 % regulation tolerance
Note (2): Current limit at T<sub>C</sub> = 25 °C imposed by package

Note (3): Typical current limit calculated by I<sub>D(max)</sub> = √(PD/R<sub>D</sub>S<sub>(typ)</sub>(T<sub>vJ(max)</sub>,I<sub>D(max)</sub>))

Note (4): Verified by design

Note (5): P<sub>D</sub> = (T<sub>vJ</sub> - T<sub>c</sub>)/R<sub>TH(JC,typ)</sub>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice..

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 2]

MOSFET Characteristics (Per Position) (T<sub>v,</sub> = 25 °C Unless Otherwise Specified)

<table><tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr><tr><td>Drain-Source Breakdown Voltage</td><td>V<sub>(BR)DSS</sub></td><td>3300</td><td></td><td></td><td rowspan="3">V</td><td>V<sub>GS</sub> = 0 V, T<sub>vJ</sub> = -55 °C</td><td></td></tr><tr><td rowspan="2">Gate Threshold Voltage</td><td rowspan="2">V<sub>GS(th)</sub></td><td>2.6</td><td>3.5</td><td>4.4</td><td>V<sub>DS</sub> = V<sub>GS</sub>, I<sub>D</sub> = 530 mA</td><td></td></tr><tr><td></td><td>2.6</td><td></td><td>V<sub>DS</sub> = V<sub>GS</sub>, I<sub>D</sub> = 530 mA, T<sub>vJ</sub> = 175 °C</td><td></td></tr><tr><td>Zero Gate Voltage Drain Current</td><td>I<sub>DSS</sub></td><td></td><td>20</td><td>400</td><td>µA</td><td>V<sub>GS</sub> = 0 V, V<sub>DS</sub> = 3300 V</td><td></td></tr><tr><td>Gate-Source Leakage Current</td><td>I<sub>GSS</sub></td><td></td><td>200</td><td>5000</td><td>nA</td><td>V<sub>GS</sub> = 18 V, V<sub>DS</sub> = 0 V</td><td></td></tr><tr><td rowspan="2">Drain-Source On-State Resistance (Devices Only)</td><td rowspan="2">R<sub>DS(on)</sub></td><td></td><td>2.0</td><td>2.6</td><td rowspan="2">m�</td><td>V<sub>GS</sub> = 18 V, I<sub>D</sub> = 900 A</td><td rowspan="2">Fig. 2 Fig. 3</td></tr><tr><td></td><td>5.0</td><td></td><td>V<sub>GS</sub> = 18 V, I<sub>D</sub> = 900 A, T<sub>vJ</sub> = 175 °C</td></tr><tr><td rowspan="2">Transconductance</td><td rowspan="2">gfs</td><td></td><td>617</td><td></td><td rowspan="2">S</td><td>V<sub>DS</sub> = 20 V, I<sub>DS</sub> = 900 A</td><td rowspan="2">Fig. 4</td></tr><tr><td></td><td>619</td><td></td><td>V<sub>DS</sub> = 20 V, I<sub>DS</sub> = 900 A, T<sub>vJ</sub> = 175 °C</td></tr><tr><td>Internal Gate Resistance</td><td>RG<sub>(int)</sub></td><td></td><td>0.5</td><td></td><td>�</td><td>f = 100 kHz</td><td></td></tr><tr><td>Input Capacitance</td><td>C<sub>iss</sub></td><td></td><td>159.9</td><td></td><td rowspan="2">nF</td><td rowspan="3">V<sub>GS</sub> = 0 V, V<sub>DS</sub> = 1800 V, V<sub>AC</sub> = 25 mV, f = 100 kHz</td><td rowspan="3">Fig. 9</td></tr><tr><td>Output Capacitance</td><td>CO<sub>SS</sub></td><td></td><td>2.4</td><td></td></tr><tr><td>Reverse Transfer Capacitance</td><td>C<sub>rss</sub></td><td></td><td>6.7</td><td></td><td>pF</td></tr><tr><td>FET Thermal Resistance, Junction to Heatsink</td><td>R<sub>th</sub> JHS</td><td></td><td>0.021</td><td></td><td>°C/W</td><td></td><td></td></tr></table>

Diode Characteristics (Per Position) (T<sub>v,</sub> = 25 °C Unless Otherwise Specified)

<table><tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr><tr><td rowspan="2">Body Diode Forward Voltage</td><td rowspan="2">V<sub>SD</sub></td><td></td><td>5.7</td><td></td><td rowspan="2">V</td><td>V<sub>GS</sub> = -5 V, I<sub>SD</sub> = 900 A</td><td rowspan="2">Fig. 7</td></tr><tr><td></td><td>4.7</td><td></td><td>V<sub>GS</sub> = -5 V, I<sub>SD</sub> = 900 A, T<sub>vJ</sub> = 175 °C</td></tr></table>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 3]

Module Physical Characteristics

<table><tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td></tr><tr><td>Package Resistance</td><td>R<sub>pkg</sub></td><td></td><td>0.19</td><td></td><td>m�</td><td>T<sub>C</sub> = 25 °C, Note 6</td></tr><tr><td>Stray Inductance</td><td>LS<sub>tra</sub>y</td><td></td><td>9.5</td><td></td><td>nH</td><td>Between DC+ and DC-, f = 10 MHz</td></tr><tr><td>Storage Temperature</td><td>T<sub>Stg</sub></td><td>-55</td><td></td><td>150</td><td>°C</td><td></td></tr><tr><td>Weight</td><td>W</td><td></td><td>745</td><td></td><td>g</td><td></td></tr><tr><td rowspan="3">Mounting Torque</td><td rowspan="3">M<sub>S</sub></td><td>3.5</td><td>4.5</td><td>5.5</td><td rowspan="3">N-m</td><td>Baseplate, M6 bolts</td></tr><tr><td>8</td><td>12</td><td>16</td><td>Power Terminals, M8 bolts</td></tr><tr><td>0.5</td><td>0.7</td><td>1.3</td><td>Auxiliary Terminals, M3 bolts</td></tr><tr><td>Case Isolation Voltage</td><td>V<sub>isol</sub></td><td>6</td><td></td><td></td><td>kV</td><td>AC, 50 Hz, 1 min</td></tr><tr><td>Comparative Tracking Index</td><td>CTI</td><td>600</td><td></td><td></td><td></td><td></td></tr><tr><td rowspan="2">Clearance Distance</td><td rowspan="2"></td><td></td><td>11</td><td></td><td rowspan="4">mm</td><td>Terminal to Terminal</td></tr><tr><td></td><td>33</td><td></td><td>Terminal to Baseplate</td></tr><tr><td rowspan="2">Creepage Distance</td><td rowspan="2"></td><td></td><td>23</td><td></td><td>Terminal to Terminal</td></tr><tr><td></td><td>45</td><td></td><td>Terminal to Baseplate</td></tr></table>

Note (6): Total Effective Resistance (Per Switch Position) = MOSFET R<sub>DS(on)</sub> + Switch Position Package Resistance

Temperature Sensor (NTC) Characteristics

<table><tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Test Conditions</td></tr><tr><td>Resistance at 25 °C</td><td>R<sub>25</sub></td><td></td><td>4700</td><td></td><td>�</td><td>T<sub>NTC</sub> = 25 °C</td></tr><tr><td>Tolerance of R<sub>25</sub></td><td></td><td></td><td>±1</td><td></td><td>%</td><td></td></tr><tr><td>Beta Value for 25 °C to 85 °C</td><td>B25/80</td><td></td><td>3435</td><td></td><td>K</td><td></td></tr><tr><td>Beta Value for 0 °C to 100 °C</td><td>B0/100</td><td></td><td>3399</td><td></td><td>K</td><td></td></tr><tr><td>Tolerance of B<sub>2</sub>5/85</td><td></td><td></td><td>±1</td><td></td><td>%</td><td></td></tr><tr><td>Maximum Power Dissipation</td><td>P<sub>25</sub></td><td></td><td>50</td><td></td><td>mW</td><td>T<sub>NTC</sub> = 25°C</td></tr></table>

Steinhart & Hart Coefficients for NTC Resistance & NTC Temperature Computation (T in K)

In R = NB D
A + C
T2 + T3
R<sub>2</sub>5

T

1
= T

A<sub>1</sub> + B<sub>1</sub> In ( R R<sub>2</sub>5) + C<sub>1</sub> ln<sup>2</sup>
( R
(R<sub>2</sub>5)

+D<sub>1</sub> ln<sup>3</sup>
R
(R<sub>2</sub>5)

A

B

C

D

A<sub>1</sub>

B<sub>1</sub>

C<sub>1</sub>

D<sub>1</sub>

-1.289E+01

4.245E+03

-8.749E+04

-9.588E+06

3.354E-03

3.001E-04

5.085E-06

2.188E-07

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 4]

<figure type="CHART">Figure 1. Output Characteristics for Various Junction Temperatures
tp < 350 µs
V_GS = 18 V
-40 °C
25 °C
100 °C
125 °C
150 °C
175 °C
Drain-Source Current, I_DS (A)
Drain-Source Voltage, V_DS (V)</figure>

<figure type="CHART">Figure 2. Normalized On-State Resistance vs. Drain Current
for Various Junction Temperatures
Normalized On-resistance (p.u.)
Drain-Source Current, IDS (A)
tp < 350 µs
VGS = 18 V
175 °C
150 °C
125 °C
100 °C
25 °C
0 °C
-40 °C</figure>

<figure type="CHART">Figure 3. Normalized On-State Resistance vs. Junction Temperature
Normalized On-resistance (p.u.)
Virtual Junction Temperature, TVJ (°C)
tp < 350 µs
VGS = 18 V
IDS = 900 A</figure>

<figure type="CHART">Figure 4. Transfer Characteristic for Various Junction Temperatures
tp < 350 µs
V_DS = 20 V
Drain-Source Current, I_DS (A)
Gate-Source Voltage, V_GS (V)
175 °C
150 °C
125 °C
100 °C
25 °C
-40 °C</figure>

<figure type="CHART">Figure 5. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = 18 V
tp < 350 µs
VGS = 18 V
-40 °C
25 °C
100 °C
125 °C
150 °C
175 °C
Source-Drain Current, ISD (A)
Source-Drain Voltage, VSD (V)</figure>

<figure type="CHART">Figure 6. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = 0 V (Body Diode)
Source-Drain Current, ISD (A)
Source-Drain Voltage, VSD (V)
tp < 300 µs
VGS = 0 V
-40 °C
25 °C
100 °C
125 °C
150 °C
175 °C</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
2026

trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 5]

<figure type="CHART">Figure 7. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = -5 V (Body Diode)
Source-Drain Current, ISD (A)
Source-Drain Voltage, VSD (V)
tp < 350 µs
VGS = -5 V
175 °C
150 °C
100 °C
25 °C
-40 °C</figure>

<figure type="CHART">Figure 8. Typical Capacitances vs. Drain to Source Voltage
(0 - 200 V)
Capacitance (nF)
Drain-Source Voltage, VDS (V)
Ciss
Coss
Crss
TVJ = 25 °C
VAC = 25 mV
f = 100 kHz</figure>

<figure type="CHART">Figure 9. Typical Capacitances vs. Drain to Source Voltage
(0 - 3300V)
Capacitance (nF)
Drain-Source Voltage, VDS (V)
Ciss
Coss
Crss
TVJ = 25 °C
VAC = 25 mV
f = 100 kHz</figure>

<figure type="CHART">Figure 10. Threshold Voltage vs. Junction Temperature
Threshold Voltage, VTH (V)
Virtual Junction Temperature, TVJ (°C)
VGS = VDS
IDS = 530 mA</figure>

<figure type="CHART">Figure 11. Continuous Drain Current Derating vs. Case Temperature
Drain-Source DC Current, IDS (DC) (A)
Case Temperature, TC (°C)
Package Limit
Conditions:
TVJ ≤ 175 °C</figure>

<figure type="CHART">Figure 12. Maximum Power Dissipation Derating vs. Case Temperature
FET Power Dissipation, PD (W)
Case Temperature, TC (°C)
Conditions:
TVJ ≤ 175 °C</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ Wolfspeed, Inc. All rights Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
2026 trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 6]

<figure type="DIAGRAM">90% VGS
Gate – Source Voltage, VGS (V)
toff
td(off)
tf
Drain – Source Voltage, VDS (V)
90% IS
*dv/dtOFF
di/dtOFF*
10% VDS
Source Current, IS (A)
10% IS
EOFF = ∫ VDS x IS
*Peak rate of change for a sliding 5 ns window</figure>

<figure type="DIAGRAM">Gate – Source Voltage, V_GS (V)
10% V_GS
t_on
t_d(on)r
t_r
Source Current, I_S (A)
90% I_S
*di/dt_ON
dv/dt_ON*
Drain – Source Voltage, V_DS (V)
10% I_S
10% V_DS
E_ON = ∫ V_DS x I_S
*Peak rate of change for a sliding 5 ns window
Figure 14. Turn-on Transient Definitions</figure>

<figure type="DIAGRAM">Reverse Recovery Current, I_RR (A)
I_F
di/dt_RR
0 A
Q_RR
0 A
t_rr
t_f
t_s
I_RRM
*Peak rate of change for a sliding 5 ns window during the falling event</figure>

<figure type="CHART">Figure 16. VGS Transient Definitions
Gate - Source Voltage, VGS (V)
23 V
18 V
-5 V
-10 V
VGS-Static
VGS-Dynamic</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 7]

<figure type="DIAGRAM">1
2
3
4
5
6
7
8
9
10
11
12
13
14
15</figure>

<figure type="DIAGRAM">1,2
9
10
11
12
3,4,5
13
14
-t°
15
8
6,7</figure>

<figure type="DIAGRAM">6
1
7
2
15
14
13
12
5
4
3
8
9
10
11</figure>

<figure type="DIAGRAM">8× M3 ∓ 5 MAX
7× M8 ∓ 15 MAX
A4
A3
B3
A2
C5
3
4
5
12
11
C8
10
C7
C4
9
C6
13
8
C3
C2
14
7
B2
C1
6
15
1
2
68.96±0.75
A7
A6
C10
B5
B6
B4
C9
A5
A1
B1
0
73.24±0.30</figure>

<figure type="DIAGRAM">B
CT
AB</figure>

<table><tr><td colspan="3">DIMENSION TABLE</td></tr><tr><td>SYMBOL</td><td>DIMENSION</td><td>TOLERANCE</td></tr><tr><td>A1&gt;</td><td>2× 6.5</td><td>±1.0</td></tr><tr><td>AZ</td><td>2× 133.5</td><td>±1.0</td></tr><tr><td>AD</td><td>140</td><td>±0.75</td></tr><tr><td>(A)</td><td>144</td><td>±0.5</td></tr><tr><td>A5</td><td>2× 6.9</td><td>±0.75</td></tr><tr><td>AB</td><td>2× 92.9</td><td>±0.75</td></tr><tr><td>A7</td><td>99.8</td><td>±0.5</td></tr><tr><td>AB</td><td>4</td><td>±0.3</td></tr><tr><td>B1</td><td>2× 11</td><td>±0.5</td></tr><tr><td>[8]</td><td>2× 40.5</td><td>±0.5</td></tr><tr><td>B3</td><td>3× 133.5</td><td>±0.5</td></tr><tr><td>B4</td><td>3× 26.9</td><td>±0.5</td></tr><tr><td>B5</td><td>49.9</td><td>±0.5</td></tr><tr><td>E6&gt;</td><td>3× 72.9</td><td>±0.5</td></tr><tr><td>B7</td><td>40</td><td>±0.75</td></tr><tr><td>CD</td><td>57</td><td>±0.4</td></tr><tr><td>C2</td><td>66.5</td><td>±0.4</td></tr><tr><td>[C3&gt;</td><td>57</td><td>±0.6</td></tr><tr><td>CX</td><td>79 5</td><td>±0.4</td></tr><tr><td>CS</td><td>110.5</td><td>±0.4</td></tr><tr><td>[3]</td><td>82.3</td><td>±0.5</td></tr><tr><td>C7</td><td>101</td><td>±0.4</td></tr><tr><td>159</td><td>110.5</td><td>±0.4</td></tr><tr><td>C9</td><td>4× 8 9</td><td>±0.6</td></tr><tr><td>[C10]</td><td>4× 90 9</td><td>±0.6</td></tr><tr><td>C11&gt;</td><td>35</td><td>±0.75</td></tr></table>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet
Subject to change without notice

[logo: 8]

Supporting Links & Tools

Evaluation Tools & Support

* LTspice and PLECS Models

* SpeedFit<sup>®</sup> Design Simulator

* Technical Support Forum

Dual-Channel Gate Driver Board

* CGD12HB00D: Differential Transceiver Daughter Board Companion Tool for Differential Gate Drivers

* CGD1700HB2M-UNA: Wolfspeed Gate Driver Board

* EVAL-ADUM4146WHB1Z: Analog Devices<sup>®</sup> Gate Driver Board

* UCC21710QDWEVM-054: Texas Instruments<sup>®</sup> Gate Driver Board

Application Notes

* PRD-08407: LM Module Platform Mounting Guide

* PRD-04814: Design Options for Wolfspeed® Silicon Carbide MOSFET Gate Bias Power Supplies

* PRD-09301: Gate Driver Design for SiC Power Modules

* PRD-06379: Environmental Considerations for Power Electronics Systems

* PRD-07845: Power Module Baseplate Capacitance and Electromagnetic Compatibility

* PRD-07933: Wolfspeed Power Module Thermal Interface Material Application User Guide

* PRD-08376: Thermal Characterization Methods and Applications

* PRD-08710: Measuring Stray Inductance in Power Electronics Systems

* PRD-08911: Considerations for Current Balancing in Paralleled SiC Power Modules

* PRD-09035: Power Module RC Thermal Models User Guide

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

Preliminary Datasheet

[logo: 9]

Notes & Disclaimers

WOLFSPEED PROVIDES TECHNICAL AND RELIABILITY DATA, DESIGN RESOURCES, APPLICATION OR OTHER DESIGN
ADVICE, WEB TOOLS, AND OTHER RESOURCES "AS IS" AND WITH ALL FAULTS, AND DISCLAIMS ALL WARRANTIES,
EXPRESS AND IMPLIED, WITH RESPECT THERETO, INCLUDING WITHOUT LIMITATION ANY IMPLIED WARRANTIES
OF MERCHANTABILITY, SUITABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT OF THIRD-
PARTY INTELLECTUAL PROPERTY RIGHTS.

This document and the information contained herein are subject to change without notice. Any such change
shall be evidenced by the publication of an updated version of this document by Wolfspeed. No communication
from any employee or agent of Wolfspeed or any third party shall effect an amendment or modification of this
document. No responsibility is assumed by Wolfspeed for any infringement of patents or other rights of third
parties which may result from use of the information contained herein. No license is granted by implication or
otherwise under any patent or patent rights of Wolfspeed.

The information contained in this document (excluding examples, as well as figures or values that are labeled as
"typical") constitutes Wolfspeed's sole published specifications for the subject product. "Typical" parameters are
the average values expected by Wolfspeed in large quantities and are provided for informational purposes only.
Any examples provided herein have not been produced under conditions intended to replicate any specific end
use. Product performance can and does vary due to a number of factors.

This product has not been designed or tested for use in, and is not intended for use in, any application in which
failure of the product would reasonably be expected to cause death, personal injury, or property damage. For
purposes of (but without limiting) the foregoing, this product is not designed, intended, or authorized for use as a
critical component in equipment implanted into the human body, life-support machines, cardiac defibrillators, and
similar emergency medical equipment; air traffic control systems; or equipment used in the planning, construction,
maintenance, or operation of nuclear facilities. Notwithstanding any application-specific information, guidance,
assistance, or support that Wolfspeed may provide, the buyer of this product is solely responsible for determining
the suitability of this product for the buyer's purposes, including without limitation (1) selecting the appropriate
Wolfspeed products for the buyer's application, (2) designing, validating, and testing the buyer's application, and
(3) ensuring the buyer's application meets applicable standards and any other legal, regulatory, and safety-related
requirements.

RoHS Compliance

The levels of RoHS restricted materials in this product are below the maximum concentration values (also
referred to as the threshold limits) permitted for such substances, or are used in an exempted application, in
accordance with EU Directive 2011/65/EC (RoHS2), as implemented January 2, 2013. RoHS Declarations for this
product can be obtained from your Wolfspeed representative or from the Product Documentation sections of
www.wolfspeed.com.

REACh Compliance

REACh substances of high concern (SVHCs) information is available for this product. Since the European Chemical
Agency (ECHA) has published notice of their intent to frequently revise the SVHC listing for the foreseeable future,
please contact your Wolfspeed representative to ensure you get the most up-to-date REACh SVHC Declaration.
REACh banned substance information (REACh Article 67) is also available upon request.

Contact info:
4600 Silicon Drive
Durham, NC 27703 USA
Tel: +1.919.313.5300
www.wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed® and the Wolfstreak logo are registered trademarks and the Wolfspeed logo is a trademark of Wolfspeed, Inc.
PATENT: https://www.wolfspeed.com/legal/patents

The information in this document is subject to change without notice.

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered
trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- doc_id=parse-01mad8ahxdx78cx44mae8fqcf5 -->