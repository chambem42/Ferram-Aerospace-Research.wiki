[Back to the summary](Validation-Real-Craft)

Lift, base-corrected drag and pitching moment about 0.25 c, not trimmed (canard flap and elevons 0), against NASA TP-1514 Fig 17 (0.03-scale model in the Ames tunnels): Mach 0.6 to 1.4 with the wing tips level, 1.6 to 2.53 with them folded 65 deg.

<ul><li>The craft&#x27;s inlets (crafts/xb70_inlets.py): two AJE intakes of the real 3.61 m2 capture each fill the inlet face, each opening 2.19 x 1.68 m from the wing&#x27;s underside to the cowl lip, the duct box tapering out behind them to its full 9.16 x 2.30 m. FAR ducts 7.1 m2 of the real 7.2 (until 2026-12-06 the openings were short: 0.35 m of blunt cowl face showed below them and FAR ducted 5.5 m2). The fuselage (crafts/xb70_fuselage.py) has its build&#x27;s flat-sided cross-sections; CustomProceduralParts had rejected 34 of 36 and drawn ellipses.</li><li>The tunnel model was built to the airplane&#x27;s twisted, cambered design shape: with the tips level its zero lift is at +0.9 to +1.1 deg (Mach 0.6-1.4). The craft&#x27;s B9 wing is a flat plate, so on the Mach 0.6-1.4 craft the main wing, with the fins and the whole nacelle on it, is turned 1.0 deg nose down (crafts/xb70_incidence.py): FAR&#x27;s lift at 1.8 deg, Mach 0.6, is now the tunnel&#x27;s (0.0405 against 0.0408). The folded-tip craft stays flat: there the tunnel&#x27;s zero lift is +0.3 to +0.65 deg, near what the cowl&#x27;s sloped underside gives FAR.</li><li>Lift slope, recommended: x0.98 of the tunnel&#x27;s at Mach 0.6, x0.88-0.89 at 0.95-1.2, x1.03 at 1.6 and x1.11 at 2.53 with the tips folded (upstream x0.96, 0.78, 0.48, 0.68 and 0.85). Both wings sit on a flat body (the duct box, 2.6 times as broad as deep along the root), which flatBodyWing gives no wing-body interference factors.</li><li>With the tips folded, recommended lift sits above the tunnel&#x27;s by a near-constant amount, the slopes close: at the lowest angles 0.075 against 0.054 at Mach 1.6 (x1.39), 0.076 against 0.050 at 2.1 and 0.059 against 0.046 at 2.53 (x1.29). Until #192&#x27;s f472184b (2026-12-11) the supersonic body lift faded by each body section&#x27;s own crossflow, and sections whose centroid line tilts sideways lost it early: Mach 1.6 then matched the tunnel and Mach 2.53&#x27;s lowest angle had too little (0.025, x0.54). Faded by the crossflow about the section&#x27;s axis with that tilt taken out, the body keeps its slender lift: at Mach 1.6, 4.6 deg its normal force went from 0.005 to 0.015, which FAR&#x27;s body sections predict (0.0146). The real nacelle&#x27;s compression lift, which FAR does not model for a ducted inlet, is still missing. At Mach 1.2 the lowest angle has too much lift (x1.41).</li><li>Stability (dCm/dCL about 0.25 c), recommended: -0.018, -0.067, -0.087 and -0.120 at Mach 0.6, 0.95, 1.2 and 1.4 against the tunnel&#x27;s -0.025, -0.080, -0.121 and -0.137; folded tips -0.002, -0.049 and -0.060 at Mach 1.6, 2.1 and 2.53 against -0.065, -0.062 and -0.059 (Mach 1.6 near neutral). Upstream: +0.031 to -0.032, close to neutral throughout.</li><li>Drag at the lowest angle, recommended: CD 0.017 against the tunnel&#x27;s 0.009 at Mach 0.6, 0.016 against 0.012 at 0.95, 0.027-0.030 against 0.012-0.013 at Mach 1.2-1.4 and 0.027-0.029 against 0.011-0.012 with the tips folded (0.037-0.043 on 2026-12-07). The upstream settings&#x27; 0.006-0.025 lie closer. Below Mach 1 FAR&#x27;s base drag on the box (CD about 0.011) is most of the difference, since the tunnel corrected its base to free-stream pressure. Drag and Cm are drawn but left out of the tables.</li><li>planformEdge changes nothing here: no flat body runs ahead of the wing root.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/xb70-top.jpg" alt="XB-70A in KSP, top view" width="420"></td><td><img src="images/validation/real/xb70-top.jpg" alt="Real XB-70A, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/xb70-front.jpg" alt="XB-70A in KSP, front view" width="420"></td><td><img src="images/validation/real/xb70-front.jpg" alt="Real XB-70A, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/xb70-right.jpg" alt="XB-70A in KSP, right side view" width="420"></td><td><img src="images/validation/real/xb70-right.jpg" alt="Real XB-70A, right side, drawing" width="420"><br><sub>Real (mirrored)</sub></td></tr>
</table>

<sub>Real views: USAF XB-70A three-view dimension drawing; Public domain (U.S. Air Force).</sub>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.60, wing tips 0 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E1B2K1N2C1V1G7: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m060-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.60, wing tips 0 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m060-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.60, wing tips 0 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m060-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.60, wing tips 0 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60 1.8 deg</td><td align="right">1.76</td><td align="right">0.0408</td><td align="right">0.03913</td><td align="right">🟢&nbsp;&times;0.96</td><td align="right">0.04056</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M0.60 2.9 deg</td><td align="right">2.86</td><td align="right">0.0854</td><td align="right">0.08597</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.08751</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M0.60 4 deg</td><td align="right">4.01</td><td align="right">0.1306</td><td align="right">0.1349</td><td align="right">🟢&nbsp;&times;1.03</td><td align="right">0.1369</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M0.60 5.2 deg</td><td align="right">5.19</td><td align="right">0.1866</td><td align="right">0.185</td><td align="right">🟢&nbsp;&times;0.99</td><td align="right">0.1878</td><td align="right">🟢&nbsp;&times;1.01</td></tr>
<tr><td>M0.60 6.4 deg</td><td align="right">6.37</td><td align="right">0.2432</td><td align="right">0.235</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.2388</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M0.60 7.5 deg</td><td align="right">7.5</td><td align="right">0.2911</td><td align="right">0.2825</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.2878</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E1B2K1N2C1V1G7: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m095-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m095-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m095-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.95 1.9 deg</td><td align="right">1.85</td><td align="right">0.0408</td><td align="right">0.04335</td><td align="right">🟢&nbsp;&times;1.06</td><td align="right">0.04845</td><td align="right">🟡&nbsp;&times;1.19</td></tr>
<tr><td>M0.95 3.1 deg</td><td align="right">3.14</td><td align="right">0.1056</td><td align="right">0.09731</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.1057</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
<tr><td>M0.95 4.4 deg</td><td align="right">4.41</td><td align="right">0.1655</td><td align="right">0.1481</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.1625</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M0.95 5.8 deg</td><td align="right">5.75</td><td align="right">0.2417</td><td align="right">0.2014</td><td align="right">🟡&nbsp;&times;0.83</td><td align="right">0.2235</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M0.95 7.1 deg</td><td align="right">7.14</td><td align="right">0.312</td><td align="right">0.2563</td><td align="right">🟡&nbsp;&times;0.82</td><td align="right">0.2869</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E1B2K1N2C1V1G7: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m120-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m120-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m120-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.20 1.9 deg</td><td align="right">1.94</td><td align="right">0.0434</td><td align="right">0.04405</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.06126</td><td align="right">🔴&nbsp;&times;1.41</td></tr>
<tr><td>M1.20 3.2 deg</td><td align="right">3.17</td><td align="right">0.1053</td><td align="right">0.081</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.1103</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M1.20 4.5 deg</td><td align="right">4.45</td><td align="right">0.1687</td><td align="right">0.1099</td><td align="right">🔴&nbsp;&times;0.65</td><td align="right">0.1658</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M1.20 5.9 deg</td><td align="right">5.85</td><td align="right">0.2371</td><td align="right">0.1408</td><td align="right">🔴&nbsp;&times;0.59</td><td align="right">0.23</td><td align="right">🟢&nbsp;&times;0.97</td></tr>
<tr><td>M1.20 7.1 deg</td><td align="right">7.13</td><td align="right">0.3011</td><td align="right">0.1685</td><td align="right">🔴&nbsp;&times;0.56</td><td align="right">0.2888</td><td align="right">🟢&nbsp;&times;0.96</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E2B1K1N2C1V1G1: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m160-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m160-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m160-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.60 2.1 deg</td><td align="right">2.09</td><td align="right">0.0541</td><td align="right">0.04967</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.07468</td><td align="right">🔴&nbsp;&times;1.38</td></tr>
<tr><td>M1.60 4.6 deg</td><td align="right">4.55</td><td align="right">0.1378</td><td align="right">0.1082</td><td align="right">🟡&nbsp;&times;0.79</td><td align="right">0.1628</td><td align="right">🟡&nbsp;&times;1.18</td></tr>
<tr><td>M1.60 7 deg</td><td align="right">7.04</td><td align="right">0.2281</td><td align="right">0.1702</td><td align="right">🔴&nbsp;&times;0.75</td><td align="right">0.2562</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
<tr><td>M1.60 8.3 deg</td><td align="right">8.27</td><td align="right">0.2778</td><td align="right">0.2025</td><td align="right">🔴&nbsp;&times;0.73</td><td align="right">0.3047</td><td align="right">🟢&nbsp;&times;1.10</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E2B1K1N2C1V1G1: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m253-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m253-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m253-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M2.53 2.1 deg</td><td align="right">2.07</td><td align="right">0.0459</td><td align="right">0.04473</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.05926</td><td align="right">🔴&nbsp;&times;1.29</td></tr>
<tr><td>M2.53 4.3 deg</td><td align="right">4.28</td><td align="right">0.1043</td><td align="right">0.09256</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.1218</td><td align="right">🟡&nbsp;&times;1.17</td></tr>
<tr><td>M2.53 6.6 deg</td><td align="right">6.63</td><td align="right">0.1665</td><td align="right">0.1444</td><td align="right">🟡&nbsp;&times;0.87</td><td align="right">0.1901</td><td align="right">🟡&nbsp;&times;1.14</td></tr>
<tr><td>M2.53 8.9 deg</td><td align="right">8.9</td><td align="right">0.2243</td><td align="right">0.1967</td><td align="right">🟡&nbsp;&times;0.88</td><td align="right">0.2585</td><td align="right">🟡&nbsp;&times;1.15</td></tr>
</tbody></table>
</details>
