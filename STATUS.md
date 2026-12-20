# Physics Demos handoff

## Simulation audit

Branch `fix/simulation-audit` follows #12 and #13. The rolling cylinders demo evaluates exact intervals of rolling and slipping, integrates frictional heat, and supports seeking past 900 s. The gravity probe follows the allowed separation range. The Brewster shortcut disables for equal indices. The traveling wave explains a wavelength longer than the plot. The oscillator pauses on nonfinite states and its companion page qualifies energy decay and precision.

Checked 229,824 coefficient-model states through 901 s, including backward seeks, with maximum energy residual below 3e-13 J and no decrease in accumulated heat. Reviewed all six changed pages in Chromium at 375 and 1280 px with locally served Three.js and KaTeX and fallback fonts. Verified probe clamping at contact, equal indices, the wavelength hint and forced integration failure with restart. Physical devices and live CDN loading remain unchecked.

Review before merging. After publication, check the live pages on a phone and verify 3D loading.

## Shared instructions pilot

[AGENTS.md](AGENTS.md) contains the simulation rules and handoff procedure. CLAUDE.md imports those rules for Claude Code. See [DECISIONS.md](DECISIONS.md) for the reason.

Only documentation changed in this pilot. No simulation behavior was tested as part of it.

## Next check

In a fresh Claude Code session on the branch containing these files, ask which reset label applies to textbook problems and what changed in the rolling cylinders demo. Compare the answers with the rules and #12. Record any missing context here.
