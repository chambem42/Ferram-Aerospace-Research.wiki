[Back to the summary](Validation-Real-Craft)

Aerodynamic centre (Mason), low-speed lift (Salmon), L/D at its published points and subsonic cruise L/D against Mach (Cormery).

<ul><li>Vortex lift, which FAR has no model for, is a third of the real lift by 12 deg.</li><li>2026-12-06: 5 of the fuselage&#x27;s 16 cross-sections had been rejected by CustomProceduralParts and drawn as ellipses (outlines within 10 % of the real ones); fixed, the figures move under 1 %.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/concorde-top.jpg" alt="Concorde in KSP, top view" width="420"></td><td><img src="images/validation/real/concorde-top.jpg" alt="Real Concorde, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/concorde-front.jpg" alt="Concorde in KSP, front view" width="420"></td><td><img src="images/validation/real/concorde-front.jpg" alt="Real Concorde, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/concorde-right.jpg" alt="Concorde in KSP, right side view" width="420"></td><td><img src="images/validation/real/concorde-right.jpg" alt="Real Concorde, right side, drawing" width="420"><br><sub>Real (mirrored)</sub></td></tr>
</table>

<sub>Real views: AIAA 2020 engine design RFP &quot;Let&#x27;s Re-Engine the Concorde&quot;, Fig. 1.2 Concorde Dimensions; AIAA competition document.</sub>

### Concorde&#x27;s subsonic cruise L/D against Mach at CL 0.20, FL290 (the drag rise), with the published points

<sub>Source: Cormery (NASA TM-75464) Table 4: M0.93 cruise 11.47, hold 250 kt FL100 9.27</sub>

<p><img src="images/validation/img/concorde-cruise-ld.png" alt="Concorde&#x27;s subsonic cruise L/D against Mach at CL 0.20, FL290 (the drag rise), with the published points" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>Concorde: LD</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>hold 250 kt FL100</td><td align="right">0.4523</td><td align="right">9.27</td><td align="right">6.205</td><td align="right">🔴&nbsp;&times;0.67</td><td align="right">8.541</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M0.6</td><td align="right">0.6</td><td align="right">&ndash;</td><td align="right">8.657</td><td align="right">&ndash;</td><td align="right">10.73</td><td align="right">&ndash;</td></tr>
<tr><td>M0.7</td><td align="right">0.7</td><td align="right">&ndash;</td><td align="right">8.624</td><td align="right">&ndash;</td><td align="right">11</td><td align="right">&ndash;</td></tr>
<tr><td>M0.8</td><td align="right">0.8</td><td align="right">&ndash;</td><td align="right">8.49</td><td align="right">&ndash;</td><td align="right">11.3</td><td align="right">&ndash;</td></tr>
<tr><td>M0.85</td><td align="right">0.85</td><td align="right">&ndash;</td><td align="right">8.258</td><td align="right">&ndash;</td><td align="right">11.48</td><td align="right">&ndash;</td></tr>
<tr><td>M0.9</td><td align="right">0.9</td><td align="right">&ndash;</td><td align="right">7.392</td><td align="right">&ndash;</td><td align="right">11.71</td><td align="right">&ndash;</td></tr>
<tr><td>M0.93 cruise</td><td align="right">0.93</td><td align="right">11.47</td><td align="right">6.627</td><td align="right">🔴&nbsp;&times;0.58</td><td align="right">11.79</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
<tr><td>M0.95</td><td align="right">0.95</td><td align="right">&ndash;</td><td align="right">6.157</td><td align="right">&ndash;</td><td align="right">11.53</td><td align="right">&ndash;</td></tr>
<tr><td>M0.98</td><td align="right">0.98</td><td align="right">&ndash;</td><td align="right">5.565</td><td align="right">&ndash;</td><td align="right">9.055</td><td align="right">&ndash;</td></tr>
<tr><td>M1</td><td align="right">1</td><td align="right">&ndash;</td><td align="right">4.825</td><td align="right">&ndash;</td><td align="right">7.877</td><td align="right">&ndash;</td></tr>
<tr><td>M1.05</td><td align="right">1.05</td><td align="right">&ndash;</td><td align="right">4.344</td><td align="right">&ndash;</td><td align="right">7.967</td><td align="right">&ndash;</td></tr>
<tr><td>M1.1</td><td align="right">1.1</td><td align="right">&ndash;</td><td align="right">3.814</td><td align="right">&ndash;</td><td align="right">8.08</td><td align="right">&ndash;</td></tr>
<tr><td>M1.2</td><td align="right">1.2</td><td align="right">&ndash;</td><td align="right">2.77</td><td align="right">&ndash;</td><td align="right">8.364</td><td align="right">&ndash;</td></tr>
<tr><td>M1.3</td><td align="right">1.3</td><td align="right">&ndash;</td><td align="right">4.221</td><td align="right">&ndash;</td><td align="right">8.73</td><td align="right">&ndash;</td></tr>
</tbody></table>
</details>

### Concorde L/D at its published operating points: take-off, second segment, approach (low speed) and the M2 cruise

<sub>Source: Table data: Cormery, NASA TM-75464 Table 4 (rotation 3.94 gear down, second segment 4.97, approach 4.35 gear down; M2.0 cruise 7.14 at CL 0.125, ISA+5)</sub>

<p><img src="images/validation/img/concorde-ld-points.png" alt="Concorde L/D at its published operating points: take-off, second segment, approach (low speed) and the M2 cruise" width="600"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>low speed: LD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>approach</td><td align="right">0.6</td><td align="right">4.35</td><td align="right">2.62</td><td align="right">🔴&nbsp;&times;0.60</td><td align="right">4.064</td><td align="right">🟢&nbsp;&times;0.93</td></tr>
<tr><td>second segment</td><td align="right">0.61</td><td align="right">4.97</td><td align="right">2.575</td><td align="right">🔴&nbsp;&times;0.52</td><td align="right">4.026</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>rotation VR 185 t</td><td align="right">0.7892</td><td align="right">3.94</td><td align="right">3.324</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">2.984</td><td align="right">🟡&nbsp;&times;0.76</td></tr>
</tbody></table>
<table><caption>M2 cruise: LD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M2 FL550</td><td align="right">0.125</td><td align="right">7.14</td><td align="right">4.448</td><td align="right">🔴&nbsp;&times;0.62</td><td align="right">7.037</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
</tbody></table>
</details>

### Concorde aerodynamic centre along the climb (% of the root chord c0)

<sub>Source: Mason, Configuration Aerodynamics ch. 10 Fig 10-33 (from the AIAA Concorde case study, Rech &amp; Leyman); solid Xac: Concorde</sub>

<p><img src="images/validation/img/concorde-mason-ac.png" alt="Concorde aerodynamic centre along the climb (% of the root chord c0)" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>Xac: acPctC0</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.5 FL100</td><td align="right">0.5</td><td align="right">55</td><td align="right">57.73</td><td align="right">🟢&nbsp;&times;1.05</td><td align="right">57.81</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M0.7 FL200</td><td align="right">0.7</td><td align="right">56.6</td><td align="right">57.75</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">58.96</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M0.9 FL280</td><td align="right">0.9</td><td align="right">58.4</td><td align="right">57.67</td><td align="right">🟢&nbsp;&times;0.99</td><td align="right">60.98</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M1.02 FL300</td><td align="right">1.02</td><td align="right">64.5</td><td align="right">58.65</td><td align="right">🟢&nbsp;&times;0.91</td><td align="right">66.44</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
<tr><td>M1.5 FL415</td><td align="right">1.5</td><td align="right">62</td><td align="right">67.53</td><td align="right">🟢&nbsp;&times;1.09</td><td align="right">68.98</td><td align="right">🟡&nbsp;&times;1.11</td></tr>
<tr><td>M2 FL550</td><td align="right">2</td><td align="right">61.3</td><td align="right">67.45</td><td align="right">🟡&nbsp;&times;1.10</td><td align="right">68.64</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
</tbody></table>
</details>

### Concorde low-speed lift curve, clean, out of ground effect (FAR&#x27;s predicted sweep at M0.25; the test&#x27;s point: alpha at CL 0.5)

<sub>Source: Salmon, NASA TM-76973 Fig 4 (ONERA, 1969 design data): c. vortex lift (H infinite), d. linear lift; reference CL 0.5 at 12 deg on c</sub>

<p><img src="images/validation/img/concorde-salmon-lift.png" alt="Concorde low-speed lift curve, clean, out of ground effect (FAR&#x27;s predicted sweep at M0.25; the test&#x27;s point: alpha at CL 0.5)" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL 0.5 point: aoaDeg</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>Salmon 12 deg</td><td align="right">0.5</td><td align="right">12</td><td align="right">16.28</td><td align="right">🔴&nbsp;&times;1.36</td><td align="right">13.09</td><td align="right">🟢&nbsp;&times;1.09</td></tr>
</tbody></table>
</details>
