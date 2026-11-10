# E.G.O

Choose **E.G.O** in the top bar to edit an E.G.O. The middle of the window then shows the E.G.O page, with three tabs: **Awakening**, **Corrosion** and **Passives**.

The skill, its coins, the effects and the passives are edited the same way as in an Identity: see [Skills](Skills), [Passives](Passives) and [Effects](Effects). This page covers what is different.

![The E.G.O page, with its parts numbered](images/window-ego-annotated.png)

## What you can edit

| # | What | How |
|---|---|---|
| 1 | **The picture**: the round `thumb.png` (in the Corrosion tab, `corrosion_thumb.png`, if there is one) | Double-click: opens [Images](Images). |
| 2 | **Sin resistances**: one column per sin, with its icon, name (Fatal, Weak…) and multiplier. Only in the editor: the game's E.G.O page does not show them | Double-click: the multiplier. With 1 the resistance is removed (a sin that is not listed counts as 1). |
| 3 | **Name**: the name plate. It is the name of the E.G.O | Double-click. It does not rename the folder. The sinner's name behind it is not editable: it is the E.G.O's folder. |
| 4 | **Grade**: the Hebrew letter and its plate (ZAYIN, TETH, HE, WAW, ALEPH) | Double-click: a menu. |
| 4 | **Abnormality**: **Abnormality: Pagoda Veneration**. Only in the editor; in combat it is shown on the E.G.O's entrance plate | Double-click and type it. Empty removes it: the base E.G.O have none, and show the sinner's name in combat instead (the editor shows *No abnormality (sinner)*, faded). |
| 5 | **Awakening / Corrosion / Passives** tabs | |
| 6 | **Cost**: each sin it needs (icon and `xN`), a `+`, and the SP (with the brain icon) | Double-click a sin: sin and amount. Right-click: delete (not the last one: it needs at least one). The `+` adds one with one click. SP: double-click. |
| 7 | **+ II**: adds a second Awakening, a copy of the first | With two, the **I** and **II** tabs appear in its place. **✕** on the skill deletes the one you see. |
| 8 | **The skill** | As in [Skills](Skills), with the level III frame and no copies (`xN`). If its icon is empty, it shows `profile.png` (in the Corrosion, `corrosion_profile.png`), as in the game. |
| 9 | **Random** and **Indiscriminate**: how it chooses its targets. Faded when off | Double-click: switch it on or off. |
| 10 | **The effects** of the skill and its coins | See [Effects](Effects). |

## The Corrosion

![The Corrosion tab](images/ego-corrosion.png)

The **Corrosion** is the other version of the E.G.O's skill:

- When the E.G.O is used, the Corrosion can come out instead of the Awakening, depending on the SP left after paying: never from 0 to −22, 25 % from −23 to −33, 75 % from −34 to −44, and always at −45 or less.
- **OVERCLOCK:** holding its card in the E.G.O menu asks for the Corrosion on purpose. It costs 50 % more resources and SP, and always gives the Corrosion.
- At **−45 SP** at the start of a turn, a unit with an E.G.O that has a Corrosion does not panic: it uses that Corrosion for the whole turn, for free (forced corrosion).

In the editor:

- An E.G.O without a Corrosion shows *No Corrosion* in that tab, with **+ Corrosion**: it adds one as a copy of the (first) Awakening, with `corrosion_profile.png` as its icon if that image exists.
- **✕** on the Corrosion's skill removes it.

## Passives

Like an Identity's (see [Passives](Passives)), with these differences:

- An E.G.O has **one or more** passives: **✕** only shows when there is more than one.
- Each one has **Always Active** (its `allways-active`): double-click to switch it.
  - **On:** the passive counts from the start of the battle.
  - **Off:** it counts from the turn after the E.G.O is first used (used in combat, not just chosen), and every turn after that. In a forced corrosion, it counts that same turn.
- **+ Passive** adds one with an empty `<When condition="Combat Start"/>`.

## Good to know

- **Sin resistances** take effect when the E.G.O is used: the sinner's resistances become the E.G.O's until another one is used.
- **Using an E.G.O** pays its resources when chosen and its SP just before its attack. In a clash, it only pays the SP if it wins.
- **Random** targets: in a forced corrosion, each card's targets are chosen at random at the start of the turn. With **Indiscriminate**, allies can be targets too.

## See also

- [Skills](Skills) · [Passives](Passives) · [Effects](Effects) · [Images](Images) · [Creating a new Identity or E.G.O](Creating-New)
