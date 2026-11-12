# ReplaceAnim

Changes the unit's animations while it is on: in the game, some statuses and conditions change the default ones (Wild Hunt Heathcliff riding Dullahan, Waxen Pinion of Dawn Office Fixer Sinclair, the skills of Blade of HoS Ryoshu...). The other animations come from the same `sprites.json`, made in the [Animator](Animator).

## Syntax

Two forms:

| Form | What it does |
|---|---|
| `<ReplaceAnim from="s1c1" to="s1c1_dullahan"/>` | One animation for another. `from` can be a coin (`s1c1`), a clash win animation (`s4win`), a pose or a group (`guard`, `evade`, `hurt`, `move`, `stand`, `attack`, `clash`) or `idle`. If `to` doesn't exist, the usual one (with a warning in the browser console). |
| `<ReplaceAnim variant="dullahan"/>` | Every animation `X` becomes `X_dullahan`, if the `sprites.json` has it; the ones it doesn't have stay as usual (no warning), so only the ones that change have to be made. |

**Who:** the owner of the effect (in a [Grant](Grant), the unit that has it).

**Only inside an `Always`** ([When](When)): of a passive, a skill, a coin, a custom status ([Statuses](Statuses)) or a `<Grant condition="Always">`. It is on while the `Always` is on and its [If](If) holds: a passive's or a status's, the whole combat; a skill's, while the skill is used; a coin's, only in that coin. Anywhere else, the ID doesn't load.

**Names:** `<animation>_<variant>`, by convention: `s1c1_dullahan`, `s4win_dullahan`, `guard_dullahan`. Without spaces or `, = + |` (the ID doesn't load). The idle of a variant is another top-level key of the `sprites.json`, next to `idle` and with its same shape: `idle_dullahan` (or the `to` of `from="idle"`).

**Several at once:** a `from`/`to` wins over a `variant`; between two of the same kind, the one that went on first.

**Description:** none. The game doesn't tell it, so the description leaves it out, and an `<If>` with only a `<ReplaceAnim>` inside leaves no text either.

## Examples

Dullahan as a custom status: while the unit has it, all its animations are the `_dullahan` ones (`idle_dullahan`, `guard_dullahan`, `s1c1_dullahan`...), also between turns:
```xml
<Status id="dullahan" kind="positive">
    <Effect>
        <When condition="Always"><ReplaceAnim variant="dullahan"/></When>
    </Effect>
</Status>
```

In a skill, only one coin, only when a condition holds:
```xml
<Effect>
    <When condition="Always">
        <If condition="user sp" more-than="19">
            <Then><ReplaceAnim from="s3c2" to="s3c2_alt"/></Then>
        </If>
    </When>
</Effect>
```

## In the Animator

The variants of the coins and of the clash win animations are listed under **Variants (ReplaceAnim)**: each skill with all its coins (`s1_dullahan`), and each coin. They are created with **New coin**, with the name of the coin plus `_<variant>` (`s1c1_dullahan`). The poses (`guard_dullahan`) are made under **Poses and groups**, and the idle of a variant with `gif2sheet.py ... --key idle_dullahan`.

## In combat

- **The coins:** each one carries its own in the `ANIM` of its `HIT` lines: the `from`/`to` already applied and the variants after a `+` (`ANIM s1c1+dullahan`: `s1c1_dullahan` if it exists, else `s1c1`).
- **The poses, the idle and the clash win animation:** with the change `ANIMS |id| from=to,... variant,...` of the log, on the line where they change, and between turns with the teams.
