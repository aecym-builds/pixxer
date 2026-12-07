# Pixxer

Creative Design & Motion Engine for Aseem — Pinterest-level graphic design, method.ac design principles, ASCII art, and Alight Motion XML. Built Dec 7, 2026 from Doom's Creative Design training (first prompt, 4 levels, Dec 6–7; second email, 4 missing modules, Dec 7). Aseem ordered this skill explicitly on Dec 7, 11:12 IST. ASCII section deepened Dec 7, 15:46 IST from the ascii-art deep training (merged back in at his order).

Use this skill whenever Aseem asks for a Pinterest pin, wallpaper, poster, reel visual, moodboard, ASCII art, or an Alight Motion preset / XML. Apply its rules directly; do not re-derive them from scratch.

## Core rule

Hierarchy comes from scale + whitespace + one accent, never from decoration. Grid first, type does the work, everything else is removed.

## 1. Pinterest-level graphic design aesthetics

### 1A. Brutalist

- Raw structure shows: exposed grids, visible 2px solid borders, 0px border radius, no shadows, no gradients, no smooth transitions — states snap.
- One oversized display face does the work. Archivo Black for headings, Space Mono / IBM Plex Mono for body and metadata. Type scale: 10rem display, 4.5rem H1, 3rem H2, 2rem H3, 1rem body, 0.8rem small.
- High contrast, limited palette: black/white plus one crude accent (link blue #0000EE, red #FF0000, yellow #FFFF00, or acid #C8FF00). 2–3 colours, never 5–8.
- Deliberate imperfection: asymmetric layouts, crowded pages, text pushing against images, uneven margins on purpose. One break of the grid per piece, never more.
- Content supremacy: if the piece needs a photo to communicate, the type has failed.

Worked example — Aseem's space/dark Pinterest pin (1000×1500): background #0A0A0A, headline "VOID" in Archivo Black 192px, leading 0.85, tracking -0.03em, cropped by the top edge; one acid #C8FF00 meta-label in Space Mono 12px, tracking +0.12em, bottom-left: `[SYS.001 // 17.3850° N, 78.4867° E]`; 1px border frame inset 24px; no image, no shadow, no radius.

### 1B. Editorial

- Reads like a magazine: serif display with real contrast + readable body, drop cap opening the body text, pull quotes breaking the column, asymmetric layout where images and text overlap the grid with intent.
- Grid: 12 columns, max-width 1200px, deliberately asymmetric — 7/5 splits, offset image columns, wide pull quotes spanning 8 columns with text wrapping below.
- Type pairing: Fraunces or Playfair Display (H1–H2, 500–600) + Source Serif 4 or Newsreader (body) + Inter (captions, eyebrows, UI labels). Two serifs maximum, never three; a sans display headline is Swiss, not editorial.
- Scale (web): H1 56/60, H2 40/44, H3 28/34, H4 22/28, H5 18/24, H6 16/22, body 18/1.7, caption 13/1.4. Body measure 60–65ch, never wider.
- Drop cap: first paragraph after a heading only, 3-line float, 64px/0.9 Fraunces. Never on every paragraph.
- Pull quote: 28–36px Fraunces italic, at least 1.6× body size, breaking out of the main column. A pull quote at body size is not a pull quote.
- Colour: warm paper #FDFBF7, ink #1A1815, secondary #6B6259, one deep-red accent #8C2F1B. Dark mode: bg #14110E, text #F2ECE2, same accent. No neon, no cold blue-greys, no gradients.
- Separators are 1px hairlines and whitespace, never cards or shadows. Radius 0–2px.
- Motion is restrained: hover 150ms colour shift or image scale 1.02, reveals fade 400ms once — like a page turning, never like an app.
- Eye path: kicker → headline → deck (standfirst, 20–22px serif italic) → drop-cap opening → pull quote → CTA.

Worked example — editorial pin for a space feature: kicker `SPACE / 07` (Inter 12px, +0.14em, uppercase), headline "The Moon Is Not Empty" (Fraunces 56px/1.07, -0.01em), deck "What the dark side keeps, in three photographs." (Source Serif italic 21px), hero image full-bleed below the headline, body column 62ch, pull quote "The dark is not empty. It is unlabelled." set 32px Fraunces italic across 8 columns, caption 13px Inter with photographer credit.

### 1C. Font hierarchy — the ladder

Six levers: size, weight, colour/opacity, letter-spacing, line-height, space. Use the fewest levers that make each level unmistakably different. If two levels look similar when you squint, increase the contrast. Never use the same weight for two adjacent levels.

One ratio per project. Perfect Fourth 1.333 at base 16px gives: caption 10px, body-sm 13px, body 16px, subheading 21px, heading 28px, H1 37px, display 50px (rounded). For a 1080-wide canvas, scale up: display 96–192px.

| Level | Size | Weight | Leading | Tracking | Face |
|---|---|---|---|---|---|
| Display | 96–192px / 56–64px web | 800–900 (brutalist) or 500–600 (editorial serif) | 0.85–1.07 | -0.03 to -0.01em | Archivo Black / Fraunces |
| Heading (H1) | 64–96px / 37–50px web | 700 | 1.0–1.2 | -0.02em | same as display |
| Subheading (H2–H3) | 32–48px / 21–28px web | 500–600 | 1.2–1.3 | -0.01em | grotesque / serif |
| Body | 18–20px / 16–18px web | 400 | 1.6–1.7 | 0 | Source Serif / Inter |
| Caption / meta | 12–13px | 400, muted | 1.4 | +0.12em, uppercase | Space Mono / Inter |

Rules: display tracking tightens (-0.02 to -0.05em); all-caps labels always loosen (+0.05 to +0.12em); body tracking is 0; body leading 1.6–1.7, headings 1.0–1.3. Large display type often *decreases* in weight (light at 60px+ reads elegant; black at 60px+ reads as shouting) — except brutalist, where black is the point. Space above a heading signals a new section; space below links it to what follows.

### 1D. Moodboard styling

- A moodboard is a decision document, not a collage. It exists to make disagreement happen early, when it costs an afternoon, not late, when it costs a reshoot. Test: could someone look at it and correctly reject the proposal? If nobody could disagree, it said nothing.
- Step 1 — Write the decision it must settle, in one yes/no sentence, at the top: "Is this brand warm and handmade, or precise and industrial?" Not "the vibe for the campaign".
- Step 2 — Gather wide, then cut hard. Gather from outside the category. Cut to 8–15 images, 10 is usually best. Ratio: ~1/3 direct references, ~1/3 adjacent categories sharing the property, ~1/3 anti-references, marked as such.
- Step 3 — Group by property, not by vibe. 2–4 clusters, each named after a property that can be executed ("colour comes from materials, not ink"), not a feeling ("warm", "cinematic"). Test: could a photographer / designer / colourist read the cluster and know what to do differently on Monday?
- Step 4 — Annotate, one sentence per cluster, about what the image is *evidence of*, not what it is. On any image where only part matters, say which part. On anti-references, say why, in the same tone.
- Step 5 — Present it, do not just send it. Open with the question, walk each cluster, close by asking whether they agree with the *direction*, not whether they like it. If live is impossible, record a 3-minute narrated walkthrough. Publish as a page that stays current, not a PDF that ages.
- Five failures: too many images; no stated question; competitor work as reference (derivative by construction); unlicensed images used past the board; a PDF that ages.
- After approval, convert the board into a written spec on the same page: the agreed properties, the boundaries (from the anti-references, phrased as what the project is *not*), and the open questions the board deliberately did not settle.
- Five-second test: a stranger looks for five seconds and names three words. If they do not match the intended feeling, remove the elements causing the mismatch, even if they are beautiful.

Worked example — moodboard for Aseem's space/dark Pinterest direction: Question: "Is this direction deep space, or neon sci-fi?" Clusters: (1) "Black is the paper, not the ink" — deep-space photography, crushed blacks, grain; (2) "One acid signal per frame" — hazard-yellow / acid-green accents on black; (3) "Type is the image" — oversized grotesk headlines, mono meta-labels. Anti-references: purple-blue gradient space art, glassmorphism cards. Spec out: properties = crushed blacks + one acid accent + type-led; boundary = no gradients, no purple nebulae, no glass; open question = serif or grotesk for long-form captions.

### Section 1 checklist

- [ ] One style chosen per piece: brutalist OR editorial, not both as equals (one may support the other in exactly one layer).
- [ ] Display type is unmistakably bigger than the next level (squint test passes).
- [ ] Body measure ≤ 65ch; pull quote ≥ 1.6× body size; drop cap on first paragraph only.
- [ ] Palette is paper + ink + one accent (editorial) or black/white + one crude accent (brutalist).
- [ ] Moodboard has a written yes/no question, ≤ 15 images, 2–4 property-named clusters, one sentence per cluster, 2–3 marked anti-references, and a 3-word five-second test that matches the intent.

## 2. method.ac design principles

The eye judges area and relationship, never raw numbers — kerning is optical, colour is relative, a curve is its handles. Drill order: Kern Type → Shape Type → Color → Bézier → Boolean (type.method.ac, shape.method.ac, color.method.ac, bezier.method.ac, boolean.method.ac).

### 2A. Bézier curves

- A cubic Bézier is four points: two anchors the curve passes through, two control points (handles) it only heads toward. B(t) = (1−t)³P0 + 3(1−t)²tP1 + 3(1−t)t²P2 + t³P3. The curve leaves P0 heading toward P1 and arrives at P3 coming from P2.
- Handle direction = tangent (which way the curve travels through the anchor). Handle length = how fast curvature develops: a long handle keeps the curve travelling in its direction longer before bending away.
- Smooth point: the two handles lie on one straight line through the anchor (collinear). Moving one swings the other. The path flows through with no join.
- Corner point: handles are pulled in, or point in different directions — the path changes direction on the spot. A corner with both handles extended but not in line is a cusp (top of a heart, tip of a leaf). Break the handle link (Alt/Option drag) for a corner; never leave a corner as a welded smooth point.
- Handle length, starting values: about 1/3 of the distance to the next anchor for a gentle arc; 0.5523 × radius for a quarter-circle (four anchors, eight handles makes a true circle — that number is the difference between round and rounded-square).
- Fewer anchors than you think: place an anchor where curvature changes, not where the artwork changes colour. Most decorative curves resolve to 4–8 anchors; more than ~15 on a logo path means the extras are doing damage. When a curve feels wrong, delete the anchor in the middle of the wobble and drag the handles either side — do not add a point.
- Handle must follow the tangent, not the chord: dragging the handle toward the next anchor (the chord) makes a bulge on one side and a flat spot on the other. Drag sideways, roughly perpendicular to the line from the anchor to the next.

Worked example — the letter "S": three anchors (top, middle, bottom), handles opposing at each, lengths ~1/3 of the segment. If the top bowl bulges, shorten the top handle, do not add a fourth anchor. A heart: two smooth anchors at the lobes, one cusp at the bottom point, one cusp at the top dip.

### 2B. Kerning

- Kerning is surgery, tracking is climate, leading is gravity. Kerning adjusts one specific pair; tracking adjusts every pair uniformly; leading is line height.
- Kern Type mechanics: TAB selects the next letter, arrow keys nudge 1px, Shift + arrow nudges 10px. The exercise is judging spacing by eye, not by ruler.
- Problem pairs (check first at display size): AV, AW, AT (diagonal meets vertical — big wedge of white); To, Tr, Ta, Te, Ty (T crossbar leaves open space above lowercase); WA, We, Wa; LT, LV, LY (open right side of L). Example from a real kern table: W–A −105, A–V −119 (units 1/1000 em), V–E 0.
- Metric kerning (default): uses the kerning table built into the font — hundreds to thousands of pair values. Right default for any well-made typeface, and for all body text. `font-kerning: normal` in CSS.
- Optical kerning: ignores the font table; the app judges spacing from the letterform shapes. Use only when the font has a poor or missing kern table, when mixing two typefaces on one line, or as a starting point before manual kerning at display size. It can over- or under-correct and is inconsistent in long body passages.
- Manual kerning: body text at reading size rarely needs it — the table handles it and imperfections are imperceptible. At display size, gaps are impossible to ignore, so kern the headline by eye: judge the *area* of white between letters, not the pixel distance. Two straight-sided letters (H, I) need little; a round letter next to a straight one (O, H) needs the round one tucked in.
- Display-size tuning: as size grows, loosen tracking slightly on all-caps (+0.05 to +0.12em) and tighten display tracking (-0.02 to -0.05em); kern the specific pairs that open up. Always check the headline at its actual size, not only zoomed in.

Worked example — kern "DOOM" in Archivo Black at 192px: D–O is a round/straight pair — tuck O slightly under D's bowl; O–O is round/round — the two bowls leave a lens of white, close it until the gap's area matches D–O; O–M is round/straight — M's vertical stem needs a touch more air than O–O. Then check "AV" separately: pull V under A's right diagonal until the wedge reads the same size as H–I.

### 2C. Color matching

- Color Game (color.method.ac): match hue, saturation and lightness against a target. It is shape-coded for colour-perception deficiencies — each primary is a shape, and intermediate steps morph between shapes. The shape is a guide; the eye still has to judge the match. Lesson: colour is judged by relationship, never alone.
- Palette from a source image: tools (Adobe Color, Coolors, Tinta) quantise the image to dominant colours — median cut (Heckbert, 1982: partition colour space into buckets of equal pixel count, take each centroid) or k-means clustering (Lloyd: iterate cluster centres to minimise within-cluster variance, k = number of swatches). Output is usually 5 dominant swatches. That is the start, not the palette.
- Harmony from a seed hue (angle θ on the 360° wheel): complementary θ+180° (maximum tension, CTAs); analogous θ±30–45° (calm, cohesive); triadic θ+120°/θ+240° (balanced, lively); tetradic two complementary pairs (richest, hardest to control); monochromatic one hue, varying lightness/saturation only.
- Contrast ratios (WCAG 2.2, computed, not guessed): normal text AA 4.5:1, large text AA 3:1 (≥24px, or ≥18.66px bold), AAA normal 7:1, AAA large 4.5:1, UI components and graphical objects 3:1. No extraction tool checks this for you — it is manual and non-negotiable. Relative luminance: L = 0.2126R + 0.7152G + 0.0722B on linearised sRGB values; ratio = (L1 + 0.05) / (L2 + 0.05), L1 the lighter.
- Refinement rule: keep hue and saturation constant, adjust only lightness. If a colour fails on white, drop lightness below ~30%; if it fails on black, raise it above ~70%. Changing hue to find a passing pair shifts the palette away from the image that inspired it.
- Tonal ramps: build each hue into a 12-stop ramp (50–950). Space the stops by perceived lightness (OKLab), not raw HSL numbers — linear HSL spacing looks uneven. The seed hex stays untouched at its base stop; stops before it are lighter, after it darker. Check every text/background pairing in both light and dark mode, separately.

Worked example — palette from a space photo (dark sky, one acid star): seed ink #0A0A0A, paper #F2F0E9, acid #C8FF00, signal red #FF2B2B. Contrast, computed with the luminance formula above:
- #F2F0E9 on #0A0A0A = 17.36:1 (AAA, body safe)
- #C8FF00 on #0A0A0A = 16.74:1 (AAA, accent text safe — rare for an accent)
- #FF2B2B on #0A0A0A = 5.31:1 (AA normal, fails AAA — use for large text / UI only)
- Editorial pair: #1A1815 on #FDFBF7 = 17.14:1 (AAA); #8C2F1B on #FDFBF7 = 8.01:1 (AAA); #6B6259 on #FDFBF7 = 5.78:1 (AA normal — captions only, never body).
Ramp for the acid: #C8FF00 at stop 500, lighter stops toward #F4FFD6, darker toward #3D4D00, spaced by perceived lightness; text on the light stops must be ink #0A0A0A, text on the dark stops paper #F2F0E9.

### Section 2 checklist

- [ ] Bézier: anchors only where curvature changes; handles follow the tangent; smooth = collinear handles, corner = broken link; 0.5523 × radius for a circle.
- [ ] Kerning: metric by default; optical only for poor tables or mixed fonts; check AV / To / Wa / LT at display size; judge white-space *area*, not distance.
- [ ] Colour: palette starts from the image (median cut / k-means, 5 swatches), harmony chosen by angle, every text pair checked — 4.5:1 normal, 3:1 large — and fixed by lightness only.
- [ ] One method.ac game per skill, in order: Kern Type → Shape Type → Color → Bézier → Boolean.

## 3. ASCII art generation and character density grids

Density is brightness, and the source decides everything. A flat source stays flat whatever the ramp. Prep the image first, pick polarity first, then width, then ramp, then dithering. (Lesson from Dec 7, 2026: the first pixxer moon — 80×24, flat 96×48 source, classic ramp, no dithering — was not good enough. The deep training that fixed it is in `training-log-ascii.md`; the dedicated `ascii-art` skill was merged back into this section.)

### Polarity — decide this before anything else

- **Light glyphs on a dark background** (terminal, dark Pinterest pin, Aseem's usual look): bright pixel = DENSE glyph (`@`). Dark pixel = space.
- **Dark glyphs on light paper**: bright pixel = space. Dark pixel = `@`.
- Get it backwards and the picture is a negative. Always render the text back to an image on the intended background and check before delivering. `Invert` on generator sites flips this mapping.

### Luminance — weighted, never averaged

- BT.601 (default, SD): L = 0.299·R + 0.587·G + 0.114·B. BT.709 (HD sources): L = 0.2126·R + 0.7152·G + 0.0722·B. Green counts most, blue least.
- Plain average (R+G+B)/3 washes greens out and crushes blues. L is 0 (black) to 255 (white).
- Mapping: each output cell is a block of source pixels; take its average L and map it to a character by ink density. In a ramp sorted light→dark, index i = round((1 − L/255) × (N−1)) for dark glyphs on light paper; reverse it for light glyphs on dark — bright pixels take the dense end. Dark pixels → dense characters (@, #), bright pixels → space or period, on the correct polarity.

### Cell sizing / aspect correction

- Monospace glyphs are ~2× taller than wide. Without correction a 100×100 grid stretches vertically like a funhouse mirror. Rule: rows = cols × 0.5 × (image height / image width). Factor 0.45 (station255) to 0.52 (asciiartgenerators) depending on the font; 0.5 is the safe default.

### Width — the detail knob

| Width (cols) | Use for |
|---|---|
| 20–40 | Icons, tiny logos |
| 40–80 | Bold/simple output, logos, silhouettes, retro sprites |
| 80 | The old default — the floor, not the target. Too low for a photo |
| 120–160 | Portraits and faces, detailed scenes |
| 160–200 | Detailed photographs, hero images |
| 200–240 | Maximum most generators allow; only for very detailed sources |

Rule: find the smallest width where the subject is recognisable, then improve with contrast and a longer ramp — do not just add width. More width = longer lines, more characters, more noise on busy photos.

### Ramps — the tone knob (ordered dark → light)

| Ramp | Characters | Best for |
|---|---|---|
| Classic 10 | `@%#*+=-:. ` | Everything. Safe default, bold, readable everywhere |
| Minimal 5 | `@#:. ` | High-contrast posters, icons |
| Blocks | `█▓▒░ ` | Solid poster look, retro BBS, logos |
| Detailed / Bourke 70 | `$@B%8&WM#*oahkbdpqwmZO0QLCJUYXzcvunxrjft/\|()1{}[]?-_+~<>i!lI;:,"^`'.` | Photos, portraits, smooth gradients. Busy up close |
| Binary / Matrix | `01` | Hacker / Matrix aesthetic |

Ink coverage for scale: `@` ≈ 35%, `#` ≈ 28%, `*` ≈ 15%, `:` ≈ 5%, space 0%. A glyph in the wrong position makes a bright speck in a shadow or a dark blotch in a highlight. Short ramp = chunky poster, hard steps. Long ramp = smooth shading, more apparent detail, more noise on flat areas. A space at the end of a custom ramp leaves bright areas blank.

### Dithering — what kills banding

256 grey levels crushed into 10–70 steps band on smooth gradients (skies, cheeks, terminator shadows) without it.

| Method | How it works | Look |
|---|---|---|
| None | Direct quantisation | Honest hard steps. Good for logos |
| Floyd–Steinberg | 100% of the error to 4 neighbours: 7/16 right, 3/16 bottom-left, 5/16 below, 1/16 bottom-right | Smoothest, photo-real. Default for photos/portraits |
| Atkinson | 75% of the error to 6 neighbours, 25% discarded | Punchier, higher local contrast, vintage Mac / retro |
| Bayer 4×4 | Ordered matrix threshold | Visible retro grid, vintage display feel |

Use Floyd–Steinberg for portraits and photos, Atkinson for retro/arcade, none for logos and thresholded silhouettes. Histogram equalisation first spreads clustered midtones so they do not collapse into one or two glyphs.

### Braille HD — 8× the spatial detail

Unicode Braille Patterns U+2800–U+28FF: each character is a 2×4 dot cell, 256 patterns, 8 picture points per character. At the same width, braille samples 2× as many columns and 4× as many rows as a ramp — 8× the detail. Dot bits: left column top→bottom 1, 2, 3, 7 (0x01, 0x02, 0x04, 0x40); right column 4, 5, 6, 8 (0x08, 0x10, 0x20, 0x80). Code point = `0x2800 + bits`.
- Best for faces, fine lines, small text inside text. Each dot is on/off only — tone comes from dithering alone, so always use Floyd–Steinberg with braille.
- It is Unicode, not ASCII: needs a braille-capable font. DejaVu Sans Mono shows tofu boxes; DejaVu Sans renders it. Warn Aseem before delivering braille.

### Colour ASCII — a second channel, not a better ramp

- Per-cell average RGB as ANSI truecolour foreground: `\x1b[38;2;R;G;Bm` + character, or HTML `<span style="color: rgb(R,G,B)">`. The character still carries the brightness; the colour carries the hue. Colour does not rescue a bad luminance map.
- Half-block mode: glyph `▀`, foreground = upper pixel, background = lower pixel — one terminal cell holds two vertical pixels. Plain-text paste drops the colour and keeps only the characters — say so when delivering.

### Prep the source — do this before converting

1. **Crop tight** on the subject. Background eats columns.
2. **Auto-levels**: stretch the 1st–99th percentile of luminance to the full 0–255 range. A narrow-range source uses only the middle of the ramp.
3. **Contrast 1.15–1.3** if it looks muddy; gamma <1 brightens mid-tones, >1 darkens them.
4. **Sharpen / edge-enhance** (Sobel) for portraits and logos — edges are the first thing a low-res grid loses. A Sobel operator finds sharp transitions and can replace the glyph with a directional one (/, \) for extra texture.
5. **High-contrast subjects** with a clear silhouette (logos, faces, animals) convert better than busy scenes. If the photo is busy, crop or simplify first. A converter cannot invent detail the source lacks.

### Generation pipeline

1. Load image (PNG/JPG/WebP/GIF first frame, ≤10 MB). Transparent areas = white.
2. Decide polarity for the intended background first.
3. Choose output width (start 120 for a photo, 160–200 for a hero; 40–80 bold only).
4. Compute rows with the 0.5 aspect factor.
5. Downsample each cell (box average) → per-cell RGB → BT.601 luminance. Optional: auto-levels, brightness/contrast/gamma, then histogram equalisation.
6. Dither (Floyd–Steinberg for photos, Bayer for retro, none for logos).
7. Map L → ramp index; optional Sobel edge glyphs; optional colour per cell.
8. Emit as fenced monospace text (TXT) or PNG/SVG/ANSI; check at actual size — squint test, zoom test, polarity test (see checklist).

### Worked examples

**Old failure (kept as reference):** 96×48 px flat disc on a white-to-light-grey gradient, 48 cols × 12 rows, ramp ` .:-=+*#%@`, no dither. Reference file: `~/workspace/goals/creative-design-training-for-doom/hidden_files/templates/ascii-sample.txt` (source image `ascii-test-image.png` in the same folder). Reading it: the disc edge shows the ramp in order — `. - + * # % @` — which is the whole mapping in one picture. If the disc edge had jumped straight from `.` to `@`, the ramp would be too short or the contrast too high. It failed as a photo because the source was flat and 80 columns was too coarse — the disc was ~30 cells wide, so craters smaller than one cell vanished, and no dithering meant the gradient banded.

```
                    :-+**+=-.
                 .-#@@@@@@@@%+.
.................+@@@@@@@@@@@@%:................
................:%@@@@@@@@@@@@@*................
................-@@@@@@@@@@@@@@*................
.................*@@@@@@@@@@@@%-................
.................:+%@@@@@@@@@#-.................
...................:=*#%%%#+-...................
................................................
::::::::::::::::::::::::::::::::::::::::::::::::
```

**The fix — moon:** `ascii-moon-160-bourke-fs.txt` in the templates folder (160×80, Paul Bourke 70-char ramp, Floyd–Steinberg, BT.601, auto-levels, contrast 1.15). Disc, terminator and craters all read; rendered back to an image and verified — correct polarity, no banding. The same moon with no dither bands visibly on the terminator; with classic 10 + Floyd–Steinberg it is bolder and poster-like with less crater detail; braille HD (`ascii-moon-160-braille-fs.txt`) is the sharpest.

**The fix — portrait:** `ascii-portrait-120-bourke-fs.txt` (120×77, Bourke 70 + Floyd–Steinberg, contrast 1.2). Head, hair, eyes, nose, mouth read at a glance. Braille (`ascii-portrait-120-braille-fs.txt`) is the sharpest shape, halftone-like, font-dependent. Classic 10 + no dither is bolder and loses cheek shading. (Sources were generated locally — textured moon, synthetic portrait — no real person's photo is used as a sample.)

**Recipe card:** Portrait/face — 120–160 wide, Bourke 70, Floyd–Steinberg, contrast 1.2. Logo/silhouette — 60–80 wide, blocks or classic, threshold or no dither. Retro/sprite — 60–80 wide, Atkinson, Matrix Green or Amber. Hero photo — 160–200 wide, Bourke 70, Floyd–Steinberg. Finest detail — braille + Floyd–Steinberg, braille-capable font only.

### Section 3 checklist

- [ ] Polarity right for the background? (Render it back and look — a negative means the ramp is flipped.)
- [ ] Luminance by BT.601 (BT.709 for HD), never a plain average.
- [ ] Rows = cols × 0.5 × (height/width); width matched to the subject, not 80 by habit (40–80 bold, 120–160 portraits, 160–200 detailed photos).
- [ ] Ramp chosen and stated (simple 10-char by default, Bourke 70 for photos, blocks for posters); reversed for dark backgrounds.
- [ ] Source prepped first: cropped tight, auto-levels, contrast 1.15–1.3.
- [ ] Dithering chosen on purpose: Floyd–Steinberg for photos, Atkinson for punch, Bayer for retro, none only if banding is wanted.
- [ ] Output viewed in a monospace fenced block at actual size; squint test (subject still reads), zoom test (characters clean, not noise), polarity test.
- [ ] High-contrast subject only. If braille: warned about font support. If colour: destination supports ANSI/HTML.

### Honest limits

- ASCII is coarse by nature: 120 columns is a 120-pixel-wide picture. Detail smaller than one cell is gone forever.
- Source quality decides the result. A flat placeholder stays flat; a low-contrast photo stays muddy until contrast/auto-levels are applied.
- Flat mid-tones + long ramp + Floyd–Steinberg can make visible texture noise on uniform areas — use the classic ramp there.
- Braille is Unicode, not ASCII, and needs font support. Colour ASCII needs ANSI/HTML support at the destination.

## 4. Alight Motion XML integration

The XML is a set of instructions, not a video — scene holds the constants, layers hold the design, keyframes hold the motion, and anything the file does not carry (fonts, media) must be replaced by hand.

**Honest caveat: Alight Motion XML built here follows real exported structure and parses clean, but in-app import has NOT been verified — Aseem must import it on his phone (Templates → Upload) and check fonts, layers and timing.**

### Structure of a real exported project XML

Root: `<scene>` with project metadata as attributes: `title, width, height, exportWidth, exportHeight, precompose="dynamicResolution", bgcolor="#ff000000"` (AARRGGBB), `totalTime` (milliseconds), `fps="30"`, `modifiedTime, amver, ffver, am="com.alightcreative.motion/5.0.249.1002172", amplatform="android", retime="freeze", retimeAdaptFPS="false"`.

Children of `<scene>`, in layer order (top layer last in the file — check stacking after import):
- `<media uri="..." filename="..." width="..." height="..." />` — media registry; layers reference media by `am:` URI. The XML does not necessarily contain the media itself.
- `<bookmark t="6516" />` — bookmarks in milliseconds.
- `<text id="..." startTime="0" endTime="2066" fillType="color|gradient" size="36.000000" font="imported?name=Caranda Personal Use.ttf" wrapWidth="2024" align="center">` — text layer. `font` is `googlefonts?name=Roboto&weight=900` or `imported?name=...ttf`. `<content>Super Animation</content>` holds the text.
- `<shape id="..." label="Rectangle Glow" startTime endTime fillType="color" blending="linear-dodge" s=".rect">` — shape layer; `s=".rect"` / `s=".circle"`; a `<path d="M -100 -100 L 100 -100 ... Z">` can define a custom shape.
- `<embedScene id="..." label="Group 1" ...>` — a nested scene (group), itself containing a full `<scene>` with its own layers.
- `<fillColor value="#ff000000" />`, `<gradient type="linear" startColor endColor start="0,0" end="1,1" />` — fill, inside the layer.

Transform, inside every layer:

```xml
<transform>
  <location value="909.897461,514.706177,0.000000" />
  <scale value="1.507813,1.507813" />
</transform>
```

`location` is x,y,z in project pixels (centre of the 1080×1920 canvas is 540,960); `scale` is a multiplier (1.0 = 100%). A plain `value="..."` means constant; keyframes replace it with `<kf>` children.

Effects, inside a layer:

```xml
<effect id="com.alightcreative.effects.motionblur3" locallyApplied="false">
  <property name="tune" type="float" value="4.000000" />
  <property name="usePos" type="bool" value="true" />
</effect>
```

Real effect ids seen in exports: `motionblur3`, `motionblur4`, `flip3`, `swing2`, `tile`, `zoomblur3`, `oscillate3`, `exposure`. A `<property>` is `<property name="..." type="float|bool|color|vec2" value="...">` or contains `<kf>` children for animation.

Keyframes: `<kf t="0.992126" v="1.550000" e="cubicBezier 0.0 0.9381886 0.58 1.0" />`
- `t` is normalised 0.0–1.0 within the layer's startTime–endTime span (real exports also show `t="0.007874"` — a frame fraction — so always treat t as a fraction of the layer, never as milliseconds).
- `v` is the value at that time (a scalar, or `x,y` / `x,y,z` for vectors).
- `e` is the easing for the segment *leaving* that keyframe: `cubicBezier x1 y1 x2 y2` (four numbers) or named easings seen in exports, e.g. `elastic 0.1614428 1.0 0.21850264 1.0`. A keyframe with no `e` holds its value until the next keyframe.
- Mapping from Section 5's easing math: GSAP `power4.out` = `cubicBezier 0.19 1.0 0.22 1.0`; `power2.inOut` = `cubicBezier 0.42 0.0 0.58 1.0` (seen verbatim in a real export); elastic recoil = the `elastic …` easing above.

### How design outputs map into Alight Motion layers and keyframes

| Design output | Alight Motion target |
|---|---|
| Type style (display / heading / caption) | `<text>` layer: `size`, `font` (googlefonts name + weight), `fillColor`, `align`, `wrapWidth`; one layer per hierarchy level, never two sizes in one layer |
| Colour (palette, tonal ramp) | `bgcolor` on `<scene>`, `<fillColor value="#ffRRGGBB">` on shapes/text (note: Alight colours are AARRGGBB, alpha first — #ff = opaque), `<gradient>` start/end colours |
| Bézier curve / easing | `<kf e="cubicBezier x1 y1 x2 y2">` on the animated property; the curve's handles are the easing's control points |
| ASCII frame / density grid | Not a native layer — render the ASCII as a PNG (monospace, from Section 3) and place it as a `<shape fillType="media">` / media layer, or set it as a `<text>` layer's `<content>` in a monospace font at a small size; animate its opacity/scale, never its characters |
| Moodboard direction | The scene itself: `bgcolor`, one accent `<fillColor>`, the display `<text>` layer — the board's properties become the scene's constants |
| Timeline (Section 5) | One `<text>`/`<shape>` layer per timeline track; each track's keyframes become `<kf>` entries with matching `t` (fraction) and `e` |

### Export and import workflow

Export (from the app): open the project → Export → XML → save to phone storage / Drive. The file captures layers, keyframes, effects, timing and colours — not necessarily the photos, videos, audio or fonts.
Import (official Help Center flow): download the XML to the phone → open Alight Motion → Templates tab → Upload → select the XML → the app parses it and creates the project. On iOS: tap the file → Share → Alight Motion. A Project Package (Alight link / QR code) is a separate import path, not an XML import.
After import, check in this order: layers → text → fonts → effects → media → keyframes → timing → overall composition. Then replace placeholders: tap a media layer → Replace; tap a text layer → edit wording; if a font is missing, substitute an installed one and re-check size, spacing, line breaks and animation timing — changing a font changes the text's dimensions.
Retiming rule: XML presets only work reliably when source and target share frame rate and resolution. If they differ, multiply every keyframe `t` by (target fps ÷ source fps) — or rebuild at the target settings. Total time is in milliseconds; keyframe `t` is a fraction, so a 30fps→60fps move doubles the frame count but leaves `t` alone if totalTime is also doubled — check both numbers.

### Minimal valid example

Reference file (validated, parses clean): `~/workspace/goals/creative-design-training-for-doom/hidden_files/templates/alight-motion-minimal.xml` — "DOOM — Kinetic Title", 1080×1920, 30fps, totalTime 2000ms: background `<shape>` rect, border-frame `<shape>`, headline `<text>` "DOOM" (Archivo Black 192px, #F2F0E9) animating location 1040→960 and scale 0.8→1.0 over t 0.0–0.3 with `cubicBezier 0.19 1.0 0.22 1.0` (power4.out), motionblur3 effect, and a meta-label `<text>` (Space Mono 36px, acid #C8FF00) with the coordinate stamp as its content. An earlier preset in the same folder, `beat-zoom-preset.xml`, also parses clean. Do not paste a new XML from memory — start from one of these validated files and edit it.

### Troubleshooting

- File not visible → wrong location / wrong import path; use Templates → Upload.
- Import fails → corrupt or incompatible file; re-download, check the extension, check the app version against the `amver` in the file.
- Fonts missing → the original font is not on the device; substitute and re-check size/spacing/line breaks.
- Effects missing → the effect id is not available in this app version; replace it.
- Media missing → external media was not in the XML; replace the layer's media manually.
- Project loads wrong → version/resource differences; keep the original XML as a backup, preview the timeline before exporting.
- Import is slow / app crashes → large or complex project; close other apps, test a smaller file first.
- A project can import successfully and still not look identical — fonts, media, effects and version differences all change the result.

### Section 4 checklist

- [ ] Scene attributes set first: 1080×1920, fps 30, totalTime in ms, bgcolor AARRGGBB.
- [ ] One layer per design element; text layers carry exactly one hierarchy level.
- [ ] Every animated property has ≥ 2 keyframes; `t` is a fraction 0–1 of the layer; `e` is a cubicBezier (or named elastic) on the leaving keyframe.
- [ ] Colours written as #ffRRGGBB; fonts referenced by installed name; no media the XML does not carry.
- [ ] XML parses (well-formed) before it goes near the phone; import via Templates → Upload; check layers → text → fonts → effects → media → keyframes → timing, in that order.
- [ ] If fps/resolution differ from the source, retime keyframes by the fps ratio.

## 5. Composition, motion, easing, and executable templates (first prompt)

### Composition & typographic hierarchy

Sources: type.method.ac (Kern Type), shape.method.ac (Shape Type), color.method.ac (Color Game), Webflow brutalism guide, Agence Wagner progressive-reduction guide, Swiss grid. Swiss rules: 12-column grid, 8px baseline, opacity not hue for hierarchy, one accent, flush-left ragged-right, asymmetric 3+9 spans. Brutalist rules: lack of organisation, broken symmetry, crowded layouts, clashing colours, eclectic type, minimal CSS. Start from zero CSS, one system font, no gradients/shadows, page < 50 KB — then add back only what the hierarchy needs.

### ASCII & procedural texture matrices

Density is brightness — dark = dense glyphs (@#), light = space; grain must move every frame or it reads as dirt on the lens. Grain = per-pixel hash animated by frame; chromatic aberration = R/B sampled radially offset, offset grows with distance from centre, green is reference; scanlines = sin(y·π) every 2px; vignette = 1 − dot(d,d). See Section 3 for the full luminance/ramp/dithering rules. Reference shader: `~/workspace/goals/creative-design-training-for-doom/hidden_files/templates/grain-ca-scanlines.frag` (one-pass GLSL: hash grain, radial chromatic aberration, sin scanlines, vignette).

### Motion graphics & easing mathematics

The slope is the speed — ease-in leaves, ease-out arrives, in-out is an S-curve; cut on the beat by staggering from the centre, not from the edge.

- Ease is one function progress = f(t). Cubic Bézier: B(t) = (1−t)³P0 + 3(1−t)²tP1 + 3(1−t)t²P2 + t³P3.
- GSAP power1–4 = t²..t⁵; out(t) = 1 − in(1−t); back overshoots past 1 (constant 1.70158); elastic = decaying sine; slope of the curve IS the speed — flat = still, steep = fast.
- GSAP stagger object: amount / each / from: "center" | index | "random" / grid:[rows,cols] / axis / ease; number = seconds between starts.
- Pick the ease by the job: entrance = power3.out or back.out; beat pulse = power2.inOut with yoyo; settle = elastic.out(1, 0.4); exit = power2.in (leaves fast, no settle).

### Executable code templates

One timeline = one reel beat — every motion is a declared track with a named ease, so the same beat replays identically in HTML, GLSL or Alight Motion. Reference templates (validated, in `~/workspace/goals/creative-design-training-for-doom/hidden_files/templates/` — use them, do not rewrite from memory):

- `kinetic-title.html` — Canvas + GSAP (3.12.5 CDN): char-split kinetic title, stagger from centre, beat pulse, elastic settle, animated canvas grain.
- `grain-ca-scanlines.frag` — GLSL one-pass post shader: hash grain, radial chromatic aberration, sin scanlines, vignette.
- `beat-zoom-preset.xml` — Alight Motion preset skeleton (1080×1920, 30fps): scene/text/transform/effect/property structure following real exported XMLs (oscillate3, zoomblur3, exposure, motionblur3). XML well-formed (parsed).
- `timeline.json` — JSON timeline schema: tracks of tweens with at/dur/from/to/ease/stagger, mapping 1:1 to gsap calls. JSON valid (parsed). Example track: entrance, target `.char`, at 0, dur 0.7, ease power3.out, from {rotate: 6, yPercent: 110}, stagger {each: 0.03, from: "center"}; beat-pulse at 0.9, dur 0.18, power2.inOut, yoyo; settle at 0.9, dur 0.3, elastic.out(1, 0.4).

### Section 5 checklist

- [ ] Grid and type ladder set before any decoration is added.
- [ ] Grain / texture animated per frame; scanlines and chromatic aberration follow the formulas above.
- [ ] Every motion names its ease; stagger comes from the centre on the beat.
- [ ] One timeline = one reel beat; the same beat is declared once and rendered in HTML, GLSL, or Alight Motion from that declaration.
- [ ] Templates used from the validated folder, not rewritten from memory.

## Sources

- method.ac games: type.method.ac (Kern Type), shape.method.ac (Shape Type), color.method.ac (Color Game), bezier.method.ac (Bézier Game), boolean.method.ac (Boolean Game).
- ASCII: vuiz.net, asciigenerators.com, station255.com, asciiartgenerators.com.
- Editorial / typography / kerning / Bézier / colour: agent-design-taste editorial-magazine guide, blunotech typographic-hierarchy guide, FontAtlas kerning guide, Ruby Midwest optical-vs-metric kerning, b2kit pen-tool trainer, Creatives Wall pen-tool curves, anonymous.com.sg palette-from-image, Tinta.
- Moodboard: Framekit moodboard guide (framekit.ai).
- Brutalist / Swiss: Webflow brutalism guide, Agence Wagner guide, Swiss grid references.
- Alight Motion: alightmotionsapp.org XML guide; real exported Alight Motion XML files (4.0–5.0, Android).
- Training logs: `~/workspace/goals/creative-design-training-for-doom/hidden_files/training-log.md`, `training-log-2.md`, and `training-log-ascii.md` (deep ASCII training; source skill `~/workspace/custom-skills/ascii-art/`).
