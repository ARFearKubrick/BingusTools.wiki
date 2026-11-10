# Chance

`<Chance>` runs its content only with some probability: *"50% chance to inflict 1 Bleed"*.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `percent` | Yes | The chance, in %, that the content runs: a whole number from 0 to 100. |

**Content:** the effects to run when the roll succeeds, as in a [When](When), in the order they are written.

## Examples

On a passive (Split Evil, LCB Sinner Rodion):
```xml
<When condition="On Hit">
    <Chance percent="50">
        <Inflict status="bleed" potency="true">1</Inflict>
    </Chance>
</When>
```
**In game:** On Hit: 50% chance to inflict 1 Bleed

On a coin:
```xml
<When condition="Heads Hit">
    <Chance percent="25">
        <Inflict status="offense level down" next-turn="true">2</Inflict>
    </Chance>
</When>
```
**In game:** [Heads Hit] 25% chance to inflict 2 Offense Level Down next turn

One roll for everything inside (both or neither):
```xml
<When condition="On Hit">
    <Chance percent="30">
        <Inflict status="bleed">2</Inflict>
        <Inflict status="bleed" count="true">1</Inflict>
    </Chance>
</When>
```
**In game:** [On Hit] 30% chance to inflict 2 Bleed and +1 Bleed Count

Separate rolls:
```xml
<When condition="On Hit">
    <Chance percent="30"><Inflict status="bleed">2</Inflict></Chance>
    <Chance percent="30"><Inflict status="sinking">2</Inflict></Chance>
</When>
```
**In game:** [On Hit] 30% chance to inflict 2 Bleed and 30% chance to inflict 2 Sinking

Inside an [If](If):
```xml
<When condition="On Hit">
    <If condition="target sp" less-than="0">
        <Then><Chance percent="50"><Inflict status="fragile">1</Inflict></Chance></Then>
    </If>
</When>
```
**In game:** [On Hit] If the target has less than 0 SP, 50% chance to inflict 1 Fragile

Given to an ally with [Grant](Grant) (Keen Observation, LCB Sinner Faust):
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

## Details

- **It rolls every time it runs.** In an `On Hit` that is every hit; in an area skill, every hit on every target. Inside a [ForEach](ForEach), once per unit of the loop.
- **One roll for the whole block:** all its effects happen, or none. For separate rolls, use several `<Chance>`.
- **A failed roll counts as "did nothing":** it doesn't use up a `max-times` of its [When](When) (`On Hit: 50% chance to gain 2 Poise (once per turn)` keeps trying until it succeeds once), and it doesn't count for the `maxOccurs` of a [ForEach](ForEach).
- It can go inside a [NextCoin](NextCoin), around the powers.
- **What fails to load:**
  - No `percent`: `The required attribute 'percent' is missing.`
  - A `percent` outside 0-100: `<Chance percent="150"> needs a percent from 0 to 100.`

## See also

- [Effects](Effects) · [When](When) · [If](If) · [ForEach](ForEach) · [Grant](Grant) · [NextCoin](NextCoin)
