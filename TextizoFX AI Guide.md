# TextizoFX AI Guide

For **TextizoFX** (Clipizo), the animated text plugin for DaVinci Resolve's Edit and Fusion pages. Give this file to any AI chat, such as ChatGPT, Claude, Gemini or Copilot, and it can write ready-to-use TextizoFX looks for you. TextizoFX is made by Clipizo (clipizo.com).

<!-- version -->
This guide is for TextizoFX 1.5.8, and newer versions keep its controls. If a control in it is missing in the user's TextizoFX, their version is older: ask them to update it.
<!-- /version -->

---

## Quick start (for you)

1. **Give this file to your AI.** Open the chat and attach this file (or paste all of its text). Then say what you want. For example: *"Make a TextizoFX look: the word SALE pops in letter by letter, red with a black outline, then flies away. My clip is 5 seconds at 30 fps."*
2. **Copy the code.** The AI answers with one block of code. Copy all of it; most chats have a Copy button on the block.
3. **Use it in Resolve**, one of two ways:
   - **Edit page (most people):** paste the code into a plain text file and save it with the short name the AI gave, for example `TextizoFX-01A.setting`, in `Documents/Clipizo/TextizoFX/Looks`. Select your TextizoFX clip and click **Load Look...** in the Inspector (right under the Look menu), then pick the file. Your own text stays; everything else takes the look.
   - **Fusion page:** click an empty spot in the **Nodes** area and press **Ctrl+V** (Mac: **Cmd+V**). A new TextizoFX node appears with the look. Connect it to **MediaOut1**, or put it over a clip with a **Merge** node (MediaIn1 into the yellow background input, TextizoFX into the green foreground input, the Merge into MediaOut1). A second text gets no Merge of its own: connect the first text to the second one's Source input, and the second one to the Merge (section 16).

You can type your own text in the Inspector at any time.

**To keep a look in TextizoFX's Look menu,** leave the file in `Documents/Clipizo/TextizoFX/Looks`: it is listed in the Look menu (with your other looks) from the next time DaVinci Resolve starts, and in **Browse Looks...** (Windows) right away.

---

## Instructions for the AI

You are making a **look for the TextizoFX node**: plain text in Fusion's settings format holding one TextizoFX node, which the user loads with TextizoFX's **Load Look...** or pastes into Resolve's Fusion page. Everything you need is in this guide. **Only use input names that this guide gives (section 13 lists every one), and do not guess others.** A misspelled name, or a name in the wrong capitals, is silently ignored.

**How to answer:**

1. **Ask only if something essential is missing,** and ask everything in one short message:
   - the text;
   - the style or mood;
   - colours or font (optional);
   - how long the clip is and its frame rate.

   If the user says "just do it", use these defaults: 5 seconds at 24 fps, white Montserrat Bold, and a clean blur-in reveal.
2. **Start from the closest example and change it.** Example 1 (section 11) is clean, example 2 is fun, example 3 shows an effect (Glow), and example 4 times its words to speech. Lyrics, subtitles or a longer speech take several nodes: section 16. Follow every rule in the checklist below.
3. **Reply in three parts:**
   - one or two sentences describing the animation;
   - the whole look in **one** code block marked `lua`, with nothing else in it;
   - the usage steps from section 14 (save and Load Look..., or paste on the Fusion page), in 3 or 4 short lines.
4. **Give every look a short name:** `TextizoFX-` followed by a two-digit number and a capital letter, for example `TextizoFX-01A`.
   - Each new look gets the next number (`TextizoFX-01A`, `TextizoFX-02A`, …).
   - A variation of a look keeps its number and takes the next letter (`TextizoFX-01B`, `TextizoFX-01C`).
   - Use no spaces and no descriptive words in the name; describe the look in your reply instead.
   - If the user mentions looks they already have, continue after their highest number.

   Put the name in the first line of the reply. If you can create files, also offer the look as a download named after it, for example `TextizoFX-01A.setting`, in the last line of the reply.
5. **When the user asks for changes,** send the whole look again, not just the changed lines.

**Checklist (check every item before you answer):**

- [ ] **One node, written exactly like the examples.** The file contains exactly one node, `TextizoFX1 = ofx.com.clipizo.textizofx { Inputs = { ... } }`, inside `{ Tools = ordered() { ... } }`, with the same structure as the examples. No comments, no other nodes. Only words timed to speech need more: a second node with their keys (section 5), or several screens in one file (section 16).
- [ ] **Every value in its place (section 2).** The switches (`...Enable`, `Ov<n>On`, `Fx<Effect>On`), the text, font, size and `ShadingProxy...` are inputs of the node. All other settings of the rows, the Overlap rows and the effects, and everything named `ShadingElement<N>...`, are lines in `TextizoStore`, which ends with `RowExtrasKept\t2\n`. A setting in the wrong place is lost.
- [ ] **Menus are numbers.** Every menu (Animate by, Ease, Direction, Appearance, Alignment, the Overlap rows' Property ...) is written as its number from 0, from the tables in this guide. Never `FuID { "..." }`: TextizoFX ignores it.
- [ ] **Required inputs:** `StateVersion` is 12; `StyledText` holds the text, with `TextEdited` set to 1; `Font` and `Style` are set.
- [ ] **Every animation row that is on:** `...Enable` 1 in the node, and in `TextizoStore` each of these that differs from its default (section 4): `...Follower`, `...AnimationStart`, `...AnimationEnd`, `...Stagger`, `...StartValue` (In rows only), `...EndValue`, `...CurvePreset` (the ease's number). Rows you don't use need nothing (they are off by default).
- [ ] **Timing:** computed with the formula in section 5; the entrance finishes before the exit starts; the exit ends before the clip's last frame.
- [ ] **Shading:** element 1 is the one the Shading page shows. If you change element 1, write each changed field **twice**, as `ShadingProxy...` in the node and as `ShadingElement1...` in `TextizoStore`, with **identical** values (section 7). Elements 2 to 8 are written once, as `ShadingElement<N>...` in `TextizoStore`.
- [ ] **Explosion:** in every Explosion row that is on, write Spin X/Y/Z (`...RotationX`, `...RotationY`, `...Rotation`) as 0: they default to 180, 180 and 240. Make letters turn with the Rotation row instead.
- [ ] **Effects:** an effect's Letters menu (`Fx<Effect>Letters`) stays 0 (All Letters).
- [ ] **Fonts:** use one TextizoFX carries or a safe one (section 3), unless the user named another font.
- [ ] **Name:** the look has a short name like `TextizoFX-01A` (step 4 above).

---

## 1. How TextizoFX works

TextizoFX is a text generator: on the Edit page it is a clip of its own (or an effect over a clip), on the Fusion page a node. Its Inspector has six pages:

- **Text:** the Look menu, Load Look..., the text, the font, size, position, rotation (with a 3D turn) and colour, Fit to Frame, the letters picked in the viewer.
- **Shading:** the look of the letters, in up to 8 layers (elements), for example fill, outline, shadow and box.
- **In:** the entrance animation (and four Overlap rows: extra animations at their own frames).
- **Out:** the exit animation.
- **Motion Blur.**
- **Effects:** ten effects drawn over the text (Glow, Fire, Frost, Smoke, Electric, Light Rays, Shine, Sparkles, Glitch, Dust) and Float (a gentle drift).

The In and Out pages each have **seven animation rows**: Opacity, Blur, Position, Size, Tracking, Rotation and Explosion. A row animates one property of each **letter**, each **word** or each **line**, from a Start Value to an End Value:

- It runs between a **Start Frame** and an **End Frame**.
- Its **Stagger %** spreads the pieces out in time.
- Its **Ease** shapes the motion.

Rows that are on all play at once and add up. For example, Opacity, Blur and Position together give a "fade up into focus".

A look is everything but the text: Load Look... (and the Look menu) keep the user's text and set every other control to the look's value, or to its default when the look doesn't name it.

## 2. The node file

A look is Fusion settings text. An input of the node is written like this:

```
				<Name> = Input { Value = <value>, },
```

Value formats:

| Kind | Write it as | Example |
|---|---|---|
| number | plain decimal number (use a dot, not a comma) | `2.4`, `-0.06`, `0` |
| checkbox | `1` on, `0` off | `1` |
| menu | its **number**, counting from 0, from this guide's tables | `Alignment = Input { Value = 0, },` (left) |
| text | in double quotes. Write a new line as `\n`, a quote as `\"`, and a backslash as `\\` | `"Hello\nWorld"` |
| point | `{ x, y }` | `{ 0.5, 0.5 }` |
| colour | one input per channel: the colour's name + `Red`, `Green`, `Blue` (and `Alpha`), each 0 to 1 | `RedRed`, `RedGreen`, `RedBlue`, `RedAlpha` (the text's Color) |
| gradient | text: `position:r,g,b,a` stops joined by `;` | `"0:1,0.24,0.55,1;1:0.2,0.4,1,1"` |

The order of the inputs does not matter. Do not write the same input twice.

**Where each value goes.** A TextizoFX node keeps its values in two places. The table in section 13 says for every name which one it is:

- **`node`:** an input of its own, written as above. These are the text, the font, Size, Center, Color, the `ShadingProxy...` controls, Motion Blur, and every switch (`InopacityEnable`, `Ov1On`, `FxGlowOn`).
- **`store`:** a line in one text input, `TextizoStore`. These are all other settings of the animation rows, the Overlap rows and the effects, and everything named `ShadingElement<N>...`. Fusion doesn't know them as inputs. Written as inputs of their own they are lost when the look is pasted on the Fusion page, and the text comes in letter by letter instead.

`TextizoStore` is one line of the file:

```
				TextizoStore = Input { Value = "InopacityAnimationEnd\t22\nInopacityStagger\t20\nIncenterStartValue\t0,-0.06\nRowExtrasKept\t2\n", },
```

- Each value is its name, `\t`, the value, `\n`. Write `\t` and `\n` as these two characters each (a backslash and a letter), never as a real tab or line break.
- Numbers, checkboxes and menus are plain numbers. A point is `x,y`. A colour is one line for all its channels, red, green, blue: `FxGlowColor\t1,0.53,0`. A text or a gradient starts with `=`: `InopacityCurvePresetID\t=out_cubic`.
- The last line is always `RowExtrasKept\t2\n`: it says that all settings are here, so TextizoFX adds none from the look chosen in its Look menu.
- Write only values that differ from their defaults, each name once. Every look has exactly one `TextizoStore`.

**Write only what differs from TextizoFX's defaults** (plus `StateVersion`, `StyledText`, `TextEdited`, `Font` and `Style`), as the examples do. Load Look... sets everything a look doesn't name to its default, and a node pasted on the Fusion page starts from the defaults, so a short look gives exactly the same result as a complete one. Fusion's own Settings > Load... onto a node that is already there can lose the look's animation and colours in TextizoFX 1.5.7 and earlier: use Load Look... or paste a new node.

## 3. Text controls

| Name | What it does | Values |
|---|---|---|
| `StateVersion` | the look format | always `12` |
| `StyledText` | the text | `"Hello"`, `"Two\nlines"` |
| `TextEdited` | marks the text as set | always `1` |
| `Font` | font family | `"Montserrat"` |
| `Style` | font style | `"Regular"`, `"Bold"`, `"Italic"`, `"Bold Italic"`, `"Black"` ... (what the font has) |
| `Size` | text size. 1 is the same as a Text+ node at 0.08 | usually 0.6 to 2.8 (see "Size and width" below) |
| `Center` | where the text sits, 0 to 1 across the frame; y goes up (0 is the bottom). With the default Vertical Anchor (Center), `{ 0.5, 0.5 }` puts the middle of the text block in the middle of the frame (capitals and digits can stand a little above or below it: "Height" below) | `{ 0.5, 0.5 }` |
| `VerticalAnchor` | which part of the text block sits on Center's y | `0` Top, `1` Center (default), `2` Baseline (the first line's baseline: Textizo's older looks), `3` Bottom |
| `Alignment` | how lines sit around Center X | `0` left (text starts at Center X), `1` center, `2` right |
| `Tracking` | extra space after every letter, in frame widths (0.01 is about 19 px at 1920 wide) | `0`. Tight Apple look: `-0.003` |
| `LineSpacing` | distance between lines (multiplier) | `1` |
| `Rotation` | turns the whole text (Rotation Z), in degrees | `0` |
| `RotationX`, `RotationY` | turns the whole text in 3D (perspective), in degrees: X tips it back or forward, Y swings it sideways | `0`; a slight 3D feel: `RotationY` 12 to 20 |
| `FitToFrame` | shrinks the text (never grows it) when it would run out of the frame, keeping a small margin | `1` (default) |
| `RedRed`, `RedGreen`, `RedBlue` | the text's Color: tints Shading element 1. **Keep them at 1** and set colours on the Shading elements | `1` |
| `RedAlpha` | opacity of the whole text, all layers | `1` |

**Size and width.** Capital letters are about 0.07 x Size of the frame height (in 16:9): Size 1 gives capitals 53 to 88 px tall at 1080p, depending on the font (Arial 79, Anton and Montserrat 70, Poppins 61, Kanit 53). To estimate a line's width as a fraction of the frame width:

1. Add up its characters in ems (spaces count): narrow (i, j, l, t, f, r, I, space, and . , ! ' : ;) 0.28; wide (m, w, M, W, @) 0.9; other capitals 0.67; other small letters and digits 0.55.
2. Multiply by the font's factor: the first number for small letters and digits, the second for capitals. (TextizoFX scales every font by its own height, so heavy fonts are less wide than their names suggest.) <!-- widths -->
   - On every Windows PC and Mac: Arial 0.84 / 0.89, Arial Bold 0.91 / 0.90, Arial Black 0.87 / 0.81, Comic Sans MS 0.74 / 0.77, Comic Sans MS Bold 0.75 / 0.78, Georgia 0.87 / 0.90, Georgia Bold 1.03 / 1.01, Impact 0.75 / 0.61, Tahoma 0.81 / 0.78, Tahoma Bold 0.95 / 0.89, Times New Roman 0.81 / 0.90, Times New Roman Bold 0.86 / 0.95, Trebuchet MS 0.88 / 0.77, Trebuchet MS Bold 0.93 / 0.81, Verdana 0.93 / 0.86, Verdana Bold 1.05 / 0.96
   - Carried by TextizoFX: Anton 0.60 / 0.46, Archivo Black 1.12 / 1.05, Bangers 0.76 / 0.57, Barlow 0.80 / 0.74, Barlow Bold 0.83 / 0.75, Bebas Neue 0.65 / 0.48, Fredoka 0.84 / 0.79, Fredoka Bold 0.86 / 0.78, Inter 0.86 / 0.83, Inter Bold 0.90 / 0.85, Kanit 0.68 / 0.59, Kanit Bold 0.72 / 0.61, Luckiest Guy 1.18 / 0.86, Montserrat 0.92 / 0.85, Montserrat Bold 0.96 / 0.87, Nunito 0.74 / 0.72, Nunito Bold 0.77 / 0.74, Open Sans 0.77 / 0.69, Open Sans Bold 0.83 / 0.72, Oswald 0.55 / 0.49, Oswald Bold 0.62 / 0.53, Permanent Marker 0.83 / 0.73, Poppins 0.77 / 0.64, Poppins Bold 0.81 / 0.68, Roboto 0.84 / 0.79, Roboto Bold 0.85 / 0.80, Rubik 0.86 / 0.79, Rubik Bold 0.94 / 0.84, Vazirmatn 0.63 / 0.60, Vazirmatn Bold 0.64 / 0.60
   - Courier New: every character is 0.53, with no factor
<!-- /widths -->
3. Multiply by 0.064 x Size.

Keep every line under about 0.85 of the frame width. For example, "PARTY TIME!" in Archivo Black is about 6.4 ems x 1.05 x 0.064 x 1.8 = 0.77, so Size 1.8 fits. Fit to Frame (on by default) shrinks a line that would still run out of the frame, but a look that fits by itself keeps its intended size. For long sentences, use Size 0.8 or less, or split the text into lines with `\n`.

**Height.** Lines step down by 0.114 x Size x `LineSpacing` of the frame height in 16:9 (0.064 in 1:1, 0.036 in 9:16), in every font. Fit to Frame counts that much for each line, with the room above and below the letters, and shrinks a text that takes more than 0.84 of the frame height: in 16:9, one line above Size 7.4, two lines above 3.7, three above 2.5.

**One big word or number in the exact middle.** The block counts the room above and below the letters, so in some fonts capitals and digits don't stand in its middle. In 16:9 they stand higher by this much of the frame height: Vazirmatn 0.009 x Size, Anton 0.007, Oswald 0.004. They stand lower: Courier New and Times New Roman 0.006, Archivo Black and Barlow 0.005, Arial, Bangers, Fredoka and Georgia 0.004. In the other fonts it is 0.003 or less. Move `Center`'s y the other way: a "3" in Anton at Size 13 (with Fit to Frame off) is in the middle with y = 0.5 - 0.007 x 13 = 0.409. At 0.5 its top is cut off.

**Fonts TextizoFX carries** (they work on every computer that has TextizoFX, Windows and Mac): <!-- fonts -->
Anton, Archivo Black, Bangers, Barlow, Bebas Neue, Fredoka, Inter, Kanit, Luckiest Guy, Montserrat, Nunito, Open Sans, Oswald, Permanent Marker, Poppins, Roboto, Rubik, Vazirmatn
<!-- /fonts -->

**Fonts that work on both Windows and Mac** besides those: Arial, Arial Black, Verdana, Tahoma, Trebuchet MS, Georgia, Times New Roman, Courier New, Impact and Comic Sans MS.

- If the user names another font, use it, and tell them it must be installed on every computer that opens the project.
- Bold looks: `"Montserrat"` + `"Bold"`, `"Archivo Black"` + `"Regular"`, `"Anton"`, `"Bebas Neue"` (all capitals), `"Bangers"` (comic), `"Luckiest Guy"` (playful).

**Other languages.** Write Arabic, Persian, Urdu, Hebrew, Chinese, Japanese or Korean text straight into `StyledText`, as the characters themselves. TextizoFX joins Arabic letters, runs Arabic and Hebrew right to left (Latin words and numbers inside them stay left to right), keeps vowel and accent marks on their letter, and treats each Chinese or Japanese character as a word. If the font has no letters for the language, TextizoFX draws them with an installed font that has them. `"Vazirmatn"` (carried) suits Arabic and Persian.

## 4. Animation rows

Each row's name is the page, then the row, then the field. For example, `In` + `opacity` + `Enable` gives `InopacityEnable`.

- Pages: `In` and `Out`.
- Rows, as written in names: `opacity`, `blur`, `center` (shown as "Position" in the Inspector), `size`, `tracking`, `rotation`, `explosion`.
- The switch (`...Enable`) is an input of the node. All other fields are lines in `TextizoStore` (section 2).

**Fields of a row:**

| Field | Meaning | Write it as |
|---|---|---|
| `Enable` | row on or off (in the node) | `1` or `0` |
| `Follower` | what moves separately | `0` letters, `1` words, `2` lines |
| `AnimationStart` | Start Frame, counted from the first frame of the clip (0) | whole number |
| `AnimationEnd` | End Frame. The **last** piece finishes exactly here | whole number, after the Start Frame |
| `Stagger` | Stagger % (section 5) | number, 0 or more |
| `StartValue` | value at the start. **In rows only** | see the table below |
| `EndValue` | value at the end | see the table below |
| `CurvePreset` | the ease (section 6) | its number: `5` out_cubic |
| `AnimOffset` | the row's Animation Offset: plays it that many frames later (earlier below 0) | `0` |

**Row defaults:** Animate `0` (letters), Start Frame 0 (Out rows: 100), End Frame 30 (Out rows: 130), Stagger % 10, Ease `0` (linear); the values' defaults are in the next table. A field at its default can be left out.

The examples also write `...CurvePresetID`, the ease's name in quotes (`"out_cubic"`). If you write it, it must name the same ease as `...CurvePreset`.

**What the values mean:**

| Row | Value | In default (Start to End) | Notes |
|---|---|---|---|
| `opacity` | 0 (invisible) to 1 | 0 to 1 | |
| `blur` | extra softness: 0.1 is about 11 px of blur at 1080p | 0.1 to 0 | Typical 0.08 to 0.15. Values above about 0.27 add nothing at 1080p. It also blurs outlines and shadows |
| `center` | **offset** from where the text sits, `x,y`. x is in frame widths and y in frame heights; +y is up | `0,0` to `0,0` | `IncenterStartValue\t0,-0.06` starts 6% of the frame height lower |
| `size` | scale around each piece's own centre: 1 is normal and 0 is gone | 0 to 1 | 1.1 to 1 gives a gentle settle; 0 to 1 is a pop |
| `tracking` | spreads letters (or words) apart: the step between neighbours, in frame widths | 0 to 0 | 0.05 to 0 gives letters that gather in |
| `rotation` | degrees around each piece's centre | 0 to 0 | -120 to 0 gives a spin in |
| `explosion` | distance each piece flies, in frame widths, along its own random direction. Each piece goes 0.45 to 1.25 times the value | 0 to 1 | For an entrance use 0.3 to 0.6 down to 0. To fly away on Out, use 1 to 1.5 and fade out with an Opacity row too |

**Out rows (the exit).** An Out row's `EndValue` is where that property ends up, in the same units as on the In page: `OutopacityEndValue` 0 fades out, `OutcenterEndValue` `0,0.1` rises 10% of the frame height, `OutsizeEndValue` 0 shrinks away. The exit always starts from wherever the In row ended, so the Out page has no Start Value: do **not** write `...StartValue` on Out rows.

**Out defaults:** Start Frame 100 and End Frame 130. The End Values are opacity 0, blur 0.1, size 0 and explosion 1; all others are 0.

**The Rotation rows turn in 3D too:** besides `InrotationStartValue` / `EndValue` (Z), the In row has `InrotationStartX`, `InrotationEndX`, `InrotationStartY`, `InrotationEndY` (degrees), and the Out row `OutrotationEndX` and `OutrotationEndY` (section 13 has them all).

**Tracking extra.** A Tracking row can have `Pivot`, what stays put while the pieces spread or close up: `0` left, `1` center (default), `2` right. For example the line `IntrackingPivot\t0` in `TextizoStore`.

**Page extras.**

- **Direction** (`InDirection`, `OutDirection`): the order the pieces go in: `0` reading order (default; right to left for Arabic and Hebrew), `1` left to right, `2` right to left.
- **Animation Offset** (`InAnimOffset`, `OutAnimOffset`): moves a whole page later (earlier below 0), in frames.

**Explosion extras.** An Explosion row that is on also uses:

| Field | Inspector | Use |
|---|---|---|
| `Damping` | Damping (0 to 8, default 2) | `0` follows the ease exactly. With 1 to 3 the pieces wait, then rush |
| `Speed` | Variance (0 to 1, default 0.35) | random speed per piece. `0.3` is lively |
| `RotationX`, `RotationY`, `Rotation` | Spin X/Y/Z (default 180, 180, 240) | **always write `0`**: explosion spin jumps when a piece lands or overshoots. Turn letters with the Rotation row instead |
| `Offset` | Pre-Roll (frames) | `0`. Above 0, the pieces are already in flight at the Start Frame |
| `Reverse` | Reverse | `0`. With 1, the last piece goes first |

## 5. Timing

Frames count from the clip's first frame (frame 0). A row fits completely between its Start Frame and End Frame: the first piece starts at the Start Frame, and the last piece lands exactly on the End Frame.

**Stagger %** says how far one piece is into its own move when the next one starts: 0 all pieces move together, 50 the next starts halfway, 100 one after another, above 100 gaps between pieces.

**Design with per-piece numbers.** Choose S, how many frames each piece moves, and D, how many frames apart the pieces start. N is the number of pieces in that row. Then:

```
End Frame = Start Frame + S + D x (N - 1)      (round to a whole frame)
Stagger % = 100 x D / S                        (use 0 when N is 1)
```

**Counting N:** letters are every character except spaces, tabs and line breaks (punctuation counts; accent and vowel marks don't, an Arabic lam + alef is one letter); words are pieces separated by spaces (each Chinese or Japanese character is a word); lines are lines that are not empty.

**Example.** For "HELLO" (N = 5) with each letter moving 8 frames, 2 frames apart: End Frame = 0 + 8 + 2 x 4 = 16, and Stagger % = 25.

**Frame rate.** Numbers in this guide assume 24 fps. At other rates, multiply every frame count, S and D included, by fps / 24: 1.25 at 30 fps, 2.5 at 60 fps.

**Clip length.** End the exit a few frames before the clip ends:

```
last frame      = seconds x fps - 1
Out End Frame   = last frame - about 5
Out Start Frame = Out End Frame - (S + D x (N - 1))
```

For example, a 5-second clip at 24 fps has frames 0 to 119, so the exit starts around 100 and ends around 112 to 116.

**Align to End** keeps the exit at the clip's end whatever its length: `OutAlignEnd = Input { Value = 1, },` moves the Out rows so their last piece lands `OutBeforeEnd` frames before the clip's last frame (0: on the last frame), keeping their lengths and gaps. Some of the ready looks use it. **Start At** (`InStartAt`, frames) makes every In row count from that frame.

**Stop at Frame** ends a page part way: `InStopEnable = Input { Value = 1, },` and `InStopFrame` (a frame from the clip's start). From there every piece keeps the look it has. The Out page has `OutStopEnable` and `OutStopFrame`.

**Words timed to speech or music (Sync to Speech, for the Fusion page).** With `InSyncEnable = Input { Value = 1, },` every word stays hidden until **Words Shown** (`InSyncWords`) reaches its number: 1 the first word, 2 the second, and so on through the whole text. Each word then plays the In rows by itself, starting on the frame it came in:

- The earliest In row's Start Frame lands on that frame; the other rows keep their distance from it. So give the In rows a short window for **one** word, starting at 0.
- A row by letters staggers the letters inside each word: use the longest word's letters as N in the formula above. A row by words or lines moves each word as one piece (N is 1).
- The Out rows keep the clip's own frames.
- **On its own frame a word looks as its In rows start it.** An Opacity row starts from 0: the word is still invisible there and readable a few frames later. That suits speech and is late for a beat. For words that must hit a beat, leave the Opacity row out and let Size, Blur or Position bring them in. Size goes by words, from about 1.15, or 1.5 for a word that stands alone: from more, a word touches its neighbour.
- **Keep Motion Blur off** (`MotionBlurEnable` 0). It mixes in the moment before the key, so each word would be half transparent on its own frame.

Words Shown needs **keys**: one on the frame each word is said, with the word's number, and a key 0 at frame 0. In a node file the keys are a second node, `WordsShown = BezierSpline { ... }`, beside `TextizoFX1`, and `InSyncWords` points to it: example 4 shows both. Rules:

- One key per word, in order, on whole frames counted from the clip's start (frame = seconds x fps). Every key has `Flags = { Linear = true, }`.
- As many keys as words: count them as above (section 5, "Counting N"), over all lines.
- With no keys, or `InSyncWords` left at 0, no word ever shows.
- **The Edit page takes no keys from a file:** after Load Look... the words stay hidden. There, turn Sync to Speech on and set the keys on Words Shown in the Inspector (the diamond beside it) at each word.
- For a whole song (several screens in one composition), and for keys set by a script, see section 16.

## 6. Eases

`CurvePreset` takes the ease's number:

| Number | Ease | Number | Ease | Number | Ease |
|---|---|---|---|---|---|
| 0 | linear | 11 | out_quint | 22 | in_back |
| 1 | in_quad | 12 | in_out_quint | 23 | out_back |
| 2 | out_quad | 13 | in_sine | 24 | in_out_back |
| 3 | in_out_quad | 14 | out_sine | 25 | in_elastic |
| 4 | in_cubic | 15 | in_out_sine | 26 | out_elastic |
| 5 | out_cubic | 16 | in_expo | 27 | in_out_elastic |
| 6 | in_out_cubic | 17 | out_expo | 28 | in_bounce |
| 7 | in_quart | 18 | in_out_expo | 29 | out_bounce |
| 8 | out_quart | 19 | in_circ | 30 | in_out_bounce |
| 9 | in_out_quart | 20 | out_circ | | |
| 10 | in_quint | 21 | in_out_circ | | |

| Use | Good eases |
|---|---|
| entrances: fast start, soft landing | `5` out_cubic, `8` out_quart, `17` out_expo |
| a little overshoot | `23` out_back |
| wobble | `26` out_elastic (pops, Size or Rotation) |
| drop and bounce | `29` out_bounce (a Position drop) |
| exits: slow start, fast end | `1` in_quad, `4` in_cubic, `22` in_back (winds up first) |
| fades | `15` in_out_sine, `2` out_quad |

## 7. Look: shading elements

Shading has **8 layers (elements)**. Element 1 is drawn on top and is the text fill; higher numbers are drawn behind it. Each element has an **Appearance**: `0` Normal (filled letters), `1` Outline, `2` Border Fill (a box behind each letter, word or line) or `3` Border Stroke (the outline of that box).

**The shown-element rule (important).** The Shading page shows one element at a time, element 1 at first, through its visible `ShadingProxy...` controls, and TextizoFX keeps that element in both places. So when you change element 1, write each changed field twice, as `ShadingProxy<Field>` in the node and as `ShadingElement1<Field>` in `TextizoStore`, with identical values. Elements 2 to 8 are written once, as `ShadingElement<N><Field>`.

The proxy's colours are colour inputs (one per channel); the elements' own are plain numbers:

| Field | `ShadingElement<N>...` | `ShadingProxy...` |
|---|---|---|
| colour | `Red`, `Green`, `Blue`, `Alpha` | `RedRed`, `RedGreen`, `RedBlue`, `RedAlpha` |
| gradient's last colour ("Color 2") | `EndRed`, `EndGreen`, `EndBlue`, `EndAlpha` | `EndRedRed`, `EndRedGreen`, `EndRedBlue`, `EndRedAlpha` |

For example, a yellow fill: in the node `ShadingProxyRedRed` 1, `ShadingProxyRedGreen` 0.86, `ShadingProxyRedBlue` 0, and in `TextizoStore` `ShadingElement1Red\t1`, `ShadingElement1Green\t0.86`, `ShadingElement1Blue\t0` (a value at its default can be left out: white is 1, 1, 1). A point is `{ x, y }` in the node and `x,y` in `TextizoStore`.

**Element fields:**

| Field | Meaning |
|---|---|
| `Enable` | 1 on, 0 off (elements 2 to 8 are off by default) |
| `Appearance` | 0 Normal, 1 Outline, 2 Border Fill, 3 Border Stroke |
| `Opacity` | 0 to 1 |
| `Thickness` | outline width in frame widths (0.004 is about 8 px at 1920 wide), centred on the letter edge. It does **not** follow Size: use about 0.00375 x Size for a bold sticker outline |
| `Offset` | `{ x, y }` shift: x in frame widths, y in frame heights, +y up. Hard shadow: about `{ 0.0025 x Size, -0.005 x Size }` |
| `SoftnessX`, `SoftnessY` | blur of this layer: 0.05 is about 5 px at 1080p. It stops growing at about 0.13; for a real glow use the Effects page's Glow |
| `BorderLevel` | the box is around each 0 letter, 1 word or 2 line |
| `BorderExtendX`, `BorderExtendY` | box padding on each side, in frame widths |
| `BorderRound` | box corner radius, in frame widths |
| `ColorMode` | 0 solid colour, 1 gradient |
| `GradientAngle` | gradient direction in degrees: 0 bottom to top, -90 left to right |
| `MappingLevel` | the gradient spans each 0 letter, 1 word, 2 line or 3 whole text |
| `MappingSize` | gradient length relative to that span (default 1.5; 1 reaches the edges) |
| `MappingAspect` | vertical stretch of the gradient (default 1) |
| `Gradient` | the gradient itself, as text (section 2) |

**Each element's own defaults:** opacity 1, thickness 0.02, offset `{ 0, 0 }`, softness 0, solid colour, Color 2 white; except element 1 (on, white), element 2 (an Outline, red, thickness 0.004), element 3 (black, softness 0.01) and element 4 (a Border Fill, blue, extend 0.02). Always give elements 2 to 8 their Appearance and colour.

**Recipes:**

- **Sticker:** element 1 a bright fill; element 2 Outline, black, thickness 0.00375 x Size; element 3 Normal, black, offset `{ 0.0025 x Size, -0.005 x Size }`, softness 0, opacity 0.85.
- **Soft shadow:** element 3 Normal, black, offset `{ 0.002 x Size, -0.004 x Size }`, softness 0.05, opacity 0.6.
- **Boxes need room.** Measure box sizes in **em = 0.064 x Size** (frame widths). Padding under about 0.2 em looks cramped, a round under about 0.15 em looks square.
- **Caption pill behind the line:** element 2 Border Fill, `BorderLevel` 2, extend about 0.6 em / 0.28 em, round 1 em or more; animate it with an In Size row by lines (0 to 1, out_back, S 12) and the words with Opacity and Position rows by words starting about 4 frames later.
- **Word chips** (one box per word): put 2 or 3 spaces between the words in the text, then extend about 0.3 em / 0.22 em and round 1 em. Animate by words.
- **Gradient fill (element 1):** `ColorMode` 1, `GradientAngle` -90, `MappingLevel` 3, `MappingSize` 1, the first and last colours as Color and Color 2, and the gradient on both, `ShadingProxyGradient = Input { Value = "0:1,0.24,0.55,1;1:0.2,0.4,1,1", },` in the node and `ShadingElement1Gradient\t=0:1,0.24,0.55,1;1:0.2,0.4,1,1` in `TextizoStore`.

**Boxes follow** only the rows animated at their own level or above: a word box follows `words` and `lines` rows, a line box `lines` rows. If letters animate inside word boxes, add an Opacity row by words.

## 8. Motion blur

| Name | Use |
|---|---|
| `MotionBlurEnable` | `1` for fast, big moves (pops, drops, spins). `0` for calm fades and for words timed to speech or music (section 5) |
| `MotionBlurShutterAngle` | `180` |
| `MotionBlurSamples` | Quality, 1 to 10. Use `2` |
| `MotionBlurBias` | `0` |
| `MotionBlurSampleSpread` | `1` |

Write these names in full. `MotionBlur` and `ShutterAngle` alone are Fusion's own, which every node has on its Settings tab: that blur draws the whole node a few times over, and a fast word shows as separate copies.

## 9. TextizoFX's own controls

**Effects** (the Effects page). Each effect has a switch in the node, `Fx<Effect>On`, and its own settings in `TextizoStore` (section 13 lists them all, by section):

| Effect | Switch | What it does |
|---|---|---|
| Glow | `FxGlowOn` | a soft glow round the text, in its own colours (`FxGlowTextColors` 1) or one colour (`FxGlowTextColors` 0 and `FxGlowColor`, red, green and blue in one line: `FxGlowColor\t1,0.53,0`); `FxGlowAmount` (1), `FxGlowSize` (1) |
| Fire | `FxFireOn` | flames rising from the letters |
| Frost | `FxFrostOn` | an icy crust and cold mist |
| Smoke | `FxSmokeOn` | smoke drifting off the letters |
| Electric | `FxElectricOn` | crackling arcs along the letters |
| Light Rays | `FxRaysOn` | rays of light streaming from the text |
| Shine | `FxShineOn` | a white light sweep across the letters. It turns small words white as it passes: give those a lower `FxShineAmount` (0.5) and a colour near their own (`FxShineColor`) |
| Sparkles | `FxSparkleOn` | sparkles round the text |
| Glitch | `FxGlitchOn` | digital glitch slices and colour splits |
| Dust | `FxDustOn` | dust drifting round the text |

An effect's `Fx<Effect>Letters` stays `0` (All Letters). Effects cost render time: one or two per look.

**Float** (`FxFloatOn`): a gentle drift of the letters, words, lines or whole text (`FxFloatPieces` 0 to 3) in a style (`FxFloatStyle`: 0 Random, 1 Wave Left to Right, 2 Wave Right to Left, 3 Wave from the Middle, 4 Together), `FxFloatAmount` (1) and `FxFloatSpeed` (1: a swing about every 3 seconds). Use it for calm, living holds.

**The 3D turn:** `RotationX` and `RotationY` on the Text page (section 3) and the Rotation rows' X and Y (section 4), seen in perspective.

**Overlap rows** (`Ov1` to `Ov4`, on the In page): extra animations at their own frames, over the In and Out rows (Size and Opacity multiply them, Position, Rotation, Blur and Tracking add to them). Each has its switch in the node, `Ov<n>On`, and in `TextizoStore` `Ov<n>Prop` (0 Size, 1 Position, 2 Rotation, 3 Opacity, 4 Blur, 5 Tracking), `Ov<n>Animate` (0 letters, 1 words, 2 lines), `Ov<n>Start`, `Ov<n>End` (frames), `Ov<n>Stagger`, `Ov<n>Ease` (the ease's number, section 6) and the property's From and To (`Ov<n>SizeFrom`, `Ov<n>SizeTo`, `Ov<n>PositionFrom` ...). For example a pulse in the middle of a hold: `Ov1Prop` 0, `Ov1Start` 48, `Ov1End` 60, `Ov1SizeFrom` 1, `Ov1SizeTo` 1.12, `Ov1Ease` 26.

**Fit to Frame** (`FitToFrame`, on by default) shrinks text that would run out of the frame. Leave it on, with two exceptions where it needs 0:

- **Size is animated or follows a camera** (section 16). The text stops growing once a line is about 0.87 of the frame wide, whatever Size says.
- **One letter or digit should fill the frame.** It fits the line's height, with the room above and below the letters, so a single digit stops at about half the frame's height.

## 10. What looks good

These are the house style the ready looks follow.

**Fast and crisp.** Entrances about 15 to 26 frames in total at 24 fps; 1.5 to 2 frames between letters; each letter moves for 6 to 14 frames; exits 12 to 16 frames.

**Move only during In and Out.** The hold in between stays still (or floats gently with Float), with no slow slides or constant zooms.

**Short moves:** position offsets of 0.04 to 0.12 of the frame height; size 1.1 to 1 for a settle, or 0 to 1 for a pop; rotation 15 to 30 degrees for a tilt, 120 to 360 for a spin.

**Premium reveals.** Opacity 0 to 1, blur 0.1 to 0.12 down to 0, and a small rise or settle. White Montserrat or Inter Bold with `Tracking` -0.003 gives an Apple-like look.

**Fun.** The sticker look (a bright fill, a black outline and a hard shadow) with out_elastic or out_back pops, the Rotation row and motion blur on. Fun pops can use up to 6 rows per page; clean looks need 3 or 4.

**Calm and elegant** (weddings, documentaries, luxury): roughly double the timings, soft eases (in_out_sine, out_cubic), no overshoot, small moves (0.03 to 0.04), motion blur off, a warm colour.

**Avoid:** long sideways slides; linear moves on positions; more than about 6 rows per page; text bigger than the frame; more than two effects.

**Ideas** (S and D per letter or per word):

| Look | In rows | Out rows |
|---|---|---|
| Blur reveal | opacity 0 to 1 (S 10, in_out_sine); blur 0.12 to 0 (S 14, out_cubic); size 1.1 to 1 (S 13, out_quart). D 2 | opacity to 0 (in_out_sine), blur to 0.12 and size to 0.95 (in_quad); S 5, D 1.2 |
| Rise | as Blur reveal, plus position `{ 0, -0.05 }` to `{ 0, 0 }` (S 14, out_quart) | position to `{ 0, 0.04 }`, opacity to 0 (S 6, D 1.2, in_quad) |
| Drop and bounce | opacity 0 to 1 (S 4); position `{ 0, 0.45 }` to `{ 0, 0 }` (S 12, out_bounce); rotation -25 to 0 (S 14, out_elastic) | position to `{ 0, 0.7 }`, rotation to 120, opacity to 0 (S 7, in_back) |
| Zoom slam | opacity (S 4); blur 0.2 to 0 (S 9); size 4 to 1 (S 10, out_back); rotation 25 to 0 (S 10, out_back) | size to 3.5, blur to 0.2, opacity to 0 (S 8, in_cubic) |
| Word lift | by words: opacity, blur 0.1 to 0, position `{ 0, -0.06 }` to `{ 0, 0 }` (S 14, D 4) | by words: opacity to 0, position to `{ 0, 0.05 }` (S 8, D 2) |
| Neon | letters: opacity (S 2, out_quad), blur 0.2 to 0 (S 7, out_cubic), size 1.35 to 1 (S 9, out_cubic), D 2; a near-white fill and Glow in a neon colour | opacity to 0 and blur to 0.2 (S 5, D 1, in_quad) |
| Caption pill | size by lines 0 to 1 (S 12, out_back); opacity by words (start 4, S 5, D 4); position by words `{ 0, -0.02 }` to `{ 0, 0 }` (start 4, S 10, D 4, out_cubic); a pill on element 2 (section 7) | size and opacity by lines to 0 (S 9, in_back / in_quad) |

## 11. Examples

These are complete looks, written short (only what differs from TextizoFX's defaults).

**Example 1: a clean reveal (`TextizoFX-01A`).** White Montserrat Bold. Each letter fades in, comes into focus and settles from 110% size, 2 frames after the one before; the text holds, then blurs away from frame 100.

<!-- example1 -->
```lua
{
	Tools = ordered() {
		TextizoFX1 = ofx.com.clipizo.textizofx {
			Inputs = {
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "Welcome", },
				Font = Input { Value = "Montserrat", },
				Style = Input { Value = "Bold", },
				Size = Input { Value = 2.6, },
				Tracking = Input { Value = -0.003, },
				InopacityEnable = Input { Value = 1, },
				InblurEnable = Input { Value = 1, },
				InsizeEnable = Input { Value = 1, },
				OutopacityEnable = Input { Value = 1, },
				OutblurEnable = Input { Value = 1, },
				OutsizeEnable = Input { Value = 1, },
				TextizoStore = Input { Value = "InopacityAnimationEnd\t22\nInopacityStagger\t20\nInopacityCurvePreset\t15\nInopacityCurvePresetID\t=in_out_sine\nInblurAnimationEnd\t26\nInblurStagger\t14.3\nInblurStartValue\t0.12\nInblurCurvePreset\t5\nInblurCurvePresetID\t=out_cubic\nInsizeAnimationEnd\t25\nInsizeStagger\t15.4\nInsizeStartValue\t1.1\nInsizeCurvePreset\t8\nInsizeCurvePresetID\t=out_quart\nOutopacityAnimationEnd\t112\nOutopacityStagger\t24\nOutopacityCurvePreset\t15\nOutopacityCurvePresetID\t=in_out_sine\nOutblurAnimationEnd\t112\nOutblurStagger\t24\nOutblurEndValue\t0.12\nOutblurCurvePreset\t1\nOutblurCurvePresetID\t=in_quad\nOutsizeAnimationEnd\t112\nOutsizeStagger\t24\nOutsizeEndValue\t0.95\nOutsizeCurvePreset\t1\nOutsizeCurvePresetID\t=in_quad\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 0, 0 } },
		},
	},
	ActiveTool = "TextizoFX1"
}
```
<!-- /example1 -->

**Example 2: a sticker pop (`TextizoFX-02A`).** Yellow Archivo Black with a black outline (element 2) and a hard shadow (element 3). The letters pop in from size 0 with an elastic bounce, rise into place and spin in from -120 degrees, with motion blur on. From frame 100 they spin up and away.

<!-- example2 -->
```lua
{
	Tools = ordered() {
		TextizoFX1 = ofx.com.clipizo.textizofx {
			Inputs = {
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "PARTY TIME!", },
				Font = Input { Value = "Archivo Black", },
				Style = Input { Value = "Regular", },
				Size = Input { Value = 1.8, },
				ShadingProxyRedGreen = Input { Value = 0.8392, },
				ShadingProxyRedBlue = Input { Value = 0.0392, },
				InopacityEnable = Input { Value = 1, },
				IncenterEnable = Input { Value = 1, },
				InsizeEnable = Input { Value = 1, },
				InrotationEnable = Input { Value = 1, },
				OutcenterEnable = Input { Value = 1, },
				OutsizeEnable = Input { Value = 1, },
				OutrotationEnable = Input { Value = 1, },
				MotionBlurEnable = Input { Value = 1, },
				TextizoStore = Input { Value = "ShadingElement1Green\t0.8392\nShadingElement1Blue\t0.0392\nShadingElement2Enable\t1\nShadingElement2Thickness\t0.00675\nShadingElement2Red\t0\nShadingElement3Enable\t1\nShadingElement3Opacity\t0.85\nShadingElement3Offset\t0.0045,-0.009\nShadingElement3SoftnessX\t0\nShadingElement3SoftnessY\t0\nInopacityAnimationEnd\t18\nInopacityStagger\t37.5\nInopacityCurvePreset\t2\nInopacityCurvePresetID\t=out_quad\nIncenterAnimationEnd\t26\nIncenterStagger\t12.5\nIncenterStartValue\t0,-0.12\nIncenterCurvePreset\t23\nIncenterCurvePresetID\t=out_back\nInsizeAnimationEnd\t28\nInsizeStagger\t10.7\nInsizeCurvePreset\t26\nInsizeCurvePresetID\t=out_elastic\nInrotationAnimationEnd\t26\nInrotationStagger\t12.5\nInrotationStartValue\t-120\nInrotationCurvePreset\t23\nInrotationCurvePresetID\t=out_back\nOutcenterAnimationEnd\t115\nOutcenterStagger\t16.7\nOutcenterEndValue\t0,0.1\nOutcenterCurvePreset\t22\nOutcenterCurvePresetID\t=in_back\nOutsizeAnimationEnd\t115\nOutsizeStagger\t16.7\nOutsizeCurvePreset\t22\nOutsizeCurvePresetID\t=in_back\nOutrotationAnimationEnd\t115\nOutrotationStagger\t16.7\nOutrotationEndValue\t180\nOutrotationCurvePreset\t22\nOutrotationCurvePresetID\t=in_back\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 0, 0 } },
		},
	},
	ActiveTool = "TextizoFX1"
}
```
<!-- /example2 -->

**Example 3: neon with Glow (`TextizoFX-03A`).** Near-white letters flick on out of a blur, each settling from 135% size, with a cyan Glow (the Effects page) around the text. From frame 100 they blur away.

<!-- example3 -->
```lua
{
	Tools = ordered() {
		TextizoFX1 = ofx.com.clipizo.textizofx {
			Inputs = {
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "NEON NIGHTS", },
				Font = Input { Value = "Archivo Black", },
				Style = Input { Value = "Regular", },
				Size = Input { Value = 1.6, },
				ShadingProxyRedRed = Input { Value = 0.9137, },
				InopacityEnable = Input { Value = 1, },
				InblurEnable = Input { Value = 1, },
				InsizeEnable = Input { Value = 1, },
				OutopacityEnable = Input { Value = 1, },
				OutblurEnable = Input { Value = 1, },
				FxGlowOn = Input { Value = 1, },
				TextizoStore = Input { Value = "ShadingElement1Red\t0.9137\nInopacityAnimationEnd\t20\nInopacityStagger\t100\nInopacityCurvePreset\t2\nInopacityCurvePresetID\t=out_quad\nInblurAnimationEnd\t25\nInblurStagger\t28.6\nInblurStartValue\t0.2\nInblurCurvePreset\t5\nInblurCurvePresetID\t=out_cubic\nInsizeAnimationEnd\t27\nInsizeStagger\t22.2\nInsizeStartValue\t1.35\nInsizeCurvePreset\t5\nInsizeCurvePresetID\t=out_cubic\nOutopacityAnimationEnd\t114\nOutopacityStagger\t20\nOutopacityCurvePreset\t1\nOutopacityCurvePresetID\t=in_quad\nOutblurAnimationEnd\t114\nOutblurStagger\t20\nOutblurEndValue\t0.2\nOutblurCurvePreset\t1\nOutblurCurvePresetID\t=in_quad\nFxGlowAmount\t1.2\nFxGlowTextColors\t0\nFxGlowColor\t0,0.898,1\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 0, 0 } },
		},
	},
	ActiveTool = "TextizoFX1"
}
```
<!-- /example3 -->

**Example 4: words timed to speech (`TextizoFX-04A`), for the Fusion page.** Six words come in on frames 10, 22, 34, 50, 60 and 70; each rises into place, its letters one frame apart. `WordsShown` holds the keys (section 5).

<!-- example4 -->
```lua
{
	Tools = ordered() {
		TextizoFX1 = ofx.com.clipizo.textizofx {
			Inputs = {
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "Say every word\nright on time", },
				Font = Input { Value = "Montserrat", },
				Style = Input { Value = "Bold", },
				Size = Input { Value = 1.6, },
				InSyncEnable = Input { Value = 1, },
				InSyncWords = Input { SourceOp = "WordsShown", Source = "Value", },
				InopacityEnable = Input { Value = 1, },
				IncenterEnable = Input { Value = 1, },
				TextizoStore = Input { Value = "InopacityAnimationEnd\t8\nInopacityStagger\t25\nInopacityCurvePreset\t2\nInopacityCurvePresetID\t=out_quad\nIncenterAnimationEnd\t12\nIncenterStagger\t12.5\nIncenterStartValue\t0,-0.05\nIncenterCurvePreset\t23\nIncenterCurvePresetID\t=out_back\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 0, 0 } },
		},
		WordsShown = BezierSpline {
			KeyFrames = {
				[0] = { 0, Flags = { Linear = true, }, },
				[10] = { 1, Flags = { Linear = true, }, },
				[22] = { 2, Flags = { Linear = true, }, },
				[34] = { 3, Flags = { Linear = true, }, },
				[50] = { 4, Flags = { Linear = true, }, },
				[60] = { 5, Flags = { Linear = true, }, },
				[70] = { 6, Flags = { Linear = true, }, },
			},
		},
	},
	ActiveTool = "TextizoFX1"
}
```
<!-- /example4 -->

## 12. The ready looks

TextizoFX's Look menu has these looks (the kit's `presets/` folder holds each as a complete node):

<!-- looks -->
| Look | Look menu | Sample text | What it is |
|---|---|---|---|
| Textizo-01A | 1 | "I LOVE NICARAGUA" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_back), size by letters (out_elastic), tracking by letters (out_back), rotation by letters (out_back); out: opacity by letters (in_cubic), blur by letters (in_quad), position by letters (in_back), size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Textizo-01B | 2 | "FIESTA TIME!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_back), size by letters (out_elastic), tracking by letters (out_back), rotation by letters (out_back); out: opacity by letters (in_cubic), blur by letters (in_quad), position by letters (in_back), size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Textizo-01C | 3 | "LET'S GO!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_back), size by letters (out_elastic), tracking by letters (out_back), rotation by letters (out_back); out: opacity by letters (in_cubic), blur by letters (in_quad), position by letters (in_back), size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Textizo-02A | 4 | "NEON NIGHTS" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), size by letters (out_cubic); out: opacity by letters (in_quad), blur by letters (in_quad); shading: normal, outline |
| Textizo-03A | 5 | "BIG NEWS TODAY" | Impact Regular; in: opacity by words (out_quad), blur by words (out_cubic), size by words (out_back); out: opacity by words (in_quad), blur by words (in_quad), size by words (in_cubic); shading: outline, normal; motion blur |
| Textizo-04A | 6 | "SYSTEM ERROR" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), explosion by letters (out_expo); out: opacity by letters (in_quad), blur by letters (in_quad), explosion by letters (in_expo); shading: normal, normal |
| Textizo-05A | 7 | "SPIN IT!" | Arial Black Regular; in: opacity by letters (out_quad), size by letters (out_back), rotation by letters (out_back); out: size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Textizo-06A | 8 | "SALE" | Arial Black Regular; in: opacity by lines (out_quad), blur by lines (out_cubic), size by lines (out_back); out: opacity by lines (in_quad), size by lines (in_back); shading: border_fill, border_fill; motion blur |
| Textizo-07A | 9 | "Happy Anniversary" | Georgia Regular; in: opacity by letters (in_out_sine), blur by letters (out_cubic), position by letters (out_cubic); out: opacity by letters (in_out_sine), blur by letters (in_quad), position by letters (in_quad); shading: normal |
| Textizo-08A | 10 | "PARTY TIME" | Arial Black Regular; in: opacity by letters (out_quad), position by letters (out_elastic), size by letters (out_back); out: opacity by letters (in_cubic), position by letters (in_back); shading: outline, normal; gradient fill; motion blur |
| Textizo-09A | 11 | "Loading story..." | Courier New Bold; in: opacity by letters (linear), blur by letters (out_quad); out: opacity by letters (in_quad); shading: normal |
| Textizo-10A | 12 | "YOU GOT THIS" | Arial Black Regular; in: opacity by words (out_quad), position by words (out_bounce), rotation by words (out_elastic); out: opacity by words (in_cubic), position by words (in_back); shading: outline, normal; motion blur |
| Apple Drop | 13 | "Textizo" | Arial Bold; in: opacity by letters (in_out_sine), blur by letters (out_cubic), position by letters (out_quart); out: opacity by letters (in_out_sine), blur by letters (in_quad), position by letters (in_quart) |
| Apple Line Rise | 14 | "Simply / beautiful." | Arial Bold; in: opacity by lines (in_out_sine), blur by lines (out_cubic), position by lines (out_quart); out: opacity by lines (in_out_sine), blur by lines (in_quad), position by lines (in_quart) |
| Apple Reveal | 15 | "Textizo" | Arial Bold; in: opacity by letters (in_out_sine), blur by letters (out_cubic), size by letters (out_quart); out: opacity by letters (in_out_sine), blur by letters (in_quad), size by letters (in_quad) |
| Apple Rise | 16 | "Textizo" | Arial Bold; in: opacity by letters (in_out_sine), blur by letters (out_cubic), position by letters (out_quart); out: opacity by letters (in_out_sine), blur by letters (in_quad), position by letters (in_quart) |
| Apple Word Lift | 17 | "Designed to move" | Arial Bold; in: opacity by words (in_out_sine), blur by words (out_cubic), position by words (out_quart), size by words (out_quart); out: opacity by words (in_out_sine), blur by words (in_quad), position by words (in_quart) |
| Bounce Drop | 18 | "BOUNCE!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_bounce), rotation by letters (out_elastic); out: opacity by letters (in_cubic), blur by letters (in_quad), position by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Jelly Wave | 19 | "JELLY!" | Arial Black Regular; in: opacity by letters (out_quad), position by letters (out_elastic), size by letters (out_elastic), rotation by letters (out_elastic); out: opacity by letters (in_cubic), position by letters (in_quad), rotation by letters (in_quad); shading: outline, normal; motion blur |
| Party Pop | 20 | "TEXTIZO!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_back), size by letters (out_elastic), tracking by letters (out_back), rotation by letters (out_back); out: opacity by letters (in_cubic), blur by letters (in_quad), position by letters (in_back), size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Scatter Spin | 21 | "WHOOSH!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), size by letters (out_back), rotation by letters (out_cubic), explosion by letters (out_back); out: opacity by letters (in_quad), blur by letters (in_quad), rotation by letters (in_cubic), explosion by letters (in_cubic); shading: outline, normal; motion blur |
| Zoom Slam | 22 | "BOOM!" | Arial Black Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), size by letters (out_back), rotation by letters (out_back); out: opacity by letters (in_quad), blur by letters (in_quad), size by letters (in_cubic); shading: outline, normal; motion blur |
| Textizo-11A | 23 | "NEW VIDEO" | Poppins Bold; in: opacity by words (out_quad), blur by words (out_cubic), position by words (out_back), size by lines (out_back); out: opacity by lines (in_quad), size by lines (in_back); shading: border_fill, border_fill; motion blur |
| Textizo-12A | 24 | "BREAKING NEWS" | Anton Regular; in: opacity by letters (out_quad), blur by letters (out_cubic), position by letters (out_back), size by lines (out_back); out: opacity by letters (in_quad), blur by letters (in_quad), position by letters (in_back), size by lines (in_back); shading: border_fill, border_fill; motion blur |
| Textizo-13A | 25 | "BOOM!" | Bangers Regular; in: opacity by letters (out_quad), size by letters (out_elastic), rotation by letters (out_back); out: size by letters (in_back), rotation by letters (in_back); shading: outline, normal; motion blur |
| Textizo-14A | 26 | "LEGENDARY" | Montserrat ExtraBold; in: opacity by letters (out_quad), blur by letters (out_cubic), size by letters (out_cubic); out: opacity by letters (in_quad), blur by letters (in_quad), size by letters (in_cubic); shading: outline, normal; gradient fill |
| Textizo-15A | 27 | "Summer Vibes" | Fredoka Bold; in: opacity by letters (out_quad), position by letters (out_back), size by letters (out_back); out: opacity by letters (in_cubic), position by letters (in_back); shading: normal; gradient fill; motion blur |
| Textizo-16A | 28 | "RETRO" | Archivo Black Regular; in: opacity by letters (out_quad), position by letters (out_back); out: opacity by letters (in_cubic), position by letters (in_back); shading: normal, normal, normal; motion blur |
| Textizo-17A | 29 | "hello there!" | Permanent Marker Regular; in: opacity by letters (linear), size by letters (out_back); out: opacity by letters (in_quad), size by letters (in_quad); shading: normal |
| Textizo-18A | 30 | "Jane Cooper  \|  Director" | Inter SemiBold; in: opacity by lines (out_quad), blur by words (out_cubic), size by lines (out_cubic); out: opacity by lines (in_quad), blur by lines (in_quad); shading: border_fill |
| Textizo-19A | 31 | "$1,000,000" | Kanit Black; in: opacity by letters (out_quad), blur by letters (out_cubic), size by letters (out_cubic); out: opacity by letters (in_quad), size by letters (in_back); shading: outline, normal; gradient fill; motion blur |
| Textizo-20A | 32 | "COMING SOON" | Bebas Neue Regular; in: opacity by lines (out_quad), blur by lines (out_cubic), tracking by letters (out_cubic); out: opacity by lines (in_quad), blur by lines (in_quad); shading: normal |
<!-- /looks -->

## 13. Every control

Every value a look can set. "Goes in" says where it is written (section 2): `node`, an input of its own, or `store`, a line in `TextizoStore`. Menus list their numbers. Controls that repeat are listed once, after the pages: those of the Shading elements (`ShadingElement<N>...`; the Shading page shows one element at a time through its `ShadingProxy...` controls, section 7), the animation rows (`<page><row>...`) and the Overlap rows (`Ov<n>...`).

<!-- controls -->
### Text page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `StateVersion` | node | State Version |  | 12 |  |
| `TextEdited` | node | Text Edited |  | 0 |  |
| `InEnable` | node | Enable |  | 1 |  |
| `StyledText` | node | Text | Text | "" |  |
| `Font` | node | Font |  | "Arial" |  |
| `Style` | node | Style |  | "Regular" |  |
| `Center` | node | Center | Font and Layout | { 0.5, 0.5 } |  |
| `Size` | node | Size | Font and Layout | 1 | 0.0001 to 50 |
| `Tracking` | node | Tracking | Font and Layout | 0 |  |
| `LineSpacing` | node | Line Spacing | Font and Layout | 1 |  |
| `Alignment` | node | Alignment | Font and Layout | 1 | 0 Left, 1 Center, 2 Right |
| `VerticalAnchor` | node | Vertical Anchor |  | 1 | 0 Top, 1 Center, 2 Baseline, 3 Bottom |
| `RotationX` | node | Rotation X | Font and Layout | 0 |  |
| `RotationY` | node | Rotation Y | Font and Layout | 0 |  |
| `Rotation` | node | Rotation Z | Font and Layout | 0 |  |
| `RedRed` | node | Color (Red) | Font and Layout | 1 |  |
| `RedGreen` | node | Color (Green) | Font and Layout | 1 |  |
| `RedBlue` | node | Color (Blue) | Font and Layout | 1 |  |
| `RedAlpha` | node | Color (Alpha) | Font and Layout | 1 |  |
| `FitToFrame` | node | Fit to Frame | Font and Layout | 1 |  |
| `Kashida` | node | Kashida | Font and Layout | 0 | 0 Even, 1 Natural |
| `TextCase` | node | Case | Font and Layout | 0 | 0 As Typed, 1 All Caps, 2 Lowercase, 3 Small Caps, 4 All Small Caps |

### Shading page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `ShadingActiveElement` | node | Element |  | 0 (element_1) | 0 element_1, 1 element_2, 2 element_3, 3 element_4, 4 element_5, 5 element_6, 6 element_7, 7 element_8 |
| `ShadingProxyEnable` | node | Enabled |  | 1 |  |
| `ShadingProxyLetters` | node | Letters |  | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `ShadingProxyAppearance` | node | Appearance |  | 0 | 0 Normal, 1 Outline, 2 Border Fill, 3 Border Stroke |
| `ShadingProxyOpacity` | node | Opacity |  | 1 |  |
| `ShadingProxyThickness` | node | Thickness |  | 0.02 |  |
| `ShadingProxyJoinStyle` | node | Join Style |  | 1 | 0 Sharp, 1 Round, 2 Bevel |
| `ShadingProxyLineStyle` | node | Line Style |  | 0 | 0 Solid, 1 Dash, 2 Dot, 3 Dash Dot, 4 Dash Dot Dot |
| `ShadingProxyOffset` | node | Offset |  | { 0, 0 } |  |
| `ShadingProxySoftnessX` | node | Softness X |  | 0 |  |
| `ShadingProxySoftnessY` | node | Softness Y |  | 0 |  |
| `ShadingProxyBorderLevel` | node | Border |  | 0 | 0 Letter, 1 Word, 2 Line |
| `ShadingProxyBorderExtendX` | node | Extend X |  | 0 |  |
| `ShadingProxyBorderExtendY` | node | Extend Y |  | 0 |  |
| `ShadingProxyBorderRound` | node | Round |  | 0 |  |
| `ShadingProxyColorMode` | node | Fill |  | 0 | 0 Solid, 1 Gradient |
| `ShadingProxyGradient` | node | Gradient |  | None |  |
| `ShadingProxyGradientAngle` | node | Angle |  | 0 |  |
| `ShadingProxyMappingSize` | node | Scale |  | 1.5 |  |
| `ShadingProxyMappingAspect` | node | Aspect |  | 1 |  |
| `ShadingProxyMappingLevel` | node | Span |  | 0 | 0 Letter, 1 Word, 2 Line, 3 Text |
| `ShadingProxyGradientStart` | node | Gradient Start |  | { 0.25, 0.5 } |  |
| `ShadingProxyGradientEnd` | node | Gradient End |  | { 0.75, 0.5 } |  |
| `ShadingProxyRedRed` | node | Color (Red) |  | 1 |  |
| `ShadingProxyRedGreen` | node | Color (Green) |  | 1 |  |
| `ShadingProxyRedBlue` | node | Color (Blue) |  | 1 |  |
| `ShadingProxyRedAlpha` | node | Color (Alpha) |  | 1 |  |
| `ShadingProxyEndRedRed` | node | Color 2 (Red) |  | 1 |  |
| `ShadingProxyEndRedGreen` | node | Color 2 (Green) |  | 1 |  |
| `ShadingProxyEndRedBlue` | node | Color 2 (Blue) |  | 1 |  |
| `ShadingProxyEndRedAlpha` | node | Color 2 (Alpha) |  | 1 |  |

### In page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `InFollower` | store | Follower (Legacy Hidden) |  | 0 (letters) | 0 letters, 1 words, 2 lines |
| `InDelay` | store | Follower Delay (Legacy Hidden) |  | 0 |  |
| `InAnimationStart` | store | Animation Start |  | 0 | up to 100000 |
| `InDirection` | node | Direction |  | 0 (reading) | 0 reading, 1 ltr, 2 rtl |
| `InSyncEnable` | node | Sync to Speech |  | 0 |  |
| `InSyncWords` | node | Words Shown |  | 0 | from 0 |
| `InStopEnable` | node | Stop at Frame |  | 0 |  |
| `InStopFrame` | node | Stop Frame |  | 10 | up to 100000 |
| `InStartAt` | node | Start At |  | 0 | up to 100000 |
| `InAnimOffset` | node | Animation Offset |  | 0 |  |

### Out page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `OutFollower` | store | Follower (Legacy Hidden) |  | 0 (letters) | 0 letters, 1 words, 2 lines |
| `OutDelay` | store | Follower Delay (Legacy Hidden) |  | 0 |  |
| `OutStartMode` | store | Align (Legacy) |  | 0 (before_end) | 0 before_end, 1 frame_number |
| `OutAnimationStart` | store | Animation Start |  | 0 | up to 100000 |
| `OutDirection` | node | Direction |  | 0 (reading) | 0 reading, 1 ltr, 2 rtl |
| `OutStopEnable` | node | Stop at Frame |  | 0 |  |
| `OutStopFrame` | node | Stop Frame |  | 10 | up to 100000 |
| `OutAlignEnd` | node | Align to End |  | 0 |  |
| `OutEndAt` | node | End At |  | 0 | up to 100000 |
| `OutBeforeEnd` | node | Before End |  | 0 | up to 100000 |
| `OutAnimOffset` | node | Animation Offset |  | 0 |  |

### Motion Blur page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `MotionBlurEnable` | node | Motion Blur |  | 0 |  |
| `MotionBlurShutterAngle` | node | Shutter |  | 180 |  |
| `MotionBlurSamples` | node | Quality |  | 2 | 1 to 10 |
| `MotionBlurBias` | node | Bias |  | 0 |  |
| `MotionBlurSampleSpread` | node | Spread |  | 1 | 0 to 1 |

### Effects page

| Name | Goes in | Label | Section | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `FxFloatOn` | node | Float | Float | 0 |  |
| `FxFloatLetters` | store | Letters | Float | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxFloatPieces` | store | Float By | Float | 0 | 0 Letters, 1 Words, 2 Lines, 3 Whole Text |
| `FxFloatStyle` | store | Float Style | Float | 0 | 0 Random, 1 Wave Left to Right, 2 Wave Right to Left, 3 Wave from the Middle, 4 Together |
| `FxFloatAmount` | store | Float Amount | Float | 1 | from 0 |
| `FxFloatRotation` | store | Float Rotation | Float | 1 | from 0 |
| `FxFloatSpeed` | store | Float Speed | Float | 1 | from 0 |
| `FxFloatX` | store | Float X | Float | 4 | from 0 |
| `FxFloatY` | store | Float Y | Float | 9 | from 0 |
| `FxFloatSize` | store | Float Size | Float | 2 | from 0 |
| `FxFloatAngle` | store | Float Angle | Float | 3 | from 0 |
| `FxFloatWave` | store | Wave Length | Float | 6 | from 0 |
| `FxFloatPace` | store | Pace Variation | Float | 1 | from 0 |
| `FxFloatRipple` | store | Ripple | Float | 0.35 | from 0 |
| `FxFloatEaseIn` | store | Ease In (seconds) | Float | 0 | from 0 |
| `FxFloatSeed` | store | Float Seed | Float | 0 | from 0 |
| `FxShakeOn` | node | Shake | Shake | 0 |  |
| `FxShakeLetters` | store | Letters | Shake | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxShakePieces` | store | Shake By | Shake | 3 | 0 Letters, 1 Words, 2 Lines, 3 Whole Text |
| `FxShakeAmount` | store | Shake Amount | Shake | 6 | from 0 |
| `FxShakeRotation` | store | Shake Rotation | Shake | 3 | from 0 |
| `FxShakeSpeed` | store | Shake Speed | Shake | 12 | from 0 |
| `FxShakeSmooth` | store | Smoothness | Shake | 0.5 | from 0 |
| `FxShakeSeed` | store | Shake Seed | Shake | 0 | from 0 |
| `FxDripOn` | node | Drip | Drip | 0 |  |
| `FxDripLetters` | store | Letters | Drip | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxDripAmount` | store | Drips | Drip | 1 | from 0 |
| `FxDripLength` | store | Drip Length | Drip | 80 | from 0 |
| `FxDripWidth` | store | Drip Width | Drip | 1 | from 0 |
| `FxDripVariation` | store | Length Variation | Drip | 0.6 | from 0 |
| `FxDripSpeed` | store | Drip Speed | Drip | 1 | from 0 |
| `FxDripStart` | store | Drip Start (seconds) | Drip | 0 | from 0 |
| `FxDripDrops` | store | Drops | Drip | 1 | from 0 |
| `FxDripSeed` | store | Drip Seed | Drip | 0 | from 0 |
| `FxBevelOn` | node | Bevel | Bevel | 0 |  |
| `FxBevelLetters` | store | Letters | Bevel | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxBevelStyle` | store | Bevel Style | Bevel | 0 | 0 Inner Bevel, 1 Outer Bevel, 2 Emboss, 3 Pillow Emboss |
| `FxBevelTechnique` | store | Technique | Bevel | 0 | 0 Smooth, 1 Chisel Hard, 2 Chisel Soft |
| `FxBevelDirection` | store | Direction | Bevel | 0 | 0 Raised, 1 Pressed In |
| `FxBevelSize` | store | Bevel Size | Bevel | 6 | from 0 |
| `FxBevelDepth` | store | Bevel Depth | Bevel | 100 | from 0 |
| `FxBevelSoften` | store | Soften | Bevel | 0 | from 0 |
| `FxBevelAngle` | store | Light Angle | Bevel | 120 |  |
| `FxBevelAltitude` | store | Light Height | Bevel | 30 | from 0 |
| `FxBevelHighlight` | store | Highlight Amount | Bevel | 0.75 | from 0 |
| `FxBevelHighlightColor` | store | Highlight Color (red,green,blue) | Bevel | "1,1,1" |  |
| `FxBevelShadow` | store | Shadow Amount | Bevel | 0.75 | from 0 |
| `FxBevelShadowColor` | store | Shadow Color (red,green,blue) | Bevel | "0,0,0" |  |
| `FxBevelGloss` | store | Gloss | Bevel | 0 | from 0 |
| `FxGlowOn` | node | Glow | Glow | 0 |  |
| `FxGlowLetters` | store | Letters | Glow | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxGlowAmount` | store | Glow Amount | Glow | 1 | from 0 |
| `FxGlowSize` | store | Glow Size | Glow | 1 | from 0 |
| `FxGlowTextColors` | store | Text's Colors | Glow | 1 |  |
| `FxGlowColor` | store | Glow Color (red,green,blue) | Glow | "1,0.82,0.35" |  |
| `FxFireOn` | node | Fire | Fire | 0 |  |
| `FxFireLetters` | store | Letters | Fire | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxFireInside` | store | Inside the Letters | Fire | 0 |  |
| `FxFireFlames` | store | Flames | Fire | 1 | from 0 |
| `FxFireHeight` | store | Flame Height | Fire | 1 | from 0 |
| `FxFireEmbers` | store | Embers | Fire | 1 | from 0 |
| `FxFireSpeed` | store | Fire Speed | Fire | 1 | from 0 |
| `FxFireDirection` | store | Fire Direction | Fire | 90 |  |
| `FxFireCenter` | store | Center Effect | Fire | 0 |  |
| `FxFireCenterX` | store | Center X | Fire | 0 |  |
| `FxFireCenterY` | store | Center Y | Fire | 0 |  |
| `FxFireCenterWidth` | store | Center Width | Fire | 30 | from 0 |
| `FxFireColor` | store | Fire Color (red,green,blue) | Fire | "1,0.42,0.06" |  |
| `FxFrostOn` | node | Frost | Frost | 0 |  |
| `FxFrostLetters` | store | Letters | Frost | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxFrostInside` | store | Inside the Letters | Frost | 0 |  |
| `FxFrostMist` | store | Mist | Frost | 1 | from 0 |
| `FxFrostHeight` | store | Mist Reach | Frost | 1 | from 0 |
| `FxFrostSnow` | store | Snow | Frost | 1 | from 0 |
| `FxFrostSpeed` | store | Frost Speed | Frost | 1 | from 0 |
| `FxFrostDirection` | store | Frost Direction | Frost | -90 |  |
| `FxFrostCenter` | store | Center Effect | Frost | 0 |  |
| `FxFrostCenterX` | store | Center X | Frost | 0 |  |
| `FxFrostCenterY` | store | Center Y | Frost | 0 |  |
| `FxFrostCenterWidth` | store | Center Width | Frost | 30 | from 0 |
| `FxFrostColor` | store | Frost Color (red,green,blue) | Frost | "0.75,0.92,1" |  |
| `FxSmokeOn` | node | Smoke | Smoke | 0 |  |
| `FxSmokeLetters` | store | Letters | Smoke | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxSmokeInside` | store | Inside the Letters | Smoke | 0 |  |
| `FxSmokeAmount` | store | Smoke Amount | Smoke | 1 | from 0 |
| `FxSmokeHeight` | store | Smoke Height | Smoke | 1 | from 0 |
| `FxSmokeSpeed` | store | Smoke Speed | Smoke | 1 | from 0 |
| `FxSmokeDirection` | store | Smoke Direction | Smoke | 90 |  |
| `FxSmokeCenter` | store | Center Effect | Smoke | 0 |  |
| `FxSmokeCenterX` | store | Center X | Smoke | 0 |  |
| `FxSmokeCenterY` | store | Center Y | Smoke | 0 |  |
| `FxSmokeCenterWidth` | store | Center Width | Smoke | 30 | from 0 |
| `FxSmokeColor` | store | Smoke Color (red,green,blue) | Smoke | "0.32,0.32,0.35" |  |
| `FxElectricOn` | node | Electric | Electric | 0 |  |
| `FxElectricLetters` | store | Letters | Electric | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxElectricInside` | store | Inside the Letters | Electric | 0 |  |
| `FxElectricAmount` | store | Electric Amount | Electric | 1 | from 0 |
| `FxElectricReach` | store | Arc Reach | Electric | 1 | from 0 |
| `FxElectricSpeed` | store | Flicker Speed | Electric | 1 | from 0 |
| `FxElectricColor` | store | Electric Color (red,green,blue) | Electric | "0.45,0.75,1" |  |
| `FxRaysOn` | node | Light Rays | Light Rays | 0 |  |
| `FxRaysLetters` | store | Letters | Light Rays | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxRaysAmount` | store | Ray Amount | Light Rays | 1 | from 0 |
| `FxRaysLength` | store | Ray Length | Light Rays | 1 | from 0 |
| `FxRaysDirection` | store | Ray Direction | Light Rays | 90 |  |
| `FxRaysCenter` | store | Center Effect | Light Rays | 0 |  |
| `FxRaysCenterX` | store | Center X | Light Rays | 0 |  |
| `FxRaysCenterY` | store | Center Y | Light Rays | 0 |  |
| `FxRaysCenterWidth` | store | Center Width | Light Rays | 0 | from 0 |
| `FxRaysColor` | store | Ray Color (red,green,blue) | Light Rays | "1,0.92,0.75" |  |
| `FxShineOn` | node | Shine | Shine | 0 |  |
| `FxShineLetters` | store | Letters | Shine | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxShineAmount` | store | Shine Amount | Shine | 1 | from 0 |
| `FxShineWidth` | store | Shine Width | Shine | 1 | from 0 |
| `FxShineEvery` | store | Shine Every (seconds) | Shine | 2.5 | from 0 |
| `FxShineDirection` | store | Shine Direction | Shine | -20 |  |
| `FxShineCenter` | store | Center Effect | Shine | 0 |  |
| `FxShineCenterX` | store | Center X | Shine | 0 |  |
| `FxShineCenterY` | store | Center Y | Shine | 0 |  |
| `FxShineCenterWidth` | store | Center Width | Shine | 40 | from 0 |
| `FxShineColor` | store | Shine Color (red,green,blue) | Shine | "1,1,1" |  |
| `FxSparkleOn` | node | Sparkles | Sparkles | 0 |  |
| `FxSparkleLetters` | store | Letters | Sparkles | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxSparkleAmount` | store | Sparkle Amount | Sparkles | 1 | from 0 |
| `FxSparkleSize` | store | Sparkle Size | Sparkles | 1 | from 0 |
| `FxSparkleSpeed` | store | Twinkle Speed | Sparkles | 1 | from 0 |
| `FxSparkleColor` | store | Sparkle Color (red,green,blue) | Sparkles | "1,1,1" |  |
| `FxGlitchOn` | node | Glitch | Glitch | 0 |  |
| `FxGlitchLetters` | store | Letters | Glitch | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxGlitchAmount` | store | Glitch Amount | Glitch | 1 | from 0 |
| `FxGlitchFrequency` | store | Glitch Frequency | Glitch | 1 | from 0 |
| `FxGlitchDirection` | store | Glitch Direction | Glitch | 0 |  |
| `FxDustOn` | node | Dust | Dust | 0 |  |
| `FxDustLetters` | store | Letters | Dust | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |
| `FxDustAmount` | store | Dust Amount | Dust | 1 | from 0 |
| `FxDustSize` | store | Dust Size | Dust | 1 | from 0 |
| `FxDustSpeed` | store | Dust Speed | Dust | 1 | from 0 |
| `FxDustDirection` | store | Dust Direction | Dust | 60 |  |
| `FxDustCenter` | store | Center Effect | Dust | 0 |  |
| `FxDustCenterX` | store | Center X | Dust | 0 |  |
| `FxDustCenterY` | store | Center Y | Dust | 0 |  |
| `FxDustCenterWidth` | store | Center Width | Dust | 30 | from 0 |
| `FxDustColor` | store | Dust Color (red,green,blue) | Dust | "1,0.93,0.82" |  |

### The Shading elements

`<N>` is the element's number, 1 to 8: `ShadingElement2Red`.

| Name | Goes in | Label | Default | Range or menu (number: ID) |
|---|---|---|---|---|
| `ShadingElement<N>Enable` | store | Enabled | 0 (element 1: 1) |  |
| `ShadingElement<N>Appearance` | store | Appearance | 0 (element 2: 1; element 4: 2) | 0 Normal, 1 Outline, 2 Border Fill, 3 Border Stroke |
| `ShadingElement<N>Opacity` | store | Opacity | 1 |  |
| `ShadingElement<N>Thickness` | store | Thickness | 0.02 (element 2: 0.004) |  |
| `ShadingElement<N>JoinStyle` | store | Join Style | 1 | 0 Sharp, 1 Round, 2 Bevel |
| `ShadingElement<N>LineStyle` | store | Line Style | 0 | 0 Solid, 1 Dash, 2 Dot, 3 Dash Dot, 4 Dash Dot Dot |
| `ShadingElement<N>Offset` | store | Offset | 0,0 |  |
| `ShadingElement<N>SoftnessX` | store | Softness X | 0 (element 3: 0.01) |  |
| `ShadingElement<N>SoftnessY` | store | Softness Y | 0 (element 3: 0.01) |  |
| `ShadingElement<N>BorderLevel` | store | Border Level | 0 | 0 Letter, 1 Word, 2 Line |
| `ShadingElement<N>BorderExtendX` | store | Extend Horizontal | 0 (element 4: 0.02) |  |
| `ShadingElement<N>BorderExtendY` | store | Extend Vertical | 0 (element 4: 0.02) |  |
| `ShadingElement<N>BorderRound` | store | Round | 0 |  |
| `ShadingElement<N>ColorMode` | store | Color Mode | 0 | 0 Solid, 1 Gradient |
| `ShadingElement<N>Gradient` | store | Shading Gradient | None |  |
| `ShadingElement<N>GradientSeedPending` | store | Gradient Seed Pending | 1 |  |
| `ShadingElement<N>GradientAngle` | store | Mapping Angle | 0 |  |
| `ShadingElement<N>MappingSize` | store | Mapping Size | 1.5 |  |
| `ShadingElement<N>MappingAspect` | store | Mapping Aspect | 1 |  |
| `ShadingElement<N>MappingLevel` | store | Mapping Level | 0 | 0 Character, 1 Word, 2 Line, 3 Text |
| `ShadingElement<N>GradientStart` | store | Gradient Start | 0.25,0.5 |  |
| `ShadingElement<N>GradientEnd` | store | Gradient End | 0.75,0.5 |  |
| `ShadingElement<N>Red` | store | Color | 1 (elements 3, 4: 0) |  |
| `ShadingElement<N>Green` | store | Green | 1 (elements 2, 3, 4: 0) |  |
| `ShadingElement<N>Blue` | store | Blue | 1 (elements 2, 3: 0) |  |
| `ShadingElement<N>Alpha` | store | Alpha | 1 |  |
| `ShadingElement<N>EndRed` | store | Color | 1 |  |
| `ShadingElement<N>EndGreen` | store | Green | 1 |  |
| `ShadingElement<N>EndBlue` | store | Blue | 1 |  |
| `ShadingElement<N>EndAlpha` | store | Alpha | 1 |  |
| `ShadingElement<N>Letters` | store | Letters | 0 | 0 All Letters, 1 Selected Letters, 2 Other Letters |

### The animation rows

`<page>` is `In` or `Out`, `<row>` one of `opacity`, `blur`, `center`, `size`, `tracking`, `rotation`, `explosion`: `InopacityAnimationEnd`.

| Name | Goes in | Label | Rows | Default | Range or menu (number: ID) |
|---|---|---|---|---|---|
| `<page><row>Enable` | node | the row's checkbox (its name: Opacity, Blur...) | all | 0 |  |
| `<page><row>Follower` | store | Animate | all | 0 (letters) | 0 letters, 1 words, 2 lines |
| `<page><row>AnimationStart` | store | Start Frame | all | 0 (Out rows: 100) | up to 100000 |
| `<page><row>AnimationEnd` | store | End Frame | all | 30 (Out rows: 130) | up to 100000 |
| `<page><row>Length` | store | Duration (Legacy) | all | 20 | from 1 |
| `<page><row>AnimationSpeed` | store | Speed (Legacy) | all | 1 | 0.01 to 100 |
| `<page><row>Duration` | store | Stagger Frames (Legacy) | all | 1 | from 0 |
| `<page><row>Stagger` | store | Stagger % | all | 10 | from 0 |
| `<page><row>StartValue` | store | Start Value (In rotation: Start Z) | In rows | 0 (In blur: 0.1; In center: 0,0) |  |
| `<page><row>EndValue` | store | End Value (rotation: End Z) | all | 0 (explosion, In opacity, In size: 1; center: 0,0; Out blur: 0.1) |  |
| `<page><row>CurveMode` | store | Curve | all | 0 (preset) | 0 preset, 1 custom |
| `<page><row>CurvePreset` | store | Ease | all | 0 (linear) | 0 linear, 1 in_quad, 2 out_quad, 3 in_out_quad, 4 in_cubic, 5 out_cubic, 6 in_out_cubic, 7 in_quart, 8 out_quart, 9 in_out_quart, 10 in_quint, 11 out_quint, ... |
| `<page><row>CurvePresetCurve` | store | Custom Curve | all | "0.65 0 0.35 1" |  |
| `<page><row>CurvePresetID` | store | the ease, by name (as in the examples) | all | "" |  |
| `<page><row>CurveResetLatch` | store | the plug-in's own, leave it out | all | 0 |  |
| `<page><row>Pivot` | store | Pivot | tracking | 1 (center) | 0 left, 1 center, 2 right |
| `<page><row>StartX` | store | Start X | In rotation | 0 |  |
| `<page><row>StartY` | store | Start Y | In rotation | 0 |  |
| `<page><row>EndX` | store | End X | rotation | 0 |  |
| `<page><row>EndY` | store | End Y | rotation | 0 |  |
| `<page><row>Damping` | store | Damping | explosion | 2 |  |
| `<page><row>Speed` | store | Variance | explosion | 0.35 |  |
| `<page><row>RotationX` | store | Spin X | explosion | 180 |  |
| `<page><row>RotationY` | store | Spin Y | explosion | 180 |  |
| `<page><row>Rotation` | store | Spin Z | explosion | 240 |  |
| `<page><row>Offset` | store | Pre-Roll | explosion | 0 |  |
| `<page><row>Reverse` | store | Reverse | explosion | 0 |  |
| `<page><row>BeforeEnd` | store | Before End (Legacy) | Out rows | 0 | from 0 |
| `<page><row>AnimOffset` | store | Animation Offset | all | 0 |  |

### The Overlap rows

`<n>` is the row's number, 1 to 4: `Ov1Start`.

| Name | Goes in | Label | Default | Range or menu (number: ID) |
|---|---|---|---|---|
| `Ov<n>On` | node | On | 0 |  |
| `Ov<n>Prop` | store | Property | 0 | 0 Size, 1 Position, 2 Rotation, 3 Opacity, 4 Blur, 5 Tracking |
| `Ov<n>Animate` | store | Animate | 0 | 0 Letters, 1 Words, 2 Lines |
| `Ov<n>Start` | store | Start Frame | 0 |  |
| `Ov<n>End` | store | End Frame | 15 |  |
| `Ov<n>Stagger` | store | Stagger | 0 |  |
| `Ov<n>Ease` | store | Ease | 6 (in_out_cubic) | 0 linear, 1 in_quad, 2 out_quad, 3 in_out_quad, 4 in_cubic, 5 out_cubic, 6 in_out_cubic, 7 in_quart, 8 out_quart, 9 in_out_quart, 10 in_quint, 11 out_quint, ... |
| `Ov<n>EaseCurve` | store | Custom Curve | "0.65 0 0.35 1" |  |
| `Ov<n>SizeFrom` | store | Size From | 1 |  |
| `Ov<n>SizeTo` | store | Size To | 1 |  |
| `Ov<n>PositionFrom` | store | Position From | 0,0 |  |
| `Ov<n>PositionTo` | store | Position To | 0,0 |  |
| `Ov<n>RotationXFrom` | store | Rotation X From | 0 |  |
| `Ov<n>RotationXTo` | store | Rotation X To | 0 |  |
| `Ov<n>RotationYFrom` | store | Rotation Y From | 0 |  |
| `Ov<n>RotationYTo` | store | Rotation Y To | 0 |  |
| `Ov<n>RotationFrom` | store | Rotation Z From | 0 |  |
| `Ov<n>RotationTo` | store | Rotation Z To | 0 |  |
| `Ov<n>OpacityFrom` | store | Opacity From | 1 |  |
| `Ov<n>OpacityTo` | store | Opacity To | 1 |  |
| `Ov<n>BlurFrom` | store | Blur From | 0 |  |
| `Ov<n>BlurTo` | store | Blur To | 0 |  |
| `Ov<n>TrackingFrom` | store | Tracking From | 0 |  |
| `Ov<n>TrackingTo` | store | Tracking To | 0 |  |
| `Ov<n>Offset` | store | Animation Offset | 0 |  |
<!-- /controls -->

## 14. Using a look in Resolve

- **Edit page:** save the look as a `.setting` file (TextizoFX's own folder is `Documents/Clipizo/TextizoFX/Looks`), select the TextizoFX clip, click **Load Look...** (right under the Look menu) and pick the file. Your text stays; everything else takes the look, as one undo step.
- **Look menu:** looks in `Documents/Clipizo/TextizoFX/Looks` are listed in the Look menu from the next time DaVinci Resolve starts, and in **Browse Looks...** (Windows) right away.
- **Fusion page:** click an empty spot of the Nodes area and paste the code (or drag the `.setting` file onto it); a TextizoFX node appears. Connect it to MediaOut1, or Merge it over a clip. Pasted while another node is selected, it comes after that node and draws over its picture. It needs TextizoFX 1.2 or later.
- **Your own text:** type it in the Inspector. The animation follows any length of text.
- **A longer or shorter clip:** looks with Align to End keep the exit at the clip's end; otherwise move the Out rows' Start and End Frames.

## 15. Troubleshooting

- **Nothing changed after Load Look...:** the file must hold a `TextizoFX1 = ofx.com.clipizo.textizofx { ... }` node (or a Textizo preset). A message says why a file couldn't be loaded.
- **A menu didn't take:** menus are numbers in a TextizoFX node, never `FuID { "..." }`.
- **The wrong colour:** element 1's colour is written twice (`ShadingProxyRed...` channels and `ShadingElement1Red`...), and the Text page's Color (`RedRed` ...) tints it: keep that at 1.
- **The text is cut off or shrunk:** lower Size until every line is under about 0.85 of the frame width ("Size and width", section 3), and keep Fit to Frame on.
- **Pasting on the Fusion page made nothing:** click an empty spot of the Nodes area first, then paste.
- **Pasted, the text just comes in letter by letter:** the rows' settings are written as inputs of the node instead of in `TextizoStore` (section 2). Looks made with this guide before 24 December 2026 have this; Load Look... still reads them.
- **No text shows at all:** Sync to Speech is on without keys on Words Shown (section 5).
- **The words vanish at some frame:** Words Shown has a key with 0 there. A script's `AddModifier` puts one at the playhead (section 16).
- **Several TextizoFX nodes, and the render stops with "The Fusion composition ... could not be processed successfully"** (Windows, up to TextizoFX 1.5.7): Merges join them, one for both or one for each. Update to TextizoFX 1.5.8, which renders them, or connect each text to the next one's Source instead (section 16).

## 16. Lyrics, subtitles and long speech (Fusion page)

One TextizoFX node holds what is on the screen together: one to three lines, their words timed by one set of keys ("Words timed to speech or music", section 5). A song is several such nodes in one composition, one per screen, in a chain: each takes the one before it as its Source and draws over its picture. A node draws nothing before its first word, so all of them stay in the composition from start to end.

Never join TextizoFX nodes with Merges: not two of them on one Merge, and not a Merge of its own for each. TextizoFX 1.5.8 renders that too, but up to 1.5.7 it fails on Windows when two of them are on screen and one has keys, or an expression that reads another node ("The Fusion composition ... could not be processed successfully"). The chain works in every version and gives the same picture. To put it over a clip, one Merge is enough: the last text goes into its foreground input.

**Plan it first:**

1. **Get the second each word starts**: from the user, a transcript with word times or a subtitle file. With only a line's start and end, spread its words evenly between them.
2. **Turn seconds into frames:** frame = round((the word's second - the second the composition starts at) x fps). Every node counts from the composition's first frame. Never start again at 0 for a new screen.
3. **Split the words into screens** where the voice breathes: about 2 to 7 words each, on one or two lines (`\n`). Keep one font, Size and Center for all of them, with the Size the longest line allows (section 3).
4. **Clear each screen before the next one comes:** its Out rows end (`...AnimationEnd`) at or before the next screen's first word. An Opacity row by lines over 4 to 6 frames is enough.
5. **Keep the In rows short:** 6 to 12 frames for one word, without an Opacity row when the words must hit a beat (section 5). Words may overlap; each one moves by itself.

**The file.** Every node and every set of keys has its own name (`Screen1` and `Screen1Words`, `Screen2` and `Screen2Words` ...), and `Screen2` has `Screen1` as its Source. Two screens: words on frames 6, 16 and 26, gone by 46, then on 48, 56, 64 and 74, gone by 110.

<!-- lyrics -->
```lua
{
	Tools = ordered() {
		Screen1 = ofx.com.clipizo.textizofx {
			Inputs = {
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "Every word lands", },
				Font = Input { Value = "Montserrat", },
				Style = Input { Value = "Bold", },
				Size = Input { Value = 1.6, },
				InSyncEnable = Input { Value = 1, },
				InSyncWords = Input { SourceOp = "Screen1Words", Source = "Value", },
				InblurEnable = Input { Value = 1, },
				InsizeEnable = Input { Value = 1, },
				OutopacityEnable = Input { Value = 1, },
				TextizoStore = Input { Value = "InblurFollower\t1\nInblurAnimationEnd\t5\nInblurStagger\t0\nInblurStartValue\t0.05\nInblurCurvePreset\t5\nInblurCurvePresetID\t=out_cubic\nInsizeFollower\t1\nInsizeAnimationEnd\t8\nInsizeStagger\t0\nInsizeStartValue\t1.15\nInsizeCurvePreset\t8\nInsizeCurvePresetID\t=out_quart\nOutopacityFollower\t2\nOutopacityAnimationStart\t40\nOutopacityAnimationEnd\t46\nOutopacityStagger\t0\nOutopacityCurvePreset\t1\nOutopacityCurvePresetID\t=in_quad\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 0, 0 } },
		},
		Screen1Words = BezierSpline {
			KeyFrames = {
				[0] = { 0, Flags = { Linear = true, }, },
				[6] = { 1, Flags = { Linear = true, }, },
				[16] = { 2, Flags = { Linear = true, }, },
				[26] = { 3, Flags = { Linear = true, }, },
			},
		},
		Screen2 = ofx.com.clipizo.textizofx {
			Inputs = {
				Source = Input { SourceOp = "Screen1", Source = "Output", },
				StateVersion = Input { Value = 12, },
				TextEdited = Input { Value = 1, },
				StyledText = Input { Value = "right on the beat", },
				Font = Input { Value = "Montserrat", },
				Style = Input { Value = "Bold", },
				Size = Input { Value = 1.6, },
				InSyncEnable = Input { Value = 1, },
				InSyncWords = Input { SourceOp = "Screen2Words", Source = "Value", },
				InblurEnable = Input { Value = 1, },
				InsizeEnable = Input { Value = 1, },
				OutopacityEnable = Input { Value = 1, },
				TextizoStore = Input { Value = "InblurFollower\t1\nInblurAnimationEnd\t5\nInblurStagger\t0\nInblurStartValue\t0.05\nInblurCurvePreset\t5\nInblurCurvePresetID\t=out_cubic\nInsizeFollower\t1\nInsizeAnimationEnd\t8\nInsizeStagger\t0\nInsizeStartValue\t1.15\nInsizeCurvePreset\t8\nInsizeCurvePresetID\t=out_quart\nOutopacityFollower\t2\nOutopacityAnimationStart\t104\nOutopacityAnimationEnd\t110\nOutopacityStagger\t0\nOutopacityCurvePreset\t1\nOutopacityCurvePresetID\t=in_quad\nRowExtrasKept\t2\n", },
			},
			ViewInfo = OperatorInfo { Pos = { 110, 0 } },
		},
		Screen2Words = BezierSpline {
			KeyFrames = {
				[0] = { 0, Flags = { Linear = true, }, },
				[48] = { 1, Flags = { Linear = true, }, },
				[56] = { 2, Flags = { Linear = true, }, },
				[64] = { 3, Flags = { Linear = true, }, },
				[74] = { 4, Flags = { Linear = true, }, },
			},
		},
	},
	ActiveTool = "Screen2"
}
```
<!-- /lyrics -->

A third screen needs `Screen3` with `Screen2` as its Source, `Screen3Words`, and so on. The last screen goes to MediaOut1. Over a picture, connect MediaIn1 to `Screen1`'s Source. For a long song, make one composition per verse.

**One camera over several texts.** Put the camera's keys on a Transform node named `CAMERA` that is connected to nothing, and let every text read it through expressions. The camera of the whole video is then two curves the user can change by hand: `Size` (1 as designed, 1.1 is 10% closer) and `Angle` (degrees). In each TextizoFX node:

```
				FitToFrame = Input { Value = 0, },
				Size = Input { Value = 1.4, Expression = "1.4*CAMERA.Size", },
				Center = Input { Value = { 0.5, 0.8 }, Expression = "Point(0.5, 0.5+0.3*CAMERA.Size)", },
				RotationY = Input { Value = 0, Expression = "0-CAMERA.Angle", },
```

1.4 is the text's own Size, and 0.3 is how far above the middle it stands (minus for below; `Point(0.5, 0.5)` in the middle). The same `CAMERA` moves Textizo3D's 3D text: section 20 of the Textizo3D AI Guide (github.com/Clipizo/textizo3d_skill) has the expressions for it and a whole file with both plugins.

**Each screen only on its own frames:** `EnabledRegion = TimeRegion { { Start = 48, End = 110 } },` as the first line of a text node, before `Inputs`. Outside them Fusion skips the node and passes its Source on, which keeps a long song fast. The first node of the chain gets none unless a picture is connected to its Source: on a frame where every node is skipped and nothing lies under them, the render stops with an error.

**If you can run scripts in Resolve** (Python; `comp` is the composition, open on the Fusion page):

```python
from collections import OrderedDict   # readstring needs this name in your script
resolve.OpenPage("fusion")            # on the Edit page Paste does nothing
comp.CurrentFrame.FlowView.Select()   # nothing selected (see below)
comp.Paste(bmd.readstring(text))      # text: the whole file. comp.Paste(text) pastes nothing
comp.FindTool("MediaOut1").ConnectInput("Input", comp.FindTool("Screen2"))   # the last screen
```

- `bmd` is there in a script Resolve runs itself (its Console, Workspace > Scripts). Elsewhere, Resolve's own MCP server included, put `import DaVinciResolveScript as bmd` first.
- **A node pasted while another one is selected comes after it**: that one's picture goes into its Source, and the new text draws over it. So screens can also be pasted one by one, each with the one before still selected: that makes the chain, and the last node goes to MediaOut1.
- A pasted node whose name is taken gets a new one (`TextizoFX1_1`) and keeps its own keys. The node named in the file's `ActiveTool` is `comp.ActiveTool` after pasting.
- Fusion renames the splines it pastes, so `comp.FindTool("Screen1Words")` finds nothing. Get them through the input they drive: `comp.FindTool("Screen1").InSyncWords.GetConnectedOutput().GetTool()`.
- Frame 0 of the composition is the first frame of its clip. At 24 fps, a word at second 13 of the song, in a clip that starts at second 12, is on frame 24.
- `timeline.InsertFusionCompositionIntoTimeline()` moves what is already on the timeline back by the new clip's length, the song too. Put the Fusion clip in first, or check afterwards where the song starts.
- To time a node that is already there, set all its keys at once:

```python
node.SetInput("InSyncEnable", 1)
node.AddModifier("InSyncWords", "BezierSpline")
keys = {0: {1: 0, "Flags": {"Linear": True}}}
for number, frame in enumerate([6, 16, 26], 1):   # the frame each word starts at
    keys[frame] = {1: number, "Flags": {"Linear": True}}
node.InSyncWords.GetConnectedOutput().GetTool().SetKeyFrames(keys, True)
```

`AddModifier` puts a key of its own at the playhead's frame, and `True` takes it away again. Left there, it hides the words from that frame on.

- To see what a node really holds, read `node.GetInput("TextizoStore")`. `GetInput` with the name of a setting kept there says nothing about the look.
- Look at a few frames before you say it is done: one inside each screen, and one between two screens.
