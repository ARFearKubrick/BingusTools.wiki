# Assist Defense

**Assist Defense** is a status: when an ally that did not choose a defense is about to take an **unopposed attack** from an enemy, the unit with Assist Defense spends 1 of it, **takes the attack itself** and **clashes** with it, using a skill tied to the status. Three pieces of the XML make it:

| Piece | Where | What it does |
|---|---|---|
| `skill="..."` on [Gain](Gain) / [Inflict](Inflict) | With an Assist Defense status | The skill the holder helps with. |
| `<AssistDefense/>` | First in the `<Effect>` of a [custom status](Statuses) | Makes that status a variant of Assist Defense (like Lordsguard). |
| `On Assist Defense` | A [When](When) trigger | Fires when the unit helps. |

## Rules

- **Max 3**, and it is gone at the end of the turn. One help for each one it has: with 3, up to 3 attacks in a turn.
- **When:** an ally is about to take an attack that is not clashing with anything (after the clashes and the clashable defenses are paired), from an enemy. The attack goes to the helper (it becomes its main target; the extra targets stay) and they clash.
- **The skill** is always a **Clashable Guard** or a **Clashable Counter** (`skillType="guard"` or `"counter"` with `clashable="true"`): the clash is that defense's (Power Guard, Power Counter). If its `Before Use` swaps it for another skill (`<Use replace="true">`), it clashes as that one.
- **Who it helps:** an ally on the field that did **not** choose a defense this turn (in any slot). Never itself.
- **Who helps:** a unit on the field that can act (not dead, staggered or panicking). It **can** have chosen its own defense: often that defense is what gives it Assist Defense.
- **Priority:** with several helpers, the one with the most Assist Defense (variants count too) goes first; with the same, the fastest. If the helper falls or is staggered before that attack, it does not help and keeps its Assist Defense.

## Syntax

### `skill` on Gain and Inflict

| Attribute | Meaning |
|---|---|
| `skill` | The `name` of a skill of this Identity: the one the holder clashes with. A Clashable Guard or Clashable Counter. If the holder is another unit, it uses a copy of that skill (its effects are the holder's: `user` is the holder). |

`assist defense` needs `skill`. A custom status whose `<AssistDefense>` already names a skill doesn't (if both do, the one on the Gain or Inflict wins).

### `<AssistDefense>`

| Attribute | Required | Meaning |
|---|---|---|
| `skill` | No | The `name` of a skill of the Identity that defines the status. In combat, the one of the unit that inflicted the status. |
| `protect` | No | `any` (default): it helps any ally. `source`: only the unit that inflicted the status. |

Give the status `unique="assist defense"` so that it counts as Assist Defense (priority, `user status` with `status="assist defense"`).

## Examples

The defense skill gives it at Combat Start (Heishou Pack - Mao Branch Adept Faust):
```xml
<Skill name="It Shall Be Done." skillType="counter" attackType="slash" clashable="true" ...>
    <Effect>
        <When condition="Combat Start" max-times="1" limit="per turn">
            <Gain status="assist defense" skill="Swiftfeet Protection">1</Gain>
        </When>
    </Effect>
    ...
</Skill>
```
**In game:** [Combat Start] Gain 1 Assist Defense (once per turn)

The skill it helps with, an extra skill (`equivalence`) that is not a card. With 10+ Tianjiu Star's Blade it is used as another skill:
```xml
<Skill name="Swiftfeet Protection" skillType="guard" clashable="true" equivalence="It Shall Be Done." ...>
    <Effect>
        <When condition="Before Use">
            <If condition="user status" status="tianjiu" more-than="9">
                <Then><Use skill="Ascendant Heishou - Mao Technique: Cloudsplitting Manifestation" replace="true"/></Then>
            </If>
        </When>
        <When condition="On Use" max-times="1" limit="per turn"><Gain status="protection">2</Gain></When>
    </Effect>
    <Coin unbreakable="true"/>
</Skill>
```
**In game:**
Assist Defense exclusive Skill
[Before Use] If this unit has 10+ Tianjiu Star's Blade, activate as 'Ascendant Heishou - Mao Technique: Cloudsplitting Manifestation'
[On Use] Gain 2 Protection (once per turn)

The trigger, in a passive:
```xml
<When condition="On Assist Defense">
    <Gain status="tianjiu">5</Gain>
</When>
```
**In game:** On Assist Defense: Gain 5 Tianjiu Star's Blade

A variant that only protects the unit that gave it, with a copy of its skill (Lordsguard, The Lord of Hongyuan Hong Lu):
```xml
<Status id="lordsguard" name="Lordsguard" unique="assist defense" kind="positive" display="count" max-count="1" turns="1">
    <Effect><AssistDefense skill="Lordsguard" protect="source"/></Effect>
</Status>
```
**In game:**
When the unit that applied this effect is about to take an Unopposed Attack from an enemy, consume 1 Stack to redirect the enemy's targeting to self; then, copy and use their 'Lordsguard' Skill
\- Does not activate for allies who equipped Defense Skills

The Identity gives it to its allies with an [Inflict](Inflict), for example `<ForEach group="other allies"><Inflict status="lordsguard">1</Inflict></ForEach>`.

## Details

- **Text:** the Gain or Inflict reads "Gain 1 Assist Defense", as in the game. The skill it names, if it is an extra skill (`equivalence`), starts with "Assist Defense exclusive Skill".
- **`On Assist Defense`** fires after the helper's skill's `Before Use` and `On Use`, so what it gives doesn't count for them: with 5 Tianjiu Star's Blade, the Guard above is used, and then the passive leaves it at 10.
- **In a copied skill** (a variant), a `<Use skill>` looks for the skill on the holder, and does nothing if it doesn't have it.
- **Fails to load:** `<AssistDefense>` outside a custom status; `skill` on [Reduce](Reduce), with `random`, in an E.G.O, or with a status that is not an Assist Defense; a skill that doesn't exist or is not a Clashable Guard or Counter; `assist defense` without `skill`.

## See also

- [Effects](Effects) · [Gain](Gain) · [Inflict](Inflict) · [When](When) · [Use](Use) · [Statuses](Statuses) · [Skills](Skills) · [Assist Attack](AssistAttack)
