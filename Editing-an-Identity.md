# Editing an Identity

Everything on the ID info page is edited right where it is shown. This page covers the Identity's own data: name, traits, HP, Stagger, speed, defense and resistances. Skills and passives have their own pages: [Skills](Skills) and [Passives](Passives).

![The ID info, with the parts numbered](images/window-identity-annotated.png)

## How editing works

- **Double-click** a value. A field opens in its place, or a small form for values that have several parts (HP, speed…).
- **Enter** (or **OK**) writes it. **Esc** leaves it as it was.
- A value that makes no sense (a letter in the HP, for example) turns **red** and is not written.
- Every change is kept in memory until you **Save** (Ctrl+S). The window title gets a `*` meanwhile.

> [!TIP]
> Hover over anything to see what it is and how to edit it.

## What you can edit

| What | Where (number in the picture) | How |
|---|---|---|
| **Name** | The name plate (5) | Double-click. It does not rename the folder. |
| **Traits** | The small brown boxes right of `LV 65` (6) | `+` adds one. Double-click edits one; emptying it deletes it. Right-click: delete. |
| **HP** | The number next to the heart, at the top and at the bottom (7, 3) | Two numbers: `base` and `mult`. You see the HP at level 65: `base + 65 × mult`. |
| **Stagger** | The HP bar (7) | The thresholds as fractions of the HP, separated by commas: `0.7, 0.4, 0.2`. On the bar they show as HP. |
| **Speed** | Bottom left, next to the boot (3) | `min` and `max`. |
| **Defense** | Bottom left, next to the shield (3) | The modifier. You see `65 + mod`. |
| **Resistances** | Bottom left, the second row (4) | One multiplier each for Slash, Pierce and Blunt. The name and colour (Fatal, Weak, Normal…) come by themselves from the multiplier, as in the game. |

The background picture (2) is `thumb.png`: double-click it to open the [Images](Images) panel.

## Examples

LCB Sinner Faust, the one in the picture:

| What | In the XML | On the page |
|---|---|---|
| HP | `base="84" mult="2.9"` | `272` (84 + 65 × 2.9 = 272.5) |
| Stagger | `0.6, 0.3, 0.15` | `163`, `81`, `40` on the bar |
| Speed | `min="2" max="4"` | `2 - 4` |
| Defense | `1` | `66 (65+1)` |
| Resistances | `slash="2.0" pierce="0.5" blunt="1.0"` | Fatal (x2.0), Ineff. (x0.5), Normal (x1.0) |

The resistance names, as in the game: **Fatal** from 2, **Weak** above 1, **Normal** at 1, **Endure** from 0.75, **Ineff.** above 0, **Immune** at 0.

## See also

- [Skills](Skills): the skills, their coins and their effects.
- [Passives](Passives).
- [Effects](Effects): writing the logic.
- [Saving](Saving): what gets written, and when the zip is updated.
