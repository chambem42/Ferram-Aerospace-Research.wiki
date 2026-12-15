[Back to the summary](Validation-Real-Craft)

Trimmed polars from Lockheed LR 16097 (NASA TM 81237 Fig 23b), Mach 0.8 to 1.8; stabilizer-fixed lift-curve slope from flight (NASA Memo 2-2-59H Fig 6); trimmed 1 g lift at Lockheed&#x27;s flight conditions (NASA CR-2144 Table III-2), Mach 1.1 to 2.

<ul><li>Zero-lift drag above Mach 1 is 0.7-0.8 of Lockheed&#x27;s.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/f104-top.jpg" alt="F-104G in KSP, top view" width="420"></td><td><img src="images/validation/real/f104-top.jpg" alt="Real F-104G, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/f104-front.jpg" alt="F-104G in KSP, front view" width="420"></td><td><img src="images/validation/real/f104-front.jpg" alt="Real F-104G, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/f104-right.jpg" alt="F-104G in KSP, right side view" width="420"></td><td><img src="images/validation/real/f104-right.jpg" alt="Real F-104G, right side, drawing" width="420"><br><sub>Real (left side)</sub></td></tr>
</table>

<sub>Real views: <a href="https://commons.wikimedia.org/wiki/File:Lockheed_F-104B_Starfighter_3-view_line_drawing.png">Lockheed F-104B Starfighter 3-view line drawing (U.S. military, Wikimedia Commons)</a>; Public domain. An F-104B (two-seat) drawing: no F-104G three-view was found; the G is single-seat with the same wing and tail.</sub>

### F-104 lift-curve slope, stabilizer fixed, Mach 1.2 to 1.8 (the test&#x27;s sweeps at 35,000 ft)

<sub>Source: Andrews &amp; Rediess, NASA Memo 2-2-59H Fig 6: YF-104A flight at 40,000 ft, CL_alpha&#x27; from stabilizer pulses, the faired line (+-0.002 /deg)</sub>

<p><img src="images/validation/img/f104-clalpha.png" alt="F-104 lift-curve slope, stabilizer fixed, Mach 1.2 to 1.8 (the test&#x27;s sweeps at 35,000 ft)" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL_alpha: CLalphaPerDeg</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.8 CL0.1</td><td align="right">0.8</td><td align="right">&ndash;</td><td align="right">0.07699</td><td align="right">&ndash;</td><td align="right">0.06524</td><td align="right">&ndash;</td></tr>
<tr><td>M0.9 CL0.1</td><td align="right">0.9</td><td align="right">&ndash;</td><td align="right">0.08151</td><td align="right">&ndash;</td><td align="right">0.07132</td><td align="right">&ndash;</td></tr>
<tr><td>M1.0 CL0.1</td><td align="right">1</td><td align="right">&ndash;</td><td align="right">0.08291</td><td align="right">&ndash;</td><td align="right">0.07815</td><td align="right">&ndash;</td></tr>
<tr><td>M1.2 CL0.1</td><td align="right">1.2</td><td align="right">0.075</td><td align="right">0.08688</td><td align="right">🟡&nbsp;&times;1.16</td><td align="right">0.1133</td><td align="right">🔴&nbsp;&times;1.51</td></tr>
<tr><td>M1.4 CL0.1</td><td align="right">1.4</td><td align="right">0.065</td><td align="right">0.07805</td><td align="right">🟡&nbsp;&times;1.20</td><td align="right">0.08819</td><td align="right">🔴&nbsp;&times;1.36</td></tr>
<tr><td>M1.8 CL0.1</td><td align="right">1.8</td><td align="right">0.051</td><td align="right">0.04831</td><td align="right">🟢&nbsp;&times;0.95</td><td align="right">0.05884</td><td align="right">🟡&nbsp;&times;1.15</td></tr>
</tbody></table>
</details>

### F-104G trimmed lift-drag polars, M 0.8 to 1.8 (the test&#x27;s points at CL 0 and 0.1)

<sub>Source: Axelson &amp; Hill, NASA TM 81237 Fig 23(b), from Lockheed LR 16097 (1962); solid: data, dashed: the report&#x27;s estimate</sub>

<p><img src="images/validation/img/f104-fig23b.png" alt="F-104G trimmed lift-drag polars, M 0.8 to 1.8 (the test&#x27;s points at CL 0 and 0.1)" width="600"></p>

<details><summary>The points (6 tables)</summary>
<table><caption>M0.8: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.8 CL0.0</td><td align="right">0</td><td align="right">0.0158</td><td align="right">0.01313</td><td align="right">🟡&nbsp;&times;0.83</td><td align="right">0.01679</td><td align="right">🟢&nbsp;&times;1.06</td></tr>
<tr><td>M0.8 CL0.1</td><td align="right">0.1</td><td align="right">0.0171</td><td align="right">0.01442</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.01858</td><td align="right">🟢&nbsp;&times;1.09</td></tr>
</tbody></table>
<table><caption>M0.9: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.9 CL0.0</td><td align="right">0</td><td align="right">0.017</td><td align="right">0.01921</td><td align="right">🟡&nbsp;&times;1.13</td><td align="right">0.01654</td><td align="right">🟢&nbsp;&times;0.97</td></tr>
<tr><td>M0.9 CL0.1</td><td align="right">0.1</td><td align="right">0.0183</td><td align="right">0.0206</td><td align="right">🟡&nbsp;&times;1.13</td><td align="right">0.01844</td><td align="right">🟢&nbsp;&times;1.01</td></tr>
</tbody></table>
<table><caption>M1.0: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.0 CL0.0</td><td align="right">0</td><td align="right">0.0385</td><td align="right">0.02518</td><td align="right">🔴&nbsp;&times;0.65</td><td align="right">0.03784</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M1.0 CL0.1</td><td align="right">0.1</td><td align="right">0.0396</td><td align="right">0.02654</td><td align="right">🔴&nbsp;&times;0.67</td><td align="right">0.03978</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
</tbody></table>
<table><caption>M1.2: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.2 CL0.0</td><td align="right">0</td><td align="right">0.0489</td><td align="right">0.03509</td><td align="right">🔴&nbsp;&times;0.72</td><td align="right">0.04104</td><td align="right">🟡&nbsp;&times;0.84</td></tr>
<tr><td>M1.2 CL0.1</td><td align="right">0.1</td><td align="right">0.052</td><td align="right">0.03607</td><td align="right">🔴&nbsp;&times;0.69</td><td align="right">0.04248</td><td align="right">🟡&nbsp;&times;0.82</td></tr>
</tbody></table>
<table><caption>M1.4: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.4 CL0.0</td><td align="right">0</td><td align="right">0.046</td><td align="right">0.03538</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.03845</td><td align="right">🟡&nbsp;&times;0.84</td></tr>
<tr><td>M1.4 CL0.1</td><td align="right">0.1</td><td align="right">0.0498</td><td align="right">0.03665</td><td align="right">🔴&nbsp;&times;0.74</td><td align="right">0.04046</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
</tbody></table>
<table><caption>M1.8: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.8 CL0.0</td><td align="right">0</td><td align="right">0.0438</td><td align="right">0.03785</td><td align="right">🟡&nbsp;&times;0.86</td><td align="right">0.03248</td><td align="right">🔴&nbsp;&times;0.74</td></tr>
<tr><td>M1.8 CL0.1</td><td align="right">0.1</td><td align="right">0.0476</td><td align="right">0.03972</td><td align="right">🟡&nbsp;&times;0.83</td><td align="right">0.03545</td><td align="right">🔴&nbsp;&times;0.74</td></tr>
</tbody></table>
</details>

### F-104 trimmed 1 g level flight: lift coefficient at the trimmed angle of attack, Mach 1.1 to 2

<sub>Source: Heffley &amp; Jewell, NASA CR-2144 Table III-2 (F-104A, Lockheed LR-10794 with flight data; 16,300 lb, CG 0.07 c, CL = W/qS); trimmed about 0.07 c</sub>

<p><img src="images/validation/img/f104-trim.png" alt="F-104 trimmed 1 g level flight: lift coefficient at the trimmed angle of attack, Mach 1.1 to 2" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL: CL</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.10 1 deg</td><td align="right">1.1</td><td align="right">0.0464</td><td align="right">0.0496</td><td align="right">🟢&nbsp;&times;1.07</td><td align="right">0.06055</td><td align="right">🔴&nbsp;&times;1.30</td></tr>
<tr><td>M1.20 3 deg</td><td align="right">1.2</td><td align="right">0.1653</td><td align="right">0.1495</td><td align="right">🟢&nbsp;&times;0.90</td><td align="right">0.1951</td><td align="right">🟡&nbsp;&times;1.18</td></tr>
<tr><td>M1.50 3.8 deg</td><td align="right">1.5</td><td align="right">0.17</td><td align="right">0.142</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.1729</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M1.80 4.8 deg</td><td align="right">1.8</td><td align="right">0.1906</td><td align="right">0.133</td><td align="right">🔴&nbsp;&times;0.70</td><td align="right">0.1682</td><td align="right">🟡&nbsp;&times;0.88</td></tr>
<tr><td>M2.00 3 deg</td><td align="right">2</td><td align="right">0.0957</td><td align="right">0.06367</td><td align="right">🔴&nbsp;&times;0.67</td><td align="right">0.08278</td><td align="right">🟡&nbsp;&times;0.86</td></tr>
</tbody></table>
</details>
