[Back to the summary](Validation-Real-Craft)

STS-1&#x27;s ascent, Mach 0.6 to 3.2, engines off and running (NASA CP-2283: STS-1 flight forebody, Fig 14; STS-2 flight base drag, Fig 6).

<ul><li>FAR now gives base drag to steps partway along the body: the tank&#x27;s aft dome, the booster skirts and the orbiter&#x27;s base. Below Mach 1 that took FAR from 0.025 to 0.12 against the real 0.26.</li><li>FAR&#x27;s engines-running base drag (CA 0.098) now matches the flight&#x27;s (0.094). The rest of the gap below Mach 1 is the forebody, about 0.03 against 0.17.</li><li>Above Mach 1 FAR is 1.2-1.7x high, above even the real forebody alone. Not investigated yet.</li><li>The two errors don&#x27;t cancel over the climb. A 2D point-mass sim of the first stage, fitted to CR-179077&#x27;s Mach-time points with the flight CA curve, puts drag losses to SRB burnout at 133 m/s with the flight CA and 160 m/s with FAR&#x27;s. Below Mach 1 FAR saves 11 m/s, above it costs 38 m/s. Flown with the same gravity turn, FAR&#x27;s stack reaches burnout 31 m/s slower at about the same altitude.</li><li>The test engines&#x27; nozzle exits are undersized (the stock Vector tapers): SSMEs about 1.4 m against 2.3 m, boosters 2.5 m against 3.77 m. Effect on CA 0.012 or less.</li><li>At zero angle of attack FAR&#x27;s body model gives the stack a lift coefficient of 0.06-0.14: the cross-sections&#x27; centres rise and fall where the orbiter starts and ends, and FAR tilts those sections&#x27; axes by up to 10 deg. The lift on them points slightly forward, -0.02 to -0.035 in CA. A cambered body shouldn&#x27;t get thrust from its own lift, so this is a FAR artifact.</li><li>NASA&#x27;s own pre-flight wind-tunnel forebody was 0.10-0.12 below Mach 1, against 0.17 from STS-1&#x27;s flight; the paper puts the difference down to plume effects on the aft body. FAR&#x27;s remaining gap to the wind-tunnel value is interference between the nearly touching bodies, protuberances, and the artifact above.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/shuttle-top.jpg" alt="Space Shuttle in KSP, top view" width="420"></td><td><img src="images/validation/real/shuttle-top.jpg" alt="Real Space Shuttle, top, drawing" width="420"><br><sub>Real (top (orbiter side))</sub></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/shuttle-front.jpg" alt="Space Shuttle in KSP, front view" width="420"></td><td><img src="images/validation/real/shuttle-front.jpg" alt="Real Space Shuttle, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/shuttle-right.jpg" alt="Space Shuttle in KSP, right side view" width="420"></td><td><img src="images/validation/real/shuttle-right.jpg" alt="Real Space Shuttle, right side, drawing" width="420"></td></tr>
</table>

<sub>Real views: <a href="https://commons.wikimedia.org/wiki/File:Elevations_of_the_Space_Shuttle_Launch_Stack_Assembly_-_Space_Transportation_System,_Lyndon_B._Johnson_Space_Center,_2101_NASA_Parkway,_Houston,_Harris_County,_TX_HAER_TX-116_(sheet_3_of_6).tif">HAER TX-116 sheet 3, Full Stack Elevations (J. Klimek)</a>; Public domain.</sub>

### Space Shuttle launch vehicle axial force coefficient against Mach at zero angle of attack (2690 ft2 reference): FAR&#x27;s whole stack, its bases included, power off and with the SSMEs and boosters running, on STS-1&#x27;s flight-extracted forebody

<sub>Source: NASA CP-2283 (Shuttle Performance: Lessons Learned, 1983; NTRS 19840002048) p30 Fig 14 left: STS-1 vehicle forebody axial force, flight data (x) against the nominal prediction (solid) and its variations (dotted); hollow squares: the test&#x27;s readings of the flight data</sub>

<p><img src="images/validation/img/shuttle-fig14.png" alt="Space Shuttle launch vehicle axial force coefficient against Mach at zero angle of attack (2690 ft2 reference): FAR&#x27;s whole stack, its bases included, power off and with the SSMEs and boosters running, on STS-1&#x27;s flight-extracted forebody" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>power on (forebody + bases): CAon</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60</td><td align="right">0.5799</td><td align="right">0.17</td><td align="right">0.01297</td><td align="right">🔴&nbsp;&times;0.08</td><td align="right">0.1239</td><td align="right">🔴&nbsp;&times;0.73</td></tr>
<tr><td>M0.80</td><td align="right">0.7742</td><td align="right">0.165</td><td align="right">0.01274</td><td align="right">🔴&nbsp;&times;0.08</td><td align="right">0.1226</td><td align="right">🔴&nbsp;&times;0.74</td></tr>
<tr><td>M0.90</td><td align="right">0.8729</td><td align="right">0.21</td><td align="right">0.0587</td><td align="right">🔴&nbsp;&times;0.28</td><td align="right">0.1203</td><td align="right">🔴&nbsp;&times;0.57</td></tr>
<tr><td>M1.05</td><td align="right">1.016</td><td align="right">0.285</td><td align="right">0.1773</td><td align="right">🔴&nbsp;&times;0.62</td><td align="right">0.4265</td><td align="right">🔴&nbsp;&times;1.50</td></tr>
<tr><td>M1.25</td><td align="right">1.219</td><td align="right">0.33</td><td align="right">0.1742</td><td align="right">🔴&nbsp;&times;0.53</td><td align="right">0.4102</td><td align="right">🟡&nbsp;&times;1.24</td></tr>
<tr><td>M1.40</td><td align="right">1.371</td><td align="right">0.347</td><td align="right">0.1693</td><td align="right">🔴&nbsp;&times;0.49</td><td align="right">0.3807</td><td align="right">🟢&nbsp;&times;1.10</td></tr>
<tr><td>M2.00</td><td align="right">1.993</td><td align="right">0.339</td><td align="right">0.1599</td><td align="right">🔴&nbsp;&times;0.47</td><td align="right">0.2835</td><td align="right">🟡&nbsp;&times;0.84</td></tr>
<tr><td>M2.40</td><td align="right">2.398</td><td align="right">0.336</td><td align="right">0.1697</td><td align="right">🔴&nbsp;&times;0.51</td><td align="right">0.323</td><td align="right">🟢&nbsp;&times;0.96</td></tr>
<tr><td>M2.80</td><td align="right">2.8</td><td align="right">0.347</td><td align="right">0.1717</td><td align="right">🔴&nbsp;&times;0.49</td><td align="right">0.3154</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
<tr><td>M3.20</td><td align="right">3.203</td><td align="right">0.387</td><td align="right">0.1683</td><td align="right">🔴&nbsp;&times;0.43</td><td align="right">0.2881</td><td align="right">🔴&nbsp;&times;0.74</td></tr>
</tbody></table>
</details>

### Space Shuttle launch vehicle total axial force coefficient along STS-1&#x27;s ascent (Mach 0.6 at 2.8 km to 3.2 at 27 km), zero angle of attack: FAR power off and on against the real total (forebody + bases)

<sub>Source: Real total = STS-1 flight forebody (CP-2283 Fig 14) + STS-2 flight base axial force at the same altitude (CP-2283 Fig 6), NTRS 19840002048; hollow squares: that total, and the forebody alone (grey)</sub>

<p><img src="images/validation/img/shuttle-total.png" alt="Space Shuttle launch vehicle total axial force coefficient along STS-1&#x27;s ascent (Mach 0.6 at 2.8 km to 3.2 at 27 km), zero angle of attack: FAR power off and on against the real total (forebody + bases)" width="600"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>power on: CAon</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60</td><td align="right">0.5799</td><td align="right">0.264</td><td align="right">0.01297</td><td align="right">🔴&nbsp;&times;0.05</td><td align="right">0.1239</td><td align="right">🔴&nbsp;&times;0.47</td></tr>
<tr><td>M0.80</td><td align="right">0.7742</td><td align="right">0.242</td><td align="right">0.01274</td><td align="right">🔴&nbsp;&times;0.05</td><td align="right">0.1226</td><td align="right">🔴&nbsp;&times;0.51</td></tr>
<tr><td>M0.90</td><td align="right">0.8729</td><td align="right">0.279</td><td align="right">0.0587</td><td align="right">🔴&nbsp;&times;0.21</td><td align="right">0.1203</td><td align="right">🔴&nbsp;&times;0.43</td></tr>
<tr><td>M1.05</td><td align="right">1.016</td><td align="right">0.362</td><td align="right">0.1773</td><td align="right">🔴&nbsp;&times;0.49</td><td align="right">0.4265</td><td align="right">🟡&nbsp;&times;1.18</td></tr>
<tr><td>M1.25</td><td align="right">1.219</td><td align="right">0.39</td><td align="right">0.1742</td><td align="right">🔴&nbsp;&times;0.45</td><td align="right">0.4102</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M1.40</td><td align="right">1.371</td><td align="right">0.384</td><td align="right">0.1693</td><td align="right">🔴&nbsp;&times;0.44</td><td align="right">0.3807</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M2.00</td><td align="right">1.993</td><td align="right">0.324</td><td align="right">0.1599</td><td align="right">🔴&nbsp;&times;0.49</td><td align="right">0.2835</td><td align="right">🟡&nbsp;&times;0.87</td></tr>
<tr><td>M2.40</td><td align="right">2.398</td><td align="right">0.309</td><td align="right">0.1697</td><td align="right">🔴&nbsp;&times;0.55</td><td align="right">0.323</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M2.80</td><td align="right">2.8</td><td align="right">0.307</td><td align="right">0.1717</td><td align="right">🔴&nbsp;&times;0.56</td><td align="right">0.3154</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
<tr><td>M3.20</td><td align="right">3.203</td><td align="right">0.329</td><td align="right">0.1683</td><td align="right">🔴&nbsp;&times;0.51</td><td align="right">0.2881</td><td align="right">🟡&nbsp;&times;0.88</td></tr>
</tbody></table>
<table><caption>power off (ref: forebody alone): CAoff</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.60</td><td align="right">0.5799</td><td align="right">0.17</td><td align="right">0.013</td><td align="right">🔴&nbsp;&times;0.08</td><td align="right">0.1373</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>M0.80</td><td align="right">0.7742</td><td align="right">0.165</td><td align="right">0.01293</td><td align="right">🔴&nbsp;&times;0.08</td><td align="right">0.1224</td><td align="right">🔴&nbsp;&times;0.74</td></tr>
<tr><td>M0.90</td><td align="right">0.8729</td><td align="right">0.21</td><td align="right">0.09042</td><td align="right">🔴&nbsp;&times;0.43</td><td align="right">0.1166</td><td align="right">🔴&nbsp;&times;0.56</td></tr>
<tr><td>M1.05</td><td align="right">1.016</td><td align="right">0.285</td><td align="right">0.1773</td><td align="right">🔴&nbsp;&times;0.62</td><td align="right">0.4263</td><td align="right">🔴&nbsp;&times;1.50</td></tr>
<tr><td>M1.25</td><td align="right">1.219</td><td align="right">0.33</td><td align="right">0.1737</td><td align="right">🔴&nbsp;&times;0.53</td><td align="right">0.404</td><td align="right">🟡&nbsp;&times;1.22</td></tr>
<tr><td>M1.40</td><td align="right">1.371</td><td align="right">0.347</td><td align="right">0.1684</td><td align="right">🔴&nbsp;&times;0.49</td><td align="right">0.3746</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M2.00</td><td align="right">1.993</td><td align="right">0.339</td><td align="right">0.1602</td><td align="right">🔴&nbsp;&times;0.47</td><td align="right">0.2848</td><td align="right">🟡&nbsp;&times;0.84</td></tr>
<tr><td>M2.40</td><td align="right">2.398</td><td align="right">0.336</td><td align="right">0.1699</td><td align="right">🔴&nbsp;&times;0.51</td><td align="right">0.3233</td><td align="right">🟢&nbsp;&times;0.96</td></tr>
<tr><td>M2.80</td><td align="right">2.8</td><td align="right">0.347</td><td align="right">0.172</td><td align="right">🔴&nbsp;&times;0.50</td><td align="right">0.3158</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
<tr><td>M3.20</td><td align="right">3.203</td><td align="right">0.387</td><td align="right">0.1687</td><td align="right">🔴&nbsp;&times;0.44</td><td align="right">0.2886</td><td align="right">🔴&nbsp;&times;0.75</td></tr>
</tbody></table>
</details>
