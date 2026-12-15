[Back to the summary](Validation-Real-Craft)

Cruise L/D against Mach at FL350 against Poll and Schumann&#x27;s 737-800 model, with OpenAP&#x27;s polar from ADS-B climbs beside it.

<ul><li>The reference is a model, not a measurement: Poll and Schumann&#x27;s cruise drag model for the 737-800 without winglets, like the craft (Aeronaut. J. 2025, Part 3), from Mach 0.6 to 0.80. Above 0.80 its wave drag is uncalibrated and the test compares nothing. Their papers check fuel burn against flight records for six other types, not the 737.</li><li>Recommended is x1.03-1.10 of it from Mach 0.6 to 0.80, the gap widening with Mach: FAR&#x27;s drag creep starts later than the model&#x27;s. Upstream is x1.42-1.49.</li><li>OpenAP&#x27;s polar (TU Delft, fitted to about 100 climbs out of Schiphol, mostly winglet aircraft) sits within 3 % of the model to Mach 0.80. Its wave drag is experimental and off by default, so it is drawn without it. Sun et al. 2020&#x27;s polar from the same data (CD0 0.023, k 0.044) gives 14.7, 15 % below; the test&#x27;s CSV carries both.</li></ul>

<table>
<tr><th></th><th>In KSP</th><th>Real</th></tr>
<tr><th>Top</th><td><img src="images/validation/views/b737-top.jpg" alt="Boeing 737-800 in KSP, top view" width="420"></td><td><img src="images/validation/real/b737-top.jpg" alt="Real Boeing 737-800, top, drawing" width="420"></td></tr>
<tr><th>Front</th><td><img src="images/validation/views/b737-front.jpg" alt="Boeing 737-800 in KSP, front view" width="420"></td><td><img src="images/validation/real/b737-front.jpg" alt="Real Boeing 737-800, front, drawing" width="420"></td></tr>
<tr><th>Right side</th><td><img src="images/validation/views/b737-right.jpg" alt="Boeing 737-800 in KSP, right side view" width="420"></td><td><img src="images/validation/real/b737-right.jpg" alt="Real Boeing 737-800, right side, drawing" width="420"><br><sub>Real (mirrored)</sub></td></tr>
</table>

<sub>Real views: Boeing D6-58325-7 (737NG airport planning, rev C), fig. 2.2.5 General Dimensions: Model 737-800 (no winglets), its blue lines alone; Copyright Boeing (public airport-planning document).</sub>

### 737-800 cruise L/D against Mach at CL 0.50, FL350: Poll and Schumann&#x27;s model (no winglets) and OpenAP&#x27;s ADS-B polar

<sub>Source: Hollow squares: Poll &amp; Schumann&#x27;s 737-800 model (Aeronaut. J. 2025, Part 3, eqs 30-45, B738 Table 2; no winglets) from Mach 0.6 to 0.80, where its wave drag is calibrated; at CL 0.581 its design point, L/D 17.4 at M0.758 FL373.4 (Aeronaut. J. 2024 Table 2). Dotted diamonds: OpenAP&#x27;s b738 polar (CD0 0.019, k 0.042; TU Delft, fitted to ADS-B climbs out of Schiphol, mostly winglet aircraft), no wave drag, to Mach 0.8</sub>

<p><img src="images/validation/img/b737-cruise-ld.png" alt="737-800 cruise L/D against Mach at CL 0.50, FL350: Poll and Schumann&#x27;s model (no winglets) and OpenAP&#x27;s ADS-B polar" width="600"></p>

<details><summary>The points (2 tables)</summary>
<table><caption>CL 0.50, FL350: LD</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>M0.5</td><td align="right">0.5</td><td align="right">&ndash;</td><td align="right">24.35</td><td align="right">&ndash;</td><td align="right">17.15</td><td align="right">&ndash;</td></tr>
<tr><td>M0.6</td><td align="right">0.6</td><td align="right">17.19</td><td align="right">24.58</td><td align="right">🔴&nbsp;&times;1.43</td><td align="right">17.58</td><td align="right">🟢&nbsp;&times;1.02</td></tr>
<tr><td>M0.7</td><td align="right">0.7</td><td align="right">17.38</td><td align="right">24.74</td><td align="right">🔴&nbsp;&times;1.42</td><td align="right">17.99</td><td align="right">🟢&nbsp;&times;1.04</td></tr>
<tr><td>M0.74</td><td align="right">0.74</td><td align="right">17.23</td><td align="right">24.79</td><td align="right">🔴&nbsp;&times;1.44</td><td align="right">18.15</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
<tr><td>M0.76</td><td align="right">0.76</td><td align="right">17.08</td><td align="right">24.79</td><td align="right">🔴&nbsp;&times;1.45</td><td align="right">18.22</td><td align="right">🟢&nbsp;&times;1.07</td></tr>
<tr><td>M0.78</td><td align="right">0.78</td><td align="right">16.9</td><td align="right">24.76</td><td align="right">🔴&nbsp;&times;1.47</td><td align="right">18.26</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M0.785</td><td align="right">0.785</td><td align="right">16.84</td><td align="right">24.76</td><td align="right">🔴&nbsp;&times;1.47</td><td align="right">18.27</td><td align="right">🟢&nbsp;&times;1.08</td></tr>
<tr><td>M0.8</td><td align="right">0.8</td><td align="right">16.63</td><td align="right">24.74</td><td align="right">🔴&nbsp;&times;1.49</td><td align="right">18.27</td><td align="right">🟢&nbsp;&times;1.10</td></tr>
<tr><td>M0.82</td><td align="right">0.82</td><td align="right">&ndash;</td><td align="right">24.7</td><td align="right">&ndash;</td><td align="right">18.13</td><td align="right">&ndash;</td></tr>
<tr><td>M0.84</td><td align="right">0.84</td><td align="right">&ndash;</td><td align="right">22.91</td><td align="right">&ndash;</td><td align="right">17.74</td><td align="right">&ndash;</td></tr>
<tr><td>M0.86</td><td align="right">0.86</td><td align="right">&ndash;</td><td align="right">19.53</td><td align="right">&ndash;</td><td align="right">17.01</td><td align="right">&ndash;</td></tr>
<tr><td>M0.88</td><td align="right">0.88</td><td align="right">&ndash;</td><td align="right">16.12</td><td align="right">&ndash;</td><td align="right">15.88</td><td align="right">&ndash;</td></tr>
<tr><td>M0.9</td><td align="right">0.9</td><td align="right">&ndash;</td><td align="right">13.33</td><td align="right">&ndash;</td><td align="right">14.38</td><td align="right">&ndash;</td></tr>
</tbody></table>
<table><caption>design point, CL 0.581, FL373: LD</caption><thead><tr><th>Point</th><th align="right">mach</th><th align="right">Reference</th><th align="right">Upstream</th><th align="right">Ratio</th><th align="right">Recommended</th><th align="right">Ratio</th></tr></thead><tbody>
<tr><td>Poll design cruise</td><td align="right">0.758</td><td align="right">17.4</td><td align="right">24.61</td><td align="right">🔴&nbsp;&times;1.41</td><td align="right">18.33</td><td align="right">🟢&nbsp;&times;1.05</td></tr>
</tbody></table>
</details>
