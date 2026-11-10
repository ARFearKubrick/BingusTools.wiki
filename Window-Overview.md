# Window overview

The window has three parts:

- **The top bar:** what is open, and the buttons.
- **The page in the middle:** the Identity's **ID info** or the E.G.O page, drawn as in the game. This is where you edit everything.
- **The status bar at the bottom:** whether it is valid, and whether it is saved.

> [!TIP]
> Not sure what something is? Hover over it: the tooltip says what it is and how to edit it.

![The window with an Identity open](images/window-identity-annotated.png)

| # | Part | More |
|---|---|---|
| 1 | [The top bar](#the-top-bar) | |
| 2 | Background picture (`thumb.png`) | [Images](Images) |
| 3 | HP, speed and defense | [Editing an Identity](Editing-an-Identity) |
| 4 | Resistances | [Editing an Identity](Editing-an-Identity) |
| 5 | Name plate | [Editing an Identity](Editing-an-Identity) |
| 6 | Traits, and `+` to add one | [Editing an Identity](Editing-an-Identity) |
| 7 | HP bar, with the Stagger thresholds | [Editing an Identity](Editing-an-Identity) |
| 8 | **Skills** / **Passives** tabs | [Skills](Skills), [Passives](Passives) |
| 9 | One tab per skill, and `+` to add one | [Skills](Skills) |
| 10 | The skill | [Skills](Skills) |
| 11 | Its effects: the skill's and each coin's | [Effects](Effects) |
| 12 | **+ Skill extra** | [Skills](Skills) |
| 13 | [The status bar](#the-status-bar) | [Saving](Saving) |

## The top bar

| Control | What it does |
|---|---|
| **ID / E.G.O** | What kind of thing you are editing. Switching opens one of that kind, of the same sinner if they have one (if not, the first one). |
| **Sinner** | The sinners that have at least one Identity (or E.G.O), in the official order. Choosing one opens their first one. |
| **ID** / **E.G.O** | The Identities (or E.G.O) of that sinner. |
| **New…** | Creates a new Identity or E.G.O, depending on the kind chosen. See [Creating a new Identity or E.G.O](Creating-New). |
| **Images…** | Chooses the images the game uses (`thumb`, `profile`, `portrait`…) and the skill icons. See [Images](Images). |
| **Statuses…** | The custom statuses of the Identity or E.G.O. You can also **Ctrl+click** a status in any description. See [Statuses](Statuses). |
| **Open Animator** | Opens the Animator on this Identity or E.G.O, for its animations. It is greyed out for an E.G.O that has no `sprites.json` yet. See [Animator](Animator). |
| **Reload** | Reads it again from disk, throwing away what you have not saved. If there are unsaved changes, it [asks first](#unsaved-changes). |
| **Save (Ctrl+S)** | Saves the XML and the images in the folder and in the zip. See [Saving](Saving). |
| **ES** / **EN** | Switches the language. The editor reopens on the same Identity or E.G.O. |
| **Data folder…** | The folder with `Identities` and `EGO` inside. When it changes, the editor reopens. |

### Unsaved changes

If there are unsaved changes, the editor asks before leaving them behind: when you switch kind, sinner, Identity or E.G.O, press **Reload** or **New…**, or close the window. The question is *"X has unsaved changes."*, with three buttons:

- **Save:** saves first, then goes on.
- **Discard:** goes on and loses the changes.
- **Cancel:** stays where you were.

## The E.G.O page

With **E.G.O** chosen in the top bar, the middle shows the E.G.O page. The skill, its coins, the effects and the passives work as in an Identity.

![The window with an E.G.O open](images/window-ego-annotated.png)

| # | Part | More |
|---|---|---|
| 1 | The round picture (`thumb.png`; in the Corrosion tab, `corrosion_thumb.png`) | [Images](Images) |
| 2 | Sin resistances, one column per sin. Only in the editor: the game's E.G.O page does not show them | [E.G.O](EGO) |
| 3 | Name plate (the sinner's name is behind it, faded) | [E.G.O](EGO) |
| 4 | Grade (ZAYIN…ALEPH) and **Abnormality** | [E.G.O](EGO) |
| 5 | **Awakening** / **Corrosion** / **Passives** tabs | [E.G.O](EGO) |
| 6 | **Cost**: the sins it needs, `+` to add one, and the SP | [E.G.O](EGO) |
| 7 | **+ II**: adds a second Awakening. With two, you get the **I** and **II** tabs here | [E.G.O](EGO) |
| 8 | The skill | [Skills](Skills) |
| 9 | **Random** and **Indiscriminate**: how it chooses its targets (faded when off) | [E.G.O](EGO) |
| 10 | Its effects | [Effects](Effects) |
| 11 | [The status bar](#the-status-bar) | [Saving](Saving) |

An E.G.O without a Corrosion shows *No Corrosion* in that tab, with a **+ Corrosion** button.

## The status bar

- **On the left**, whether the game can load it:
  - in green, **✓ The identity is valid (schema and EffectParser): the game loads it.** (or *The E.G.O is valid…*);
  - in red, **✗ Not valid:** and the reason.
- **On the right**, **Saved** or **Unsaved changes**. With unsaved changes, the window title also gets a `*`.

After saving, it says where it went:

- **Saved in the folder and in X.zip:** everything is up to date.
- **Saved only in the folder (not valid: the zip was not touched):** the game still has the last valid version.

See [Saving](Saving).

## Panels

**Images…** and **Statuses…** open on top of the page. Closing them takes you back to the page; nothing is lost, and nothing is written to disk until you **Save**.
