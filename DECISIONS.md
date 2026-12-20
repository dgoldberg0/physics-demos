# Project decisions

## One source for simulation rules

Keep the shared rules in [AGENTS.md](AGENTS.md). Claude Code can load the same file through the import in CLAUDE.md. This keeps changes to physics conventions, interface requirements and publishing rules in one place.

Use [STATUS.md](STATUS.md) for the current handoff. Keep lasting design decisions and their rationale here. Git history retains earlier handoffs.

## Rolling cylinders: sample values, not textbook values

The textbook problem behind this demo is symbolic, so M = 1.00 kg, R = 0.0800 m, k = 50.0 N/m and x₀ = 0.250 m are sample values. The reset button says "Default values" rather than "Textbook values" so students do not think the numbers come from the book. The other textbook-problem rules still apply.

## Rolling cylinders: exact contact intervals

With friction coefficients, the motion is split at each change between rolling and slipping. Each interval is solved exactly (shifted simple harmonic motion with constant kinetic friction while slipping), and heat is the work of kinetic friction through the slip distance. This replaced fixed-step stepping with interpolation, which created heat with zero friction, let heat decrease and stopped at 900 s. Tradeoff: the code is longer and relies on root finding for the end of each slip; an independent integrator is the check.

## Review material stays out of this repository

The repository and site are public. Audits, reviews and their test scripts are kept in a private repository, not here. Only fixes and short handoff notes come back to this repository.
