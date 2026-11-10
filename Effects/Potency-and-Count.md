# Potency and Count

Change the Potency or the Count of a custom status **on the unit that has it**. They only work in the `<Effect>` of a custom `<Status>` (see [Statuses](Statuses)), and they always change that same status.

## Syntax

`<Potency>` and `<Count>` take the same attributes:

| Attribute | Required | Meaning |
|---|---|---|
| `set` | No | `true`: sets it to the amount, instead of adding the amount. |
| `max` | No | The amount never goes above this number. |

**Content (required):** the amount, a [value](Values): a number (`1`, `-1`) or an expression. A negative amount takes away. Inside a status, two more values are available: `status potency` and `status count`, the Potency and Count of this status on its holder.

## Potency

### Examples

In the `<Effect>` of a `<Status>`:
```xml
<When condition="On Hit">
    <Potency>1</Potency>
</When>
```
**In game:** [On Hit] Potency +1

Taking away:
```xml
<When condition="Turn End">
    <Potency>-2</Potency>
</When>
```
**In game:** [Turn End] Reduce Potency by 2

Setting it:
```xml
<When condition="Turn End">
    <Potency set="true">7</Potency>
</When>
```
**In game:** [Turn End] Set Potency to 7

## Count

### Examples

A status that fades by 1 every turn, healing its Potency in SP first:
```xml
<When condition="Turn End">
    <Heal sp="status potency"/>
    <Count>-1</Count>
</When>
```
**In game:** [Turn End] Heal X SP and reduce Count by 1

An amount from the status itself:
```xml
<When condition="Turn End">
    <Count>status potency / 2</Count>
</When>
```
**In game:** [Turn End] Count +(X / 2) (rounded down)

Inside an [If](If):
```xml
<When condition="Turn End">
    <If condition="status count" more-than="2">
        <Then><Potency>1</Potency></Then>
    </If>
</When>
```
**In game:** [Turn End] If Count is 3+, Potency +1

## Details

- **Where:** only in the `<Effect>` of a `<Status>`, inside `<Statuses>` at the end of `identity.xml` or `EGO.xml`. Anywhere else (a skill, a coin, a passive) it fails to load: `<Count> only works in the <Effect> of a <Status> (Status.xsd): it changes that status.` (the same for `<Potency>`). `status potency` and `status count` fail the same way outside a status.
- **Whose status:** that `<Effect>` works like a passive of the unit that has the status, so `<Potency>` and `<Count>` change the status on that unit.
- **In the text,** X stands for the Potency and Y for the Count, as in the status explanations: the game replaces them with the real numbers.
- **The generated text is the status explanation** when the `<Status>` has no `<Description>` of its own (see [Statuses](Statuses)).
- **Reaching 0:** the status is removed when a number that goes down reaches 0, unless its `keep-at-zero` allows that number to stay at 0:
  - `keep-at-zero="count"`: the Count can reach 0 and the status stays while it has Potency (like Charge);
  - `keep-at-zero="potency"`: the same, with the Potency;
  - `keep-at-zero="both"`: it is only removed when both are 0.
  - With both numbers at 0, it is always removed.
- **Caps:** the status never goes above its `max-potency` and `max-count` (99 by default). `max` on the element only caps the amount of that change.
- **`set="true"`** adds whatever is needed to reach the amount, so it follows the same rules (caps, `keep-at-zero`). Setting it to the value it already has does nothing.
- No amount fails to load: `<Potency> has no amount: write it as content or in value="...".`
- To change a status from outside (a skill, a coin or a passive), use [Inflict](Inflict), [Gain](Gain) or [Reduce](Reduce).

## See also

- [Statuses](Statuses) · [Effects](Effects) · [Values](Values) · [Inflict](Inflict) · [Gain](Gain) · [Reduce](Reduce) · [If](If)
