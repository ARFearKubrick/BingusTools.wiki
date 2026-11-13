# Gain

The owner of the effect gains a status: Poise, Haste, Protection... With a negative amount, it loses it. It works exactly like [Inflict](Inflict), but on yourself.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The status id, in lowercase: `poise`, `haste`, `protection`... With `random="true"`, several ids separated by `\|`: `poise\|haste`. |
| `random` | No | `true`: each time it runs, picks one of the statuses of `status` at random (all equally likely) and gains only that one. Needs 2 statuses or more. |
| `potency` | No | `true`: the amount goes to the Potency. |
| `count` | No | `true`: the amount goes to the Count. |
| `value` | No | The amount, if you don't write it as content. If both are there, `value` wins. |
| `max` | No | The amount never goes above this number. |
| `max-per-target` | No | The most this Gain gives in total per turn (or per `limit`), as in [Inflict](Inflict): "(max 5 per turn)". |
| `limit` | No | Only with `max-per-target`: `per turn` (default), `per coin`, `per skill` or `per battle`. |
| `turns` | No | How many turns the status lasts: `1` = this turn, `2` = this turn and the next one... |
| `next-turn` | No | `true`: the status is not applied now, but at the start of the next turn. |
| `skill` | No | Only with an Assist Defense status (`assist defense`, or a custom one with `<AssistDefense>`): the `name` of a skill of this Identity, a Clashable Guard or Counter, that the holder clashes with when it helps an ally. See [Assist Defense](AssistDefense). |

**Content:** the amount, a [value](Values): a number (`2`, `-2`) or an expression (`highest resonance`). You need either the content or `value`.

## Examples

On a skill:
```xml
<When condition="On Use">
    <Gain status="poise">2</Gain>
</When>
```
**In game:** [On Use] Gain 2 Poise

Count:
```xml
<When condition="Heads Hit">
    <Gain status="poise" count="true">1</Gain>
</When>
```
**In game** (on a coin): [Heads Hit] Gain +1 Poise Count

Next turn (Des Coups, LCB Sinner Meursault):
```xml
<When condition="On Use">
    <Gain status="protection" count="true" next-turn="true">3</Gain>
</When>
```
**In game:** [On Use] Gain 3 Protection next turn

A negative amount:
```xml
<When condition="On Use">
    <Gain status="poise">-2</Gain>
</When>
```
**In game:** [On Use] Lose 2 Poise

A calculated amount, with a cap:
```xml
<When condition="On Use">
    <Gain status="poise" count="true" value="highest resonance / 3" max="2"/>
</When>
```
**In game:** [On Use] Gain +1 Poise Count for every 3 highest Resonance (max 2)

A cap for the whole turn, adding up every time it runs:
```xml
<When condition="Turn End">
    <Gain status="poise" max-per-target="5">2</Gain>
</When>
```
**In game** (in a passive): Turn End: Gain 2 Poise (max 5 per turn)

In a passive:
```xml
<When condition="Turn Start">
    <If condition="user hp-lost-last" equals="0">
        <Then><Gain status="damage up">1</Gain></Then>
    </If>
</When>
```
**In game:** Turn Start: If this unit took no damage last turn, gain 1 Damage Up

## Details

- **Who gets it:** always the owner of the effect, even inside a [ForEach](ForEach) (to give a status to the unit of the loop, use [Inflict](Inflict): it reads "give"). Inside a [Grant](Grant), the unit that has the granted trigger.
- **Potency or Count, when you write neither:** the same rule as [Inflict](Inflict). A status that only shows Count (Protection, Haste, Fragile, Damage Up...) gets Count, and the text shows no "+" or "Count": `<Gain status="protection">2</Gain>` reads "Gain 2 Protection". One that shows both (Poise, Sinking...) gets Potency.
- **Negative amounts** take the status away, like a [Reduce](Reduce) on yourself: "Lose 2 Poise", "Lose 2 Poise Count". At 0 the status is removed.
- **`turns`, `next-turn`, `random`, `max`, `max-per-target`** work as in [Inflict](Inflict). A negative amount doesn't use up `max-per-target`. With `random`, the text is "Gain 2 of a random status, chosen from Poise and Haste".
- **Fails to load:** the same cases as [Inflict](Inflict) (no `status`, no amount, a list without `random`, `random` with only one status, and the `skill` ones).
- **Assist Defense:** `<Gain status="assist defense" skill="Swiftfeet Protection">1</Gain>` reads "Gain 1 Assist Defense": the skill doesn't show there, but in the skill's own text ("Assist Defense exclusive Skill"). See [Assist Defense](AssistDefense).

## See also

- [Effects](Effects) · [Values](Values) · [Inflict](Inflict) · [Reduce](Reduce) · [Grant](Grant) · [Statuses](Statuses)
