# Burst

Triggers a status's Burst on the target. Without `status`, it is a **Tremor Burst**: the target's next Stagger threshold goes up by its Tremor Potency.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | No | The status that bursts. By default, `tremor`. |
| `times` | No | How many times in a row. By default, 1. |

It has no content: write it as `<Burst/>`.

## Examples

On a coin (Nailing Fist, LCB Sinner Meursault):
```xml
<When condition="On Hit">
    <Burst/>
</When>
```
**In game:** [On Hit] Trigger Tremor Burst

Several times, then spending Count (as in Limbus):
```xml
<When condition="Heads Hit">
    <Burst times="2"/>
    <Reduce status="tremor" count="true">2</Reduce>
</When>
```
**In game:** [Heads Hit] Trigger Tremor Burst 2 times; then, reduce target's Tremor Count by 2

On every enemy, from a passive:
```xml
<When condition="Combat Start">
    <ForEach group="all enemies">
        <Burst/>
        <Reduce status="tremor" count="true">1</Reduce>
    </ForEach>
</When>
```
**In game:** Combat Start: For each enemy: trigger Tremor Burst; then, reduce their Tremor Count by 1

## Details

- **Who:** the target of the trigger; inside a [ForEach](ForEach), the unit of the loop. Units that don't have the status are skipped.
- **Tremor Burst:** raises the target's next pending Stagger threshold by its Tremor Potency (never above its Max HP). If the threshold ends up at or above its current HP, it is Staggered on that hit, even with Shield (Shield only stops the Stagger from damage). With no thresholds left, nothing happens.
- **It does not spend Count.** For that, put a `<Reduce status="tremor" count="true">N</Reduce>` right after it. When the Reduce is of the same status and has `count="true"`, the text joins them: "Trigger Tremor Burst; then, reduce target's Tremor Count by 1" ("their" inside a ForEach). Any other Reduce (without `count`, or of another status) is written as a separate action: "Trigger Tremor Burst and reduce Tremor Potency by 1".
- **Only Tremor reacts to a Burst**, and its variants (Tremor - Scorch, Tremor - Superposition...: see [Statuses](Statuses#variants) and [Convert and Entangle](Amplitude)). A variant bursts like Tremor, raising the threshold by its Potency, and then does what its own `On Tremor Burst` says. `<Burst status="rupture"/>` loads and reads "Trigger Rupture Burst", but does nothing in combat.
- **Triggers.** Each Tremor Burst on a unit (each one of `times`) fires two [triggers](When#tremor-burst):
  1. `On Tremor Burst` on the unit bursted, with itself as the target;
  2. then `On Trigger Tremor Burst` on the unit that did it, with the unit bursted as the target.

  In both, the value `threshold raised` is how much the threshold went up ([Values](Values)). They fire even when there are no thresholds left (with 0). A `<Burst/>` inside one of these triggers still bursts, but doesn't fire them again.
- **Fails to load:** `times` below 1: `<Burst status="tremor"> needs times of 1 or more.`

## See also

- [Effects](Effects) · [Activate](Activate) · [Reduce](Reduce) · [Inflict](Inflict) · [ForEach](ForEach) · [Convert and Entangle](Amplitude) · [When](When#tremor-burst)
