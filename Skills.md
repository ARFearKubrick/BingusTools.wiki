# Skills

The **Skills** tab shows one skill at a time, as the game's skill panel does, and everything on it is edited in place.

![A skill, with its parts numbered](images/skill-card.png)

| # | Part | How to edit it |
|---|---|---|
| 1 | **The skill tabs** | **Skill 1, 2, 3…** are the attack skills, in order; the others go by their type (**Evade**, **Guard**…). `+` adds a skill. |
| 2 | **◀ ▶ ✕** | Move the skill left or right, or delete it. |
| 3 | **Base power** (the big number) | Double-click. |
| 4 | **Icon** (the heptagon, with the frame of its level and the colour of its sin) | Double-click: opens [Images](Images) with the icon's slot. |
| 5 | **Coin power** (`+N`) and **the coins** | Double-click `+N` to change it. Double-click a coin: its `animation-id` and `unbreakable`. Right-click a coin: **Make Unbreakable** (or **Remove Unbreakable**), **Duplicate coin**, **Delete coin** (not the last one). The `+` after them adds a coin. Unbreakable coins are drawn red. |
| 6 | **Name plate** | Double-click: rename it. Right-click: the skill's menu (below). |
| 7 | **`xN`**: copies in the deck (`amount`) | Double-click. Empty removes it. |
| 8 | **Details line** | `Off. Lv` / `Def. Lv` (`offense-mod` / `defense-mod`), `Atk Weight` (`attackWeight`; an effect can change it in combat, see [AttackWeight](AttackWeight)), and the skill type, damage type and sin, each with a menu. Double-click each one. |
| 9 | **The skill's effect** | Click to write it. See [Effects](Effects). |
| 10 | **Each coin's effect** (`I Coin`, `II Coin`…) | Click to write it. The line also shows the coin's animation. |
| 11 | **+ Skill extra** | Adds an extra skill to this one (see [Extra skills](#extra-skills)). |

> [!NOTE]
> Renaming a skill does not break anything: its extra skills follow the new name.

## The name plate menu

Right-click the name plate:

- **Choose icon…**: opens [Images](Images) with the icon's slot.
- **Clashing:**
  - an **attack** clashes unless it has `clashable="false"`: **Make it not clash (clashable=false)** / **Make it clash (remove clashable)**;
  - a **Guard** or a **Counter** only clashes with `clashable="true"`: **Make it clashable (clashable=true)** / **Remove clashable (it doesn't clash)**. That is a Clashable Guard or a Clashable Counter: it clashes with an unopposed attack on its unit. All the coins of a Clashable Guard are Unbreakable, whatever they say.

  The details line then says `No clash` or `Clashable`; double-click it to remove it.
- **Clash win animation (win-anim)…**: the animation (from `sprites.json`) played in the last round of a clash the skill wins. Empty removes it. With one, the details line shows `Win anim: …` (double-click to edit it).
- **Equivalence…**: makes this skill an extra skill of another one, or a normal one again with **(none)**. See below.
- **Duplicate skill**.
- **Delete the skill**.

## Extra skills

An **extra skill** is not a card and not a defense: it only comes out through a [`<Use>`](Use) in an effect (for example, a coin that uses it). In the XML it has `equivalence` set to the `name` of the skill it belongs to.

- It has no tab of its own. It is shown **under its skill**, at the same size and after a line, with **▲ ▼** to order it among that skill's extras and **✕** to delete it.
- It has no copies in the deck (no `amount`).
- **+ Skill extra**, at the bottom, adds one to the skill of the current tab: `equivalence` with its name, no `amount`, and the same sin.
- **Equivalence…**, in the name plate menu, turns any skill into an extra of another one. The list only shows the Identity's other skills that are not extras themselves.

> [!WARNING]
> An `equivalence` with a name that does not exist stops the Identity from loading. Use the menu instead of typing it.

## See also

- [Effects](Effects): what to write in the effects of the skill and its coins.
- [Use](Use): reusing coins and using other skills.
- [Coin-Targeting](Coin-Targeting): which targets each coin hits.
- [AttackWeight](AttackWeight): changing the Atk Weight with an effect.
- [Images](Images): skill icons.
- [Animator](Animator): the animations that `animation-id` and `win-anim` refer to.
