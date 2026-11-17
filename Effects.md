# Effects

The logic of skills, coins and passives is written in XML, inside their `<Effect>`. The editor shows each effect as the **description** the game generates from it, and turns it into XML when you click it.

This page explains how to write effects in the editor and how they are built, and lists **every effect** with a link to its own page.

## Writing an effect in the editor

**Click** an effect (or its *"… effect (click to write it)"* placeholder) to open its XML. You only write what goes *inside* `<Effect>`: the editor adds the `<Effect>` tags and the indentation.

![Editing a coin's effect](images/effect-editor.png)

- **Checked as you type**, in two steps:
  1. **The schema:** a mistake is underlined in red where it is, with its line and column.
  2. **The whole Identity** with this effect, as the game would load it. These errors have no line; they show under the editor.

  When it is valid, the line under the editor says **✓ Valid**, and under it you see the description it will have.

  ![A schema error, underlined](images/effect-error.png)

- **Suggestions**, as in a code editor: they appear by themselves, or with **Ctrl+Space**. Each one comes with its explanation.
  - After `<`: the elements that fit there, with their required attributes already filled in, and the closing tag of the open element.
  - Inside a tag: the attributes it is missing, the required ones first.
  - Inside a value: its options (the triggers of `condition`, `true`/`false`, the statuses in `status`, the skills of the Identity in `skill`, its traits in `trait`…).
- **Typing shortcuts:** `=` adds the quotes, `>` closes the tag, `</` completes the closing tag.
- **`<` and `>` inside a value** are typed as they are: `where="hp% < 50 and min hp"`. The editor saves them in the file as `&lt;` and `&gt;`.
- **Click outside** to finish:
  - if it is valid, it is written and you see the description again;
  - if not, it stays open in red and nothing is written;
  - if it is empty, the `<Effect>` is removed (except in passives, which need one).
- **Esc** leaves it as it was.
- **Ctrl+click** on a status in a description (its icon or its underlined name) opens it in the [Statuses](Statuses) panel instead of the XML.

### The Fix button

A `<DamageBonus>` or `<DamageTaken>` inside an `On Hit` does not work: that trigger fires *after* the damage. The editor explains it and, when the fix is valid, offers a **Fix** button that turns it into `<When condition="Always" label="On Hit">`: a bonus that is on all the time and still reads *"[On Hit] …"*.

![The Fix button](images/effect-fix.png)

It is not offered when the `On Hit` has other effects too (an `Inflict` would then run at every check, and a `Chance` would be rolled again), or with other triggers (with `Heads Hit`, the `Always` would also apply on Tails). There you have to split it by hand. See [DamageBonus](DamageBonus).

## How an effect is built

```xml
<When condition="On Hit">                      <!-- when: the trigger -->
    <If condition="target hp%" less-than="50">  <!-- optionally, conditions and loops -->
        <Then>
            <Inflict status="bleed">2</Inflict> <!-- what it does -->
        </Then>
    </If>
</When>
```

- An effect is a list of **`<When>`**, one per trigger. Each `<When>` becomes one line of the description. See [When](When) for every trigger.
- Inside a `<When>` go the **actions** (`Inflict`, `Gain`, `Heal`, `CoinPower`…), in the order they run, optionally wrapped in **flow control** (`If`, `ForEach`, `Chance`…).
- Amounts and comparisons are **values**: a number (`2`, `-5`) or an expression (`target sinking / 3`, `damage dealt * 30 / 100`). See [Values](Values).

### Where effects go

| Owner | What fires it | Reads as |
|---|---|---|
| **A skill** (its own effect, before its coins) | The skill while it is used, and the triggers of the skill (Combat Start, Clash Win, Attack End…) | `[On Use] …` |
| **A coin** | That coin: its toss and its hits | `[On Hit] …` |
| **A passive** | The unit while the passive is active | `On Hit: …` |
| **A custom status** | The unit that has the status (see [Statuses](Statuses)) | as a status explanation |
| **A `<Use>`** | Only the extra coin or skill used that time (see [Use](Use)) | `[Reuse - Heads Hit] …` |

### Who is who

- **`target`:** the target of the trigger: the unit being hit, the opponent of the clash…
- **`this`** (or **`user`**): the owner of the effect.
- **`ally`** (or **`selected`**): the unit of the current [ForEach](ForEach) loop.

## All effects

### Triggers

| Element | What it does |
|---|---|
| [`<When>`](When) | Runs its contents when a trigger fires (`On Hit`, `Clash Win`, `Turn Start`…), or all the time with `Always`. |

### Flow control

| Element | What it does |
|---|---|
| [`<If>`](If) | Runs `<Then>` if a condition holds; otherwise `<ElseIf>` or `<Else>`. |
| [`<ForEach>`](ForEach) | Runs its contents once for each unit of a group (allies, enemies, the targets…), filtered and ordered. |
| [`<Chance>`](Chance) | Runs its contents with a probability (`percent`). |
| [`<NextCoin>`](NextCoin) | Its power or damage bonus only counts for the next coin. |
| [`<Grant>`](Grant) | Inside a `ForEach`: gives that unit an extra trigger until the end of the turn. |

### Statuses

| Element | What it does |
|---|---|
| [`<Inflict>`](Inflict) | Inflicts a status on the target (Potency or Count, for some turns, next turn, random among several). |
| [`<Gain>`](Gain) | The owner gains a status (or loses it, with a negative amount). |
| [`<Reduce>`](Reduce) | Reduces a status's Potency or Count on the target. |
| [`<InflictBonus>`](InflictBonus) | While it is on (inside `Always`), every Inflict of that status by the unit's skills gives N more: *"On Crit, this unit inflicts +2 more Bleed Potency using its Skills"*. |
| [`<Activate>`](Activate) | Triggers a status's effect on the target, once or several times. |
| [`<Burst>`](Burst) | Triggers a Burst (Tremor Burst by default). Each Tremor Burst fires `On Tremor Burst` and `On Trigger Tremor Burst` ([When](When#tremor-burst)). |
| [`<Convert>`](Amplitude) | Amplitude Conversion: the target's Tremor becomes a variant of Tremor (Tremor - Scorch...), with the same Potency and Count. |
| [`<Entangle>`](Amplitude) | Amplitude Entanglement: the target's Tremor becomes Tremor - Superposition, which does what several variants do at once. |
| [`<Potency>` and `<Count>`](Potency-and-Count) | Only in a custom status: change that same status's Potency or Count. |
| [`<AssistDefense/>`](AssistDefense) | Only in a custom status, first in its Effect: the status is a variant of Assist Defense (it takes the unopposed attacks on an ally and clashes them). With `skill="..."` on a Gain or Inflict, the skill Assist Defense uses. |
| [`<AssistAttack/>`](AssistAttack) | Only in a custom status, first in its Effect: the status is an Assist Attack (when the unit that gave it ends its attack or skill, the holder follows up with an Unopposed Attack with one of its skills, without using a card). Its triggers are `On Assist Attack End` and `On Assist Attack Fail` ([When](When)). |

### HP, SP and resources

| Element | What it does |
|---|---|
| [`<Heal>`](Heal) | Heals (or takes away) HP and SP. |
| [`<Get>`](Get) | Gets sin resources: of one sin, or of the N sins the team has the fewest of (`least-owned`). For now it does nothing in combat. |

### Power

| Element | What it does |
|---|---|
| [`<CoinPower>`](Power) | Adds to what each Heads coin adds (the skill's coin power). |
| [`<BasePower>`](Power) | Adds to the skill's base power. |
| [`<FinalPower>`](Power) | Adds to the result of every roll, in clashes and in attacks. |
| [`<ClashPower>`](Power) | Adds to the result of every roll, only in clashes. |

### Damage

| Element | What it does |
|---|---|
| [`<DamageBonus>`](DamageBonus) | +N % damage dealt: while it is on (inside `Always`), after a won clash (`Clash Win`) or for the next coin (`NextCoin`). |
| [`<DamageTaken>`](DamageTaken) | +N % damage taken, while it is on (inside `Always`). |
| [`<CritDamage>`](CritDamage) | +N % to the static modifier of critical hits, on top of their +20 % (inside `Always`): *"+5% Critical Damage for every Poise"*. |
| [`<CritDamageTaken>`](CritDamageTaken) | +N % damage taken from critical hits (inside `Always`): *"take +(X * 3)% damage on Critical Hit"*. |
| [`<CritChance>`](CritChance) | +N points of crit chance, on top of Poise's Potency × 5 (inside `Always` or a `Rival`): *"double the crit chance"*. |
| [`<ExtraDamage>`](ExtraDamage) | Deals extra damage, pure or of a type and sin; it is not a hit. |

### The opponent

| Element | What it does |
|---|---|
| [`<Rival>`](Rival) | The Powers, `DamageBonus`, `DamageTaken` and `CritChance` inside it go to the unit's opponent (whoever clashes with it, hits it or is hit by it), only inside `Always`: *"In a Clash, the opponent has Clash Power -2"*. |

### Stagger and minimum HP

| Element | What it does |
|---|---|
| [`<PreventStagger>`](PreventStagger) | "Cannot be Staggered": by anything, by damage, by some statuses' damage or by its own HP costs; keeping or spending the threshold. |
| [`<MinimumHP>`](MinimumHP) | "Cannot fall below 1 HP": damage from those sources doesn't take the HP below a value. |
| [`<NullifyDamage/>`](NullifyDamage) | Only in `On Fatal Damage`: that damage is left at 0. |
| [`<StaggerThreshold>`](StaggerThreshold) | Raises (positive) or lowers (negative) the next pending Stagger Threshold. |
| [`<RemoveThreshold>`](RemoveThreshold) | Removes the next pending Stagger Threshold, or all of them, without staggering. |
| [`<RecoverStagger/>`](RecoverStagger) | "Recover from Stagger", right away. |

### Speed

| Element | What it does |
|---|---|
| [`<Speed>`](Speed) | Adds to the speed of the owner. |
| [`<MinSpeed>`](Speed) | Adds to the minimum of its speed roll. |
| [`<MaxSpeed>`](Speed) | Adds to the maximum of its speed roll. |

### Using coins and skills

| Element | What it does |
|---|---|
| [`<Use>`](Use) | Reuses a coin, or uses another skill (or the same one) as an extra attack, or instead of the current one. |
| [`<Discard>`](Discard) | Deletes skills from the unit's dashboard (by rank, or the other card of the same slot); each one fires its `On Discard`. |

### Leaving the field

| Element | What it does |
|---|---|
| [`<Retreat>`](Retreat) | The unit recovers from Stagger and leaves the field at the end of the turn, without dying, and comes back later (Battlefield Retreat). |

### Field statuses

| Element | What it does |
|---|---|
| [`<Field>`](Field) | Activates or deactivates a field status (a value of the field both sides share, like Bloodfeast), or adds to it. |
| [`<Consume>`](Field) | Consumes up to an amount of a field status: `<Then>` with `consumed` if it took anything, `<Else>` if not. |

### Animations

| Element | What it does |
|---|---|
| [`<ReplaceAnim>`](ReplaceAnim) | While its `Always` is on, the unit uses other animations of its `sprites.json`: one for another (`from`, `to`), or every animation as its `_<variant>` (mounted on Dullahan...). No text in the description. |

### Targets

| Element | What it does |
|---|---|
| [`<AttackWeight>`](AttackWeight) | Adds to the skill's Atk Weight (how many targets it hits). Only in combat: the targets are readjusted after its On Use and when its attack starts. |

### Coin targeting

These go first in the `<Effect>`, before the `<When>`s.

| Element | What it does |
|---|---|
| [`<Unfocused/>`](Coin-Targeting) | In a skill: each coin hits one random target among the skill's targets (Unfocused Volley). |
| [`<SingleTarget/>`](Coin-Targeting) | In a coin: it hits only the main target. |
| [`<SubTargets/>`](Coin-Targeting) | In a coin: it hits every target except the main one. |
| [`<AllTargets/>`](Coin-Targeting) | In a coin: it hits every target of the skill. |

### Values

[Values](Values): everything that can be written where an amount or a comparison is expected.

## See also

- [Skills](Skills) · [Passives](Passives) · [EGO](EGO) · [Statuses](Statuses)
