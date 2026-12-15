[Back to the summary](Validation-Real-Craft)

Lift, base-corrected drag and pitching moment about 0.25 c, not trimmed (canard flap and elevons 0), against NASA TP-1514 Fig 17 (0.03-scale model in the Ames tunnels): Mach 0.6 to 1.4 with the wing tips level, 1.6 to 2.53 with them folded 65 deg.

<ul><li>The craft&#x27;s inlets (crafts/xb70_inlets.py): two AJE intakes of the real 3.61 m2 capture each fill the inlet face, each opening 2.19 x 1.68 m from the wing&#x27;s underside to the cowl lip, the duct box tapering out behind them to its full 9.16 x 2.30 m. FAR ducts 7.1 m2 of the real 7.2 (until 2026-12-06 the openings were short: 0.35 m of blunt cowl face showed below them and FAR ducted 5.5 m2). The fuselage (crafts/xb70_fuselage.py) has its build&#x27;s flat-sided cross-sections; CustomProceduralParts had rejected 34 of 36 and drawn ellipses.</li><li>The tunnel model was built to the airplane&#x27;s twisted, cambered design shape: with the tips level its zero lift is at +0.9 to +1.1 deg (Mach 0.6-1.4). The craft&#x27;s B9 wing is a flat plate, so on the Mach 0.6-1.4 craft the main wing, with the fins and the whole nacelle on it, is turned 1.0 deg nose down (crafts/xb70_incidence.py): FAR&#x27;s lift at 1.8 deg, Mach 0.6, is now the tunnel&#x27;s (0.0405 against 0.0408). The folded-tip craft stays flat: there the tunnel&#x27;s zero lift is +0.3 to +0.65 deg, near what the cowl&#x27;s sloped underside gives FAR.</li><li>Lift slope, recommended: x0.99 of the tunnel&#x27;s at Mach 0.6, x0.88-0.89 at 0.95-1.2, x1.04 at 1.6 and x1.21 at 2.53 with the tips folded (upstream x0.97, 0.78, 0.48, 0.69 and 0.86). Both wings sit on a flat body (the duct box, 2.6 times as broad as deep along the root), which flatBodyWing gives no wing-body interference factors.</li><li>Mach 2.53&#x27;s lowest angle has too little lift: 0.025 against 0.046 (x0.55). It fell when the inlets were made to fill the face: the blunt face&#x27;s area step had given FAR slender-body lift, standing in for the real nacelle&#x27;s compression lift, which FAR does not model for a ducted inlet. A known gap, not tuned out with geometry. At Mach 1.2 the lowest angle has too much (x1.42).</li><li>Stability (dCm/dCL about 0.25 c), recommended: -0.037, -0.086, -0.087 and -0.119 at Mach 0.6, 0.95, 1.2 and 1.4 against the tunnel&#x27;s -0.026, -0.080, -0.121 and -0.137; folded tips -0.002, -0.048 and -0.057 at Mach 1.6, 2.1 and 2.53 against -0.064, -0.061 and -0.059 (Mach 1.6 near neutral). Upstream: +0.012 to -0.031, close to neutral throughout.</li><li>Drag at the lowest angle, recommended: CD 0.017 against the tunnel&#x27;s 0.009 at Mach 0.6, 0.016 against 0.012 at 0.95, 0.027-0.030 against 0.012-0.013 at Mach 1.2-1.4 and 0.037-0.043 against 0.011-0.012 with the tips folded. The upstream settings&#x27; 0.006-0.025 lie closer. Below Mach 1 FAR&#x27;s base drag on the box (CD about 0.011) is most of the difference, since the tunnel corrected its base to free-stream pressure. Supersonic, the recommended body pressure drag is about twice upstream&#x27;s (open). Drag and Cm are drawn but left out of the tables.</li><li>planformEdge changes nothing here: no flat body runs ahead of the wing root.</li></ul>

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
<tr><td>M0.60 1.8 deg</td><td align="right">1.76</td><td align="right">0.0408</td><td align="right">0.03987</td><td align="right">🟢&nbsp;&times;0.98</td><td align="right">0.04048</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M0.60 2.9 deg</td><td align="right">2.86</td><td align="right">0.0854</td><td align="right">0.0867</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">0.08749</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M0.60 4 deg</td><td align="right">4.01</td><td align="right">0.1306</td><td align="right">0.1356</td><td align="right">🟢&nbsp;&times;1.04</td><td align="right">0.1369</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M0.60 5.2 deg</td><td align="right">5.19</td><td align="right">0.1866</td><td align="right">0.1858</td><td align="right">🟢&nbsp;&times;1.00</td><td align="right">0.1879</td><td align="right">🟢&nbsp;&times;1.01</td></tr>
<tr><td>M0.60 6.4 deg</td><td align="right">6.37</td><td align="right">0.2432</td><td align="right">0.2357</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.239</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M0.60 7.5 deg</td><td align="right">7.5</td><td align="right">0.2911</td><td align="right">0.2832</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.2881</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E1B2K1N2C1V1G7: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m095-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m095-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m095-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 0.95, wing tips 0 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.95 1.9 deg</td><td align="right">1.85</td><td align="right">0.0408</td><td align="right">0.04411</td><td align="right">🟢&nbsp;&times;1.08</td><td align="right">0.04837</td><td align="right">🟡&nbsp;&times;1.19</td></tr>
<tr><td>M0.95 3.1 deg</td><td align="right">3.14</td><td align="right">0.1056</td><td align="right">0.098</td><td align="right">🟢&nbsp;&times;0.93</td><td align="right">0.1057</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
<tr><td>M0.95 4.4 deg</td><td align="right">4.41</td><td align="right">0.1655</td><td align="right">0.1488</td><td align="right">🟡&nbsp;&times;0.90</td><td align="right">0.1626</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M0.95 5.8 deg</td><td align="right">5.75</td><td align="right">0.2417</td><td align="right">0.2021</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.2237</td><td align="right">🟢&nbsp;&times;0.93</td></tr>
<tr><td>M0.95 7.1 deg</td><td align="right">7.14</td><td align="right">0.312</td><td align="right">0.257</td><td align="right">🟡&nbsp;&times;0.82</td><td align="right">0.2872</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E1B2K1N2C1V1G7: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m120-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m120-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m120-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.20, wing tips 0 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.20 1.9 deg</td><td align="right">1.94</td><td align="right">0.0434</td><td align="right">0.04497</td><td align="right">🟢&nbsp;&times;1.04</td><td align="right">0.06144</td><td align="right">🔴&nbsp;&times;1.42</td></tr>
<tr><td>M1.20 3.2 deg</td><td align="right">3.17</td><td align="right">0.1053</td><td align="right">0.08137</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.1109</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M1.20 4.5 deg</td><td align="right">4.45</td><td align="right">0.1687</td><td align="right">0.1103</td><td align="right">🔴&nbsp;&times;0.65</td><td align="right">0.1664</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M1.20 5.9 deg</td><td align="right">5.85</td><td align="right">0.2371</td><td align="right">0.1411</td><td align="right">🔴&nbsp;&times;0.60</td><td align="right">0.2306</td><td align="right">🟢&nbsp;&times;0.97</td></tr>
<tr><td>M1.20 7.1 deg</td><td align="right">7.13</td><td align="right">0.3011</td><td align="right">0.1688</td><td align="right">🔴&nbsp;&times;0.56</td><td align="right">0.2896</td><td align="right">🟢&nbsp;&times;0.96</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E2B1K1N2C1V1G1: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m160-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m160-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m160-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 1.60, wing tips 65 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.60 2.1 deg</td><td align="right">2.09</td><td align="right">0.0541</td><td align="right">0.05203</td><td align="right">🟢&nbsp;&times;0.96</td><td align="right">0.05317</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M1.60 4.6 deg</td><td align="right">4.55</td><td align="right">0.1378</td><td align="right">0.1108</td><td align="right">🟡&nbsp;&times;0.80</td><td align="right">0.1431</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M1.60 7 deg</td><td align="right">7.04</td><td align="right">0.2281</td><td align="right">0.1728</td><td align="right">🟡&nbsp;&times;0.76</td><td align="right">0.2377</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M1.60 8.3 deg</td><td align="right">8.27</td><td align="right">0.2778</td><td align="right">0.2054</td><td align="right">🔴&nbsp;&times;0.74</td><td align="right">0.2866</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
</tbody></table>
</details>

### XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg

<sub>Source: Daugherty, NASA TP-1514 Fig 17 (0.03-scale model in the Ames 11 ft and 9x7 ft tunnels, complete configuration W1E2B1K1N2C1V1G1: circles). Drag base-corrected, the ducts&#x27; internal drag out; canard flap and elevons 0, not trimmed. Hollow squares: the test&#x27;s references read off the circles</sub>

<p><img src="images/validation/img/xb70-m253-1.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (1 of 3)" width="440"><img src="images/validation/img/xb70-m253-2.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (2 of 3)" width="440"><img src="images/validation/img/xb70-m253-3.png" alt="XB-70A lift curve, drag polar and pitching moment (about 0.25 c), Mach 2.53, wing tips 65 deg (3 of 3)" width="440"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL(alpha): CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M2.53 2.1 deg</td><td align="right">2.07</td><td align="right">0.0459</td><td align="right">0.04693</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">0.02505</td><td align="right">🔴&nbsp;&times;0.55</td></tr>
<tr><td>M2.53 4.3 deg</td><td align="right">4.28</td><td align="right">0.1043</td><td align="right">0.09528</td><td align="right">🟢&nbsp;&times;0.91</td><td align="right">0.0948</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
<tr><td>M2.53 6.6 deg</td><td align="right">6.63</td><td align="right">0.1665</td><td align="right">0.1485</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.1698</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M2.53 8.9 deg</td><td align="right">8.9</td><td align="right">0.2243</td><td align="right">0.2012</td><td align="right">🟡&nbsp;&times;0.90</td><td align="right">0.2403</td><td align="right">🟢&nbsp;&times;1.07</td></tr>
</tbody></table>
</details>
