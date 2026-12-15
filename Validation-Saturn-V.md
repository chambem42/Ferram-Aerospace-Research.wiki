[Back to the summary](Validation-Real-Craft)

AS-503&#x27;s first-stage ascent, Mach 0.54 to 5.6, engines off and running (Boeing D5-15796-1: Fig 2-8 forebody from wind tunnel, Fig 2-7 base pressure measured in flight).

<ul><li>Engines running, each F-1&#x27;s share of the base is its nozzle exit (FAR now uses the engine&#x27;s last cross-section, not its widest).</li><li>Below Mach 1 the total matches only because two errors cancel: the base drag is about 2x the real one and the forebody about 0.4x.</li><li>Above Mach 2 FAR has nothing for the plumes pushing on the base, so the total runs 1.3-2.2x high.</li><li>Boeing&#x27;s forebody figure includes the drag on the engine fairings&#x27; aft faces, which FAR counts in its base and tail. Compare totals, not the forebody alone.</li><li>FAR&#x27;s turbulent skin friction (Prandtl&#x27;s 1/5-power law) is 0.75 of the Prandtl-Schlichting law&#x27;s at the Saturn V&#x27;s Reynolds number (10^9). With the new Schlichting option on, the Saturn V&#x27;s subsonic total rises by 0.02 and the Shuttle&#x27;s by 0.009, the 737&#x27;s cruise L/D goes from x1.04 to x0.99 and Concorde&#x27;s from x1.03 to x0.97. The option is off by default.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/saturnv-top.jpg" alt="Saturn V in KSP, top view" width="420"></td><td></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/saturnv-front.jpg" alt="Saturn V in KSP, front view" width="420"></td><td></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/saturnv-right.jpg" alt="Saturn V in KSP, right side view" width="420"></td><td><img src="images/validation/real/saturnv-right.jpg" alt="Real Saturn V, right side, drawing" width="420"><br><sub>Real (side)</sub></td></tr>
</table>

<sub>Real views: Boeing D5-15796-1 (AS-501/502/503 aerodynamic environment), Fig. 6-1 Saturn V Configuration; NASA contractor report. Only a side view was found (a rocket&#x27;s other views are much alike).</sub>

### Saturn V axial force coefficient against Mach at zero angle of attack (10.06 m reference diameter): FAR&#x27;s whole vehicle, its base included, power off and with the F-1s running, on the real forebody&#x27;s

<sub>Source: Boeing D5-15796-1, Saturn V Aerothermodynamics Flight Evaluation Summary AS-501 to AS-503 (NTRS 20160013592) Fig 2-8: forebody only, predicted from wind-tunnel data; solid AS-502/503 (the test&#x27;s reference), dash-dot AS-501 (base flow deflectors)</sub>

<p><img src="images/validation/img/saturnv-fig28.png" alt="Saturn V axial force coefficient against Mach at zero angle of attack (10.06 m reference diameter): FAR&#x27;s whole vehicle, its base included, power off and with the F-1s running, on the real forebody&#x27;s" width="600"></p>

<details><summary>The points (1 table)</summary>
<table><caption>power on (forebody + base): CAon</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.54</td><td align="right">0.5239</td><td align="right">0.15</td><td align="right">0.006332</td><td align="right">🔴&nbsp;&times;0.04</td><td align="right">0.3356</td><td align="right">🔴&nbsp;&times;2.24</td></tr>
<tr><td>M0.80</td><td align="right">0.7766</td><td align="right">0.206</td><td align="right">0.04924</td><td align="right">🔴&nbsp;&times;0.24</td><td align="right">0.3322</td><td align="right">🔴&nbsp;&times;1.61</td></tr>
<tr><td>M1.14</td><td align="right">1.111</td><td align="right">0.536</td><td align="right">0.1987</td><td align="right">🔴&nbsp;&times;0.37</td><td align="right">0.6037</td><td align="right">🟡&nbsp;&times;1.13</td></tr>
<tr><td>M1.58</td><td align="right">1.557</td><td align="right">0.495</td><td align="right">0.2027</td><td align="right">🔴&nbsp;&times;0.41</td><td align="right">0.4689</td><td align="right">🟢&nbsp;&times;0.95</td></tr>
<tr><td>M2.11</td><td align="right">2.103</td><td align="right">0.415</td><td align="right">0.2242</td><td align="right">🔴&nbsp;&times;0.54</td><td align="right">0.411</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M2.69</td><td align="right">2.694</td><td align="right">0.377</td><td align="right">0.2385</td><td align="right">🔴&nbsp;&times;0.63</td><td align="right">0.4297</td><td align="right">🟡&nbsp;&times;1.14</td></tr>
<tr><td>M3.31</td><td align="right">3.315</td><td align="right">0.348</td><td align="right">0.2424</td><td align="right">🔴&nbsp;&times;0.70</td><td align="right">0.3764</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M3.96</td><td align="right">3.964</td><td align="right">0.31</td><td align="right">0.2428</td><td align="right">🟡&nbsp;&times;0.78</td><td align="right">0.2896</td><td align="right">🟢&nbsp;&times;0.93</td></tr>
<tr><td>M4.65</td><td align="right">4.628</td><td align="right">0.25</td><td align="right">0.2507</td><td align="right">🟢&nbsp;&times;1.00</td><td align="right">0.2238</td><td align="right">🟡&nbsp;&times;0.90</td></tr>
<tr><td>M5.60</td><td align="right">5.553</td><td align="right">0.205</td><td align="right">0.2783</td><td align="right">🔴&nbsp;&times;1.36</td><td align="right">0.2293</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
</tbody></table>
</details>

### Saturn V total axial force coefficient along AS-503&#x27;s ascent (Mach 0.54 at 3 km to 5.6 at 48 km), zero angle of attack: FAR power off and on against the real total (forebody + base)

<sub>Source: Real total = Fig 2-8 forebody (AS-502/503) - 0.798 x Fig 2-7 base pressure (AS-503 flight) / q, Boeing D5-15796-1 (NTRS 20160013592); hollow squares: that total, and the forebody alone (grey)</sub>

<p><img src="images/validation/img/saturnv-total.png" alt="Saturn V total axial force coefficient along AS-503&#x27;s ascent (Mach 0.54 at 3 km to 5.6 at 48 km), zero angle of attack: FAR power off and on against the real total (forebody + base)" width="600"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>power on: CAon</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.54</td><td align="right">0.5239</td><td align="right">0.271</td><td align="right">0.006332</td><td align="right">🔴&nbsp;&times;0.02</td><td align="right">0.3356</td><td align="right">🟡&nbsp;&times;1.24</td></tr>
<tr><td>M0.80</td><td align="right">0.7766</td><td align="right">0.3261</td><td align="right">0.04924</td><td align="right">🔴&nbsp;&times;0.15</td><td align="right">0.3322</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M1.14</td><td align="right">1.111</td><td align="right">0.6064</td><td align="right">0.1987</td><td align="right">🔴&nbsp;&times;0.33</td><td align="right">0.6037</td><td align="right">🟢&nbsp;&times;1.00</td></tr>
<tr><td>M1.58</td><td align="right">1.557</td><td align="right">0.4542</td><td align="right">0.2027</td><td align="right">🔴&nbsp;&times;0.45</td><td align="right">0.4689</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
<tr><td>M2.11</td><td align="right">2.103</td><td align="right">0.317</td><td align="right">0.2242</td><td align="right">🔴&nbsp;&times;0.71</td><td align="right">0.411</td><td align="right">🔴&nbsp;&times;1.30</td></tr>
<tr><td>M2.69</td><td align="right">2.694</td><td align="right">0.2593</td><td align="right">0.2385</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.4297</td><td align="right">🔴&nbsp;&times;1.66</td></tr>
<tr><td>M3.31</td><td align="right">3.315</td><td align="right">0.1982</td><td align="right">0.2424</td><td align="right">🟡&nbsp;&times;1.22</td><td align="right">0.3764</td><td align="right">🔴&nbsp;&times;1.90</td></tr>
<tr><td>M3.96</td><td align="right">3.964</td><td align="right">0.1862</td><td align="right">0.2428</td><td align="right">🔴&nbsp;&times;1.30</td><td align="right">0.2896</td><td align="right">🔴&nbsp;&times;1.55</td></tr>
<tr><td>M4.65</td><td align="right">4.628</td><td align="right">0.1585</td><td align="right">0.2507</td><td align="right">🔴&nbsp;&times;1.58</td><td align="right">0.2238</td><td align="right">🔴&nbsp;&times;1.41</td></tr>
<tr><td>M5.60</td><td align="right">5.553</td><td align="right">0.09345</td><td align="right">0.2783</td><td align="right">🔴&nbsp;&times;2.98</td><td align="right">0.2293</td><td align="right">🔴&nbsp;&times;2.45</td></tr>
</tbody></table>
<table><caption>power off (ref: forebody alone): CAoff</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.54</td><td align="right">0.5239</td><td align="right">0.15</td><td align="right">0.006273</td><td align="right">🔴&nbsp;&times;0.04</td><td align="right">0.6202</td><td align="right">🔴&nbsp;&times;4.13</td></tr>
<tr><td>M0.80</td><td align="right">0.7766</td><td align="right">0.206</td><td align="right">0.06678</td><td align="right">🔴&nbsp;&times;0.32</td><td align="right">0.3314</td><td align="right">🔴&nbsp;&times;1.61</td></tr>
<tr><td>M1.14</td><td align="right">1.111</td><td align="right">0.536</td><td align="right">0.1988</td><td align="right">🔴&nbsp;&times;0.37</td><td align="right">0.598</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
<tr><td>M1.58</td><td align="right">1.557</td><td align="right">0.495</td><td align="right">0.2028</td><td align="right">🔴&nbsp;&times;0.41</td><td align="right">0.4602</td><td align="right">🟢&nbsp;&times;0.93</td></tr>
<tr><td>M2.11</td><td align="right">2.103</td><td align="right">0.415</td><td align="right">0.2244</td><td align="right">🔴&nbsp;&times;0.54</td><td align="right">0.4117</td><td align="right">🟢&nbsp;&times;0.99</td></tr>
<tr><td>M2.69</td><td align="right">2.694</td><td align="right">0.377</td><td align="right">0.2386</td><td align="right">🔴&nbsp;&times;0.63</td><td align="right">0.4298</td><td align="right">🟡&nbsp;&times;1.14</td></tr>
<tr><td>M3.31</td><td align="right">3.315</td><td align="right">0.348</td><td align="right">0.2426</td><td align="right">🔴&nbsp;&times;0.70</td><td align="right">0.3771</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M3.96</td><td align="right">3.964</td><td align="right">0.31</td><td align="right">0.2429</td><td align="right">🟡&nbsp;&times;0.78</td><td align="right">0.2902</td><td align="right">🟢&nbsp;&times;0.94</td></tr>
<tr><td>M4.65</td><td align="right">4.628</td><td align="right">0.25</td><td align="right">0.2504</td><td align="right">🟢&nbsp;&times;1.00</td><td align="right">0.2224</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M5.60</td><td align="right">5.553</td><td align="right">0.205</td><td align="right">0.2784</td><td align="right">🔴&nbsp;&times;1.36</td><td align="right">0.2292</td><td align="right">🟡&nbsp;&times;1.12</td></tr>
</tbody></table>
</details>
