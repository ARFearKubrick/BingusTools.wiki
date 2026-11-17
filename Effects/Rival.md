# Rival

`<Rival>` makes the effects inside it apply to the unit's **opponent** instead of the unit itself. It is for texts like *"In a Clash, the opponent has Clash Power -2"*. Inside go the effects you already know: the [Powers](Power), [DamageBonus](DamageBonus), [DamageTaken](DamageTaken) and [CritChance](CritChance).

## Syntax

`<Rival>` has no attributes.

**Content:** one or more of these, optionally inside an [If](If):

| Inside `<Rival>` | What the opponent gets |
|---|---|
| `<ClashPower>` | Clash Power on each of its rolls in a clash against this unit. |
| `<BasePower>`, `<FinalPower>` | Power on its clash rolls, its Guard and Evade rolls against this unit, and its hits on this unit. |
| `<CoinPower>` | The same, for each of its Heads coins. Broken coins don't count. |
| `<DamageBonus>` | It deals N% more (or less) damage to this unit. |
| `<DamageTaken>` | It takes N% more (or less) damage from this unit. |
| `<CritChance>` | N more (or fewer) points of crit chance on its hits on this unit: *"+10% chance for this unit to be Critically hit"*. |

Each element takes its usual [value](Values) (a number or an expression) and its `max`.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`.

## Who the opponent is

The unit in front of the owner at each moment:

| Situation | The opponent |
|---|---|
| A clash (also with a Clashable Guard or Counter, or an Assist Defense) | The unit clashing against it. |
| The owner hits a unit | The unit it hits: its Guard and Evade against the owner, and the damage it takes. |
| A unit hits the owner | The unit hitting it: the power and damage of its hits on the owner. |

The opponent's other fights are not affected. In an area attack, only the hits on the owner change.

## Examples

Acute Studies (Seven Assoc. South Section 6 Yi Sang):
```xml
<When condition="Always">
    <Rival><ClashPower>-2</ClashPower></Rival>
</When>
```
**In game:** In a Clash, the opponent has Clash Power -2

Power and damage together:
```xml
<When condition="Always">
    <Rival>
        <BasePower>-1</BasePower>
        <FinalPower>-1</FinalPower>
        <DamageBonus>-10</DamageBonus>
    </Rival>
</When>
```
**In game:** The opponent has Base Power -1 and Final Power -1 and the opponent deals -10% damage

The damage the opponent takes from this unit:
```xml
<When condition="Always">
    <Rival><DamageTaken>25</DamageTaken></Rival>
</When>
```
**In game:** The opponent takes +25% more damage

## Details

- **It is an `Always`.** It is checked at the start of combat and before each roll of the owner, and it never stacks (each check undoes it and does it again). At Turn End it is switched off. See [When](When#always).
- **Its conditions are the owner's.** An [If](If) inside or around it is checked against the owner's main target, like any `Always`, not against each opponent.
- **Put it in a passive.** On a skill or a coin it only counts while that skill or coin is in use, as with [DamageTaken](DamageTaken).
- **`ClashPower` only counts in clashes:** an unopposed attack on the owner keeps its power.
- **It shows in the combat log:** in the `BASE` of the opponent's `ROLL`, `GUARD` or `EVADE`, and in the `POWER`, `COINPOWER` and `DAMAGE` of its `HIT` lines on the owner. It is not in the win rate shown on the card.
- **What fails to load:**
  - Outside an `Always`: `<Rival> only works inside <When condition="Always"> (or <Grant condition="Always">): <When condition="Always"><Rival><ClashPower>-2</ClashPower></Rival></When>.`
  - Anything else inside (an `Inflict`, a `Chance`, another `Rival`...): `<Inflict> does not work inside <Rival>: only CoinPower, BasePower, FinalPower, ClashPower, DamageBonus, DamageTaken and CritChance (with If around them).`
  - Straight inside a [ForEach](ForEach): `<Rival> does not work straight inside a <ForEach>: to give it to the units of the loop, wrap it in a <Grant condition="Always">.`

## See also

- [Effects](Effects) · [Power](Power) · [DamageBonus](DamageBonus) · [DamageTaken](DamageTaken) · [When](When) · [Grant](Grant) · [Passives](Passives)
