# Field

A **field status** is a value of the field, not of a unit: one per combat, shared by both sides, like Bloodfeast (La Manchaland), Scorchfield (Dawn Office) or Buffet (Le Rouge). It is defined as a custom status with `field="true"` (see [Statuses](Statuses#field-statuses)), and changed with two elements:

- **`<Field>`**: turns it on or off, or adds to it.
- **`<Consume>`**: takes up to an amount of it, and runs `<Then>` if it took anything or `<Else>` if it didn't.

A field status **only counts while it is active**: before that, it does not fill up, it can't be consumed, and what is added to it is lost.

## Syntax

### `<Field>`

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The id of a field status. |
| `activate` | No | `true`: activates it. `false`: deactivates it. With `activate`, it takes no amount. |
| `max` | No | Caps the amount. |

**Content** (without `activate`): the amount to add, a [value](Values). Negative takes it away. It stays between 0 and its `max-potency`.

### `<Consume>`

| Attribute | Required | Meaning |
|---|---|---|
| `field` | Yes | The id of a field status. |
| `max` | No | The most it consumes, a [value](Values): `50`, `this hardblood * 2`. Without it, everything there is. |

**Content:** `<Then>` (what it does if it consumed anything) and/or `<Else>` (what it does if it consumed nothing: not active, or at 0). At least one of them.

The owner of the effect consumes it (in a [Grant](Grant), the unit that holds it). Inside `<Then>`, the value **`consumed`** is how much it consumed.

## Examples

Activating it while the Identity can be in the combat (Turn Start fires on the field and in support):
```xml
<When condition="Turn Start">
    <Field status="bloodfeast" activate="true"/>
</When>
```
**In game** (passive): Turn Start: Activate Bloodfeast on this field

Adding to it:
```xml
<When condition="Attack End">
    <Field status="bloodfeast">60</Field>
</When>
```
**In game:** [Attack End] Increase Bloodfeast by 60

Consuming, with what happens if it fails (Enough is Enough, The Manager of La Manchaland Don Quixote):
```xml
<When condition="On Use">
    <Consume field="bloodfeast" max="50">
        <Then><Gain status="hardblood" value="consumed / 5"/></Then>
        <Else><Gain status="bleed">5</Gain></Else>
    </Consume>
</When>
```
**In game:** [On Use] Consume up to 50 Bloodfeast and gain 1 Hardblood for every 5 Bloodfeast consumed; if this unit failed to consume Bloodfeast, gain 5 Bleed

Reading how much it has (Buffet, Le Rouge):
```xml
<When condition="Coin Start">
    <If condition="field status" status="buffet" more-than="0">
        <Then>
            <Consume field="buffet" max="1"><Then><Gain status="charge" count="true">1</Gain></Then></Consume>
        </Then>
    </If>
</When>
```
**In game:** [Coin Start] If there is 1+ Buffet on the field, consume up to 1 Buffet and gain +1 Charge Count

Reacting when an ally takes Bleed damage or consumes Bloodfeast:
```xml
<When condition="On Ally Status Damage" or="On Ally Consume" max-times="3">
    <If condition="trigger status" status="bleed+bloodfeast" equals="1">
        <Then><Gain status="hardblood">2</Gain></Then>
    </If>
</When>
```
**In game** (passive): On Ally Status Damage or On Ally Consume: If it comes from Bleed or Bloodfeast, gain 2 Hardblood (max 3 times per turn)

## Values and conditions

| Value | Meaning | Reads as |
|---|---|---|
| `field bloodfeast` | Its value; 0 if it isn't active. | *Bloodfeast on the field* |
| `field bloodfeast consumed` | What every unit has consumed of it this combat. | *total Bloodfeast consumed* |
| `this bloodfeast consumed` (or `target`, `ally`) | What that unit has consumed of it this combat. | *Bloodfeast consumed by self* |
| `consumed` | Only inside the `<Then>` of a `<Consume>`: how much it consumed. | *Bloodfeast consumed* |

| Condition | Meaning |
|---|---|
| `field status` with `status="a+b"` | The sum of the values of those field statuses. `more-than="0"`: *"If there is 1+ Buffet on the field"*. |
| `trigger status` with `status="a+b"` | In [On Ally Status Damage and On Ally Consume](When#field-statuses): 1 if the status that fired it is one of them. |

## Details

- **How it fills**, with its `stores` (see [Statuses](Statuses#field-statuses)):
  - `bleed`, `burn`: the HP damage of that status that **any unit** takes, of either side (Bloodfeast, Scorchfield). What the Shield stops doesn't count.
  - `ally heal`: the HP healed by the allies of the units that activated it (Buffet); if both sides activate it, the healing of both counts.
- **It resets every combat** (*"Resets when moving to a different zone"*).
- **Not inside an `Always`:** `<Field>` and `<Consume>` would run again on every check.
- **Not yet:** the priority between Kindreds when several consume in the same turn (*"a higher Kindred consumes first"*). Here everything resolves in order.
- **In the client:** the game doesn't show field statuses yet.
- **What fails to load:**
  - `<Inflict>` or `<Gain>` of a field status: `<Gain status="bloodfeast">: "bloodfeast" is a field status; use <Field status="bloodfeast">N</Field>.`
  - A status that isn't a field status: `<Field status="hardblood">: "hardblood" is not a field status (<Status field="true">).`
  - Inside an Always: `<Field> does not work inside an Always: it would run again on every check.`
  - `activate` with an amount: `<Field status="bloodfeast" activate="true"> takes no amount: it only turns it on.`
  - `consumed` outside a Consume: `'consumed' only works inside the <Then> of a <Consume>: what it consumed.`
  - A Consume with nothing in it: `<Consume field="bloodfeast"> needs <Then> or <Else>: what it does with what it consumed.`

## See also

- [Effects](Effects) · [Statuses](Statuses) · [When](When) · [Values](Values) · [If](If)
