# Pixxer

Creative Design & Motion Engine for Aseem — Pinterest-level graphic design, method.ac design principles, ASCII art, and Alight Motion XML. Built Dec 7, 2026 from Doom's Creative Design training (first prompt, 4 levels, Dec 6–7; second email, 4 missing modules, Dec 7). Aseem ordered this skill explicitly on Dec 7, 11:12 IST. ASCII section deepened Dec 7, 15:46 IST from the ascii-art deep training (merged back in at his order). Source-image-first redo Dec 7, 16:13 IST: the source image is the style unlock, and pixxer chooses the style that suits it — it does not wait to be told one.

Use this skill whenever Aseem asks for a Pinterest pin, wallpaper, poster, reel visual, moodboard, ASCII art, or an Alight Motion preset / XML. Apply its rules directly; do not re-derive them from scratch.

## Core rule

Hierarchy comes from scale + whitespace + one accent, never from decoration. Grid first, type does the work, everything else is removed.

## 0. Source image first — the style unlock

If Aseem gives any AI any source image, that image unlocks its peak creativity for all styles. The source image is the style unlock: the AI extracts from it, then rebuilds in any style. No source image, no guessing from a bare word — ask for one, or work from the prompt description the same way. This section runs before Sections 1–6 on every job that has a source image or a described look.

### Style is not subject

Style is how the picture looks: medium, light, palette, composition, camera angle, lens feel, depth of field, texture (grain, paper, brushwork), and mood. Subject is what it shows: the person, product, building, logo, character, words on a sign. Borrow the style, never the subject. Reproducing the reference's subject, composition and details together is copying. Change the subject and the composition, keep the treatment. Describe visual qualities, never "in the style of [living artist]". Leave out faces, logos and trademarks from a reference you do not own, and upload only images you are allowed to share.

### Extract the Design DNA first

Read the source image and write it down in concrete values — hex colours, approximate sizes, named fonts — before making anything. One source, one reference, one clear role per image.

| DNA field | What to extract |
|---|---|
| Layout / composition | Grid, centred / asymmetric / layered, content zones and their relationships, alignment, margins, eye path (first → second → third), aspect ratio |
| Palette + proportions | 5 dominant swatches with hex + approximate % of the frame each covers (big quiet background first, mid-ground masses, small vivid highlights). Raw extraction is the start, not the palette — refine it: cut, mute, widen the value range, keep one accent (see Section 2C) |
| Texture / material | Matte, glossy, paper grain, noise, fabric, metallic; overlay effects (grain, halftone, blur, duotone); shadow style (none, soft, hard, long, coloured); flat or layered depth |
| Lighting | Direction, hardness, colour temperature, contrast (lifted blacks? crushed shadows?), highlights vs shadows |
| Mood | What it feels like before you can describe it — calm, uneasy, warm, lonely, cinematic — and how it is achieved ("uneasy: low contrast, off-centre subject, heavy negative space above") |
| Medium / era | Oil, gouache, watercolour, 35mm film, 3D render, vector, pencil, screen print; era as compression (one era word instead of twelve attributes) |
| Type feel | If text is present: serif / grotesk / mono, weight, size, tracking, tone of the headline (formal, playful, poetic, provocative, minimal) |
| Copy tone | Headline voice and register the image implies |

Then strip the subject out and keep a reusable style line: "warm morning light from the side, matte linen texture, cream + terracotta + sage palette, eye-level framing, shallow depth of field, calm and handmade" — no person, no product, no place in it.

### The four levers of style

Every style decomposes into four levers, pulled independently: **medium** (what it pretends to be made of — the single most powerful word, it constrains texture, edge quality and colour behaviour), **era**, **palette** (which colours, in what proportion, with what relationship), **mood** (paired with how it is achieved). Name all four before building. Pick one medium only — stacking several styles ("film grain, anime, oil painting, 3D") is a mistake.

### Style strength

When the tool takes a style reference directly (Midjourney `--sref`, Flux/SDXL IP-Adapter, Nano Banana / Gemini image upload): `--sw 50` = loose matching, `--sw 100` = default, `--sw 300` = heavy locked-in look. In a plain chat/image tool with no strength slider, control strength in words: "borrow only the palette" (weak), "borrow palette + texture" (medium), "restyle the whole scene in this medium" (strong). One change at a time — a new pose, new background, new costume and new medium all at once makes it impossible to tell which instruction caused an unwanted change. Establish the treatment first, then edit.

### Choose the style — pixxer thinks, then creates

Pixxer does not wait for Aseem to name a style. It reads the source image / prompt description — mood, subject, audience, use — scores which styles fit, picks one, states the reason in one line, then creates in that style.

**Style-decision rule:**
1. Read the brief: mood (from the DNA), subject, audience, use (pin / wallpaper / reel / poster), and what the pin must do (sell, save as inspiration, teach, plan).
2. Score the styles against it — brutalist (shouts, pattern interrupt, statement), editorial (whispers, story, magazine authority), minimal (calm, expensive, quiet luxury), anime (hype, character, glow), fashion / interior / food / travel (see Section 6 genre map).
3. Pick the highest scorer. If two tie, pick the one that contrasts most with what surrounds it in the feed.
4. State the choice in one line before the work: "Style chosen: Editorial — because the source is soft morning light and the pin must tell a story, not shout."
5. Create in that style only. One style per piece (Section 1 checklist).

Quick scoring guide: soft light + warm palette + story to tell → Editorial. Hard contrast + one loud idea + statement → Brutalist. Quiet palette + lots of empty space + premium feel → Minimal. Character + glow + hype → Anime. A clear plan / list / how-to → the genre's own look from Section 6 (checklist, collage, map pin).

### Workflow

1. Source image in (or a prompt description, treated the same way). Give it a role: "image 1 = content, image 2 = style reference" — never "make it like this".
2. Extract the Design DNA table above. Keep the source in view; compare the result against it, never from memory.
3. Strip the subject, keep the style line. Name the four levers.
4. Choose the style by the decision rule above, state why in one line.
5. Build in that style using Sections 1–6 (type ladder, palette, genre copy).
6. Check subject and style separately: is the subject still the right one, with no reference objects leaked in? Is the treatment consistent across subject and background?
7. Refine one property at a time: too strong a colour shift → narrow to texture alone; barely changed → replace vague adjectives with visible traits ("broad opaque strokes, simplified edges, limited colours").

### What NOT to do

- Do not trace or copy the source image, its subject, or its exact composition.
- Do not keep the source's subject when the new pin needs a different one.
- Do not let reference objects leak in (the vase, the book, the logo from the style image).
- Do not let one genre become the default — space/dark is one genre among many, never the fallback. When no genre is named, the style-decision rule above picks, it does not default to space.
- Do not stack several references with conflicting styles; start with one.
- Do not expect an exact match — image models reinterpret on every run, plan for a few iterations, and keep source + reference + prompt together for a matching series.

### Worked example — AI chooses the style (non-space source)

Source image (given by Aseem): a fashion photo — a woman in a cream linen shirt against a warm terracotta wall, soft morning light from the left, shot eye-level, shallow depth of field, matte linen texture, calm and handmade.

Design DNA extracted: palette cream #F7EFE3 ~55%, ink #2B2118 ~15%, terracotta #B4552D ~15%, sage #7A8B6F ~10%, warm white #FFF8ED ~5%; texture matte linen + fine grain; light soft, warm, from the left, lifted shadows; mood calm, handmade, slow morning; medium photograph, editorial; type feel — none in the source, so the pin supplies it.

Style chosen: **Editorial — because the source is soft morning light with a story to tell, and the pin is a fashion feature, not a statement.** (Brutalist scored low: the light is soft, not hard; the mood is calm, not loud. Minimal scored second: the palette is quiet, but the photo has a story and a face, which editorial carries better.)

Rebuild 1 — Editorial pin (1000×1500): warm paper #F7EFE3, kicker `FASHION / 04` (Inter 12px, +0.14em, terracotta #B4552D), headline "Linen, Worn Soft" (Fraunces 56px/1.07), deck "Three shirts, one slow morning." (Source Serif italic 21px), hero photo full-bleed below the headline, body 62ch, pull quote "Soft is not simple. It is worn in." (32px Fraunces italic), caption 13px Inter. Title: "Linen Shirts for Slow Mornings: 3 Easy Outfits". Description: "Cream linen, terracotta walls and soft morning light — three easy linen outfits for a slow, handmade wardrobe. Save this calm fashion inspiration."

Rebuild 2 — same DNA, Brutalist pin: black #0A0A0A background, headline "LINEN" (Archivo Black 192px, cropped by the top edge), one terracotta #B4552D meta-label in Space Mono 12px bottom-left `[FABRIC.001 // LINEN, CREAM, TERRACOTTA]`, 1px border frame inset 24px, no photo, no shadow. Same source, different style — the palette and the calm mood survive, the subject and the treatment change. The same DNA also rebuilds as Minimal (cream field, one small centred serif line, terracotta accent only) and as an ASCII portrait (Section 3, 120 wide, Bourke 70, Floyd–Steinberg).

### Section 0 checklist

- [ ] Source image (or prompt description) read first; Design DNA table written in concrete values before anything is made.
- [ ] Style and subject separated; style line has no subject in it; no reference objects leak into the output.
- [ ] Four levers named (medium, era, palette, mood); one medium only.
- [ ] Style chosen by the decision rule and stated in one line with its reason — never defaulted to space/dark, never waited on Aseem to name it.
- [ ] One style per piece; subject and style checked separately; refined one property at a time.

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

Worked example — editorial pin for a Japandi interior feature: kicker `HOME / 12` (Inter 12px, +0.14em, uppercase), headline "The Room Is Not Empty" (Fraunces 56px/1.07, -0.01em), deck "What a quiet room keeps, in three photographs." (Source Serif italic 21px), hero image full-bleed below the headline, body column 62ch, pull quote "Empty is not unfinished. It is unlabelled." set 32px Fraunces italic across 8 columns, caption 13px Inter with photographer credit.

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

Worked example — moodboard for Aseem's warm linen fashion direction: Question: "Is this direction soft and handmade, or crisp and tailored?" Clusters: (1) "Colour comes from fabric, not ink" — cream linen, terracotta walls, sage accents, matte texture; (2) "One warm signal per frame" — a single terracotta accent on cream; (3) "Type is quiet" — small serif headlines, mono meta-labels, lots of white space. Anti-references: neon streetwear, glassmorphism cards, purple gradients. Spec out: properties = warm neutrals + one terracotta accent + quiet type; boundary = no neon, no gradients, no glass; open question = serif or grotesk for long-form captions.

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

Worked example — palette from a source image (warm linen fashion photo: cream shirt, terracotta wall, sage accent, soft morning light): seed paper #F7EFE3, ink #2B2118, terracotta #B4552D, sage #7A8B6F, warm white #FFF8ED. Contrast, computed with the luminance formula above:
- #2B2118 on #F7EFE3 = 13.81:1 (AAA, body safe)
- #B4552D on #F7EFE3 = 4.30:1 (fails AA normal 4.5:1 — large text / UI only, never body)
- #7A8B6F on #F7EFE3 = 3.20:1 (AA large only — never body, never small captions)
- #F7EFE3 on #2B2118 = 13.81:1 (AAA, body safe on dark)
- #B4552D on #2B2118 = 3.21:1 (AA large only)
- Editorial pair: #2B2118 on #FFF8ED = 14.93:1 (AAA).
Ramp for the terracotta: #B4552D at stop 500, lighter stops toward #FBE9DC, darker toward #3A1E0E, spaced by perceived lightness; text on the light stops must be ink #2B2118, text on the dark stops cream #F7EFE3. For comparison, the VOID pin's acid #C8FF00 on #0A0A0A = 16.74:1 (AAA) — a rare accent that passes as text.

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

## 6. Pin copy & genres

No genre is the default. Space/dark is one genre among many, equal weight to the others — when a prompt names no genre, ask or pick from the brief, never fall back to space.

### General title & description rules (all genres)

- Format: vertical 2:3, 1000×1500 px. One clear idea per pin.
- Title: max 100 characters, but only the first ~40 show in the feed — put the main keyword + the payoff in the first 40. Under 20 characters is too generic. Range to write for: 40–100 characters.
- Description: max 800 characters (500 in bulk upload). It does NOT show in the home/search feed — Pinterest uses it for search matching and it is read only when someone opens the pin. Sweet spot: 150–400 characters, 2–3 natural sentences. Structure: keyword lead in the first 50–75 characters → 1–3 sentences with 2–3 related phrases → call-to-action at the end.
- Keywords: 1 primary keyword + 2–3 supporting phrases, written as natural sentences. Never a comma-separated keyword list — Pinterest treats that as spam. Title is the strongest ranking signal; keywords also belong in the description, board title/description, alt text, on-image text (Pinterest OCRs it), and the destination URL. Alt text: 500 characters, describe the image plainly, main keyword once.
- Hashtags: effectively dead — not clickable, no hashtag feed; since Oct 2023 Pinterest strips the `#` and treats the word as a plain search term, and its own SEO guidance does not mention them. Skip them; spend the characters on sentences. Use Pinterest topic tags instead (up to 10, chosen from Pinterest's list, invisible to viewers). Note: hashtag-heavy descriptions are still common on wallpaper pins in the wild — common, not required, not recommended.
- Call-to-action: explicit CTAs lift click-through (~15–20% in one 2026 analysis, directional not official). Use: "Shop the bundle", "See options", "Grab the free planner below", "Printable plan on the blog", "Tap to see the full routine".
- Fresh copy per pin, even for the same link — repetitive near-duplicate pins are treated as spam. Link must match the pin; the landing page must deliver exactly what the title promised.
- Specific beats vague: concrete titles (number, time, price, place, audience) beat generic ones by ~60–90% on CTR + saves in a 240-pin 2026 test.

### Genre map

One line per genre: look + title formula + description formula + example.

**Space / dark aesthetic** — Look: full-bleed vertical, deep black, glowing nebula core (purple/blue/magenta), dense starfield, silhouette for scale, little or no on-image text; OLED-friendly dark area for clock/icons. Title formula: mood + subject + use + `4K`. Description formula: mood + colours + where it fits (phone/desktop, OLED) + tags as words. Example title: "Black Galaxy Space Nebula – 4K Starfield Wallpaper". Example description: "Black galaxy wallpaper featuring a stunning dark nebula, glowing stars, and deep-space cosmic details. Perfect for a beautiful black space aesthetic on your phone."

**Anime / manga** — Look: vertical character close-up or collage, bold aura/glow (purple, red, pink), high saturation, emoji in title, one iconic character/moment. Title formula: character + series first, then style/use + `4K / HD / Wallpaper`. Description formula: 1–2 hype sentences about the character/moment + a question to fans + use case (mobile / iPhone / Android / lockscreen). Example title: "Solo Leveling Wallpaper ⚔️🖤 | Sung Jin-Woo & Shadow Knight Aura". Example description: "The moment a weak hunter stopped fearing monsters… and monsters started fearing him 💀🔥 Would you accept the Shadow Monarch's power? 👀"

**Art / illustration** — Look: artwork shown framed in a room/mockup first (answers "how will it look on my wall?"), overlay states what it is: "Printable Wall Art", "Digital Download", "Set of 3". Title formula: subject + medium/style + room/use + format. Description formula: what it shows + medium/style + where it fits + sizes included + "digital download — no physical item shipped" + CTA. Example title: "Sage kitchen herb printable wall art, set of 3". Example description: "This croissant art print shows a simple café table moment — two cups of coffee and fresh pastries on a sunny checked cloth, illustrated in a warm retro cafe art style. Instant download — no physical item will be shipped."

**Nature** — Look: full-bleed vertical photo, usually no text on the image, golden hour/sunset, misty mountains, calm lake/ocean, strong colour mood; place often named. Title formula: place + mood + use. Description formula: mood sentence + use (wallpaper/phone background/mood board) + soft save CTA. Example title: "🌴 Golden Hour Serenity | Calm Ocean Sunset Aesthetic". Example description: "Soft sunset hues, gentle ocean waves, and peaceful tropical vibes. A reminder to slow down and enjoy the beauty of the present moment. Perfect for aesthetic inspiration and dreamy sunset wallpapers."

**Fashion** — Look: full-length outfit photo or flat lay on a plain surface, short bold overlay naming the look, consistent colours/fonts per creator, seasonal timing (pin ~2 months early). Title formula: keyword first — item + occasion + season + style, with numbers/budget/audience ("5 outfits", "under $100", "for moms"). Description formula: pieces + occasion + who it suits, keyword repeated naturally; affiliate disclosure near the start if links earn commission. Example title: "How to style wide leg jeans for fall: 5 casual outfits". Example description: "Looking for easy fall outfits with sneakers? These casual autumn looks show you how to style sneakers with jeans, midi skirts, and oversized blazers."

**Interior / home decor** — Look: bright, clean room photo (whole room, a close detail, or before/after), one clear promise in the overlay, neutral/warm or style-matched palette (boho, Japandi, Scandinavian, farmhouse, minimalist). Title formula: room + style + constraint (size/budget/situation) + number/payoff. Description formula (4 sentences): (1) main keyword in a natural sentence, (2) related details (materials, layout, pieces), (3) who it is for / problem solved, (4) what is on the other side of the click. Example title: "Small Living Room Ideas: 15 Cozy Layouts That Make Space Feel Bigger". Example description: "Small living room ideas for apartments: cozy layouts, a narrow sofa, floating shelves and neutral decor that make a tiny room feel bigger."

**Food / recipes** — Look: close-up, well-lit shot of the finished dish that reads small on a phone; short overlay naming the dish + its hook ("5-ingredient banana bread"); big readable fonts, script fonts cost clicks. Title formula: dish name first, then the appeal — easy, quick, healthy, one-pan, ingredient count, time, diet, method. Description formula: what it is + why it is good + when to make it; do NOT list ingredients/instructions on the pin — that kills the click. Example title: "15-minute garlic butter pasta for busy weeknights". Example description: "Creamy butternut squash soup, healthy and easy — a cozy make-ahead soup for busy weeknights, ready in one pot." Titles with a specific payoff (time/price/ingredient count) had a median click rate of 1.86% vs 0.49% for others (2,320 pins, 2026).

**Travel** — Look: tall destination photo with a short overlay ("3 Days in Lisbon"), like a magazine cover; variants per post: hero photo, list pin, packing/checklist pin, map/route pin, short video pin. Title formula: destination + type of help (itinerary, things to do, budget, packing, first-timer). Description formula: same destination + help words as the title + what the linked post delivers (day-by-day plan, map, prices). Example title: "3 day Lisbon itinerary for first-timers (with map)". Example description: "3-day Lisbon itinerary for first-timers, with a map and day-by-day plan — the best viewpoints, neighbourhoods to stay in, and what to skip." Personal-story titles ("Lisbon Diaries") save poorly; planning content saves.

**Quotes / typography** — Look: tall vertical, one quote centred, large serif or clean sans, max 2 fonts, clean beige/white/pastel background, high contrast, plenty of padding; no busy photo behind text (or a dark overlay / solid panel behind it). Title formula: `[mood/topic] + quotes`, short, ~30–60 characters, keyword first. Description formula: restate the quote's theme + who it is for + where to use it (morning routine, journal, wallpaper, lock screen); save CTA is usually implicit. Example title: "Calm morning routine quotes". Example description: "A calm morning routine quote to start your day slowly. Save this for your journal, wallpaper or morning reset — soft, simple words for a quieter start." Relatability beats cleverness; readability at thumbnail size is ~35% of engagement.

**Minimal** — Look: extreme white/negative space, neutral palette (off-white, beige, cream, olive, soft pink, black text), one small centred serif phrase or one photo + short headline, one accent only. Title formula: `[number] + [topic] + [aesthetic word]` — keywords searchers use: minimalist, Japandi, Scandinavian, quiet luxury, clean girl aesthetic. Description formula: what the pin delivers + 2–4 related keywords naturally + soft save CTA. Example title: "30 Japandi Living Room Ideas That Feel Expensive". Example description: "5 cozy Scandinavian decor ideas for a calm, uncluttered living room — soft neutrals, natural wood and simple styling. Save this minimalist home inspiration for your next refresh."

**Brutalist** — Look: two sub-types — (a) graphic posters: enormous heavy black sans, type touching/cropped by edges, thick black rules and solid blocks, white background + one crude fluorescent accent, uneven margins, no decoration; (b) interiors/architecture: raw concrete, double-height ceilings, skylights, polished concrete floors, monochrome + muted tones. Title formula: short, blunt, statement-like — for posters the statement itself is the title; for interiors, descriptive + keyword-stacked. Description formula: descriptive keyword list + save-for-board CTA (inspiration, not a link click); more hashtag-heavy than other genres in practice. Example title: "FIGHT" / "EXPRESS YOURSELF" (poster) or "Massive brutalist artist loft featuring raw concrete architecture…". Example description: "Massive brutalist artist loft featuring raw concrete architecture, giant contemporary paintings, double-height ceilings, skylights, polished concrete floors, and luxurious industrial interiors. Perfect inspiration for billionaire creative spaces, modern art studios, brutalist homes, and Architectural Digest-style dream interiors." Pattern interrupt wins: surrounded by soft pastels, a sheet of enormous black type gets saved as design reference.

**Editorial / magazine** — Look: magazine-cover logic — cream/off-white canvas, large high-contrast Didone serif masthead (Didot/Bodoni-style), one hero photo full-bleed or framed, 2–3 small cover lines, contents list with page numbers, issue tag ("The Edit · Issue 12"); masthead and hero headline never the same size; 70/30 white-space split, type overlapping the photo edge ("frame-break"). Title formula: 40–70 characters, benefit + format + audience, or a question/curiosity line that still names the topic. Description formula: who it is for + what it covers + what the reader can do with it, complete sentences, keywords woven in, no hashtag row. Example title: "7 Editorial Pinterest Design Trends for Small Brands". Example description: "Learn how to give Canva Pins an editorial look using stronger typography, image crops, spacing, and consistent brand details. These practical Pinterest design ideas are made for bloggers and small brands." One headline max ~9 words on the image; the fuller title lives in the pin title field.

**Fitness** — Look: tall vertical, bold condensed type (Oswald, Montserrat/Poppins for a friendlier tone), mid-movement action photos (bottom of a squat, kettlebell swing — not static selfies), collage layouts for multi-move routines, checklist/printable graphics; high contrast, stripped back — black with white type, or bright lime with near-black type. Title formula: constraint first — time, equipment, level, then muscle group/goal. Description formula: what it is + who it is for → structure (rounds, moves, modifications) → what they get on click (printable/guide). Example title: "20 Minute Home Workout, No Equipment, Beginner Friendly". Example description: "A 20 minute home workout with no equipment, built for beginners. Four rounds of five moves, with the modifications for knees and wrists. Printable plan on the blog." Pins are saved as plans — a workout to try tonight, a challenge to start Monday. Calm, achievable, beginner-friendly beats extreme/intense; keep claims modest, no fast-weight-loss promises or medical claims.

**Tech / gadgets** — Look: clean single product photo, minimal clutter, 3–6 words of bold overlay text, high contrast, readable fonts; also desk-setup flat lays, numbered roundup infographics ("Top 10…"), comparison/pros-and-cons visuals, unboxing and setup-step photos, short video demos. Title formula: `[Product] + [Use case] + [Audience/Device] + (optional price]` — "Best…", gift guides, problem/solution framings dominate. Description formula: problem solved + key specs/features + CTA ("Shop bundle", "See options"). Example title: "Best Fast Chargers for iPhone: Reliable, Travel-Friendly Options". Example description: "The Aero Pro Standing Desk for professionals. Take your setup to the next level. This 72-inch standing desk offers massive room and vibrant RGB lighting. With adjustable height and anti-collision tech, you stay comfortable and focused in-game." Shopping-decision content wins — gift guides, bundles/starter kits, compatibility pins ("Best iPhone 15 cases — slim vs rugged"), price-bounded roundups — not random product photos.

### Section 6 checklist

- [ ] Genre named in the brief, never defaulted to space/dark.
- [ ] Title 40–100 characters, keyword + payoff in the first 40.
- [ ] Description 150–400 characters, keyword lead in the first 50–75, CTA at the end.
- [ ] Keywords as natural sentences, never a comma-separated list; no hashtags, topic tags instead.
- [ ] Fresh copy per pin, even for the same link; link matches the pin exactly.
- [ ] Title/description use the genre's formula from the map above, with that genre's example as the check.

## Sources

- method.ac games: type.method.ac (Kern Type), shape.method.ac (Shape Type), color.method.ac (Color Game), bezier.method.ac (Bézier Game), boolean.method.ac (Boolean Game).
- ASCII: vuiz.net, asciigenerators.com, station255.com, asciiartgenerators.com.
- Editorial / typography / kerning / Bézier / colour: agent-design-taste editorial-magazine guide, blunotech typographic-hierarchy guide, FontAtlas kerning guide, Ruby Midwest optical-vs-metric kerning, b2kit pen-tool trainer, Creatives Wall pen-tool curves, anonymous.com.sg palette-from-image, Tinta.
- Moodboard: Framekit moodboard guide (framekit.ai).
- Brutalist / Swiss: Webflow brutalism guide, Agence Wagner guide, Swiss grid references.
- Alight Motion: alightmotionsapp.org XML guide; real exported Alight Motion XML files (4.0–5.0, Android).
- Source image first: PhotoGenerAI style-reference guide (photogenerai.com), Vynoe image-to-prompt guide (vynoe.com), Lov Visual Clone Design DNA extractor (skillmd.com), Studio Matrx palettes-from-inspiration (studiomatrx.org), FreeAcademy style/mood/artistic reference (freeacademy.ai), Midjourney --sref / --sw via reupload.io.
- Training logs: `~/workspace/goals/creative-design-training-for-doom/hidden_files/training-log.md`, `training-log-2.md`, `training-log-ascii.md` (deep ASCII training; source skill `~/workspace/custom-skills/ascii-art/`), `training-log-pinterest-genres.md`, and `training-log-source-image.md` (source-image-first redo, Dec 7, 16:13 IST).
