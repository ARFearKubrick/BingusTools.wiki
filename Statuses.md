# Statuses

An Identity or an E.G.O can define **its own statuses**, besides the game's ones (Bleed, Sinking, Poise...). A custom status has its own icon, its own numbers, its own explanation and its own `<Effect>`. Once it exists, any skill, coin or passive can inflict it or gain it, like a game status.

This page explains what a custom status is, how to edit it in the **Statuses** panel, and every parameter it has.

## What a custom status is

Custom statuses go in a `<Statuses>` block, the **last element** of the file:
- in `identity.xml`, after `<Passives>`;
- in `EGO.xml`, after the `<Resistance>`s.

Each `<Status>` is one status:

```xml
<Statuses>
    <Status id="nails" name="Nails" icon="images/status/nails.png" kind="negative" fill="both" max-potency="30" unique="bleed">
        <Effect>
            <When condition="Always">
                <DamageTaken>status potency</DamageTaken>
            </When>
            <When condition="Turn End">
                <Count>-1</Count>
            </When>
        </Effect>
    </Status>
</Statuses>
```
**In game** (its explanation, in the hover): Take +X% more damage<br>[Turn End] Reduce Count by 1

- **The attributes** are its parameters: its id, its name, how its numbers work... See [Parameters](#parameters).
- **`<Description>`** (optional) is its explanation. Without one, the game writes it from its `<Effect>`, as above.
- **`<Effect>`** (optional) is what it does. It works like a passive of the unit that has the status. See [The status's Effect](#the-statuss-effect).
- **The icon** is an image of the package, usually in `images/status/`.

Effects use it by its id, in `status="..."`, as with any other status:

```xml
<When condition="On Hit">
    <Inflict status="nails">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict 2 Nails

The same goes for [Gain](Gain), [Reduce](Reduce), [Activate](Activate), `If condition="target status"` and the values `target nails`, `this nails count`... (see [Values](Values)).

> [!NOTE]
> Custom statuses work **for the whole game**, not only for their own package. Once an Identity or an E.G.O is loaded, its statuses exist for every unit: an Identity can inflict its status on the enemies, and another package can use it too.

## Opening the Statuses panel

There are two ways:
- the **Statuses…** button, at the top of the window;
- **Ctrl+click** on a status in any description: on its icon or on its underlined name. The panel opens on that status.

  If you Ctrl+click a description away from a status, it opens the only status the description names. If the description names several, a menu lets you choose one. If it names none, the panel opens on the list.

The panel covers the sheet, like the images panel. **Close (Esc)** goes back to the sheet.

## The panel

![The Statuses panel, on a custom status](images/statuses-panel.png)

- **On the left:** the statuses of the package (with their name and their id), and **+ New**. **+ New** asks for the id of the new status (in lowercase, for example `nails`) and opens it.
- **On the right:** the status you chose. What you see depends on what kind of status it is.

### A custom status

From top to bottom:
- **Its icon**, with its path. **Choose icon…** opens the images of the package. The image you choose is moved to `images/status/` (or copied there, if it comes from outside the package), and its path is written in `icon`. If the icon is missing, its path shows in red: *"Missing images/status/…"*.
- **Its parameters**, one per row, with their explanation next to them. Yes/no parameters and parameters with fixed options have a menu; **Unique of** has a menu with all the known statuses. Empty boxes use the default.
- **Its description.** Leave it empty to use the one the game generates from its effect.
- **Apply** and **Delete the status**.
- **Its effect**: the `<Effect>` of the status, with the same XML editor as skills, coins and passives (checked as you type, suggestions, Ctrl+Space...). Click it to write it. Inside it you can also use `<Potency>`, `<Count>`, `status potency` and `status count`. See [Effects](Effects).
- **How it reads (hover and Keywords):** its icon, its name and its explanation, as the player sees them in the game.

> [!NOTE]
> Nothing touches the disk until you **Save** (Ctrl+S), as with the rest of the editor. See [Saving](Saving).

### Apply

**Apply** writes the parameters and the description into the `<Status>`. Parameters left at their default are not written.

Before writing, it checks:
- **the id:** it is not empty, no other status of the package has it, and it is not a game status (`"bleed" is a game status: give it another id.`);
- **Turns, Max potency, Max count:** whole numbers, 1 or more;
- **Color:** a hex colour, like `#9ad0ff`;
- **Unique of:** not the status itself.

If something is wrong, it says so under the buttons and writes nothing.

**Changing the id:** if the XML names the old id somewhere (`status="..."` or `unique="..."`), Apply asks whether to change those too:
- **Change them too:** the status and every `status="..."` / `unique="..."` that named it get the new id.
- **Only the status:** only the `<Status>` changes. The places that named the old id now name a status that does nothing.
- **Cancel:** nothing changes.

Values like `target nails count` are text inside an expression: they are not renamed. Change them by hand.

### Delete the status

**Delete the status** asks first, and says how many places of the XML still name it. Those places stay as they are: without the `<Status>`, they name a status that does nothing. When the last status is deleted, the `<Statuses>` block goes too.

### A status that does not exist

A status that nobody defines (for example, a Ctrl+click on a status you inflict but have not created yet) can be created there: **Create "id"** adds it to the end of the XML and opens it.

![A status that does not exist yet](images/statuses-create.png)

Until it is defined, that status does nothing in combat and has no icon or description.

### A game status

A game status (Sinking, Bleed, Poise...) shows its sheet, but you cannot edit it. You cannot define a custom status with the id of a game status either.

![A game status: shown, not edited](images/statuses-game.png)

A custom status of **another** package is not edited here either: open that Identity or E.G.O to change it.

## Parameters

The attributes of `<Status>`, with the label the panel shows for each one:

| Parameter | Meaning | Default |
|---|---|---|
| `id` (**Id**, required) | What goes in `status="..."`, in lowercase: `nails`, `lunar memory`. It cannot be the id of a game status, or of another package's status defined in a different way. | — |
| `name` (**Name**) | The name shown in descriptions, in the hover and in the text that pops up when it is inflicted (*"Nails + 2"*). | The id with capitals: `lunar memory` → *Lunar Memory* |
| `icon` (with **Choose icon…**) | The path of its icon **inside the package**: `images/status/nails.png`. | `images/status/<id>.png` |
| `kind` (**Kind**) | `neutral`, `positive` or `negative`. `target negatives` counts the negative ones. It also gives its colour in descriptions: red if negative, yellow if positive, brown if neutral. Orders and helpers that are not buffs or debuffs, like an [Assist Attack](AssistAttack) or a `hidden` status, should be `neutral`. | `neutral` |
| `display` (**Numbers**) | Which numbers are shown next to the icon: `both`, `potency` or `count`. With `count`, an [Inflict](Inflict) or [Gain](Gain) without `potency`/`count` goes to the Count, and `target nails` reads the Count. | `both` |
| `fill` (**Fills**) | What fills itself: `count` gives 1 Count when it gets Potency without Count; `potency`, the other way round; `both`, both things (like Bleed); `none`, nothing. | `none` |
| `keep-at-zero` (**Stays at 0**) | Which number can reach 0 without the status being removed: `none`, `potency`, `count` or `both`. See [below](#keep-at-zero). | `none` |
| `turns` (**Turns**) | How many turns it lasts when the [Inflict](Inflict) or [Gain](Gain) does not say `turns`. `1` = this turn. | Until it is used up |
| `max-potency` (**Max potency**) | The highest Potency it can have. | 99 |
| `max-count` (**Max count**) | The highest Count it can have. | 99 |
| `color` (**Color**) | Hex colour (`#9ad0ff`) of the text that pops up when it is inflicted (*"Nails + 2"*). | White |
| `hidden` (**Hidden**) | `true`: the game does not draw it, neither under the unit nor when it is inflicted, and it does not take a slot in the row of statuses. It still works in combat. | `false` |
| `unique` (**Unique of**) | The status it is a unique version of: `unique="bleed"` makes it *Unique Bleed*. See [below](#unique). | None |
| `variant` (**Variant**) | `true`: it is a variant of the status in **Unique of** (Tremor - Scorch, of `tremor`): it behaves as that status and takes what is done to it. See [below](#variants). | `false` |
| `retreat` (**On Retreat**) | What happens to it when its holder retreats: `clear`, `keep` or `expire`. See [below](#retreat). | `clear` |
| `field` (**Field**) | `true`: it is a field status, a value of the field that no unit holds. See [below](#field-statuses). | `false` |
| `stores` (**Stores**) | Only with `field="true"`: what fills it: `bleed`, `burn` (the damage of that status) or `ally heal` (the healing of the allies); several with `+`. See [below](#field-statuses). | None |
| `<Description>` (**Description**) | Its explanation, with **X** for its Potency and **Y** for its Count. The game replaces them with the real numbers. | The one generated from its `<Effect>` |
| `<Effect>` (**Effect**) | What it does. See [The status's Effect](#the-statuss-effect). | None: it does nothing by itself |

### keep-at-zero

A status is removed as soon as a number that goes down reaches 0. `keep-at-zero` changes that:
- **`none`:** removed as soon as its Potency or its Count goes down to 0. All the game's statuses work like this.
- **`count`:** the Count can reach 0, and the status stays while it has Potency (like Charge in Limbus).
- **`potency`:** the same, with the Potency.
- **`both`:** it is only removed when both are 0.

With both numbers at 0, it is always removed.

### retreat

When its holder [retreats](Retreat), the status stays still while the unit is away: it neither runs nor wears off. Then:
- **`clear`** (the default, also for every status of the game): it is removed when the unit comes back to the field.
- **`keep`:** it comes back with the unit. Like Courier Trunk: *"Stack does not expire upon Retreat; it is stored instead"*.
- **`expire`:** it is removed as soon as the unit retreats. Like Launcher: *"Expires upon Retreat"*.

Of the next-turn statuses, only the `keep` ones stay when the unit retreats. With `keep` or `expire`, the generated description ends with the game's sentence (*"Does not expire upon Retreat; it is stored instead"*, *"Expires upon Retreat"*); a hand-written `<Description>` doesn't get it.

To change it when the unit comes back, use `On Return` in its own Effect: `<When condition="On Return" max-times="1" limit="per battle"><Count set="true">(status count + 1) / 2</Count></When>` halves its Count, rounding up.

### Field statuses

With `field="true"`, the status isn't on any unit: it is **a value of the field**, one per combat, shared by both sides. Bloodfeast, Scorchfield and Buffet are like that.

- It is turned on with `<Field status="..." activate="true"/>`, changed with `<Field status="...">N</Field>` and spent with `<Consume>`. See [Field](Field).
- While it is active, it fills up with what `stores` says:
  - **A status** (`bleed` for Bloodfeast, `burn` for Scorchfield): the HP damage of that status that **any unit** takes, of either side. What the Shield stops doesn't count.
  - **`ally heal`** (Buffet): the HP healed by **the allies of the units that activated it**. If both sides activate it, the healing of both counts. Healing above Max HP doesn't count.
- Its maximum is `max-potency`; for a field status it is **999** by default.
- It goes back to 0 in every combat.
- It can't have an `<Effect>` or be `unique`, and it can't be given with [Inflict](Inflict) or [Gain](Gain).
- The game doesn't show field statuses yet.

```xml
<Status id="bloodfeast" field="true" stores="bleed"/>
<Status id="buffet" field="true" stores="ally heal"/>
```

### unique

`<Status id="nails" unique="bleed">`: Nails is **Unique Bleed**. It counts as Bleed **only when something reads it**:
- in `If condition="target status" status="bleed"` (and with `user`/`ally`, and inside `status="bleed+burn"`);
- in the values `target bleed` and `target bleed count` (and with `this`/`ally`).

There, its Potency or its Count is added to the real Bleed's.

Everywhere else, they are **two separate statuses**:
- What is done to Bleed is not done to Nails: `Inflict`, `Gain`, `Reduce` and `Activate` with `status="bleed"` only touch the real Bleed. With 2 Nails and no Bleed, reducing Bleed by 1 does nothing.
- Nails does not behave like Bleed: it only does what its own `<Effect>` says.
- In `target negatives`, Nails and Bleed are two statuses.

In the hover, the first line of its explanation says *"Unique Bleed"*.

A status cannot be unique of itself, and it cannot be unique of another unique status (they do not chain).

With `variant="true"`, on the other hand, it does behave like the other one and takes what is done to it: see [Variants](#variants).

### Variants

`<Status id="tremor - scorch" unique="tremor" variant="true">`: Tremor - Scorch is a **variant of Tremor**, like Tremor - Reverb, Tremor - Chain or Tremor - Decay. In Limbus, it *"interacts the same way as normal Tremor does to effects that raise or reduce Tremor Potency/Count"*. On top of counting as Tremor when read (what `unique` does):
- **It behaves as Tremor.** A [Tremor Burst](Burst) raises the Stagger Threshold by its Potency, and at Turn End it loses 1 Count.
- **It takes what is done to Tremor** when the unit has no plain Tremor: [Inflict](Inflict), [Gain](Gain), [Reduce](Reduce) and [Burst](Burst) of `tremor` go to it.
- **Its `<Effect>` only has what it adds:** usually an `On Tremor Burst` (see [When](When#tremor-burst)).
- **It is given by converting** the unit's Tremor, with [`<Convert>`](Amplitude) (Amplitude Conversion) or [`<Entangle>`](Amplitude) (Amplitude Entanglement).

Tremor - Scorch: *"On Tremor Burst, take Wrath damage equal to (Tremor + Burn) / 2, and lose 1 Burn Count"*:
```xml
<Status id="tremor - scorch" name="Tremor - Scorch" kind="negative" fill="both" unique="tremor" variant="true">
    <Effect>
        <When condition="On Tremor Burst">
            <ExtraDamage sin="wrath">(target tremor + target burn) / 2</ExtraDamage>
            <Reduce status="burn" count="true">1</Reduce>
        </When>
    </Effect>
</Status>
```
**In game** (its explanation): [On Tremor Burst] Deal ((Tremor on target + Burn on target) / 2) extra Wrath damage (rounded down) and reduce Burn Count by 1

In `On Tremor Burst`, the **target is the unit that has the status**: the `ExtraDamage` and the `Reduce` hit it, not the one that triggered the Burst. `target tremor` already counts the variant.

**Tremor - Superposition** is a status of the game: [`<Entangle>`](Amplitude) gives it. It carries several variants at once, with one Potency and one Count, and does what all of them do. A Tremor Burst raises the threshold only once. At Turn End it loses 1 Count and turns back into plain Tremor.

## The status's Effect

The `<Effect>` of a status works **like a passive of the unit that has it**, for as long as it has it:
- **`this`** (or **`user`**) is the unit that has the status; **`target`** is the target of the trigger.
- Its `<When>`s fire on the same triggers as passives: `On Hit`, `Turn Start`, `Turn End`, `Clash Win`... (see [When](When)). They run after the passives of that unit.
- An `Always` is on while the unit has the status, and goes off when the status is removed. That is how a status keeps the unit from being Staggered ([PreventStagger](PreventStagger)) or from falling below 1 HP ([MinimumHP](MinimumHP)) while it has it; and a `When Staggered` with [RecoverStagger](RecoverStagger) makes it recover from Stagger ("when Staggered, recover from Stagger").

It is written like any other effect (see [Effects](Effects)). Inside it, and **only** there, three more things work:

| Element / value | What it does | Reads as |
|---|---|---|
| [`<Potency>N</Potency>`](Potency-and-Count) | Adds N (or takes away, with a negative N) to the Potency of this same status on the unit that has it. With `set="true"`, sets it to N. | *Potency +N*, *Reduce Potency by N*, *Set Potency to N* |
| [`<Count>N</Count>`](Potency-and-Count) | The same, with its Count. | *Count +N*, *Reduce Count by N*, *Set Count to N* |
| `status potency`, `status count` | The Potency and the Count of this status on the unit that has it. They work as a [value](Values) (`<DamageTaken>status potency</DamageTaken>`, `<Heal sp="status potency"/>`) and as the `condition` of an [If](If). | **X** and **Y** |

For example, a status that deals more damage the more Count it has:
```xml
<When condition="Always">
    <DamageBonus>status count * 5</DamageBonus>
</When>
```
**In game** (its explanation): Deal +(Y * 5)% damage

A status that heals SP and fades by 1 Count every turn:
```xml
<When condition="Turn Start">
    <Heal sp="status potency"/>
</When>
<When condition="Turn End">
    <Count>-1</Count>
</When>
```
**In game** (its explanation): [Turn Start] Heal X SP<br>[Turn End] Reduce Count by 1

- **X and Y:** in the game, the explanation shows the real numbers of the status instead of X and Y.
- **`status count` or `this nails count`?** Both read the status's numbers, but `status count` reads as *Y* and does not add the [unique](#unique) statuses. `this nails` reads as *Nails on self*.
- **Reaching 0:** a `<Potency>` or `<Count>` that leaves a number at 0 removes the status, unless its `keep-at-zero` allows it.
- **Turn Start and Turn End have no target**, as in passives: an `<Inflict>` or an `<ExtraDamage>` there needs a [ForEach](ForEach), or it does nothing. `<Heal>`, `<Gain>`, `<DamageTaken>`... act on the unit that has the status.

See [Potency-and-Count](Potency-and-Count), [Values](Values) and [When](When).

**An Assist Defense variant.** First in the `<Effect>`, before its `<When>`s, [`<AssistDefense skill="..." protect="source"/>`](AssistDefense) makes the status a variant of Assist Defense (like Lordsguard): the unit that has it takes the unopposed attacks on an ally (with `protect="source"`, only on the unit that inflicted it) and clashes them with that skill. Give it `unique="assist defense"` too.

**An Assist Attack.** In the same place, [`<AssistAttack skill="..." at="..."/>`](AssistAttack) makes the status an Assist Attack (like Target Spotted or Exalted Command): when the unit that gave it ends its attack (or its skill, with `at="skill end"`), the unit that has it follows up with an Unopposed Attack with that skill, without using a card. Give it `kind="neutral"`: it is an order, not a buff.

## Validation

The editor checks custom statuses with the rest of the Identity or E.G.O, and the line at the bottom of the window shows the first error.

- **The icon must be in the package.** An `icon="..."` that names an image the package does not have is an error: `icon="images/status/nails.png" of a <Status> is not in the package.` While it is there, **Save** only saves the folder: the zip is not touched, because the game could not load it. Use **Choose icon…** to be sure the image is in the package. See [Images](Images) and [Saving](Saving).
- **Fails to load:**
  - The same id twice in the package: `<Status id="nails"> is defined twice.`
  - A game status's id: `<Status id="bleed">: that status already exists in the game (a class of C#).`
  - An id another package already defines in a different way: `<Status id="nails">: "<package>" already defines it, differently.` (The very same `<Status>` in two packages is fine: it is the same status.)
  - Unique of itself: `<Status id="nails">: unique="nails" can't be itself.`
  - Unique of a unique status: `<Status id="nails">: unique="..." is a unique status itself (unique="..."); they don't chain.`
  - `<Potency>`, `<Count>`, `status potency` or `status count` outside a status: `<Count> only works in the <Effect> of a <Status> (Status.xsd): it changes that status.`
  - A field status with an Effect: `<Status id="bloodfeast" field="true"> can't have an <Effect>: no unit holds a field status.`
  - A unique field status: `<Status id="bloodfeast" field="true"> can't be unique.`
  - A variant without **Unique of**, or of a status that is not of the game: `<Status id="tremor - scorch" variant="true"> needs unique="..." with a status of the game (unique="tremor"): it behaves as that one.`
  - `stores` without `field="true"`: `<Status id="bloodfeast" stores="bleed">: stores only works with field="true".`
  - Any error in its `<Effect>`, as in any other effect.

> [!NOTE]
> Without an `icon` attribute, the status uses `images/status/<id>.png`. That one is not checked: if the image is not there, the panel shows its path in red, but the package is still valid and the status just has no icon. That is fine for a `hidden` status.

## Example: Fish

The statuses of John Limbus Yi Sang (a test Identity not included in BingusTools). It has two:

```xml
<Statuses>
    <Status id="readiness" name="Readiness" icon="images/status/MKF-Whole-Fish-Products_Carp.webp" kind="positive" display="potency" turns="1" max-potency="1">
        <Description>I'm Ready</Description>
    </Status>
    <Status id="fish" icon="images/status/MKF-Whole-Fish-Products_Carp_2.webp" kind="positive" display="count" max-count="9">
        <Effect>
            <When condition="Always">
                <DamageBonus>this fish * 5</DamageBonus>
            </When>
        </Effect>
    </Status>
</Statuses>
```

- **Readiness** lasts one turn, shows only its Potency and has at most 1. It has no effect: the Identity's skills and passives check it (`If condition="user status" status="readiness"`). Its explanation is its own `<Description>`: *I'm Ready*.
- **Fish** is positive (yellow in descriptions), shows only its Count and has at most 9. It has no `name`, so it reads *Fish*. Its explanation comes from its effect:

  **In game** (its explanation): Deal +(Fish on self * 5)% damage

  With `status count` instead of `this fish`, it would read *Deal +(Y * 5)% damage*.

A passive of the same Identity gives it:
```xml
<When condition="Heads Hit" max-times="1" limit="per skill">
    <Gain status="fish">1</Gain>
</When>
```
**In game:** Heads Hit: Gain 1 Fish (once per skill)

Fish has `display="count"`, so this `<Gain>` adds to its Count. The panel at the top of this page shows this status.

## See also

- [Effects](Effects) · [Potency-and-Count](Potency-and-Count) · [Values](Values) · [When](When) · [Inflict](Inflict) · [Gain](Gain) · [Images](Images) · [Saving](Saving) · [EGO](EGO)
