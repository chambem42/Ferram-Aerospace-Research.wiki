[Back to the summary](Validation-Real-Craft)

Trimmed flight lift and drag against NASA TN D-3343 Fig 7, Mach 0.65 to 5.7.

<ul><li>Voxelization varies between runs: body fineness 8.9 to 9.2 moves CD 3-4 %. Check the summary&#x27;s geometry lines before blaming a change.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/x15-top.jpg" alt="X-15 in KSP, top view" width="420"></td><td><img src="images/validation/real/x15-top.jpg" alt="Real X-15, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/x15-front.jpg" alt="X-15 in KSP, front view" width="420"></td><td><img src="images/validation/real/x15-front.jpg" alt="Real X-15, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/x15-right.jpg" alt="X-15 in KSP, right side view" width="420"></td><td><img src="images/validation/real/x15-right.jpg" alt="Real X-15, right side, drawing" width="420"><br><sub>Real (mirrored)</sub></td></tr>
</table>

<sub>Real views: NASA TN D-3343 (Saltzman &amp; Garringer, 1966), Fig. 1; Public domain (NASA).</sub>

### X-15 trimmed lift curves and drag polars, M 0.65 and 0.89 (interim configuration)

<sub>Source: Saltzman &amp; Garringer, NASA TN D-3343 Fig 7(a) (flight, trimmed, power off); origins staggered: M0.65 -12 deg / -0.12, M0.72 -6 / -0.06</sub>

<p><img src="images/validation/img/x15-fig7a-1.png" alt="X-15 trimmed lift curves and drag polars, M 0.65 and 0.89 (interim configuration) (1 of 2)" width="440"><img src="images/validation/img/x15-fig7a-2.png" alt="X-15 trimmed lift curves and drag polars, M 0.65 and 0.89 (interim configuration) (2 of 2)" width="440"></p>

<details><summary>The points (4 tables)</summary>
<table><caption>M0.65: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.65 3.7 deg</td><td align="right">3.7</td><td align="right">0.2</td><td align="right">0.1889</td><td align="right">🟢&nbsp;&times;0.94</td><td align="right">0.1956</td><td align="right">🟢&nbsp;&times;0.98</td></tr>
<tr><td>M0.65 6.6 deg</td><td align="right">6.6</td><td align="right">0.4</td><td align="right">0.3409</td><td align="right">🟡&nbsp;&times;0.85</td><td align="right">0.3486</td><td align="right">🟡&nbsp;&times;0.87</td></tr>
<tr><td>M0.65 8.4 deg</td><td align="right">8.4</td><td align="right">0.5</td><td align="right">0.4353</td><td align="right">🟡&nbsp;&times;0.87</td><td align="right">0.4432</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
</tbody></table>
<table><caption>M0.89: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.89 3.7 deg</td><td align="right">3.7</td><td align="right">0.2</td><td align="right">0.2044</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">0.214</td><td align="right">🟢&nbsp;&times;1.07</td></tr>
<tr><td>M0.89 5.6 deg</td><td align="right">5.6</td><td align="right">0.4</td><td align="right">0.3099</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.3238</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>M0.89 9.6 deg</td><td align="right">9.6</td><td align="right">0.6</td><td align="right">0.5309</td><td align="right">🟡&nbsp;&times;0.88</td><td align="right">0.5533</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M0.89 14.8 deg</td><td align="right">14.8</td><td align="right">0.8</td><td align="right">0.806</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.8421</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
</tbody></table>
<table><caption>M0.65: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.65 3.7 deg</td><td align="right">0.1956</td><td align="right">0.072</td><td align="right">0.0183</td><td align="right">🔴&nbsp;&times;0.25</td><td align="right">0.07543</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M0.65 6.6 deg</td><td align="right">0.3486</td><td align="right">0.099</td><td align="right">0.03715</td><td align="right">🔴&nbsp;&times;0.38</td><td align="right">0.09129</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M0.65 8.4 deg</td><td align="right">0.4432</td><td align="right">0.127</td><td align="right">0.05423</td><td align="right">🔴&nbsp;&times;0.43</td><td align="right">0.1057</td><td align="right">🟡&nbsp;&times;0.83</td></tr>
</tbody></table>
<table><caption>M0.89: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.89 3.7 deg</td><td align="right">0.214</td><td align="right">0.076</td><td align="right">0.035</td><td align="right">🔴&nbsp;&times;0.46</td><td align="right">0.07913</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M0.89 5.6 deg</td><td align="right">0.3238</td><td align="right">0.104</td><td align="right">0.04721</td><td align="right">🔴&nbsp;&times;0.45</td><td align="right">0.08992</td><td align="right">🟡&nbsp;&times;0.86</td></tr>
<tr><td>M0.89 9.6 deg</td><td align="right">0.5533</td><td align="right">0.163</td><td align="right">0.089</td><td align="right">🔴&nbsp;&times;0.55</td><td align="right">0.1282</td><td align="right">🟡&nbsp;&times;0.79</td></tr>
<tr><td>M0.89 14.8 deg</td><td align="right">0.8421</td><td align="right">0.276</td><td align="right">0.1723</td><td align="right">🔴&nbsp;&times;0.62</td><td align="right">0.2078</td><td align="right">🟡&nbsp;&times;0.75</td></tr>
</tbody></table>
</details>

### X-15 trimmed lift curves and drag polars, M 1.9 and 2.9 (interim configuration)

<sub>Source: Saltzman &amp; Garringer, NASA TN D-3343 Fig 7(c) (flight, trimmed, power off); origins staggered 6 deg / 0.06 per Mach: M1.9 -24 / -0.24, M2.9 -6 / -0.06</sub>

<p><img src="images/validation/img/x15-fig7c-1.png" alt="X-15 trimmed lift curves and drag polars, M 1.9 and 2.9 (interim configuration) (1 of 2)" width="440"><img src="images/validation/img/x15-fig7c-2.png" alt="X-15 trimmed lift curves and drag polars, M 1.9 and 2.9 (interim configuration) (2 of 2)" width="440"></p>

<details><summary>The points (4 tables)</summary>
<table><caption>M1.9: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.9 4.9 deg</td><td align="right">4.9</td><td align="right">0.2</td><td align="right">0.155</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.184</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M1.9 7.2 deg</td><td align="right">7.2</td><td align="right">0.3</td><td align="right">0.2319</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.2717</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
<tr><td>M1.9 9.7 deg</td><td align="right">9.7</td><td align="right">0.39</td><td align="right">0.3179</td><td align="right">🟡&nbsp;&times;0.82</td><td align="right">0.3685</td><td align="right">🟢&nbsp;&times;0.94</td></tr>
</tbody></table>
<table><caption>M2.9: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M2.9 6.1 deg</td><td align="right">6.1</td><td align="right">0.2</td><td align="right">0.128</td><td align="right">🔴&nbsp;&times;0.64</td><td align="right">0.1628</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>M2.9 9.5 deg</td><td align="right">9.5</td><td align="right">0.3</td><td align="right">0.2329</td><td align="right">🟡&nbsp;&times;0.78</td><td align="right">0.2744</td><td align="right">🟢&nbsp;&times;0.91</td></tr>
</tbody></table>
<table><caption>M1.9: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M1.9 4.9 deg</td><td align="right">0.184</td><td align="right">0.095</td><td align="right">0.05887</td><td align="right">🔴&nbsp;&times;0.62</td><td align="right">0.1206</td><td align="right">🔴&nbsp;&times;1.27</td></tr>
<tr><td>M1.9 7.2 deg</td><td align="right">0.2717</td><td align="right">0.125</td><td align="right">0.07018</td><td align="right">🔴&nbsp;&times;0.56</td><td align="right">0.1417</td><td align="right">🟡&nbsp;&times;1.13</td></tr>
<tr><td>M1.9 9.7 deg</td><td align="right">0.3685</td><td align="right">0.154</td><td align="right">0.08832</td><td align="right">🔴&nbsp;&times;0.57</td><td align="right">0.1749</td><td align="right">🟡&nbsp;&times;1.14</td></tr>
</tbody></table>
<table><caption>M2.9: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M2.9 6.1 deg</td><td align="right">0.1628</td><td align="right">0.088</td><td align="right">0.05956</td><td align="right">🔴&nbsp;&times;0.68</td><td align="right">0.1074</td><td align="right">🟡&nbsp;&times;1.22</td></tr>
<tr><td>M2.9 9.5 deg</td><td align="right">0.2744</td><td align="right">0.118</td><td align="right">0.08449</td><td align="right">🔴&nbsp;&times;0.72</td><td align="right">0.1357</td><td align="right">🟡&nbsp;&times;1.15</td></tr>
</tbody></table>
</details>

### X-15 trimmed lift curves and drag polars, M 3.7 (basic configuration)

<sub>Source: Saltzman &amp; Garringer, NASA TN D-3343 Fig 7(d) (flight, trimmed, power off); origins staggered 6 deg / 0.06 per Mach: M3.7 -12 / -0.12</sub>

<p><img src="images/validation/img/x15-fig7d-1.png" alt="X-15 trimmed lift curves and drag polars, M 3.7 (basic configuration) (1 of 2)" width="440"><img src="images/validation/img/x15-fig7d-2.png" alt="X-15 trimmed lift curves and drag polars, M 3.7 (basic configuration) (2 of 2)" width="440"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>M3.7: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M3.7 5.3 deg</td><td align="right">5.3</td><td align="right">0.1</td><td align="right">0.09503</td><td align="right">🟢&nbsp;&times;0.95</td><td align="right">0.1208</td><td align="right">🟡&nbsp;&times;1.21</td></tr>
<tr><td>M3.7 8.8 deg</td><td align="right">8.8</td><td align="right">0.2</td><td align="right">0.1849</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.2155</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M3.7 11.5 deg</td><td align="right">11.5</td><td align="right">0.3</td><td align="right">0.2581</td><td align="right">🟡&nbsp;&times;0.86</td><td align="right">0.2777</td><td align="right">🟢&nbsp;&times;0.93</td></tr>
<tr><td>M3.7 14.5 deg</td><td align="right">14.5</td><td align="right">0.4</td><td align="right">0.3859</td><td align="right">🟢&nbsp;&times;0.96</td><td align="right">0.3808</td><td align="right">🟢&nbsp;&times;0.95</td></tr>
<tr><td>M3.7 21 deg</td><td align="right">21</td><td align="right">0.6</td><td align="right">0.5807</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.5742</td><td align="right">🟢&nbsp;&times;0.96</td></tr>
</tbody></table>
<table><caption>M3.7: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M3.7 5.3 deg</td><td align="right">0.1208</td><td align="right">0.061</td><td align="right">0.05408</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.07958</td><td align="right">🔴&nbsp;&times;1.30</td></tr>
<tr><td>M3.7 8.8 deg</td><td align="right">0.2155</td><td align="right">0.092</td><td align="right">0.07736</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.1012</td><td align="right">🟡&nbsp;&times;1.10</td></tr>
<tr><td>M3.7 11.5 deg</td><td align="right">0.2777</td><td align="right">0.14</td><td align="right">0.1045</td><td align="right">🔴&nbsp;&times;0.75</td><td align="right">0.1244</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M3.7 14.5 deg</td><td align="right">0.3808</td><td align="right">0.198</td><td align="right">0.1526</td><td align="right">🟡&nbsp;&times;0.77</td><td align="right">0.1625</td><td align="right">🟡&nbsp;&times;0.82</td></tr>
<tr><td>M3.7 21 deg</td><td align="right">0.5742</td><td align="right">0.357</td><td align="right">0.2767</td><td align="right">🟡&nbsp;&times;0.78</td><td align="right">0.2787</td><td align="right">🟡&nbsp;&times;0.78</td></tr>
</tbody></table>
</details>

### X-15 trimmed lift curves and drag polars, M 5.3 and 5.7 (basic configuration)

<sub>Source: Saltzman &amp; Garringer, NASA TN D-3343 Fig 7(f) (flight, trimmed, power off); origins staggered 6 deg / 0.06 per Mach: M5.3 -24 / -0.24, M5.7 -12 / -0.12</sub>

<p><img src="images/validation/img/x15-fig7f-1.png" alt="X-15 trimmed lift curves and drag polars, M 5.3 and 5.7 (basic configuration) (1 of 2)" width="440"><img src="images/validation/img/x15-fig7f-2.png" alt="X-15 trimmed lift curves and drag polars, M 5.3 and 5.7 (basic configuration) (2 of 2)" width="440"></p>

<details><summary>The points (4 tables)</summary>
<table><caption>M5.3: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M5.3 5.3 deg</td><td align="right">5.3</td><td align="right">0.1</td><td align="right">0.08383</td><td align="right">🟡&nbsp;&times;0.84</td><td align="right">0.1035</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
<tr><td>M5.3 10 deg</td><td align="right">10</td><td align="right">0.2</td><td align="right">0.2045</td><td align="right">🟢&nbsp;&times;1.02</td><td align="right">0.2085</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M5.3 17.4 deg</td><td align="right">17.4</td><td align="right">0.38</td><td align="right">0.3923</td><td align="right">🟢&nbsp;&times;1.03</td><td align="right">0.3976</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M5.3 22.4 deg</td><td align="right">22.4</td><td align="right">0.53</td><td align="right">0.5379</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.5506</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M5.3 24.5 deg</td><td align="right">24.5</td><td align="right">0.6</td><td align="right">0.602</td><td align="right">🟢&nbsp;&times;1.00</td><td align="right">0.617</td><td align="right">🟢&nbsp;&times;1.03</td></tr>
</tbody></table>
<table><caption>M5.7: CL</caption><thead><tr><th>Point</th><th align="right">aoaDeg</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M5.7 6 deg</td><td align="right">6</td><td align="right">0.1</td><td align="right">0.09546</td><td align="right">🟢&nbsp;&times;0.95</td><td align="right">0.1132</td><td align="right">🟡&nbsp;&times;1.13</td></tr>
<tr><td>M5.7 11.5 deg</td><td align="right">11.5</td><td align="right">0.21</td><td align="right">0.2299</td><td align="right">🟢&nbsp;&times;1.09</td><td align="right">0.2383</td><td align="right">🟡&nbsp;&times;1.13</td></tr>
<tr><td>M5.7 14.8 deg</td><td align="right">14.8</td><td align="right">0.31</td><td align="right">0.3123</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.3165</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M5.7 17.7 deg</td><td align="right">17.7</td><td align="right">0.39</td><td align="right">0.3893</td><td align="right">🟢&nbsp;&times;1.00</td><td align="right">0.397</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
</tbody></table>
<table><caption>M5.3: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M5.3 5.3 deg</td><td align="right">0.1035</td><td align="right">0.049</td><td align="right">0.05369</td><td align="right">🟢&nbsp;&times;1.10</td><td align="right">0.05666</td><td align="right">🟡&nbsp;&times;1.16</td></tr>
<tr><td>M5.3 10 deg</td><td align="right">0.2085</td><td align="right">0.089</td><td align="right">0.08999</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.08225</td><td align="right">🟢&nbsp;&times;0.92</td></tr>
<tr><td>M5.3 17.4 deg</td><td align="right">0.3976</td><td align="right">0.186</td><td align="right">0.1948</td><td align="right">🟢&nbsp;&times;1.05</td><td align="right">0.1659</td><td align="right">🟡&nbsp;&times;0.89</td></tr>
<tr><td>M5.3 22.4 deg</td><td align="right">0.5506</td><td align="right">0.33</td><td align="right">0.3023</td><td align="right">🟢&nbsp;&times;0.92</td><td align="right">0.2682</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>M5.3 24.5 deg</td><td align="right">0.617</td><td align="right">0.4</td><td align="right">0.3562</td><td align="right">🟡&nbsp;&times;0.89</td><td align="right">0.3224</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
</tbody></table>
<table><caption>M5.7: CD</caption><thead><tr><th>Point</th><th align="right">CL</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M5.7 6 deg</td><td align="right">0.1132</td><td align="right">0.05</td><td align="right">0.05811</td><td align="right">🟡&nbsp;&times;1.16</td><td align="right">0.05897</td><td align="right">🟡&nbsp;&times;1.18</td></tr>
<tr><td>M5.7 11.5 deg</td><td align="right">0.2383</td><td align="right">0.096</td><td align="right">0.1065</td><td align="right">🟡&nbsp;&times;1.11</td><td align="right">0.09357</td><td align="right">🟢&nbsp;&times;0.97</td></tr>
<tr><td>M5.7 14.8 deg</td><td align="right">0.3165</td><td align="right">0.156</td><td align="right">0.1516</td><td align="right">🟢&nbsp;&times;0.97</td><td align="right">0.1266</td><td align="right">🟡&nbsp;&times;0.81</td></tr>
<tr><td>M5.7 17.7 deg</td><td align="right">0.397</td><td align="right">0.2</td><td align="right">0.2014</td><td align="right">🟢&nbsp;&times;1.01</td><td align="right">0.1684</td><td align="right">🟡&nbsp;&times;0.84</td></tr>
</tbody></table>
</details>
