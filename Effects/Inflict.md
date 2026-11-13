# Inflict

Inflicts a status on the target: Bleed, Sinking, Fragile... It can add to its Potency or its Count, last a number of turns, wait until next turn, or pick one status at random from a list.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The status id, in lowercase: `bleed`, `sinking`, `offense level down`... With `random="true"`, several ids separated by `\|`: `bleed\|sinking`. |
| `random` | No | `true`: each time it runs, picks one of the statuses of `status` at random (all equally likely) and inflicts only that one. Needs 2 statuses or more. |
| `potency` | No | `true`: the amount goes to the Potency. |
| `count` | No | `true`: the amount goes to the Count. |
| `value` | No | The amount, if you don't write it as content. If both are there, `value` wins. |
| `max` | No | The amount never goes above this number. |
| `max-per-target` | No | The most this Inflict gives **in total to each unit** per turn (or per `limit`): *"(max 5 Defense Level Down per enemy per turn)"*. When it would go over, it gives only what is left; at the cap, nothing. |
| `limit` | No | Only with `max-per-target`: when the count goes back to 0. `per turn` (default), `per coin`, `per skill` or `per battle`, as in [When](When#limits-max-times-and-limit). |
| `turns` | No | How many turns the status lasts: `1` = this turn, `2` = this turn and the next one... |
| `next-turn` | No | `true`: the status is not applied now, but at the start of the next turn. |
| `skill` | No | Only with an Assist Defense status (`assist defense`, or a custom one with `<AssistDefense>`): the `name` of a skill of this Identity, a Clashable Guard or Counter, that the holder clashes with when it helps an ally. See [Assist Defense](AssistDefense). |

**Content:** the amount, a [value](Values): a number (`2`) or an expression (`target sinking / 3`, `clash count`). You need either the content or `value`.

## Examples

On a coin:
```xml
<When condition="On Hit">
    <Inflict status="bleed">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict 2 Bleed

Potency and Count of the same status (End-stop Stab, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="On Hit">
    <Inflict status="sinking" count="true">1</Inflict>
    <Inflict status="sinking">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict +1 Sinking Count and 2 Sinking

A status that only shows Count (Fragile, Haste, Protection, Damage Up...):
```xml
<When condition="On Hit">
    <Inflict status="fragile">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict 2 Fragile

Only this turn (Downward Slash, LCB Sinner Faust):
```xml
<When condition="On Hit">
    <Inflict status="paralyze" turns="1">1</Inflict>
</When>
```
**In game:** [On Hit] Inflict 1 Paralyze this turn

Next turn (Upward Slash, LCB Sinner Faust):
```xml
<When condition="On Hit">
    <Inflict status="offense level down" next-turn="true">3</Inflict>
</When>
```
**In game:** [On Hit] Inflict 3 Offense Level Down next turn

Next turn, for 2 turns:
```xml
<When condition="On Hit">
    <Inflict status="fragile" next-turn="true" turns="2">1</Inflict>
</When>
```
**In game:** [On Hit] Inflict 1 Fragile for 2 turns starting next turn

A random status (Suddenly, One Day, Gregor's E.G.O):
```xml
<When condition="On Hit">
    <Inflict random="true" status="burn|bleed|tremor|rupture|sinking">10</Inflict>
</When>
```
**In game:** [On Hit] Inflict 10 of a random status, chosen from Burn, Bleed, Tremor, Rupture, and Sinking

A calculated amount, with a cap:
```xml
<When condition="On Hit">
    <Inflict status="burn" value="target sinking / 3" max="5"/>
</When>
```
**In game:** [On Hit] Inflict 1 Burn for every 3 Sinking on target (max 5)

Inside a [ForEach](ForEach) of allies, it reads "give":
```xml
<When condition="Combat Start">
    <ForEach group="other allies" order="random" maxOccurs="1">
        <Inflict status="damage up">1</Inflict>
    </ForEach>
</When>
```
**In game** (in a passive): Combat Start: For a random other ally: give 1 Damage Up

A cap per enemy and per turn (In Times Like These..., Molar Office Fixer Yi Sang):
```xml
<When condition="On Trigger Tremor Burst">
    <Inflict status="defense level down" value="threshold raised / 4" max-per-target="5"/>
</When>
```
**In game** (in a passive): On Trigger Tremor Burst: Inflict 1 Defense Level Down for every 4 Stagger Threshold raised (max 5 Defense Level Down per enemy per turn)

## Details

- **Who gets it:** the target of the trigger (on a hit, the unit hit). Inside a [ForEach](ForEach), the unit of the loop. To give a status to yourself, use [Gain](Gain).
- **Triggers without a target** (Combat Start, Turn Start, Turn End): outside a `ForEach` there is nobody to inflict it on, so it does nothing. Pick the units with a [ForEach](ForEach).
- **Potency or Count, when you write neither:**
  - if the status only shows one number, it goes there: Count for Protection, Haste, Fragile, Damage Up, Attack/Defense Power Up; Potency for Bind, Paralyze, Offense Level Down...
  - if it shows both (Sinking, Bleed, Rupture, Tremor, Poise, Burn), it goes to the Potency.
  - This also works for custom statuses: it follows their `display` (see [Statuses](Statuses)).
- **Both numbers:** write two `<Inflict>`, one with `count="true"`, as in the End-stop Stab example. They are joined in one line of text.
- **Filling the other number:** the main statuses (Sinking, Rupture, Bleed, Poise, Tremor, Burn) never stay at 0 in one of their numbers. Inflicting only Count on a unit without the status leaves 1 Potency, and only Potency leaves 1 Count, as in Limbus. All the Inflicts of the same trigger are added up before this happens, so `1` Potency and `1` Count on the same hit leave 1/1, not 1/2.
- **Caps:** a status never goes below 0 or above its maximum (99 for the game's statuses).
- **`max`** caps the amount of this Inflict, not the total the target ends up with.
- **`max-per-target`** caps what this Inflict has given to each unit during the period, adding up every time it ran: three Tremor Bursts that would give 2 each give 2, 2 and 1 with `max-per-target="5"`.
  - Each unit has its own count: on an area skill, every enemy can get the whole cap.
  - The count belongs to the unit that owns the effect and to **this** `<Inflict>`. The same Inflict written on two coins is two Inflicts, each with its own cap.
  - With `next-turn`, what it gives this turn counts, even if it is applied next turn.
  - It can go together with `max`: `max` caps each time, `max-per-target` the total.
  - In text, `per enemy`; when it gives to allies, `per ally`. The period reads `per turn`, `per coin`...
- **`turns`:** at the end of each turn, 1 is taken away; at 0 the status goes away. If the status already had a duration, the longest one stays. Statuses like Fragile, Protection, Paralyze, Haste, Bind or Damage Up already last only the turn they are given (with `next-turn`, the next one).
- **`next-turn`:** the status waits under the unit (drawn darker) and is applied when the next turn starts, before speed is rolled. With `turns`, the duration counts from that turn: `next-turn="true" turns="1"` lasts only the next turn.
- **`random`:** one roll each time it runs; if it reaches several units at once, they all get the same status. On an On Hit it runs once per hit, and inside a [ForEach](ForEach), once per unit, so each one rolls its own. The Potency/Count rule is the one of the status that comes out.
- **If the amount talks about a unit that is not there** (for example `target burn` with no target), it does nothing.
- **Fails to load:**
  - No `status`: `The required attribute 'status' is missing.`
  - No amount: `<Inflict status="bleed"> has no amount: write it as content or in value="...".`
  - A list without `random`: `<Inflict status="bleed|sinking"> needs random="true" to pick one of them.`
  - `random` with only one status: `<Inflict random="true" status="bleed"> needs 2 statuses or more, separated by "|".`
  - `limit` without `max-per-target`: `<Inflict status="burn" limit="per coin"> needs max-per-target="...".`
  - `max-per-target` below 1: `<Inflict max-per-target="0"> must be 1 or more.`
  - `max-per-target` inside an `Always`: `<Inflict max-per-target> does not work inside an Always: it is checked again and again.`
  - `skill` with a status that is not an Assist Defense, with `random`, in an E.G.O, or naming a skill that doesn't exist or is not a Clashable Guard or Counter (see [Assist Defense](AssistDefense)).
- **Assist Defense:** with `skill`, the unit it reaches helps its allies with a copy of that skill of yours: `<Inflict status="assist defense" skill="Guardian">1</Inflict>`. See [Assist Defense](AssistDefense).
- Status ids are not checked: a misspelled id (`bleeed`) loads and inflicts a status that does nothing. Use the editor's suggestions in `status`.

## See also

- [Effects](Effects) · [Values](Values) · [Gain](Gain) · [Reduce](Reduce) · [Activate](Activate) · [ForEach](ForEach) · [Chance](Chance) · [Statuses](Statuses)
