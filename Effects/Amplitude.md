# Convert and Entangle

`<Convert>` (**Amplitude Conversion**) and `<Entangle>` (**Amplitude Entanglement**) change the **kind of Tremor** of the target, without changing its Potency or its Count. The kinds of Tremor (Tremor - Scorch, Tremor - Reverb, Tremor - Chain...) are custom statuses with `unique="tremor" variant="true"`: see [Statuses](Statuses#variants).

- **`<Convert into="..."/>`:** the target's Tremor (plain Tremor or another variant) becomes that variant.
- **`<Entangle into="..."/>`:** the target's Tremor becomes **Tremor - Superposition**, which carries the variant it had and the new one, and does what all of them do. At Turn End it turns back into plain Tremor.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `into` | Yes | The id of the variant: a status with `unique="tremor"` and `variant="true"` (`tremor - scorch`). It must be defined in this package or in another loaded one. |

They have no content: write them as `<Convert into="..."/>`.

**Who:** the target of the trigger; inside a [ForEach](ForEach), the unit of the loop. Units without Tremor (plain or a variant) are skipped.

## Examples

On a coin (Binds Outis): the 6 Tremor of this hit are converted too.
```xml
<When condition="On Hit">
    <Inflict status="tremor">6</Inflict>
    <Convert into="tremor - fracture"/>
    <Burst/>
</When>
```
**In game:** [On Hit] Inflict 6 Tremor and trigger Amplitude Conversion into Tremor - Fracture and trigger Tremor Burst

Only if the target doesn't have it yet (Dawn Office Fixer Faust):
```xml
<When condition="On Hit">
    <If condition="target status" status="tremor - scorch" equals="0">
        <Then><Convert into="tremor - scorch"/></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has no Tremor - Scorch, trigger Amplitude Conversion into Tremor - Scorch

Entanglement (District 20 Yurodivy Hong Lu):
```xml
<When condition="On Hit">
    <Entangle into="tremor - reverb"/>
</When>
```
**In game:** [On Hit] Trigger Amplitude Entanglement into Tremor - Reverb

## Details

- **Convert:**
  - Potency, Count and turns stay the same. The combat log shows it as the old status going away and the new one coming in.
  - Without Tremor, nothing happens. Converting into the variant the target already has does nothing either.
  - On a Tremor - Superposition, it works as an Entangle: *"When triggering Amplitude Conversion on Tremor - Superposition, it activates as Amplitude Entanglement instead"*.
- **Entangle:**
  - Plain Tremor becomes a Superposition with only the new variant. A variant becomes a Superposition with that variant and the new one.
  - On a Superposition, it only adds the new variant (if it isn't there yet).
  - The Superposition does what each of its variants does (each `On Tremor Burst`...), with its own Potency and Count as their `status potency` and `status count`. A [Tremor Burst](Burst) raises the Stagger Threshold only once.
  - At Turn End it loses 1 Count, like Tremor, and turns back into plain Tremor.
- **After the conversion**, what is done to Tremor goes to the variant: an [Inflict](Inflict), [Gain](Gain) or [Reduce](Reduce) of `tremor` adds to it or takes from it, and a [Burst](Burst) bursts it.
- **Reading it:** `target tremor` counts the variant. `target tremor - scorch` and `If condition="target status" status="tremor - scorch"` count it, and also a Superposition that carries it.
- **In the same trigger** as an `Inflict` of Tremor (the first example), the Tremor inflicted so far is converted too.
- **In the description,** Amplitude Conversion and Amplitude Entanglement show with their icon and their tooltip, like a status.
- **Fails to load:**
  - `into` that is not a variant: `<Convert into="burn">: 'burn' is not a variant (a <Status> with unique="tremor" and variant="true").`
  - `into="tremor - superposition"`: the same error. The Superposition is not a variant you can give: `<Entangle>` makes it.
  - Inside an `Always`: `<Convert> does not work inside an Always: it would change the status again on every check.`

## See also

- [Statuses](Statuses#variants) · [Burst](Burst) · [When](When#tremor-burst) · [Inflict](Inflict) · [Effects](Effects)
