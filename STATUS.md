# Physics Demos handoff

## Simulation audit (PR 14)

PR 14 is merged to main. The rolling cylinders demo evaluates exact intervals of rolling and slipping, integrates frictional heat as kinetic friction times slip distance, and runs past 900 s. The gravity separation stays between contact and release and is rounded to three significant figures. Brewster indices are rounded to 0.01, so the equal-index check works however the value was entered. The traveling wave notes when a wavelength exceeds the 4 m window. The oscillator pauses with a message on a nonfinite state, and the explanation page states the conditions behind its accuracy figures.

Checked: an independent event-driven RK4 integrator agreed with the rolling model to better than 1e-9 m and 2e-10 J in 368 parameter sets, with no heat decrease and no friction along the slip. Explanation-page accuracy figures were re-measured. Chromium at 360, 768 and 1280 px showed no horizontal overflow on any page. Physical phones and tablets, screen readers and live CDN loading remain unchecked.

Open follow-ups: check the live pages on a phone and verify 3D loading; name the front view for angular directions in the rolling "Values now" card; keep the wavelength bracket visible for 2 m < λ ≤ 4 m; give the drive frequency behind the honey harmonic-balance figure and qualify "within 0.1 %" (water reaches about 0.4 %); explain the disabled Brewster button to screen readers; optional symmetry prediction question on wave pulses; offline fallback when CDN scripts fail.

## Shared instructions pilot

[AGENTS.md](AGENTS.md) contains the simulation rules and handoff procedure. CLAUDE.md imports those rules for Claude Code. See [DECISIONS.md](DECISIONS.md) for the reason.

Only documentation changed in this pilot. No simulation behavior was tested as part of it.

## Next check

In a fresh Claude Code session on the branch containing these files, ask which reset label applies to textbook problems and what changed in the rolling cylinders demo. Compare the answers with the rules and #12. Record any missing context here.
