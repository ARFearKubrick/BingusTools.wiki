# Animator

The **Animator** is the animation editor that comes inside BingusTools. It edits the `sprites.json` of an Identity or an E.G.O: which pieces of its images are shown, where, when, and with what sounds. You build each coin's animation **with the skill's gif from the wiki underneath**, and it plays the coins the way combat does (with the slowdown, the sounds, the particles, the rival reacting to the hits and the game camera).

The rest of the Identity (`identity.xml`, the pictures, the skills) is edited in the editor itself: see [Home](Home).

## What `sprites.json` holds

- **Atlases:** the big images in `images/sprites/` with many pieces packed in them (the spritesheets).
- **Sprites:** named pieces cut from an atlas (`stand`, `guard`, `s1_3`…). Each one says which atlas, its rectangle, whether it is stored upside down and which way it faces. Every piece of an atlas should have its sprite, even if no animation uses it yet.
- **Animations:** made of sprites.
  - **Coins** (`s1c1`, `s2c1`, `s2c2`…): one per coin. A coin has a `duration` and **keys**: from each key's time `t`, a sprite is shown at a position. On top of that, particles, hits, sounds, voices, camera moves, the combat bars and what it does to the rival. A coin in `identity.xml` points to its animation with `animation-id` (see [Skills](Skills)).
  - **Groups** (`attack`, `clash`): a list of sprites; combat picks one at random.
  - **Fixed poses** (`guard`, `evade`, `hurt`, `move`, `stand`): one sprite each.
  - **Clash win animations** (`s<skill>win`): like a coin, played when the skill wins a clash (`win-anim` in [Skills](Skills)).
- **Sounds** (`sfx`) and **voices** (`voice`): names for the `.wav` files of `sound/sfx/` and `sound/voice/`.
- **Idle:** the standing loop, made from a gif. The Animator shows it but does not create it.

Two rules make the numbers easy to read:

- **Positions are deltas.** A key's `dx`, `dy` is how far the character moves **from the previous key**, in pixels of the sprite (X to the right, **Y down**). The first key of a coin starts where the previous coin ended. You rarely type them: you drag the character and the Animator works them out.
- **Times are the gif's.** The `t` and `duration` in the file are those of the wiki gif. The game plays them a bit slower (the *slowdown*). Tables in the Animator always show the file's times.

## Contents

- [Opening it](#opening-it)
- [The window](#the-window)
- [Matching the gif](#matching-the-gif)
- [Editing keys](#editing-keys)
- [The scale of a key](#the-scale-of-a-key)
- [Particles](#particles)
- [The rival](#the-rival)
- [The game camera](#the-game-camera)
  - [Camera keys](#camera-keys)
  - [The combat bars](#the-combat-bars)
- [Sprites: view and rename](#sprites-view-and-rename)
- [Pivot mode](#pivot-mode)
- [Poses and groups](#poses-and-groups)
- [Sounds](#sounds)
- [Playing](#playing)
- [What it saves and where](#what-it-saves-and-where)
- [E.G.O](#ego)
- [Keyboard and mouse](#keyboard-and-mouse)

## Opening it

- In the editor, **Open Animator** (top bar) opens it on the Identity or E.G.O you have open. For an E.G.O, the button is greyed out until it has a `sprites.json`.
- From a command line: `BingusTools.exe --animator "<Identity or E.G.O name>"`, for example `BingusTools.exe --animator "LCB Sinner Faust"`.

Once open, you can switch to another sinner, Identity or E.G.O from the **Animations** panel.

### Language

The Animator uses the same language as the editor. **View → English (reopens)** / **Español** switches it, saves the choice (for the editor too) and reopens the Animator on the same Identity.

## The window

![The Animator with Don Quixote's S3 open](images/animator-window.png)

| # | Part | What it is |
|---|---|---|
| 1 | **Animations** | **Sinner**, **ID** and **E.G.O**, and the list of animations (below). **New coin** / **Delete coin**. |
| 2 | **Problems** | What is wrong in the file (see below). |
| 3 | **Playback** bar | Start, step back, **Play**, step forward, **Loop**, viewing speed, **Slowdown**, **Returns to its place**, **Sound** and its volume. See [Playing](#playing). |
| 4 | **View** bar | **Facing left**, **Rival**, **Rival gets hurt**, **Damage**, **Background**, **Drag what follows**, **Pivot mode (P)**, **Frame (F)**, **Game camera**, **View = game camera**, **HUD**. |
| 5 | **The scene** | The character and the rival, in sprite pixels. This is where you drag things. |
| 6 | **The timeline** | One strip per coin, one track per kind of thing. |
| 7 | **Coin** (the inspector) | The coin under the playhead, as tables. |
| 8 | The panel tabs | **Coin**, **Rival**, **Camera**, **Sprites**, **Poses**, **Sounds**. |
| 9 | **Background gif** | The wiki gif and its settings. See [Matching the gif](#matching-the-gif). |

> [!TIP]
> Everything can shrink: panels get scroll bars instead of getting in the way. The **View** menu hides or shows each panel and toolbar, and any panel can be pulled out into a window of its own.

### The list of animations

- **Idle** (in an E.G.O, **Idle (Corrosion)**).
- **Skills (all their coins):** `s3` plays `s3c1`, `s3c2`, `s3c3` in a row, each one starting where the last one ended, as in combat. This is the best way to work.
- **Coins**, one by one.
- **Clash win (win-anim):** the coin-like animations that are not called `s<skill>c<coin>`. Their damage numbers take the sin and attack type of the skill whose `win-anim` names them.
- **Variants (ReplaceAnim)** (only if the ID has any): the variants of the coins and the clash win animations (`s1c1_dullahan`, `s4win_dullahan`), used by a [ReplaceAnim](ReplaceAnim): each skill with all its coins (`s1_dullahan`), and each one. Their damage numbers take the sin and attack type of their coin's skill. The idle of a variant (`idle_dullahan`) isn't shown: the list shows the `idle`.
- **Poses and groups** (`attack`, `clash`, `guard`…), shown for 0.6 s, as combat does.

### Problems

Under the list, what is wrong in the file: sprites that do not exist, keys out of order, a `t` after the end of the coin, hits that do not add up to 100 %, sounds that are not in `sfx` or `voice`, and more. **No problems.** means it is clean.

### The scene

- The **blue line** is the floor, and the **dashed vertical** is where the character stands.
- The **rival** stands 320 px away (the **red line**), facing left, in its idle. Use it to check that a dash goes through it.
- **Yellow dots:** the positions of the keys (the centre of the sprite's base); the big one is the active key. The **red cross** is where the character is right now.
- **Orange dots:** the rival's keys (see [The rival](#the-rival)).
- **Red band on the floor** (with **HUD** on): where the unit's HUD would be in the game (HP bar, SP, action slots). It follows the sprite. A dashed border means a key with `detach` left it behind; it fades out under a key with `hide`.
- **Red rectangle** (with **Game camera** on): what the screen shows in combat. See [The game camera](#the-game-camera).
- **Top left:** the time, the coin and its `t`, the active key, what the rival is doing, the camera, the gif frame and the **mean error** against the gif.

### The timeline

- One strip per coin, and tracks: **Keys**, **Rival**, **Particles**, **Hits**, **Sfx**, **Voice**, **Camera**, **Bars**, and the gif's frames.
- **Filled diamonds** are keys with `slide`. Under a key with `detach`, a dashed white line; with `hide`, a red one.
- Camera and bar keys have a bar showing how long they take to arrive.
- A coin the rival dodges says "evades" on the Rival track.

### The inspector (Coin)

The coin under the playhead (it follows the playhead), with its `duration` and one tab per section: **Keys**, **Particles**, **Hits**, **Sfx**, **Voice**, **Camera**, **Bars** and **JSON**.

- In **Keys**, `x`, `y` are the summed-up position of each key (read-only, in grey); `dx`, `dy` are what is written in the file.
- **JSON** lets you edit any animation or section by hand: groups, poses, `sfx`, `voice`, `sprites`, `atlases`… Use it for anything the panels do not cover (adding an atlas, a new sprite). Press **Apply** to use it.

## Matching the gif

Each Identity page on the [wiki](https://limbuscompany.wiki.gg) has one gif per skill, `LCB_Sinner_<Identity>_Skill_<n>.gif`. They are usually at the same scale as the atlases, so you can lay your sprites right on top of them.

1. Choose the skill in the list (`s2`) and press **Open gif…**. The gif is remembered per skill: when you choose one coin (`s2c2`), the skill's gif is used, already moved to where that coin starts.
2. **Place it:** **Shift + drag** in the scene, or its `x`, `y` fields, or **Ctrl + arrows**. If the gif is not at 1:1 with the atlases, set its **Scale** (Don Quixote's S3 gif is at 0.6: button **1 / 0,6**). With a key already in the right place under the playhead, **Fit gif to character** places it for you.
3. **Timing:** with **Follows the slowdown** (on by default) the gif plays at the same speed as the coins, and its frame 0 is at **Start**. **◀ Frame** / **Frame ▶** (or `,` `.`) jump from one gif frame to the next.
4. **Compare:**
   - **Blend: Difference (match = black):** where the sprite matches the gif you see black; what does not match shows in colour.
   - **Mean error** (top left of the scene): the average colour difference (0–255) over the sprite. 1–2 is exact; a gif scaled to 0.6 leaves about 7–11.
   - **Black → transparent:** removes the gif's black background.
   - **Over the sprites:** draws the gif on top instead of underneath.
5. **Fit key to gif:** moves the active key to where it differs least from the gif frame, searching up to **Radius** px. It works best with the playhead at the start of the key (a sliding key is not in its place halfway).

> [!TIP]
> The gif is a set of keyframes, not the real movement. If the character jumps from one place to another between two frames, in the game it **travels** there: give that key `slide`.

## Editing keys

### In the scene

- **Drag the character** to move the active key. Arrows move it 1 px (Shift + arrows, 10 px).
- By default **the next key stays where it was**: the Animator fixes its `dx`, `dy` (also when it is the first key of the next coin). With **Drag what follows** on, everything after it moves too.
- **Alt + drag** moves the rival's active key; **Ctrl + drag** and **Ctrl + wheel**, the camera (see [Camera keys](#camera-keys)).
- **Click a particle** to choose it (see [Particles](#particles)).
- **The corners of the yellow box** change the key's scale (see [The scale of a key](#the-scale-of-a-key)).

### On the timeline

- **Drag a mark** to change its `t`, in hundredths (hold Shift for thousandths).
- **Drag the end of a coin** (at the top) to change its `duration`.
- **Click empty space** to move the playhead.
- **Zoom**, for long coins (an E.G.O's can last more than 10 s):
  - **Wheel**: zoom in or out around the mouse (up to ×200).
  - **Shift + wheel**, the horizontal wheel or **dragging with the middle button**: scroll.
  - With zoom, a bar at the top shows what part you are seeing (and the playhead, in red). Drag it, or click outside it to jump there.
  - **Double-click the track names** to reset the zoom.
  - While playing, or when the playhead jumps out of view, the view follows it.

### In the tables

- Edit any cell. **Emptying a cell removes that field.**
- **Add at the playhead** creates a row at the playhead's time. A new key copies the active one (its sprite and its `scale`, `slide`, `detach`, `hide`…) and **does not move anything**: it is placed where the character already is. If the active key slides, the new one is placed on the path, also with `slide`.
- **Duplicate** copies the chosen row.
- **Delete** a key: its movement passes to the next key, so nothing else moves.
- **Sort by t** sorts without moving any key.
- **Sprite…** chooses the sprite with thumbnails. In the **Sfx** and **Voice** tabs the button is **Sound…**: it chooses one of the names in `sfx` or `voice`, and plays it when you pick it.

### The key options

| Field | What it does |
|---|---|
| `slide` | While this key lasts, the character travels in a straight line to the next key's position and gets there just as it starts. For dashes and lunges. The pose still changes at once. For a pause and then a dash, split it into two keys with the same sprite: the second one with `dx`, `dy` 0 and `slide`. |
| `detach` | While this key lasts, the unit's HUD stays where it was instead of following the sprite (for a long jump, or a dash through the rival and back). |
| `hide` | While this key lasts, the HUD fades out. |
| `scale` | The size of the pose (see below). |

### Coins

- **New coin** (under the list) asks for a name: `s<skill>c<coin>` (`s2c3`) or `s<skill>win` (a clash win animation; then set it as the skill's `win-anim` in the editor, see [Skills](Skills)), or one of them with `_<variant>` (`s2c3_dullahan`, for a [ReplaceAnim](ReplaceAnim)).
- **Delete coin** deletes the chosen one.
- **Undo / Redo:** Ctrl+Z / Ctrl+Y. **Save:** Ctrl+S.

## The scale of a key

A key's `scale` is the size of its pose, around its feet. Use it for atlas pieces that were drawn at another size. Without it, 1.

- **In the scene:** with the playhead stopped on a key (no particle chosen, not in pivot mode), the yellow box around the character has **handles on its corners**. Drag one: further from the feet, bigger. Above the box, the key and its scale (if not 1).
- **In the Keys tab:** the `scale` column, and under the table the chosen key's **number** and a **slider** from ×0.1 to ×4. Emptying it, or setting 1, removes it from the file.
- Each drag is one undo step.

## Particles

Particles are sprites shown in front of the character for a while: slashes, trails, sparks. Their `dx`, `dy` are from the active key at their `t` (they are not chained like keys). Edit them in the scene, on the timeline and in the **Particles** tab.

- **Choose one:** click it in the scene (on a visible pixel), click its row in the table (the playhead goes to when it is fully visible), or click its bar on the timeline. The chosen one gets a **purple box** with corner handles and a dot at its anchor (the centre of its base). If it is not visible at the playhead, a faint outline is shown so you can still place it. **Esc**, or a click outside it, releases it.
- **Move it:** drag it, or use the arrows (Shift: 10 px).
- **Size:** drag a corner of the purple box (`scale`).
- **Rotation:** the round handle above the box turns it clockwise around its centre (`rot`). Hold Shift for 15° steps.
- **The form under the table:**

  | Field | What it does |
  |---|---|
  | `scale` | Size, ×0.1 to ×4. |
  | `rot` | Rotation, −180° to 180°, clockwise. |
  | `in`, `out` (and `inTime`, `outTime`) | The effect when it appears and when it goes. When you set one, its time starts at 0.05 s. |
  | `blend` | `normal`, or `add` (adds light: glows, light trails). |
  | `tint` | A colour that multiplies the particle's. The button opens a full colour picker (with an eyedropper to pick a colour anywhere on the screen, like the wiki gif, and opacity). The scene changes live as you move the colour; **OK** is one undo step, **Cancel** leaves it as it was. Next to it, shortcuts with the seven sin colours and white. **Remove** takes the tint off. |
  | `lighten` | How much it is lightened towards white before the tint, 0 to 1. With 1 and a tint, the particle is a flat colour. |

- **The effects** (`in` reveals the particle; `out` does the same in reverse). Directions are for an animation facing right (`right` is forwards):
  - `fade`: fades in or out.
  - `wipe-right`, `wipe-left`, `wipe-up`, `wipe-down`: a soft-edged wipe. `wipe-right` as `out` erases from left to right, like a slash whose tail goes first.
  - `grow`: grows from its centre (in `out`, shrinks).
  - `stretch`: stretches forwards from its back edge (it squashes the drawing instead of cutting it).
  - `flash`: starts white and goes back to its colour (in `out`, turns white and fades).
- **On the timeline**, each particle's bar shows its in and out as a gradient. Drag its start to change `t`, its end to change `duration`.
- A field at its default value (`scale` 1, `rot` 0, no effect, `normal`, no tint, `lighten` 0) is removed from the file.

The scene draws them as the game does.

## The rival

A coin can move, spin and change the pose of its target: throw it in the air, spin it, put it on its knees. That is the coin's **rival block**. The rival in the scene is the Identity chosen in **Rival** (View bar; by default, the same one).

Even without a rival block, with **Rival gets hurt** on (the default) each hit does what it does in combat: the rival is pushed back 36 px, switches to its `hurt` pose, and goes back to idle a moment after the last coin.

### The Rival panel

The keys of the rival block of the coin in the inspector: `t`, `pose`, `dx`, `dy`, `rot`, `slide`, `detach`, `hide`, and the summed-up position in grey.

| Field | What it does |
|---|---|
| `dx`, `dy` | How far it moves from its previous key, in the attacker's frame: +x is away from the attacker. |
| `rot` | Its rotation, clockwise, in degrees. Not added to the previous one: it is the rotation from this key on. |
| `pose` | Optional. One of its own poses or groups (`hurt`, `guard`, `attack`…), or **one of its coins** (`s1c1`…), which it then plays in full (without hits or sounds). Without it, the pose it had before. |
| `slide` | Position **and rotation** travel in a straight line to its next key. |
| `detach`, `hide` | Its HUD stays behind or fades out, as for the character's keys. |

- **Add at the playhead** creates a still key at the playhead (and the block, if there is none).
- **Delete** passes its movement to the next key; deleting the last one removes the block.
- **Sort by t** does not move any key.
- **Pose…** chooses among the rival's poses and groups, the ones combat asks for, its coins, or none.
- **return:** how long it takes, after the skill, to get back to the floor and to rotation 0 (it keeps its X). 0 = at once.
- **The rival evades this coin (only for testing):** this coin does not use its block; the rival jumps back in `evade` on the first hit and takes no damage. This is not saved in `sprites.json`, only in the Animator's own settings.

### In the scene and on the timeline

- The rival moves, spins (around the centre of its sprite) and changes pose as in the game. The hits still push it and put it in `hurt`: between a key with a pose and a hit, you see whichever came last.
- **Alt + drag** (or Alt + arrows) moves its active key. The next one stays where it was, unless **Drag what follows** is on.
- The **Rival** track of the timeline: its keys drag like the others.

## The game camera

Combat has an action camera that follows the attacker and its target, moves with the coins' camera events and shakes on every hit. The Animator works it out the same way. It is optional, in the **View** bar:

- **Game camera:** a red rectangle with what the screen shows (16:9) at each moment, with its centre marked.
- **View = game camera:** the scene is seen as in the game, following the camera; everything outside it is darkened.

The rectangle is the view at the characters' depth. It matches the game except for a few pixels at the edges.

### Camera keys

![Camera keys and the combat bars](images/animator-camera.png)

In the file, each camera event is added to the ones before it. The Animator shows them as **keys**: where and with what zoom each one leaves the camera, with everything before it summed up (like `x`, `y` of the character's keys), on top of the shot combat sets by itself. When you change one, **the next one stays where it was**, unless **Drag what follows** is on.

- **The Camera panel:**
  - **Game camera** (the same as in the View bar) and **Follows the playhead** (chooses the key active at the playhead).
  - The table: every camera key of what is playing (all the coins of the skill), with its coin, `t`, `time`, and the summed-up `x`, `y`, `zoom`, which you can edit. In grey, the file's `dx`, `dy`, `zoom`. Clicking a row chooses it and moves the playhead there.
  - The chosen key's `x`, `y`, **zoom** (slider ×0.25 to ×4), `time` (how long it takes to arrive; 0 = at once) and **snap**.
  - **◀ Previous** / **Next ▶**: the playhead to the previous or next camera key. **See settled**: the playhead to when the camera arrives.
  - **Add at the playhead:** a key that leaves the camera as it was (`time` 0.2). **Delete:** what it did passes to the next key, so the others do not move. **Still:** makes it leave the camera like the previous one.
- **In the scene** (with the camera shown), the **orange frame** of the chosen key: what you will see once the camera settles there (the red rectangle is the real camera at the playhead, which lags behind).
  - **The centre handle** (the circle) moves the key; **the corner handles** change its zoom (towards the centre: closer).
  - **Ctrl + drag** and **Ctrl + wheel** move and zoom the key active at the playhead without aiming for the handles. If no key has started yet in the current coin, they create one.
- **On the timeline**, the **Camera** track: a diamond per key and a bar until it arrives, with the zoom at its end. Drag the diamond to change `t`, the end of the bar to change `time`.

**snap** is a cut: the camera jumps straight to that key and **stays fixed** there, without following the characters, until the next key without `snap` or the end of the skill. The hit shake still happens.

> [!NOTE]
> The **Camera** tab of the inspector still shows the coin's camera events exactly as they are in the file (relative to each other).

### The combat bars

The two black bands at the top and bottom of the screen in the combat phase move with each coin's **bars** track. In the screenshot above they are the cyan lines inside the camera rectangle.

- Each key says where the edges go: `top` and `bottom` (the height of each edge at the centre of the screen, as a fraction of the screen's height) and `angle` (both bands tilted, clockwise). These are **absolute values**: whatever a key leaves out stays as it was.
- They arrive in `time` seconds, smoothly; without `time`, in 0.2 s; with `snap`, at once.
- The track carries on from one coin to the next. Before the first key and after the skill, the bands are at their usual place: straight for an Identity (`top` 0.049, `bottom` 0.833), closer together for an E.G.O (0.21, 0.795).
- **Where to edit them:**
  - The **Bars** tab of the inspector: `t`, `top`, `bottom`, `angle`, `time` and `snap`. **Add at the playhead** creates a key where the bars already were (they do not move) with `time` 0.2.
  - **In the scene** (with **Game camera** or **View = game camera**, and the playhead on a coin): the two edges where the bars are heading, as cyan dashed lines. **The square handle** in the middle of each edge moves it up or down; **the round one** tilts them (−89° to 89°; hold Shift for 5° steps). If there is no key of the current coin at the playhead, dragging creates one.
  - On the timeline, the **Bars** track: a diamond per key (filled with `snap`) and a bar until they arrive.
- With the camera shown, the black of each band is drawn inside the rectangle, up to its edge.

## Sprites: view and rename

![The Sprites panel](images/animator-sprites.png)

The **Sprites** panel shows every piece listed in `sprites`, cleaned up and the right way up, in the file's order. Pull it out into its own window to see them big.

- **Filter by name…**, the thumbnail **Size**, and **All facing right** (mirrors the ones that face left, as the game does in an animation).
- **Choose one** to see its atlas, rectangle, whether it is stored upside down, which way it faces, its size and **who uses it**: the keys and particles of each coin, the poses and groups, and the names the game looks up by itself (`stand`, and combat poses not listed in `animations`).
- **Rename (F2)** (or double-click the name): renames it everywhere it is used, in one undo step. It refuses a name that already exists, an empty one, or one with `:`. It warns you if the game looked up the old name by itself (`stand`, or `attack`, `clash`, `guard`, `evade`, `hurt`, `move` when they are not in `animations`).
- **Faces right ⇄** / **Faces left ⇄** shows the sprite's direction and switches it. Use it for a piece that comes out facing the wrong way in the animations. The keys do not change.
- **Feet** (`x`, `y`, in pixels of the sprite once upright): the point that sits on the character's position (its `pivot`). Without it, the centre of its base. Use it when something sticks out below or to one side: in Ishmael's `evade`, the mace reaches the bottom of the piece and the feet are 59 px above it. Raising `y` raises the sprite. **Change in the scene** takes you to [pivot mode](#pivot-mode); **Center of the base** removes it.
- **Show in the scene:** puts it still in the scene, like a pose.

> [!TIP]
> To give a fixed pose (`guard`, `stand`…) another sprite, use the [Poses](#poses-and-groups) panel, or change it in the **JSON** tab (`"guard": "a1_7"`). This panel is where you find the sprite's name.

## Pivot mode

**Pivot mode (P)** in the View bar changes, in the scene, where the pose under the playhead has its feet. You can also enter it with **Change in the scene** in the Sprites panel.

- A **green cross** marks the feet and stays still; a dashed box shows the pose. Above it, its name and its feet.
- **Drag** (from anywhere) to move the pose over the cross; arrows move it 1 px (Shift: 10). The aim is to put the drawn feet on top of the cross.
- **It only changes the sprite:** the keys do not move, and the change applies everywhere that pose is used (coins, groups, the rival). Each drag is one undo step.
- While it is on, a plain drag does not move keys or particles. Alt, Ctrl and Shift + drag work as usual.
- The idle is not a pose: its pivot is edited in the **JSON** tab.
- **Esc** or **P** leaves it.

## Poses and groups

The **Poses** panel holds everything in `animations` that is not a coin:

- **Groups** (`attack`, `clash`): combat picks one at random, not repeating the last one. `clash` is used for the clash rolls; `attack` for the result of each roll, and for coins with no animation.
- **Fixed poses** (`guard`, `evade`, `hurt`, `move`, `stand`): one sprite each. Every Identity should have them.

A good way to fill them, as the finished Identities do:

- `attack`: 4–7 hitting poses taken from the skills.
- `clash`: 3–4 clashing or guarding poses, with a sound that is a list of the skills' sounds (one at random each time).

**The list** at the top shows each one's kind, number of sprites and sound (♪). Empty ones, or ones with a missing sprite, are red. Hover for what combat uses it for.

- **New group…** (empty) and **New pose…** (with `stand`). Coin and skill names (`s1c1`, `s2`) and existing names are refused.
- **Delete** (it warns you if combat asks for it by name).

**The chosen one:** what combat uses it for, and its sprites as thumbnails.

- **Add…** opens the sprite picker; for a group you can choose several (Ctrl / Shift + click). For a fixed pose the button is **Change…**.
- **Remove** takes out the chosen sprite (groups only).
- **Show in the scene** (or double-click) puts it still in the scene.
- **▶ Try** plays it with its sound; each time, a different one of the group.
- **sfx:** its sound (a name from `sfx`), and ▶ to hear it.

**Clash round:** both units in `clash` for 0.6 s, silently, and then the result.

- **Winner:** this Identity, the rival (the one in the View bar), or **Tie** (both stay in `clash`).
- **Action** of the winner (`attack`, `guard`, `evade`) and **Answer** of the loser when the winner attacks (`clash`, `hurt`). **At random**, as in combat.
- With the result, the `clash` sound of whoever hits plays: the winner's if it attacks; the loser's if the winner guards or evades (the loser is the one attacking). Then the sound of the winner's action, if it has one.
- No hits or damage. Choosing anything else in the list stops the round.

**Problems** warns about an empty or missing `attack` or `clash` (combat would use `stand`) and a `clash` with no sound (its clash hits would be silent).

## Sounds

The **Sounds** panel holds the `sfx` and `voice` sections, in two tabs: **Sfx** and **Voice**.

**The names**, at the top, in the file's order (red: no files, or a file that does not exist). **Filter by name…** filters them.

- **▶ Sound** plays it as the game does (from a list, one at random, not repeating the last). **■ Stop** cuts it.
- **New…** adds a name at the end, with the file chosen below (or empty).
- **Rename (F2)** (or double-click): renames it everywhere it is used (the coins' Sfx and Voice rows, and the sound of groups and poses). It warns you if it was a voice the game asks for by name (see the table below).
- **Delete** removes it; whatever used it shows up in **Problems**.

**The files**, below: the `.wav` files of the Identity's `sound/sfx/` (or `sound/voice/`) folder, with their length. The ticked ones belong to the chosen name.

- Tick one to add it, untick it to remove it. With one file the name is saved as text; with several, as a list (one at random each time).
- Files the name uses that do not exist are listed too, in red, so you can remove them.
- With **Listen when chosen** (on by default) a file plays when you choose it; otherwise, double-click it or press **▶ File**.
- Underneath, **who uses it**: the coins (with their row numbers), the groups and poses, and the game.
- Listening works even with **Sound** off, and cuts the previous one. Only `.wav`.

**Voices the game plays by name** (outside the coins). If an Identity does not have one, it just stays silent.

| Name | When it plays |
|---|---|
| `selected` | When choosing the Identity in the selector, before combat |
| `select` | When clicking it in combat |
| `turnStart` | When the combat phase starts |
| `hit` | Sometimes, when taking a hit that does not kill it |
| `stagger` | When staggering an enemy |
| `kill` | When killing an enemy |

> [!WARNING]
> New sound files are copied into the folder by hand. The panel looks at the folder again when you switch tabs (Sfx / Voice) and with **File → Reload from disk**. **Saving in the Animator does not put sound files in the zip** (only `sprites.json` and the images of `images/sprites/`): add a new sound file to the zip yourself.

## Playing

- **Space** plays or pauses (with the scene or the timeline focused). **Home** goes to the start; `,` and `.` step back and forward (one gif frame, or 0.01 s of the file without a gif). **F** frames the scene.
- **Slowdown:** how much slower than the file's times the coins play. Changing it here does not change the game: it is only for previewing.
- **View** (the speed next to **Loop**): a viewing speed, 0.1× to 2×. It changes nothing.
- **Loop:** plays it again and again.
- **Returns to its place:** at the end, the character slides back to its place. Without it, it stays where it ended, as in combat.
- **Sound:** the coins' and poses' `sfx` and `voice`, as the game mixes them: sounds overlap; a new voice cuts the previous one. Each hit flashes the scene with a red border (only in the Animator: in the game the camera shakes).
- **Damage** and its total: the game's damage numbers over the rival on each hit, always as a normal hit.
  - The hexagon has the **colour of the skill's sin and the icon of its attack type**, read from `identity.xml`: the skill whose coin has that `animation-id`. An animation that no coin uses shows Envy and Blunt.
  - The total is split equally between the coins, and within each coin by the `percent` of its hits.
  - Top left shows how much is done (`damage 32 / 97`).
  - The first number takes a second to appear.
- **Facing left:** everything mirrored, as for the right-hand side of the field.
- **Background:** the colour behind the scene.

> [!NOTE]
> The Animator's default slowdown (1.25) is currently lower than the game's (1.5), so the game plays coins a little slower than the preview. The file's times are the same either way.

## What it saves and where

**Save** (Ctrl+S, or **File → Save (sprites.json and zip)**) writes:

- `Identities/<Sinner>/<Identity>/sprites.json`, and the same file inside `<Identity>.zip`, which is what the game loads.
- Into the zip as well, the images (`.png`, `.jpg`, `.jpeg`, `.webp`) of `images/sprites/` that are missing from it or have changed. So an atlas you edited by hand in the folder reaches the game when you save here. The idle's source `.gif` is not added, and nothing that is only in the zip is deleted.

It also warns you:

- when opening, if the `sprites.json` in the zip is different from the folder's, or an image in `images/sprites/` differs from the zip's;
- when saving, if the file changed on disk since you opened it.

The gif settings (path, position, scale, start…), the rival and the testing options (**Rival gets hurt**, **Damage**, the camera, the coins the rival evades) are the Animator's own settings, in `%APPDATA%\BingusTools\animator\<Identity>\animator.json`. They never go into the zip.

**File → Reload from disk** reads the folder again (also `identity.xml`, for the damage colours).

## E.G.O

An E.G.O (`EGO/<Sinner>/<E.G.O>/`) has its own `sprites.json` and opens like an Identity: from the editor's **Open Animator**, from `BingusTools.exe --animator "<E.G.O name>"`, or from the **E.G.O** box of the Animations panel (under **ID**; it is greyed out when the sinner has none). Only E.G.O that already have a `sprites.json` are listed. What changes:

- **Coins:** `s1c<n>` for the Awakening and `s2c<n>` for the Corrosion, grouped as skills `s1` and `s2`. Each `<Coin>` of `EGO.xml` points to its animation with `animation-id`, as in an Identity (see [EGO](EGO)).
- **Atlases:** `s1` (the Awakening's) and `s2` (the Corrosion's), with pieces `s1_<n>` and `s2_<n>`.
- **Damage:** the sin and attack type come from `EGO.xml`.
- **The idle** is the Corrosion's (**Idle (Corrosion)** in the list). It is the one shown at rest in the scene, also during Awakening coins.
- **Default rival:** the sinner's first Identity.
- **Poses are optional:** an E.G.O's poses are those of the corroded unit, and any it lacks come from the Identity. **Problems** does not warn about an empty `attack` or `clash`.
- **The combat bars** start closer together (see [The combat bars](#the-combat-bars)).
- **Sounds** in `sound/sfx/` and `sound/voice/`, as in an Identity.
- **Save** writes its `sprites.json` and the same file inside `<E.G.O>.zip`, with the changed images of `images/sprites/`.

## Keyboard and mouse

| Key | What it does |
|---|---|
| **Space** | Play / pause (with the scene or the timeline focused) |
| **Home** | To the start |
| `,` / `.` | Step back / forward: one gif frame, or 0.01 s without a gif |
| **F** | Frame the scene |
| **P** | Pivot mode on / off |
| **Esc** | Release the chosen particle; leave pivot mode |
| **Arrows** (Shift: ×10) | Move the active key 1 px, or the chosen particle, or the pose in pivot mode |
| **Alt + arrows** | Move the rival's active key |
| **Ctrl + arrows** | Move the gif |
| **F2** | Rename (Sprites and Sounds panels) |
| **Ctrl+Z** / **Ctrl+Y** | Undo / Redo |
| **Ctrl+S** | Save |

| Mouse | What it does |
|---|---|
| **Drag the character** | Move the active key |
| **Shift + drag** (scene) | Move the gif |
| **Alt + drag** | Move the rival's active key |
| **Ctrl + drag** / **Ctrl + wheel** | Move / zoom the camera key at the playhead |
| **Click a particle**, then drag | Choose and move it; its corners resize, its round handle rotates (Shift: 15° steps) |
| **Corners of the yellow box** | The key's `scale` |
| **Wheel** (timeline) | Zoom in / out |
| **Shift + wheel**, **middle-drag** (timeline) | Scroll |
| **Double-click the track names** | Reset the timeline zoom |
| **Drag a timeline mark** (Shift: finer) | Change its `t` |

## See also

- [Skills](Skills): `animation-id` of the coins and `win-anim` of the skills.
- [EGO](EGO): the E.G.O page.
- [Images](Images): the package's other pictures (`images/sprites/` belongs to the Animator).
- [Window overview](Window-Overview): the editor's **Open Animator** button.
