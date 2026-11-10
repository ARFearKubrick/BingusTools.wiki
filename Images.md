# Images

The **Images…** panel chooses which picture the game uses for each place (the *slots*) and the icon of each skill.

Open it with the **Images…** button, or by double-clicking `thumb.png` or a skill's icon.

![The Images panel](images/images-panel.png)

## The panel

- **On the left, the slots:** what the game looks for, what it uses it for, the image in it now and the size it usually has. Opened from a skill, there is also a slot for **its icon**.
- **On the right:** every image in the package's `images/` folder, with its size. The `images/sprites/` folder is not shown: those are the Animator's.
- **Close (Esc)** goes back to the page.

## Choosing an image

Two ways:

- **Select** an image on the right and press **Use the selected one** on its slot.
- **Drag** it onto its slot.

What happens to it:

- **`thumb`, `profile`, `portrait`** (and the other slots of an E.G.O): it is renamed to `images/<slot>.png`. The image that was there becomes `<slot>_old.png`, so nothing is lost.
- **A skill's icon:** it is moved to `images/skills/` with its own name, and written in the skill's `icon`. In an E.G.O it is not moved, only written in `icon`: E.G.O icons are usually `profile.png` or `corrosion_profile.png`, and moving them would empty their slot.

## Images from outside

Drag them from the Windows Explorer onto the panel (or straight onto a slot), or use **Add from file…**. They are copied into `images/`.

Only **png**, **jpg** and **webp**: what a package accepts.

> [!NOTE]
> Nothing touches the disk until you **Save**. Meanwhile, the panel marks the images it will rename, move or copy as *unsaved*.

## The slots of an Identity

| Slot | File | Used for | Usual size |
|---|---|---|---|
| `thumb` | `images/thumb.png` | Background of the ID info | 1920×1080 |
| `profile` | `images/profile.png` | Identity selector, combat dashboard, passive popups | 256×256 |
| `portrait` | `images/portrait.png` | Cards of the identity menu, passive plates in combat | 332×512 |

Skill icons live in `images/skills/`, usually at 256×256.

## The slots of an E.G.O

| Slot | File | Used for | Usual size |
|---|---|---|---|
| `thumb` | `images/thumb.png` | The round art: the E.G.O page and the circle of its card in the combat menu | 1024×1024 |
| `corrosion_thumb` | `images/corrosion_thumb.png` | Optional. The Corrosion art: its card in OVERCLOCK and the Corrosion tab. Without it, `thumb` | 1024×1024 |
| `profile` | `images/profile.png` | The icon of its skills when they have no `icon` | 256×256 |
| `corrosion_profile` | `images/corrosion_profile.png` | Optional. The icon of its Corrosion when it has no `icon`. Without it, `profile` | 256×256 |
| `portrait` | `images/portrait.png` | The card of the E.G.O view in the identity menu | 537×827 |
| `corrosion_portrait` | `images/corrosion_portrait.png` | Optional. The card of its Corrosion (not used yet) | 537×827 |
| `summary` | `images/summary.png` | The strip in the E.G.O panel of the identity menu, and the art on its passive's plate in combat | 512×128 |

## Status icons

The icon of a custom status is chosen from the [Statuses](Statuses) panel (**Choose icon…**), which opens this same panel with the status's slot. The image is moved (or copied, if it comes from outside) to `images/status/`.

## See also

- [Skills](Skills) · [EGO](EGO) · [Statuses](Statuses) · [Saving](Saving) · [Animator](Animator) (the sprites)
