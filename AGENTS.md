# physics-demos

Interactive physics simulations, served by GitHub Pages from `main` (root):
https://dgoldberg0.github.io/physics-demos/

Not every simulation is a textbook problem. Some may be concept demos, lab or research related, or exploratory.

## Rules for every simulation
- One self-contained HTML file per simulation. No build step.
- Descriptive lowercase, hyphenated filename (e.g. `wave-pulses.html`).
- Add a link for it in `index.html`. If the list gets long, group by type.
- Never rename a published file without asking: slides link to these URLs.
- Works on phone, tablet and desktop. Graph labels stay readable on a phone; no sideways scrolling.
- Light/dark: sun/moon icon button, following the device setting until clicked. Store the choice in `localStorage` key `theme` so it carries between pages. Copy the code from an existing page.
- Adjustable quantities get a slider, decrease/increase arrow buttons and a typed-entry box.
- Provide a reset to default values.
- Show units. Three significant figures unless the context calls for more.
- Use g = 9.81 m/s². Normal force is F_N.
- No em dashes in any text.
- Check the physics numerically and look at the page at phone and desktop widths before publishing.

## Extra rules for textbook problem demos
- Default values match the problem statement; the reset button says "Textbook values".
- Answers or solution sketches stay hidden until asked for, so students can predict first.
- Write the problem setup in your own words. Do not paste textbook text or figures.

## Other simulations
- The textbook rules do not apply. Ask what the audience and purpose are if unclear.
- State key assumptions and model limits on the page.
- This repository and site are public. Ask before adding unpublished research data or results.

## Working across sessions
- Start by reading STATUS.md and DECISIONS.md on the current branch. Check the relevant files and recent changes before relying on a handoff. Flag any conflict with work on another branch.
- After a significant change, update STATUS.md in the same branch. Summarize what changed, which files matter, what you actually checked, and any remaining work. Replace stale notes and preserve unrelated open items.
- Add an entry to DECISIONS.md only when a lasting design or physics choice needs explanation. Include the reason and any tradeoff. Mark proposed choices as pending until resolved.
- Keep these notes public-safe. Leave out private conversations, student information, credentials and unpublished material.
- In the handoff, identify the branch or pull request and any checks still needed. Changes stay local to a session until shared through GitHub.
