# Welcome to the BingusTools wiki!

**BingusTools** is the editor for Bingus **Identities** and **E.G.O**, with the **Animator** built in. It is a single program for Windows 10/11 (64-bit): nothing else needs to be installed.

![The editor with LCB Sinner Faust open](images/home-window.png)

## What it does

You see an Identity exactly as its **ID info** screen in the game (with its **Skills** and **Passives** tabs), and an E.G.O as its E.G.O page (**Awakening**, **Corrosion** and **Passives**). Everything is edited right where it is shown:

- **The data** (name, HP, speed, defense, resistances, traits…): double-click it.
- **The logic** of skills, coins and passives: click an effect to write its XML. It is checked as you type, with suggestions like in a code editor. When you click away, you see the description the game will show.
- **The images:** choose the `thumb`, `profile` and `portrait` pictures and the icon of each skill.
- **Custom statuses:** the **Statuses…** button, or **Ctrl+click** on a status in any description.
- **Animations:** the **Open Animator** button opens the Animator on the same Identity or E.G.O.

When you save, it writes the folder **and** the `.zip` that the game loads. The zip is only updated if the Identity or E.G.O is valid, so a broken one never reaches the game.

## Getting started

1. Extract `BingusTools.zip` anywhere. You get a `Bingus` folder.
2. Open `Bingus/BingusTools.exe`. The first time it takes a few seconds to get ready.
3. When it asks for the **data folder**, choose that same `Bingus` folder (the one with `Identities` and `EGO` inside). You can change it later with the **Data folder…** button.

## The window at a glance

- **Top bar:**
  - **ID / E.G.O:** what kind of thing you are editing.
  - **Sinner** and **ID** (or **E.G.O**): pick the sinner first, then one of their Identities or E.G.O.
  - **New…:** create a new Identity or E.G.O.
  - **Images…:** the images of the open Identity or E.G.O.
  - **Statuses…:** its custom statuses.
  - **Open Animator:** its animations.
  - **Reload:** read it again from disk (it asks first if there are unsaved changes).
  - **Save (Ctrl+S)**.
  - **ES / EN:** switch the language.
  - **Data folder…:** choose another data folder.
- **Middle:** the ID info (or the E.G.O page), as in the game.
- **Bottom bar:** whether it is valid (in green) or why not (in red), and whether there are unsaved changes (the window title also gets a `*`).

> [!TIP]
> Not sure what something is? Hover over it: the tooltip says what it is and how to edit it.

More in [Window overview](Window-Overview).

## The basic rules

- **Double-click** a value to edit it. **Enter** accepts, **Esc** cancels.
- A value that makes no sense (a letter in the HP, for example) turns **red** and is not written.
- **Nothing touches the disk until you Save.**
- If it is **not valid**, saving only writes the folder; the zip stays at its last valid version. The next valid save brings it up to date.

## Where your files are

Inside the data folder:

```
Identities/<Sinner>/<Identity>/
    identity.xml      everything you edit in the editor
    images/           its pictures (and sprites/, for the Animator)
    <Identity>.zip    what the game loads
EGO/<Sinner>/<E.G.O>/
    EGO.xml
    images/
    <E.G.O>.zip
```

You don't need to touch these files by hand: the editor keeps the XML exactly as it was written (comments, spacing…) and only changes what you edit.

## Language

The first time, the editor follows the language of Windows (Spanish if Windows is in Spanish, English otherwise). The **EN** / **ES** button switches it, and the editor reopens on the same Identity. The Animator uses the same language.

## Contents

- [Window overview](Window-Overview)
- [Editing an Identity](Editing-an-Identity)
- [Skills](Skills)
- [Passives](Passives)
- [E.G.O](EGO)
- [Effects (the XML logic)](Effects)
  - [When](When) (triggers) · [Values](Values)
  - Flow: [If](If) · [ForEach](ForEach) · [Chance](Chance) · [NextCoin](NextCoin) · [Grant](Grant)
  - Statuses: [Inflict](Inflict) · [Gain](Gain) · [Reduce](Reduce) · [Activate](Activate) · [Burst](Burst) · [Potency and Count](Potency-and-Count) · [Assist Defense](AssistDefense)
  - [Heal](Heal) · [Get](Get) · [Power](Power) · [DamageBonus](DamageBonus) · [DamageTaken](DamageTaken) · [ExtraDamage](ExtraDamage) · [Speed](Speed)
  - Stagger and minimum HP: [PreventStagger](PreventStagger) · [MinimumHP](MinimumHP) · [NullifyDamage](NullifyDamage) · [StaggerThreshold](StaggerThreshold) · [RemoveThreshold](RemoveThreshold) · [RecoverStagger](RecoverStagger)
  - [Use](Use) · [Discard](Discard) · [AttackWeight](AttackWeight) · [Coin targeting](Coin-Targeting) · [Retreat](Retreat)
  - Field statuses: [Field and Consume](Field)
- [Images](Images)
- [Statuses](Statuses)
- [Saving](Saving)
- [Creating a new Identity or E.G.O](Creating-New)
- [Animator](Animator)
