# Grant

`<Grant>` gives the unit of a [ForEach](ForEach) one more trigger, **until the end of the turn**: *"1 ally with the highest Max HP ... on hit"*. It is how one unit puts effects on another unit's hits, mostly from support passives.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `condition` | Yes | The trigger given: any [When](When#triggers) trigger (`On Hit`, `Clash Win`, `Always`...). |

**Content:** the effects of that trigger, as in a [When](When).

`<Grant>` is written like a `<When>`, but it takes **only** `condition`: `or`, `label`, `max-times` and `limit` fail to load.

## Examples

On a support passive (Keen Observation, LCB Sinner Faust):
```xml
<When condition="Combat Start">
    <ForEach group="all allies" maxOccurs="1" where="max maxhp">
        <Grant condition="On Hit">
            <Chance percent="25">
                <Inflict status="offense level down" next-turn="true">2</Inflict>
            </Chance>
        </Grant>
    </ForEach>
</When>
```
**In game:** Combat Start: For 1 ally with the highest Max HP: On Hit: 25% chance to inflict 2 Offense Level Down next turn

The same in a skill's own Effect reads `[Combat Start] For 1 ally with the highest Max HP: [On Hit] 25% chance to ...`.

A granted `Always` (Support, LCB Sinner Don Quixote):
```xml
<When condition="Always">
    <ForEach group="all allies" maxOccurs="1" where="max sp">
        <Grant condition="Always">
            <If condition="skill pierce" equals="1"><Then><DamageBonus>10</DamageBonus></Then></If>
        </Grant>
    </ForEach>
</When>
```
**In game:** For 1 ally with the highest SP: deal +10% Pierce damage

Another one (Determination to Survive, LCB Sinner Ishmael):
```xml
<When condition="Always">
    <ForEach group="all allies" maxOccurs="1" where="hp% < 50 and min hp">
        <Grant condition="Always"><ClashPower>1</ClashPower></Grant>
    </ForEach>
</When>
```
**In game:** For 1 ally with the lowest HP and less than 50% HP: Clash Power +1

[Gain](Gain) inside a Grant goes to the unit that has it:
```xml
<When condition="Combat Start">
    <ForEach group="other allies">
        <Grant condition="On Kill">
            <Gain status="poise">2</Gain>
        </Grant>
    </ForEach>
</When>
```
**In game:** Combat Start: For each other ally: On Kill: Gain 2 Poise

Less damage taken for a random ally, this turn:
```xml
<When condition="Combat Start">
    <ForEach group="other allies" order="random" maxOccurs="1">
        <Grant condition="Always"><DamageTaken>-20</DamageTaken></Grant>
    </ForEach>
</When>
```
**In game:** Combat Start: For a random other ally: take -20% damage

## Details

- **It runs as the unit that has it.** The combat fires it with that unit's own triggers, after its coin, its skill and its passives. With the state of that moment:
  - `target` is the target of **its** hit, and an [Inflict](Inflict) goes there (the description says "inflict", never "give").
  - The skill is **its** skill: the [Power](Power)s and [AttackWeight](AttackWeight) go to it, and `skill pierce`... look at it.
  - [Gain](Gain), [Heal](Heal), [DamageBonus](DamageBonus), [DamageTaken](DamageTaken) and [Speed](Speed) go to the unit that has it.
  - `this` / `user` are still the unit that **gave** the trigger, not the one that has it.
  - There is no unit of the loop inside: `ally` means nothing in a Grant (put the [If](If) on `ally` outside it, in the ForEach).
- **Until the end of the turn.** At the end of the turn every granted trigger is removed. If the ForEach runs again in the same turn (outside an `Always`), the trigger is given again, and both copies fire.
- **`<Grant condition="Always">`** is checked at the checks of the unit that has it (before each of its rolls), and undoes itself like any [Always](When#always-1). It is the only Grant where [DamageBonus](DamageBonus) and [DamageTaken](DamageTaken) work (besides `Clash Win`). What a support passive grants this way already counts before that unit's first roll.
- **Inside an `Always`**, each check takes back what the previous check granted and grants it again if it still holds, so it never stacks and it moves to another unit when the `where` picks another one.
- **What fails to load:**
  - Outside a [ForEach](ForEach): `<Grant> only works inside a <ForEach>: it goes to the unit of the loop.`
  - `max-times` or `limit`: `<Grant> does not take max-times or limit: only a <When> does.`
  - `or`: `<Grant> does not take or: only a <When> does.`
  - `label`: `<Grant> does not take label: it only works on <When condition="Always">.`
  - A [DamageBonus](DamageBonus) in a Grant that is not `Always` or `Clash Win`: `<DamageBonus> only works inside <When condition="Always"> (or <Grant condition="Always">), <When condition="Clash Win"> or <NextCoin>. ...`

## See also

- [Effects](Effects) · [ForEach](ForEach) · [When](When) · [DamageBonus](DamageBonus) · [DamageTaken](DamageTaken) · [Passives](Passives)
