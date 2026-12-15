[Back to the summary](Validation-Real-Craft)

Trimmed lift along the flight envelope (NASA TM-72852), and the SR-71A&#x27;s flight-determined angle-of-attack derivatives, Mach 0.6 to 3 (NASA TP-2002-210718), both on the one craft: FlightGear&#x27;s SR-71 geometry, its chines running to the nose.

<ul><li>Recommended since 2026-12-06 includes planformEdge and flatBodyWing. The chines run 13 m ahead of the wing&#x27;s root, so the wing&#x27;s supersonic edge is the lifting planform&#x27;s: 71 deg against the wing&#x27;s own 57, faded in as the wing&#x27;s own edge turns supersonic and capped at the lift its own edge gives. The chined body is 4 times as broad as it is deep along the root, so it takes none of the wing-body interference meant for a wing beside a round fuselage.</li><li>Supersonic, recommended: SR-71A CNalpha x0.86-1.11 of the flight&#x27;s from Mach 1.5 (upstream x0.89-1.04). Cmalpha x0.76-1.16 to Mach 2.2, then 1.8-2.2 times too stable at Mach 2.5-3 (upstream x1.3-1.5). The YF-12A&#x27;s trimmed lift (TM-72852) x0.80-0.89 (upstream x0.78-0.91). Transonic, CNalpha dips to x0.72 at Mach 1.25.</li><li>Subsonic, both settings make the airplane less stable than the flight: Cmalpha 2.5-2.8 times the flight&#x27;s (unstable) value at Mach 0.6-0.7. At Mach 0.9-0.95, where the flight&#x27;s turns stable, both stay unstable. That wrong sign counts as a factor of 10 off.</li><li>The flight CNalpha lies 15-25 % below the SR-71 simulation&#x27;s predictions (thin lines, the aero model from the wind tunnel), which the report attributes to flexibility and notes its angle-of-attack fit was the weakest; both flight sets take alpha from the nose boom.</li><li>2026-12-06: the nacelles&#x27; cross-sections had been rejected by CustomProceduralParts (each closed on a repeated point) and drawn as ellipses; their real outlines are within 6 % of that, and with them fixed CNalpha moves under 2 % and Cmalpha 5-20 % less stable.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/yf12-top.jpg" alt="YF-12A in KSP, top view" width="420"></td><td><img src="images/validation/real/yf12-top.jpg" alt="Real YF-12A, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/yf12-front.jpg" alt="YF-12A in KSP, front view" width="420"></td><td><img src="images/validation/real/yf12-front.jpg" alt="Real YF-12A, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/yf12-right.jpg" alt="YF-12A in KSP, right side view" width="420"></td><td><img src="images/validation/real/yf12-right.jpg" alt="Real YF-12A, right side, drawing" width="420"></td></tr>
</table>

<sub>Real views: NASA TN D-7900 (Smith &amp; Berry, 1975), Fig. 1; Public domain (NASA).</sub>

### SR-71A angle-of-attack derivatives, Mach 0.6 to 3: normal force slope CNalpha and pitching moment slope Cmalpha (about 0.25 c), on the YF-12A craft (FlightGear&#x27;s SR-71 geometry)

<sub>Source: NASA TP-2002-210718 (Moes and Iliff, SR-71 with externally mounted experiments) p42 Fig 16, baseline configuration: flight-determined derivatives (pEst maximum likelihood about trim, alpha 2.5-6 deg) at high KEAS (circles, thick solid fairing) and low KEAS (crosses, thick dashed), and the simulation&#x27;s predictions from the SR-71 aero model (thin lines). Hollow squares: the test&#x27;s references, read off the low-KEAS fairing from Mach 0.9 and the high-KEAS below it. FAR&#x27;s slopes from its trimmed holds +1 deg (surfaces held at trim)</sub>

<p><img src="images/validation/img/yf12-sr71-1.png" alt="SR-71A angle-of-attack derivatives, Mach 0.6 to 3: normal force slope CNalpha and pitching moment slope Cmalpha (about 0.25 c), on the YF-12A craft (FlightGear&#x27;s SR-71 geometry) (1 of 2)" width="440"><img src="images/validation/img/yf12-sr71-2.png" alt="SR-71A angle-of-attack derivatives, Mach 0.6 to 3: normal force slope CNalpha and pitching moment slope Cmalpha (about 0.25 c), on the YF-12A craft (FlightGear&#x27;s SR-71 geometry) (2 of 2)" width="440"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>CNalpha: CNalpha</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60 2.5 deg</td><td align="right">0.6</td><td align="right">0.0414</td><td align="right">0.04645</td><td align="right">🟡&nbsp;&times;1.12</td><td align="right">0.04672</td><td align="right">🟡&nbsp;&times;1.13</td></tr>
<tr><td>M0.70 2.5 deg</td><td align="right">0.7</td><td align="right">0.0429</td><td align="right">0.04713</td><td align="right">🟢&nbsp;&times;1.10</td><td align="right">0.04738</td><td align="right">🟡&nbsp;&times;1.10</td></tr>
<tr><td>M0.80 3.2 deg</td><td align="right">0.8</td><td align="right">0.0449</td><td align="right">0.04788</td><td align="right">🟢&nbsp;&times;1.07</td><td align="right">0.04834</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M0.90 3.2 deg</td><td align="right">0.9</td><td align="right">0.0491</td><td align="right">0.0472</td><td align="right">🟢&nbsp;&times;0.96</td><td align="right">0.04934</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
<tr><td>M0.95 3.3 deg</td><td align="right">0.95</td><td align="right">0.0491</td><td align="right">0.04533</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.04928</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
<tr><td>M1.10 2.1 deg</td><td align="right">1.1</td><td align="right">0.0449</td><td align="right">0.03836</td><td align="right">🟡&nbsp;&times;0.85</td><td align="right">0.04704</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M1.25 2.5 deg</td><td align="right">1.25</td><td align="right">0.0425</td><td align="right">0.03195</td><td align="right">🟡&nbsp;&times;0.75</td><td align="right">0.03045</td><td align="right">🔴&nbsp;&times;0.72</td></tr>
<tr><td>M1.50 2.9 deg</td><td align="right">1.5</td><td align="right">0.0388</td><td align="right">0.04018</td><td align="right">🟢&nbsp;&times;1.04</td><td align="right">0.04297</td><td align="right">🟡&nbsp;&times;1.11</td></tr>
<tr><td>M1.80 3.6 deg</td><td align="right">1.8</td><td align="right">0.0353</td><td align="right">0.03311</td><td align="right">🟢&nbsp;&times;0.94</td><td align="right">0.0302</td><td align="right">🟡&nbsp;&times;0.86</td></tr>
<tr><td>M2.00 4.3 deg</td><td align="right">2</td><td align="right">0.0334</td><td align="right">0.03052</td><td align="right">🟢&nbsp;&times;0.91</td><td align="right">0.03024</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
<tr><td>M2.20 4.3 deg</td><td align="right">2.2</td><td align="right">0.0319</td><td align="right">0.0284</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.02995</td><td align="right">🟢&nbsp;&times;0.94</td></tr>
<tr><td>M2.50 4.2 deg</td><td align="right">2.5</td><td align="right">0.0292</td><td align="right">0.02593</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.0295</td><td align="right">🟢&nbsp;&times;1.01</td></tr>
<tr><td>M2.80 4.4 deg</td><td align="right">2.8</td><td align="right">0.0268</td><td align="right">0.02418</td><td align="right">🟢&nbsp;&times;0.90</td><td align="right">0.02777</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M3.00 3.9 deg</td><td align="right">3</td><td align="right">0.0251</td><td align="right">0.02267</td><td align="right">🟢&nbsp;&times;0.90</td><td align="right">0.02551</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
</tbody></table>
<table><caption>Cmalpha x 1000: CmAlpha</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60 2.5 deg</td><td align="right">0.6</td><td align="right">1.23</td><td align="right">2.528</td><td align="right">🔴&nbsp;&times;2.06</td><td align="right">3.097</td><td align="right">🔴&nbsp;&times;2.52</td></tr>
<tr><td>M0.70 2.5 deg</td><td align="right">0.7</td><td align="right">0.92</td><td align="right">2.564</td><td align="right">🔴&nbsp;&times;2.79</td><td align="right">2.502</td><td align="right">🔴&nbsp;&times;2.72</td></tr>
<tr><td>M0.80 3.2 deg</td><td align="right">0.8</td><td align="right">0.29</td><td align="right">2.557</td><td align="right">🔴&nbsp;&times;8.82</td><td align="right">1.944</td><td align="right">🔴&nbsp;&times;6.70</td></tr>
<tr><td>M0.90 3.2 deg</td><td align="right">0.9</td><td align="right">-0.11</td><td align="right">4.103</td><td align="right">🔴&nbsp;&times;-37.30</td><td align="right">1.12</td><td align="right">🔴&nbsp;&times;-10.18</td></tr>
<tr><td>M0.95 3.3 deg</td><td align="right">0.95</td><td align="right">-0.63</td><td align="right">3.344</td><td align="right">🔴&nbsp;&times;-5.31</td><td align="right">0.2219</td><td align="right">🔴&nbsp;&times;-0.35</td></tr>
<tr><td>M1.10 2.1 deg</td><td align="right">1.1</td><td align="right">-2.64</td><td align="right">1.72</td><td align="right">🔴&nbsp;&times;-0.65</td><td align="right">-2.965</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
<tr><td>M1.25 2.5 deg</td><td align="right">1.25</td><td align="right">-3.27</td><td align="right">-1.199</td><td align="right">🔴&nbsp;&times;0.37</td><td align="right">-3.015</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M1.50 2.9 deg</td><td align="right">1.5</td><td align="right">-2.64</td><td align="right">-1.722</td><td align="right">🔴&nbsp;&times;0.65</td><td align="right">-2.908</td><td align="right">🟡&nbsp;&times;1.10</td></tr>
<tr><td>M1.80 3.6 deg</td><td align="right">1.8</td><td align="right">-1.78</td><td align="right">-1.501</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">-1.353</td><td align="right">🟡&nbsp;&times;0.76</td></tr>
<tr><td>M2.00 4.3 deg</td><td align="right">2</td><td align="right">-1.38</td><td align="right">-1.414</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">-1.243</td><td align="right">🟢&nbsp;&times;0.90</td></tr>
<tr><td>M2.20 4.3 deg</td><td align="right">2.2</td><td align="right">-1.15</td><td align="right">-1.239</td><td align="right">🟢&nbsp;&times;1.08</td><td align="right">-1.331</td><td align="right">🟡&nbsp;&times;1.16</td></tr>
<tr><td>M2.50 4.2 deg</td><td align="right">2.5</td><td align="right">-0.8</td><td align="right">-1.02</td><td align="right">🔴&nbsp;&times;1.28</td><td align="right">-1.437</td><td align="right">🔴&nbsp;&times;1.80</td></tr>
<tr><td>M2.80 4.4 deg</td><td align="right">2.8</td><td align="right">-0.57</td><td align="right">-0.8543</td><td align="right">🔴&nbsp;&times;1.50</td><td align="right">-1.216</td><td align="right">🔴&nbsp;&times;2.13</td></tr>
<tr><td>M3.00 3.9 deg</td><td align="right">3</td><td align="right">-0.49</td><td align="right">-0.7229</td><td align="right">🔴&nbsp;&times;1.48</td><td align="right">-1.053</td><td align="right">🔴&nbsp;&times;2.15</td></tr>
</tbody></table>
</details>

### YF-12A trimmed 1 g flight: lift coefficient at the flown angle of attack, Mach 0.7 to 3

<sub>Source: Table data: Gilyard &amp; Hill, NASA TM-72852 Table 1 (flight; CL = W/qS from KEAS and weight; nose-boom alpha); trimmed about each flight&#x27;s CG</sub>

<p><img src="images/validation/img/yf12-trim.png" alt="YF-12A trimmed 1 g flight: lift coefficient at the flown angle of attack, Mach 0.7 to 3" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>CL: CL</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.70 2.5 deg</td><td align="right">0.698</td><td align="right">0.0964</td><td align="right">0.1117</td><td align="right">🟡&nbsp;&times;1.16</td><td align="right">0.1096</td><td align="right">🟡&nbsp;&times;1.14</td></tr>
<tr><td>M0.81 3.2 deg</td><td align="right">0.814</td><td align="right">0.1318</td><td align="right">0.1499</td><td align="right">🟡&nbsp;&times;1.14</td><td align="right">0.1438</td><td align="right">🟢&nbsp;&times;1.09</td></tr>
<tr><td>M0.90 3.2 deg</td><td align="right">0.898</td><td align="right">0.1342</td><td align="right">0.1663</td><td align="right">🟡&nbsp;&times;1.24</td><td align="right">0.1451</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M0.94 3.3 deg</td><td align="right">0.944</td><td align="right">0.1344</td><td align="right">0.1693</td><td align="right">🔴&nbsp;&times;1.26</td><td align="right">0.1461</td><td align="right">🟢&nbsp;&times;1.09</td></tr>
<tr><td>M1.11 2.1 deg</td><td align="right">1.108</td><td align="right">0.1012</td><td align="right">0.1145</td><td align="right">🟡&nbsp;&times;1.13</td><td align="right">0.08386</td><td align="right">🟡&nbsp;&times;0.83</td></tr>
<tr><td>M1.22 2.1 deg</td><td align="right">1.218</td><td align="right">0.0965</td><td align="right">0.1237</td><td align="right">🔴&nbsp;&times;1.28</td><td align="right">0.09181</td><td align="right">🟢&nbsp;&times;0.95</td></tr>
<tr><td>M1.40 2.5 deg</td><td align="right">1.402</td><td align="right">0.1031</td><td align="right">0.09037</td><td align="right">🟡&nbsp;&times;0.88</td><td align="right">0.09175</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M1.60 2.9 deg</td><td align="right">1.602</td><td align="right">0.1006</td><td align="right">0.08938</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.08088</td><td align="right">🟡&nbsp;&times;0.80</td></tr>
<tr><td>M2.04 4.4 deg</td><td align="right">2.041</td><td align="right">0.1221</td><td align="right">0.1115</td><td align="right">🟢&nbsp;&times;0.91</td><td align="right">0.1064</td><td align="right">🟡&nbsp;&times;0.87</td></tr>
<tr><td>M2.20 4.3 deg</td><td align="right">2.196</td><td align="right">0.1189</td><td align="right">0.1067</td><td align="right">🟡&nbsp;&times;0.90</td><td align="right">0.1059</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M2.41 4.2 deg</td><td align="right">2.407</td><td align="right">0.1155</td><td align="right">0.09733</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.101</td><td align="right">🟡&nbsp;&times;0.87</td></tr>
<tr><td>M2.59 4.2 deg</td><td align="right">2.591</td><td align="right">0.1103</td><td align="right">0.09088</td><td align="right">🟡&nbsp;&times;0.82</td><td align="right">0.09796</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M2.78 4.4 deg</td><td align="right">2.783</td><td align="right">0.1112</td><td align="right">0.0918</td><td align="right">🟡&nbsp;&times;0.83</td><td align="right">0.09819</td><td align="right">🟡&nbsp;&times;0.88</td></tr>
<tr><td>M2.91 3.9 deg</td><td align="right">2.91</td><td align="right">0.0988</td><td align="right">0.0781</td><td align="right">🟡&nbsp;&times;0.79</td><td align="right">0.08156</td><td align="right">🟡&nbsp;&times;0.83</td></tr>
<tr><td>M2.99 3.9 deg</td><td align="right">2.985</td><td align="right">0.0986</td><td align="right">0.07714</td><td align="right">🟡&nbsp;&times;0.78</td><td align="right">0.0805</td><td align="right">🟡&nbsp;&times;0.82</td></tr>
</tbody></table>
</details>
