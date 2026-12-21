**Preliminary Datasheet**
**Subject to change without notice**

[logo: Wolfspeed]

HAB900C33LM4
3300 V, 900 A, Silicon Carbide, Half-Bridge Module

- **V<sub>DS</sub>**: 3300 V<br>- **R<sub>DS(on)</sub>**: 2 mΩ

## Technical Features

* Fully SiC MOSFET-based for Ultra-Low Loss
* Industry-Compatible Package Footprint
* High Junction Temperature (175 °C) Operation
* Low Stray Inductance (<10 nH)
* Soft Reverse Recovery from Gen 4 Body Diode
* Sintered Die Attach and Copper Die Top System
* Low-Thermal Resistance Copper Baseplate

[image: power module with copper terminals and heatsink baseplate]

[image: circuit schematic with DC+, DC-, G1, S1, G2, S2, AC, NTC and -t° labels]

**Typical Applications**

* Solar & Wind-Power Infrastructure
* Grid-Scale Energy Storage
* Rail Traction
* Heavy-Duty E-Mobility: Transportation and Mining
* Marine and Aerospace Propulsion

**System Benefits**

* Increased System Efficiency due to Low Switching & Conduction Losses of SiC
* Improved Power Cycling Capabilities for Increased System Lifetime
* Enhanced Durability and Reduced System Cost
* Enables Two-level Conversion for 2000 V or Greater DC Systems

## Maximum Parameters (Verified by Design)

<table>
<tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr>
<tr><td>Drain-Source Voltage</td><td>V<sub>DS</sub></td><td></td><td></td><td>3300</td><td rowspan="3">V</td><td></td><td></td></tr>
<tr><td>Gate-Source Voltage, Maximum Value</td><td>V<sub>GS(max)</sub></td><td>-10</td><td></td><td>23</td><td>Transient</td><td rowspan="2">Note 1<br>Fig. 16</td></tr>
<tr><td>Gate-Source Voltage, Recommended</td><td>V<sub>GS(op)</sub></td><td></td><td>-5/+18</td><td></td><td>Static</td></tr>
<tr><td rowspan="2">DC Continuous Drain Current</td><td rowspan="2">I<sub>D</sub></td><td></td><td></td><td>1200</td><td rowspan="4">A</td><td>V<sub>GS</sub> = 18 V,  T<sub>C</sub> = 25 °C, T<sub>VJ</sub> ≤ 175 °C</td><td rowspan="4">Notes<br>2, 3, 4<br>Fig. 11</td></tr>
<tr><td></td><td>908</td><td></td><td>V<sub>GS</sub> = 18 V,  T<sub>C</sub> = 90 °C, T<sub>VJ</sub> ≤ 175 °C</td></tr>
<tr><td>DC Source-Drain Current (Body Diode)</td><td>I<sub>SD(BD)</sub></td><td></td><td>876</td><td></td><td>V<sub>GS</sub> = -5 V,  T<sub>C</sub> = 90 °C, T<sub>VJ</sub> ≤ 175 °C</td></tr>
<tr><td>Pulsed Drain-Source Current</td><td>I<sub>DM</sub></td><td></td><td></td><td>3600</td><td>t<sub>Pmax</sub> limited by T<sub>VJmax</sub><br>V<sub>GS</sub> = 18 V,  T<sub>C</sub> = 25 °C</td></tr>
<tr><td>Power Dissipation</td><td>P<sub>D</sub></td><td></td><td>7282</td><td></td><td>W</td><td>T<sub>C</sub> = 25 °C, T<sub>VJ</sub> ≤ 175 °C</td><td>Note 5<br>Fig. 12</td></tr>
<tr><td>Virtual Junction Temperature</td><td>T<sub>VJ(op)</sub></td><td>-55</td><td></td><td>175</td><td>°C</td><td></td><td></td></tr>
</table>

Note (1): Recommended turn-on gate voltage is 18 V with ±5 % regulation tolerance
Note (2): Current limit at T<sub>C</sub> = 25 °C imposed by package
Note (3): Typical current limit calculated by I<sub>D(max)</sub> = √(P<sub>D</sub>/R<sub>DS(typ)</sub>(T<sub>VJ(max)</sub>,I<sub>D(max)</sub>))
Note (4): Verified by design
Note (5): P<sub>D</sub> = (T<sub>VJ</sub> - T<sub>C</sub>)/R<sub>TH(JC,typ)</sub>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice..

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo]

2

**MOSFET Characteristics (Per Position) (T<sub>VJ</sub> = 25 °C Unless Otherwise Specified)**

<table>
<tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr>
<tr><td>Drain-Source Breakdown Voltage</td><td>V<sub>(BR)DSS</sub></td><td>3300</td><td></td><td></td><td rowspan="3">V</td><td>V<sub>GS</sub> = 0 V, T<sub>VJ</sub> = -55 °C</td><td></td></tr>
<tr><td rowspan="2">Gate Threshold Voltage</td><td rowspan="2">V<sub>GS(th)</sub></td><td>2.6</td><td>3.5</td><td>4.4</td><td>V<sub>DS</sub> = V<sub>GS</sub>, I<sub>D</sub> = 530 mA</td><td></td></tr>
<tr><td></td><td>2.6</td><td></td><td>V<sub>DS</sub> = V<sub>GS</sub>, I<sub>D</sub> = 530 mA, T<sub>VJ</sub> = 175 °C</td><td></td></tr>
<tr><td>Zero Gate Voltage Drain Current</td><td>I<sub>DSS</sub></td><td></td><td>20</td><td>400</td><td>μA</td><td>V<sub>GS</sub> = 0 V, V<sub>DS</sub> = 3300 V</td><td></td></tr>
<tr><td>Gate-Source Leakage Current</td><td>I<sub>GSS</sub></td><td></td><td>200</td><td>5000</td><td>nA</td><td>V<sub>GS</sub> = 18 V, V<sub>DS</sub> = 0 V</td><td></td></tr>
<tr><td rowspan="2">Drain-Source On-State Resistance<br>(Devices Only)</td><td rowspan="2">R<sub>DS(on)</sub></td><td></td><td>2.0</td><td>2.6</td><td rowspan="2">mΩ</td><td>V<sub>GS</sub> = 18 V, I<sub>D</sub> = 900 A</td><td rowspan="2">Fig. 2<br>Fig. 3</td></tr>
<tr><td></td><td>5.0</td><td></td><td>V<sub>GS</sub> = 18 V, I<sub>D</sub> = 900 A, T<sub>VJ</sub> = 175 °C</td></tr>
<tr><td rowspan="2">Transconductance</td><td rowspan="2">g<sub>fs</sub></td><td></td><td>617</td><td></td><td rowspan="2">S</td><td>V<sub>DS</sub> = 20 V, I<sub>DS</sub> = 900 A</td><td rowspan="2">Fig. 4</td></tr>
<tr><td></td><td>619</td><td></td><td>V<sub>DS</sub> = 20 V, I<sub>DS</sub> = 900 A, T<sub>VJ</sub> = 175 °C</td></tr>
<tr><td>Internal Gate Resistance</td><td>R<sub>G(int)</sub></td><td></td><td>0.5</td><td></td><td>Ω</td><td>f = 100 kHz</td><td></td></tr>
<tr><td>Input Capacitance</td><td>C<sub>iss</sub></td><td></td><td>159.9</td><td></td><td rowspan="2">nF</td><td rowspan="3">V<sub>GS</sub> = 0 V, V<sub>DS</sub> = 1800 V,<br>V<sub>AC</sub> = 25 mV, f = 100 kHz</td><td rowspan="3">Fig. 9</td></tr>
<tr><td>Output Capacitance</td><td>C<sub>oss</sub></td><td></td><td>2.4</td><td></td></tr>
<tr><td>Reverse Transfer Capacitance</td><td>C<sub>rss</sub></td><td></td><td>6.7</td><td></td><td>pF</td></tr>
<tr><td>FET Thermal Resistance, Junction to Heatsink</td><td>R<sub>th JHS</sub></td><td></td><td>0.021</td><td></td><td>°C/W</td><td></td><td></td></tr>
</table>

**Diode Characteristics (Per Position) (T<sub>VJ</sub> = 25 °C Unless Otherwise Specified)**

<table>
<tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td><td>Note</td></tr>
<tr><td rowspan="2">Body Diode Forward Voltage</td><td rowspan="2">V<sub>SD</sub></td><td></td><td>5.7</td><td></td><td rowspan="2">V</td><td>V<sub>GS</sub> = -5 V, I<sub>SD</sub> = 900 A</td><td rowspan="2">Fig. 7</td></tr>
<tr><td></td><td>4.7</td><td></td><td>V<sub>GS</sub> = -5 V, I<sub>SD</sub> = 900 A, T<sub>VJ</sub> = 175 °C</td></tr>
</table>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo] 3

**Module Physical Characteristics**

<table>
<tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Conditions</td></tr>
<tr><td>Package Resistance</td><td>R<sub>pkg</sub></td><td></td><td>0.19</td><td></td><td>mΩ</td><td>T<sub>C</sub> = 25 °C, Note 6</td></tr>
<tr><td>Stray Inductance</td><td>L<sub>Stray</sub></td><td></td><td>9.5</td><td></td><td>nH</td><td>Between DC+ and DC-, f = 10 MHz</td></tr>
<tr><td>Storage Temperature</td><td>T<sub>Stg</sub></td><td>-55</td><td></td><td>150</td><td>°C</td><td></td></tr>
<tr><td>Weight</td><td>W</td><td></td><td>745</td><td></td><td>g</td><td></td></tr>
<tr><td rowspan="3">Mounting Torque</td><td rowspan="3">M<sub>s</sub></td><td>3.5</td><td>4.5</td><td>5.5</td><td rowspan="3">N-m</td><td>Baseplate, M6 bolts</td></tr>
<tr><td>8</td><td>12</td><td>16</td><td>Power Terminals, M8 bolts</td></tr>
<tr><td>0.5</td><td>0.7</td><td>1.3</td><td>Auxiliary Terminals, M3 bolts</td></tr>
<tr><td>Case Isolation Voltage</td><td>V<sub>isol</sub></td><td>6</td><td></td><td></td><td>kV</td><td>AC, 50 Hz, 1 min</td></tr>
<tr><td>Comparative Tracking Index</td><td>CTI</td><td>600</td><td></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2">Clearance Distance</td><td rowspan="2"></td><td></td><td>11</td><td></td><td rowspan="4">mm</td><td>Terminal to Terminal</td></tr>
<tr><td></td><td>33</td><td></td><td>Terminal to Baseplate</td></tr>
<tr><td rowspan="2">Creepage Distance</td><td rowspan="2"></td><td></td><td>23</td><td></td><td>Terminal to Terminal</td></tr>
<tr><td></td><td>45</td><td></td><td>Terminal to Baseplate</td></tr>
</table>

Note (6): Total Effective Resistance (Per Switch Position) = MOSFET R<sub>DS(on)</sub> + Switch Position Package Resistance

**Temperature Sensor (NTC) Characteristics**

<table>
<tr><td>Parameter</td><td>Symbol</td><td>Min.</td><td>Typ.</td><td>Max.</td><td>Unit</td><td>Test Conditions</td></tr>
<tr><td>Resistance at 25 °C</td><td>R<sub>25</sub></td><td></td><td>4700</td><td></td><td>Ω</td><td>T<sub>NTC</sub> = 25 °C</td></tr>
<tr><td>Tolerance of R<sub>25</sub></td><td></td><td></td><td>±1</td><td></td><td>%</td><td></td></tr>
<tr><td>Beta Value for 25 °C to 85 °C</td><td>B<sub>25/80</sub></td><td></td><td>3435</td><td></td><td>K</td><td></td></tr>
<tr><td>Beta Value for 0 °C to 100 °C</td><td>B<sub>0/100</sub></td><td></td><td>3399</td><td></td><td>K</td><td></td></tr>
<tr><td>Tolerance of B<sub>25/85</sub></td><td></td><td></td><td>±1</td><td></td><td>%</td><td></td></tr>
<tr><td>Maximum Power Dissipation</td><td>P<sub>25</sub></td><td></td><td>50</td><td></td><td>mW</td><td>T<sub>NTC</sub> = 25°C</td></tr>
</table>

**Steinhart & Hart Coefficients for NTC Resistance & NTC Temperature Computation (T in K)**

$$\ln\left(\frac{R}{R_{25}}\right) = A + \frac{B}{T} + \frac{C}{T^2} + \frac{D}{T^3} \qquad \frac{1}{T} = A_1 + B_1 \ln\left(\frac{R}{R_{25}}\right) + C_1 \ln^2\left(\frac{R}{R_{25}}\right) + D_1 \ln^3\left(\frac{R}{R_{25}}\right)$$

<table>
<tr><td>A</td><td>B</td><td>C</td><td>D</td><td>A<sub>1</sub></td><td>B<sub>1</sub></td><td>C<sub>1</sub></td><td>D<sub>1</sub></td></tr>
<tr><td>-1.289E+01</td><td>4.245E+03</td><td>-8.749E+04</td><td>-9.588E+06</td><td>3.354E-03</td><td>3.001E-04</td><td>5.085E-06</td><td>2.188E-07</td></tr>
</table>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo] 4

<figure type="CHART">
Typical Performance

Figure 1. Output Characteristics for Various Junction Temperatures

<table>
<tr><td>Drain-Source Voltage, VDS (V)</td><td>-40 °C</td><td>25 °C</td><td>100 °C</td><td>125 °C</td><td>150 °C</td><td>175 °C</td></tr>
<tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>1</td><td>~712</td><td>~480</td><td>~277</td><td>~233</td><td>~200</td><td>~171</td></tr>
<tr><td>2</td><td>~1425</td><td>~960</td><td>~554</td><td>~466</td><td>~400</td><td>~343</td></tr>
<tr><td>3</td><td>~2137</td><td>~1440</td><td>~831</td><td>~699</td><td>~600</td><td>~514</td></tr>
<tr><td>4</td><td></td><td>~1920</td><td>~1108</td><td>~932</td><td>~800</td><td>~686</td></tr>
<tr><td>5</td><td></td><td>~2400</td><td>~1385</td><td>~1165</td><td>~1000</td><td>~857</td></tr>
<tr><td>6</td><td></td><td></td><td>~1662</td><td>~1398</td><td>~1200</td><td>~1029</td></tr>
<tr><td>7</td><td></td><td></td><td>~1940</td><td>~1631</td><td>~1400</td><td>~1200</td></tr>
</table>

tp < 350 μs
VGS = 18 V

Drain-Source Current, IDS (A)

<description>Line chart of output characteristics with straight lines from the origin, one per junction temperature (-40 °C, 25 °C, 100 °C, 125 °C, 150 °C, 175 °C), plus one unlabelled descending load line from about 1870 A at 1.5 V to about 280 A at 6.2 V. The -40 °C and 25 °C lines are the steepest and leave the chart at 2400 A; the 100 to 175 °C lines fan out below them, reaching 7 V. Values are read from the lines and are approximate.</description>
</figure>

<table>
<tr><td rowspan="10">Normalized On-resistance (p.u.)</td><td>5.0</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2">2.5</td><td>tp &lt; 350 μs<br>V<sub>GS</sub> = 18 V</td><td></td><td>175 °C</td><td></td><td></td></tr>
<tr><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td rowspan="2">2.0</td><td></td><td rowspan="2"></td><td rowspan="3">150 °C<br>125 °C<br>100 °C</td><td></td><td></td></tr>
<tr><td rowspan="2"></td><td></td><td></td></tr>
<tr><td rowspan="3">1.5<br>1.0</td><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td></td><td></td><td></td></tr>
<tr><td></td><td></td><td>25 °C</td><td></td><td></td></tr>
<tr><td></td><td></td><td></td><td>0 °C</td><td></td><td></td></tr>
<tr><td>0.5</td><td></td><td></td><td>-40 °C</td><td></td><td></td></tr>
</table>

0 500 1000 1500 2000

Drain-Source Current, I<sub>DS</sub> (A)

**Figure 2.** Normalized On-State Resistance vs. Drain Current for Various Junction Temperatures

<figure type="CHART">
Figure 3. Normalized On-State Resistance vs. Junction Temperature

<table>
<tr><td>Virtual Junction Temperature, TVJ (°C)</td><td>Normalized On-resistance (p.u.)</td></tr>
<tr><td>-25</td><td>~0.73</td></tr>
<tr><td>0</td><td>~0.85</td></tr>
<tr><td>25</td><td>~1.0</td></tr>
<tr><td>50</td><td>~1.18</td></tr>
<tr><td>75</td><td>~1.38</td></tr>
<tr><td>100</td><td>~1.6</td></tr>
<tr><td>125</td><td>~1.85</td></tr>
<tr><td>150</td><td>~2.15</td></tr>
<tr><td>175</td><td>~2.5</td></tr>
</table>

tp < 350 μs
VGS = 18 V
IDS = 900 A

<description>Line chart with one unlabelled curve, rising steadily and slightly convexly from about 0.7 at about -40 °C to about 2.5 at 175 °C. The curve starts at about -40 °C, so no value is given at the -50 tick. Print conditions sit in a box at the upper left.</description>
</figure>

<figure type="CHART">
Figure 4. Transfer Characteristic for Various Junction Temperatures

<table>
<tr><td>Gate-Source Voltage, VGS (V)</td><td>175 °C</td><td>150 °C</td><td>125 °C</td><td>100 °C</td><td>25 °C</td><td>-40 °C</td></tr>
<tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>4</td><td>~100</td><td>~90</td><td>~75</td><td>~60</td><td>~40</td><td>~5</td></tr>
<tr><td>6</td><td>~1100</td><td>~1000</td><td>~950</td><td>~900</td><td>~800</td><td>~150</td></tr>
<tr><td>8</td><td>~2400</td><td>~2300</td><td>~2250</td><td>~2200</td><td>~1500</td><td>~800</td></tr>
</table>

Drain-Source Current, IDS (A)
Gate-Source Voltage, VGS (V)
tp < 350 μs
VDS = 20 V

<description>Chart.</description></figure>

<figure type="CHART">
Figure 5. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = 18 V

<table>
<tr><td>Source-Drain Voltage, VSD (V)</td><td>-40 °C</td><td>25 °C</td><td>100 °C</td><td>125 °C</td><td>150 °C</td><td>175 °C</td></tr>
<tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>1</td><td>~760</td><td>~500</td><td>~275</td><td>~240</td><td>~210</td><td>~185</td></tr>
<tr><td>2</td><td>~1520</td><td>~1000</td><td>~550</td><td>~480</td><td>~420</td><td>~370</td></tr>
<tr><td>3</td><td>~2280</td><td>~1500</td><td>~825</td><td>~720</td><td>~630</td><td>~555</td></tr>
<tr><td>4</td><td></td><td>~2000</td><td>~1100</td><td>~960</td><td>~840</td><td>~740</td></tr>
<tr><td>5</td><td></td><td></td><td>~1375</td><td>~1200</td><td>~1050</td><td>~925</td></tr>
<tr><td>6</td><td></td><td></td><td>~1650</td><td>~1440</td><td>~1260</td><td>~1110</td></tr>
<tr><td>7</td><td></td><td></td><td>~1925</td><td>~1680</td><td>~1470</td><td>~1295</td></tr>
<tr><td>8</td><td></td><td></td><td>~2200</td><td>~1920</td><td>~1680</td><td>~1480</td></tr>
</table>

Source-Drain Current, ISD (A)
Source-Drain Voltage, VSD (V)
tp < 350 μs, VGS = 18 V

<description>Line chart. Six straight lines fan out from the origin, one per junction temperature, labelled by their temperature. The -40 °C and 25 °C lines are the steepest and leave the plot top above 2400 A, so their values stop where they leave the axis range. A separate descending arrow runs from about (1.8, 2000) to about (6.8, 380) and marks no series. Values are estimated from the line slopes, not printed.</description>
</figure>

<figure type="CHART">
Figure 6. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = 0 V (Body Diode)

<table>
<tr><td>Source-Drain Voltage, VSD (V)</td><td>-40 °C</td><td>25 °C</td><td>100 °C</td><td>125 °C</td><td>150 °C</td><td>175 °C</td></tr>
<tr><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>1</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>2</td><td>~50</td><td>~40</td><td>~30</td><td>~30</td><td>~30</td><td>~30</td></tr>
<tr><td>3</td><td>~350</td><td>~330</td><td>~250</td><td>~230</td><td>~200</td><td>~180</td></tr>
<tr><td>4</td><td>~700</td><td>~750</td><td>~550</td><td>~500</td><td>~480</td><td>~430</td></tr>
<tr><td>5</td><td>~1150</td><td>~1300</td><td>~950</td><td>~900</td><td>~850</td><td>~780</td></tr>
<tr><td>6</td><td>~1600</td><td>~1850</td><td>~1250</td><td>~1150</td><td>~1100</td><td>~1000</td></tr>
<tr><td>7</td><td>~2050</td><td>~2400</td><td>~1450</td><td>~1350</td><td>~1300</td><td>~1200</td></tr>
<tr><td>8</td><td>~2350</td><td></td><td>~1650</td><td>~1520</td><td>~1420</td><td>~1340</td></tr>
</table>

Source-Drain Current, ISD (A)

tp < 300 μs; VGS = 0 V

<description>Line chart of source-drain current against source-drain voltage, with one curve per junction temperature. The curves are labelled by temperature (-40 °C, 25 °C, 100 °C, 125 °C, 150 °C, 175 °C) and fan out from a shared knee near 2-3 V, with the -40 °C curve highest and the 175 °C curve lowest. The 25 °C curve leaves the top of the plot before 8 V, so its 8 V cell is empty. Values are read approximately from the curves.</description>
</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed<sup>®</sup>, the Wolfspeed logo, the Wolfstreak logo, WolfPACK<sup>®</sup>, Wolfspeed WolfPACK<sup>®</sup>, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo]

5

<figure type="CHART">
Typical Performance

Figure 7. 3rd Quadrant Characteristic vs. Junction Temperatures at VGS = -5 V (Body Diode)

<table>
<tr><td>Source-Drain Voltage, VSD (V)</td><td>175 °C</td><td>150 °C</td><td>100 °C</td><td>25 °C</td><td>-40 °C</td></tr>
<tr><td>2</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td>3</td><td>~150</td><td>~100</td><td>~80</td><td>~50</td><td>~30</td></tr>
<tr><td>4</td><td>~600</td><td>~500</td><td>~400</td><td>~350</td><td>~250</td></tr>
<tr><td>5</td><td>~1200</td><td>~1000</td><td>~850</td><td>~800</td><td>~700</td></tr>
<tr><td>6</td><td>~1700</td><td>~1450</td><td>~1400</td><td>~1250</td><td>~1250</td></tr>
<tr><td>7</td><td>~2400</td><td>~1900</td><td>~1600</td><td>~1450</td><td>~1550</td></tr>
</table>

Source-Drain Current, ISD (A)
Source-Drain Voltage, VSD (V)
tp < 350 μs
VGS = -5 V

<description>Line chart of source-drain current against source-drain voltage, with five solid curves and one dashed curve, one per junction temperature labelled on the plot. Values are approximate, read at integer voltages; the curves have no markers. The 175 °C curve is the steepest and highest, and the -40 °C curve is the lowest at the top of the range. The dashed curve is the middle one, lying between the 100 °C and -40 °C curves at high voltage.</description>
</figure>

<figure type="CHART">
Figure 8. Typical Capacitances vs. Drain to Source Voltage (0 - 200 V)

<table>
<tr><td>Drain-Source Voltage, VDS (V)</td><td>Ciss</td><td>Coss</td><td>Crss</td></tr>
<tr><td>0</td><td>~200</td><td>~70</td><td>~60</td></tr>
<tr><td>50</td><td>~170</td><td>~5.5</td><td>~0.4</td></tr>
<tr><td>100</td><td>~165</td><td>~3.5</td><td>~0.2</td></tr>
<tr><td>150</td><td>~160</td><td>~2.7</td><td>~0.11</td></tr>
<tr><td>200</td><td>~160</td><td>~2.3</td><td>~0.06</td></tr>
</table>

Capacitance (nF)
TVJ = 25 °C
VAC = 25 mV
f = 100 kHz

<description>Line chart on a log-scale capacitance axis (0.01 to 1000 nF) with three unmarked curves labelled Ciss, Coss and Crss. Ciss is nearly flat near 160-200 nF; Coss and Crss fall steeply from 0 V, with Crss lowest throughout. Values are approximate readings.</description></figure>

<figure type="CHART">
Figure 9. Typical Capacitances vs. Drain to Source Voltage (0 - 3300V)

<table>
<tr><td>Drain-Source Voltage, VDS (V)</td><td>Ciss</td><td>Coss</td><td>Crss</td></tr>
<tr><td>0</td><td>~160</td><td>~100</td><td>~100</td></tr>
<tr><td>500</td><td>~155</td><td>~4.5</td><td>~0.2</td></tr>
<tr><td>1000</td><td>~155</td><td>~3</td><td>~0.1</td></tr>
<tr><td>1500</td><td>~150</td><td>~2.6</td><td>~0.08</td></tr>
<tr><td>2000</td><td>~150</td><td>~2.4</td><td>~0.07</td></tr>
<tr><td>2500</td><td>~150</td><td>~2.2</td><td>~0.06</td></tr>
<tr><td>3000</td><td>~150</td><td>~2.1</td><td>~0.06</td></tr>
</table>

Capacitance (nF)
Drain-Source Voltage, VDS (V)
T_VJ = 25 °C
V_AC = 25 mV
f = 100 kHz

<description>Line chart on a log value axis (Capacitance, nF, 0.01 to 1000) against Drain-Source Voltage, 0 to 3300 V. Three unmarked curves: Ciss is nearly flat near 150-160 nF; Coss and Crss fall steeply from about 100 nF at 0 V and flatten at higher voltage. Values are estimated at the 500 V tick marks.</description>
</figure>

<figure type="CHART">
Figure 10. Threshold Voltage vs. Junction Temperature

<table>
<tr><td>Virtual Junction Temperature, TVJ (°C)</td><td>Threshold Voltage, VTH (V)</td></tr>
<tr><td>-25</td><td>~3.9</td></tr>
<tr><td>0</td><td>~3.7</td></tr>
<tr><td>25</td><td>~3.5</td></tr>
<tr><td>50</td><td>~3.35</td></tr>
<tr><td>75</td><td>~3.2</td></tr>
<tr><td>100</td><td>~3.1</td></tr>
<tr><td>125</td><td>~2.95</td></tr>
<tr><td>150</td><td>~2.85</td></tr>
<tr><td>175</td><td>~2.75</td></tr>
</table>

VGS = VDS
IDS = 530 mA

<description>Line chart with one unlabelled solid black curve, no markers, falling steadily from about 4.2 V at about -40 °C to about 2.75 V at about 175 °C. Values are read at the 25 °C tick marks where the curve runs.</description>
</figure>

<figure type="CHART">
**Figure 11.** Continuous Drain Current Derating vs. Case Temperature

<table>
<tr><td>Case Temperature, TC (°C)</td><td>Drain-Source DC Current, IDS (DC) (A)</td></tr>
<tr><td>-50</td><td>~1200</td></tr>
<tr><td>-25</td><td>~1200</td></tr>
<tr><td>0</td><td>~1200</td></tr>
<tr><td>25</td><td>~1200</td></tr>
<tr><td>50</td><td>~1100</td></tr>
<tr><td>75</td><td>~980</td></tr>
<tr><td>100</td><td>~850</td></tr>
<tr><td>125</td><td>~700</td></tr>
<tr><td>150</td><td>~500</td></tr>
</table>

Drain-Source DC Current, IDS (DC) (A)
Case Temperature, TC (°C)
Conditions: TVJ ≤ 175 °C
Package Limit

<description>Line chart with a single solid curve. A flat solid segment labelled "Package Limit" sits at about 1200 A from about -55 °C to 25 °C, then the curve falls to about 500 A at 150 °C and drops vertically to 0 at 150 °C. A dashed line extends the flat limit upward to about 1480 A at -55 °C, beyond the package limit. The rows read the solid curve only, so the dashed extension is not tabulated. Values are read from the curve and are approximate.</description>
</figure>

<figure type="CHART">
Figure 12. Maximum Power Dissipation Derating vs. Case Temperature

<table>
<tr><td>Case Temperature, TC (°C)</td><td>FET Power Dissipation, PD (W)</td></tr>
<tr><td>-50</td><td>~10,900</td></tr>
<tr><td>-25</td><td>~9,700</td></tr>
<tr><td>0</td><td>~8,500</td></tr>
<tr><td>25</td><td>~7,300</td></tr>
<tr><td>50</td><td>~6,050</td></tr>
<tr><td>75</td><td>~4,850</td></tr>
<tr><td>100</td><td>~3,650</td></tr>
<tr><td>125</td><td>~2,400</td></tr>
<tr><td>150</td><td>~1,250</td></tr>
</table>

Conditions: TVJ ≤ 175 °C

<description>Line chart of a single unlabelled series, a straight solid line falling steadily from about x = -55 °C to x = 150 °C; the line has no markers and is read at the tick marks. The value axis is linear. The "Conditions" box is in the top-right corner of the plot.</description>
</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

@ 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo] 6

<figure type="DIAGRAM">
Definitions

90% V<sub>GS</sub>
Gate - Source Voltage, V<sub>GS</sub> (V)
t<sub>off</sub>
t<sub>d(off)</sub>
t<sub>f</sub>
Drain - Source Voltage, V<sub>DS</sub> (V)
90% I<sub>S</sub>
*dv/dt<sub>OFF</sub>
di/dt<sub>OFF</sub>*
10% V<sub>DS</sub>
10% I<sub>S</sub>
Source Current, I<sub>S</sub> (A)
E<sub>OFF</sub> = ∫ V<sub>DS</sub> x I<sub>S</sub>
*Peak rate of change for a sliding 5 ns window
Figure 13. Turn-off Transient Definitions

<description>Timing diagram of turn-off waveforms with three stacked traces: gate-source voltage (purple, top), drain-source voltage (dark blue, middle) and source current (light blue, bottom). Dashed vertical lines and double-headed arrows mark the timing intervals t_off, t_d(off), t_f and the energy interval E_OFF; short tick marks at the 90% and 10% levels locate the threshold crossings. The drain-source voltage rises sharply to a peak as the source current falls.</description>
</figure>

<figure type="CHART">
Figure 14. Turn-on Transient Definitions
*Peak rate of change for a sliding 5 ns window

<description>Line chart of three waveforms against time, with no numeric axis values printed, so no data table is given. The purple top curve is gate-source voltage rising from low to high; the light blue middle curve is source current rising with ringing after a peak; the dark blue bottom curve is drain-source voltage falling with ringing near zero. Labelled markers: 10% V_GS, t_d(on), t_on, t_r, 90% I_S, 10% I_S, 10% V_DS, di/dt_ON and dv/dt_ON (dashed reference lines), and E_ON = ∫ V_DS x I_S, shown as a double-headed arrow spanning the switching interval.</description>
</figure>

<figure type="DIAGRAM">
Reverse Recovery Current, IRR (A)
IF
*di/dtRR
0 A
trr
tf
ts
QRR
IRRM
0 A
*Peak rate of change for a sliding 5 ns window during the falling event
Figure 15. Reverse Recovery Definitions

<description>Labelled schematic of a diode reverse-recovery current waveform. The current falls from IF through zero, dips to a negative peak IRRM, then recovers with damped ringing. The trr bracket spans the zero crossings, split into tf and ts. QRR is the hatched area between the zero line and the dip. The *di/dtRR tick marks the steepest slope on the falling edge.</description>
</figure>

<figure type="CHART">
Figure 16. VGS Transient Definitions

Gate - Source Voltage, VGS (V)
23 V
18 V
VGS-Static
VGS-Dynamic
-5 V
-10 V

<description>Line chart of a single purple gate-source voltage waveform with no printed x-axis labels. It starts at 18 V, dips to a -10 V undershoot, settles at -5 V, then rises to a 23 V overshoot before returning to 18 V. Dashed horizontal reference lines mark 23 V, 18 V, -5 V and -10 V. Vertical double-headed arrows labelled VGS-Static (18 V to -5 V) and VGS-Dynamic (23 V to -10 V) span the two levels.</description>
</figure>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo] 7

## Schematic and Pin Out

[image: schematic pin out diagram with numbered pins 1 to 16]

## Package Dimensions (mm)

<figure type="DIAGRAM">
1,2
9
10
11
12
3,4,5
13
14
15
8
6,7
-t°

<description>Circuit schematic of a half-bridge power module: two MOSFETs, each with an anti-parallel diode, stacked between terminals 1,2 (top) and 6,7 (bottom), with midpoint terminal 12 and an NTC thermistor (-t°) wired to terminals 13 and 8.</description>
</figure>

<figure type="DIAGRAM">
1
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
15

<description>Labelled line drawing of a power semiconductor module with a rectangular housing, screw terminals and a central circuit area. Callouts, each pointing to the part it marks: 1 → upper-left terminal block; 2 → left side of the housing; 3 → right-front screw terminal; 4 → right-rear housing edge; 5 → right-rear mounting tab; 6 → rear screw terminal on the upper-left block; 7 → left-centre rib; 8 → central lower terminal area; 9 → lower centre tab; 10 → lower-right connector; 11 → lower-right slot; 12 → small rear tab; 13 and 14 → rear-right connectors; 15 → rear-most small connector.</description>
</figure>

<figure type="DIAGRAM">
Technical drawing of a power module
8× M3 ⌵ 5 MAX
7× M8 ⌵ 15 MAX
A4
A3
B3
A2
C5
C4
C2
C1
B2
B1
A1
A7
A6
C10
B5
B4
C9
C3
C6
C7
C8
A5
1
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
15
68.96±0.75
73.24±0.30
0

<description>Top-view mechanical drawing of a power module with numbered terminal positions 1-15, lettered reference callouts, and dimension lines. The top row shows three M3 and M8 screw terminals, with the "8× M3 ⌵ 5 MAX" and "7× M8 ⌵ 15 MAX" notes pointing to them. Callouts 1-7 mark the square pin positions; 8-15 mark the smaller side and corner terminals. Two large M8 terminal blocks sit at the lower left and right. Overall height is 68.96±0.75 and width 73.24±0.30.</description>
</figure>

<figure type="DIAGRAM">
Technical side-view drawing

B
C1
A

<description>Technical drawing of a device in side elevation, a tall stepped body on the left with a finned heat-sink section on the right. Three leader-line callouts run from the bottom edge: B at the far left, C1 beneath the stepped body, and A at the right, beside the finned section. The callouts point to features not separately named in the drawing.</description>
</figure>

<table>
<tr><td colspan="3">DIMENSION TABLE</td></tr>
<tr><td>SYMBOL</td><td>DIMENSION</td><td>TOLERANCE</td></tr>
<tr><td>[image: A1 callout symbol]</td><td>2x 6.5</td><td>±1.0</td></tr>
<tr><td>[image: A2 callout symbol]</td><td>2x 133.5</td><td>±1.0</td></tr>
<tr><td>[image: A3 callout symbol]</td><td>140</td><td>±0.75</td></tr>
<tr><td>[image: A4 callout symbol]</td><td>144</td><td>±0.5</td></tr>
<tr><td>[image: A5 callout symbol]</td><td>2x 6.9</td><td>±0.75</td></tr>
<tr><td>[image: AB tag]</td><td>2x 92.9</td><td>±0.75</td></tr>
<tr><td>[image: A7 tag]</td><td>99.8</td><td>±0.5</td></tr>
<tr><td>[image: A8 tag]</td><td>4</td><td>±0.3</td></tr>
<tr><td>[image: B1 tag]</td><td>2x 11</td><td>±0.5</td></tr>
<tr><td>[image: B2 tag]</td><td>2x 40.5</td><td>±0.5</td></tr>
<tr><td>[image: B3 tag]</td><td>3x 133.5</td><td>±0.5</td></tr>
<tr><td>[image: B4 tag]</td><td>3x 26.9</td><td>±0.5</td></tr>
<tr><td>[image: B5 tag]</td><td>49.9</td><td>±0.5</td></tr>
<tr><td>[image: B6 tag]</td><td>3x 72.9</td><td>±0.5</td></tr>
<tr><td>[image: B7 tag]</td><td>40</td><td>±0.75</td></tr>
<tr><td>[image: C1 tag]</td><td>57</td><td>±0.4</td></tr>
<tr><td>[image: C2 tag]</td><td>66.5</td><td>±0.4</td></tr>
<tr><td>[image: C3 tag]</td><td>57</td><td>±0.6</td></tr>
<tr><td>[image: C4 tag]</td><td>79.5</td><td>±0.4</td></tr>
<tr><td>[image: C5 label tag]</td><td>110.5</td><td>±0.4</td></tr>
<tr><td>[image: C6 label tag]</td><td>82.3</td><td>±0.5</td></tr>
<tr><td>[image: C7 label tag]</td><td>101</td><td>±0.4</td></tr>
<tr><td>[image: C8 label tag]</td><td>110.5</td><td>±0.4</td></tr>
<tr><td>[image: C9 label tag]</td><td>4x 8.9</td><td>±0.6</td></tr>
<tr><td>[image: C10 label tag]</td><td>4x 90.9</td><td>±0.6</td></tr>
<tr><td>[image: C11 label tag]</td><td>35</td><td>±0.75</td></tr>
</table>

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

**Preliminary Datasheet**
**Subject to change without notice**

[logo] 8

## Supporting Links & Tools

### Evaluation Tools & Support

* [LTspice and PLECS Models](#)
* [SpeedFit® Design Simulator](#)
* [Technical Support Forum](#)

**Dual-Channel Gate Driver Board**

* [CGD12HB00D: Differential Transceiver Daughter Board Companion Tool for Differential Gate Drivers](CGD12HB00D)
* [CGD1700HB2M-UNA: Wolfspeed Gate Driver Board](CGD1700HB2M-UNA)
* [EVAL-ADUM4146WHB1Z: Analog Devices® Gate Driver Board](EVAL-ADUM4146WHB1Z)
* [UCC21710QDWEVM-054: Texas Instruments® Gate Driver Board](UCC21710QDWEVM-054)

**Application Notes**

* [PRD-08407: LM Module Platform Mounting Guide](PRD-08407)
* [PRD-04814: Design Options for Wolfspeed® Silicon Carbide MOSFET Gate Bias Power Supplies](PRD-04814)
* [PRD-09301: Gate Driver Design for SiC Power Modules](PRD-09301)
* [PRD-06379: Environmental Considerations for Power Electronics Systems](PRD-06379)
* [PRD-07845: Power Module Baseplate Capacitance and Electromagnetic Compatibility](PRD-07845)
* [PRD-07933: Wolfspeed Power Module Thermal Interface Material Application User Guide](PRD-07933)
* [PRD-08376: Thermal Characterization Methods and Applications](PRD-08376)
* [PRD-08710: Measuring Stray Inductance in Power Electronics Systems](PRD-08710)
* [PRD-08911: Considerations for Current Balancing in Paralleled SiC Power Modules](PRD-08911)
* [PRD-09035: Power Module RC Thermal Models User Guide](PRD-09035)

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- PAGE BREAK -->

HAB900C33LM4

# Preliminary Datasheet

[logo]
9

# Notes & Disclaimers

WOLFSPEED PROVIDES TECHNICAL AND RELIABILITY DATA, DESIGN RESOURCES, APPLICATION OR OTHER DESIGN ADVICE, WEB TOOLS, AND OTHER RESOURCES "AS IS" AND WITH ALL FAULTS, AND DISCLAIMS ALL WARRANTIES, EXPRESS AND IMPLIED, WITH RESPECT THERETO, INCLUDING WITHOUT LIMITATION ANY IMPLIED WARRANTIES OF MERCHANTABILITY, SUITABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT OF THIRD-PARTY INTELLECTUAL PROPERTY RIGHTS.

This document and the information contained herein are subject to change without notice. Any such change shall be evidenced by the publication of an updated version of this document by Wolfspeed. No communication from any employee or agent of Wolfspeed or any third party shall effect an amendment or modification of this document. No responsibility is assumed by Wolfspeed for any infringement of patents or other rights of third parties which may result from use of the information contained herein. No license is granted by implication or otherwise under any patent or patent rights of Wolfspeed.

The information contained in this document (excluding examples, as well as figures or values that are labeled as "typical") constitutes Wolfspeed's sole published specifications for the subject product. "Typical" parameters are the average values expected by Wolfspeed in large quantities and are provided for informational purposes only. Any examples provided herein have not been produced under conditions intended to replicate any specific end use. Product performance can and does vary due to a number of factors.

This product has not been designed or tested for use in, and is not intended for use in, any application in which failure of the product would reasonably be expected to cause death, personal injury, or property damage. For purposes of (but without limiting) the foregoing, this product is not designed, intended, or authorized for use as a critical component in equipment implanted into the human body, life-support machines, cardiac defibrillators, and similar emergency medical equipment; air traffic control systems; or equipment used in the planning, construction, maintenance, or operation of nuclear facilities. Notwithstanding any application-specific information, guidance, assistance, or support that Wolfspeed may provide, the buyer of this product is solely responsible for determining the suitability of this product for the buyer's purposes, including without limitation (1) selecting the appropriate Wolfspeed products for the buyer's application, (2) designing, validating, and testing the buyer's application, and (3) ensuring the buyer's application meets applicable standards and any other legal, regulatory, and safety-related requirements.

**RoHS Compliance**

The levels of RoHS restricted materials in this product are below the maximum concentration values (also referred to as the threshold limits) permitted for such substances, or are used in an exempted application, in accordance with EU Directive 2011/65/EC (RoHS2), as implemented January 2, 2013. RoHS Declarations for this product can be obtained from your Wolfspeed representative or from the Product Documentation sections of www.wolfspeed.com.

**REACh Compliance**

REACh substances of high concern (SVHCs) information is available for this product. Since the European Chemical Agency (ECHA) has published notice of their intent to frequently revise the SVHC listing for the foreseeable future, please contact your Wolfspeed representative to ensure you get the most up-to-date REACh SVHC Declaration. REACh banned substance information (REACh Article 67) is also available upon request.

- **Contact info**: 4600 Silicon Drive<br>Durham, NC 27703 USA<br>Tel: +1.919.313.5300<br>www.wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed<sup>®</sup> and the Wolfstreak logo are registered trademarks and the Wolfspeed logo is a trademark of Wolfspeed, Inc.
PATENT: https://www.wolfspeed.com/legal/patents

*The information in this document is subject to change without notice.*

Preliminary Rev. 1, May 2026

4600 Silicon Drive | Durham, NC 27703 | Tel: +1.919.313.5300 | wolfspeed.com/power

© 2026 Wolfspeed, Inc. All rights reserved. Wolfspeed®, the Wolfspeed logo, the Wolfstreak logo, WolfPACK®, Wolfspeed WolfPACK®, and the Wolfspeed WolfPACK logo are registered trademarks of Wolfspeed, Inc. The information in this document is subject to change without notice.

<!-- doc_id=parse-01mad6615132810skryg0f50h5 -->