# Three Wheel Tabs Design

## Intent

Separate the raffle into three tabs: Numbers, Minor, and Major. Numbers uses 150 entries. Minor and Major use the same example name list, with names won in Minor automatically unavailable in Major.

## Scope

- Keep the existing wheel animation, sound, confetti, result dialog, and reset behavior.
- Use example names directly in `index.html` for now.
- Remove winners after the existing result dialog is continued.
- Reset restores all three tabs to their initial lists.

## Approach

Use one shared wheel renderer and switch its active entries based on the selected tab. Maintain separate number entries, minor remaining names, and minor-won names; derive Major entries by filtering the original names against minor-won names. This avoids duplicating the existing wheel implementation.

## Acceptance

The page shows accessible Numbers, Minor, and Major tabs. Numbers starts with 150 numbers. Minor starts with the example names. Major starts with the same names, then excludes each name won in Minor. Reset restores the initial state.
