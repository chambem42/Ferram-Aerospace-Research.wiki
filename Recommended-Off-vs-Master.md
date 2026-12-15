**With every new model option off, PR #192 gives master's answers.** Master's own test suite, run on master and on the branch with every option master lacks switched off: everything worked out in the editor comes out identical to the last digit, and what differs is flight run-to-run noise, test timing or the options window.

| | |
|---|---|
| **Master** | FAR master (79eb411b) as shipped: its only model option, whole-wing aspect ratio, on. Run three times, to measure how much master differs from itself. |
| **Branch** | #192 at 21477096 with every option master lacks switched off; whole-wing aspect ratio left on, as master ships it. |
| **Same for both** | Master's 191 tests, the same KSP install and mods, batchmode, three KSPs at a time, all four runs on 2026-12-15. A test-only plugin sets the switches after FAR loads its settings; every launch logs `Recommended options on: wholeWingAspectRatio`. |

## Test outcomes

| | Master (3 runs) | Branch |
|---|---|---|
| Pass | 166 to 168 | 165 |
| Fail | 0 to 2 (Envelope tests) | 3 (below) |
| Skipped | 1 | 1 |

The other 22 of the 191 are explicit tests neither run starts.

- **Envelope tests fail now and then with several KSPs running Envelope tests at once**, on both builds: master's three runs lost `Envelope_MapDisplayControls`, `Envelope_AutoFitAndSpeedAxis` and `Envelope_MapAnswersTheMouse` once each, the branch `Envelope_StaleMapIsFlagged`, which passes run on its own.
- **Two settings tests look for master's options where master shows them**: `Settings_DebugTabTogglesAndColors` looks for the whole-wing toggle in the debug window and `Settings_EveryModelOptionInTheWindowAndTheSave` for the options window's layout; #192 moves the model options to their own window with collapsible groups. The branch's own versions of both pass.

## Recorded values: 702 in all

| | Values | Branch |
|---|---|---|
| Master gives the same in all three runs | 550 | **545 identical**; 4 differ by design (below), 1 is the flaky Envelope run |
| Master varies from run to run | 152 | 36 identical to one master run, 95 within master's spread, 21 beyond it |

| Where | Identical | Within master's spread | Beyond it |
|---|---|---|---|
| Editor (static analysis, voxels, envelope sweeps, part loading) | **410 of 413** | 1 | 1: a sweep-history file name that carries the time; and the flaky Envelope run |
| Flight and launch pad | 152 of 266 | 94 | 20 |
| Settings | 19 of 23 | | 4 by design: the saved settings carry the branch's extra keys (2), the options window lists its options (2) |

## Side by side

### Mach sweep

<p><img src="images/vs-master/mach-sweep.png" alt="Mach sweep, Cd and Cl against Mach: master's line and the branch's circles on every point" width="760"></p>

`EditorGui_MachSweep`: all 12 points identical, Cl and Cd, to the four digits the test records. Drag-rise Mach 0.75 and Cd peak 0.0538 at Mach 1.95 on both; critical Mach 0.6640895456152696 on both.

### Angle-of-attack sweep (`EditorGui_AoASweep`)

| AoA | Cl master | Cl branch | Cd master | Cd branch | Cm master | Cm branch |
|---|---|---|---|---|---|---|
| -5 deg | -0.2632 | -0.2632 | 0.0223 | 0.0223 | 0.1327 | 0.1327 |
| 1 deg | 0.1281 | 0.1281 | 0.0145 | 0.0145 | -0.0791 | -0.0791 |
| 4 deg | 0.3217 | 0.3217 | 0.0255 | 0.0255 | -0.1844 | -0.1844 |
| 10 deg | 0.6993 | 0.6993 | 0.0783 | 0.0783 | -0.3864 | -0.3864 |
| 16 deg | 1.0520 | 1.0520 | 0.1665 | 0.1665 | -0.5696 | -0.5696 |
| 22 deg | 1.2788 | 1.2788 | 0.3501 | 0.3501 | -0.8573 | -0.8573 |

Cl max 1.2790 at 21 deg and best L/D 12.61 at 4 deg on both; the other four angles match too.

### To every digit printed

| Value (master's test) | Master | Branch, new options off |
|---|---|---|
| Cd at Mach 0.5 (`Editor_TransonicDragRise`) | 0.017298642239362734 | 0.017298642239362734 |
| Cd at Mach 1.1 | 0.029780393578741234 | 0.029780393578741234 |
| Lift slope per degree (`Editor_LiftRisesWithAngleOfAttack`) | 0.06653140121726951 | 0.06653140121726951 |
| Cm at 8 deg (`Editor_StableInPitch`) | -0.2968958478191368 | -0.2968958478191368 |
| Cd gear down / up (`EditorGui_RaisingTheGearCutsDrag`) | 0.01713176395438982 / 0.016810458727405476 | 0.01713176395438982 / 0.016810458727405476 |
| Largest voxel cross-section, m2 (`EditorGui_TransonicDesign`) | 3.376360924543303 | 3.376360924543303 |
| Sears-Haack drag area, m2 | 1.0168004815173453 | 1.0168004815173453 |
| Pitch derivatives Mw, Mq (`EditorGui_StabilityDerivatives`) | -0.06542, -0.006689 | -0.06542, -0.006689 |

## The 20 flight values beyond master's spread

None of them points to a change in the model:

- **The airbrake's exposed area** (`Flight_AirbrakesExposedAreaFromFar`, 2 values): 0.279 against master's 0.213, the stock drag cube larger by the same factor, so the airbrake stood further open in that one run. Run alone three times since, the branch gives 0.2134 and 0.2138, as all three master runs.
- **Fields watched after a prediction** (1): 16437 against 8192; the branch has more model fields to check.
- **Main-thread time** of a prediction (1): timing.
- **Physics of a flown craft** (16), among them: elevon pitch forces 0.3 to 1.4 % apart, a parachute's sink 0.3 %, the launch-pad wobble, the debug-voxel mesh 0.03 %, a ditching plane's last speed. Master's spread here is from three runs only, and flying in KSP does not repeat itself: master's own runs on 2026-12-11 differ from these on 2026-12-15 in 40 values, after the test install's mods were updated.

---
<sub>Earlier comparison: 2026-12-11, the branch at 09a36592 against three master runs of that day, the same result (551 of 558 repeatable values identical). The only model change on #192 since is the wing wave-drag fix, which runs only with its option on.</sub>
