# CritDamage

Adds N% to the **static** modifier of the unit's critical hits, on top of the +20% every critical hit already gets (with a negative number, less). This is the kind of bonus statuses like Swordplay of the Homeland give.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the percentage, a [value](Values): a number (`30`) or an expression (`this poise * 5`). Required.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`. Anywhere else it fails to load.

## Examples

```xml
<When condition="Always">
    <CritDamage>30</CritDamage>
</When>
```
**In game:** Gain +30% Critical Damage

"+5% Critical Damage for every Poise on self":
```xml
<When condition="Always">
    <CritDamage>this poise * 5</CritDamage>
</When>
```
**In game:** Gain +(Poise on self * 5)% Critical Damage

## Details

- **Static, not dynamic.** In the damage formula, a critical hit adds 0.2 to the static modifier, together with the resistances and the Offense Level. `CritDamage` adds to that same 0.2 (`+30` makes it 0.5). A [DamageBonus](DamageBonus) with `coin crit` ("+60% damage on Critical Hit" on a skill or a coin) goes to the dynamic modifier instead, like Damage Up, and multiplies everything else. The game uses each for different things (Damage Formula on the wiki.gg): skills and coins use `DamageBonus` with `coin crit`; statuses like Swordplay of the Homeland and passives like "+5% Critical Damage per Poise" use this one.
- **Only on critical hits.** Without a critical hit (no [Poise](Statuses), or the roll fails) it does nothing.
- **Who gets it:** the owner of the effect. In a `<Grant condition="Always">`, the unit that has the grant.
- **It is checked** like any `Always` (see [When](When#always)), and it never adds up with itself.

## See also

- [Effects](Effects) · [Values](Values) · [DamageBonus](DamageBonus) · [CritDamageTaken](CritDamageTaken) · [CritChance](CritChance) · [When](When)
