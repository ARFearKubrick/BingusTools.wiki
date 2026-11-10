# Get

Gives sin resources to your team: the resources that pay for E.G.O.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `sin` | Yes | Which sin: `wrath`, `lust`, `sloth`, `gluttony`, `gloom`, `pride` or `envy` (lowercase). |

**Content:** how many, a whole number (`1`, `2`). Only a plain number: an expression like `target sp` does not work here.

## Examples

On a coin:
```xml
<When condition="Heads Hit">
    <Get sin="wrath">1</Get>
</When>
```
**In game:** [Heads Hit] Get 1 Wrath

In a passive:
```xml
<When condition="Turn Start">
    <Get sin="gloom">2</Get>
</When>
```
**In game:** Turn Start: Get 2 Gloom

Two sins in a row:
```xml
<When condition="On Kill">
    <Get sin="pride">1</Get>
    <Get sin="envy">1</Get>
</When>
```
**In game** (on a coin): [On Kill] Get 1 Pride and 1 Envy

## Details

> [!WARNING]
> In the current version of the game, `<Get>` loads and gets its description, but **does not add resources in a match yet**: for now, it has no effect in combat.

- **The seven sins** are the ones above, the same as a skill's `sin`. Write them in lowercase: `Wrath` fails to load.
- **Whose resources:** the team of the player that owns the Identity. It doesn't matter who the target is.
- **Not to be confused with the resources a skill gives on its own:** every skill used already adds 1 of its sin to its team. `<Get>` is on top of that.
- **Negative numbers** load (`<Get sin="lust">-1</Get>` reads "Get -1 Lust"), but the text is clumsy. Avoid them.
- **Fails to load:**
  - no `sin`: `The required attribute 'sin' is missing.`
  - a sin that doesn't exist (`sin="red"`): `The 'sin' attribute is invalid - The value 'red' is invalid according to its datatype 'http://bingus/schemas/code:sin' - The Enumeration constraint failed.`
  - an expression as the amount: `The 'Get' element is invalid - The value 'target sp' is invalid according to its datatype 'Integer' - The string 'target sp' is not a valid Integer value.`

## See also

- [Effects](Effects) · [EGO](EGO) · [Skills](Skills) · [Passives](Passives)
