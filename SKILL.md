# Pixxer

Creative Design & Motion Engine for Aseem — Pinterest-level graphic design, method.ac design principles, ASCII art, and Alight Motion XML. Built Dec 7, 2026 from Doom's Creative Design training (first prompt, 4 levels, Dec 6–7; second email, 4 missing modules, Dec 7). Aseem ordered this skill explicitly on Dec 7, 11:12 IST. ASCII section deepened Dec 7, 15:46 IST from the ascii-art deep training (merged back in at his order). Source-image-first redo Dec 7, 16:13 IST: the source image is the style unlock, and pixxer chooses the style that suits it — it does not wait to be told one.

Use this skill whenever Aseem asks for a Pinterest pin, wallpaper, poster, reel visual, moodboard, ASCII art, or an Alight Motion preset / XML. Apply its rules directly; do not re-derive them from scratch. Dec 9, 2026 integration: methods from public GitHub skills were folded in (Sections 7–13), in pixxer's own words, with a source credit per section — nothing copied verbatim in full.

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

### Sourcing from curated collections — the @aredotna habit

Source: @itsvicchang reel, Dec 10, 2026 ("follow and learn from them"). A moodboard starts stronger when its images come from a curated collection, not from a raw search.

- **Follow collectors, not feeds.** Accounts like @aredotna collect thought-provoking images into themed sets (examples: Chattering Teeth, Martin Murphy, Amelie Barnathan). One collection is already a moodboard — study the set as a whole, not one image at a time.
- **Steal the idea, not the image.** From each collection, write down the property it proves ("chaos held by one repeated shape", "warmth from one saturated ground") — that property goes into the moodboard cluster, the image itself does not.
- **One collection per board.** Two collections with different logics in one board makes a pile, not a decision document. Pick the collection whose property matches the board's yes/no question.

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

### Particle photo fields — be.of.dao Gather

Source: @lorem.ipsum.designs reel, Dec 10, 2026. Gather (be.of.dao) turns a photo into thousands of tiny particles, free, in the browser — no install, no account.

- **Photo in, particle field out.** Upload a photo; the tool rebuilds it as a field of particles that hold the image's shape and colours. Use it for pin backgrounds and hero images where a straight photo would be flat and a plain texture would be empty.
- **Keep the photo's palette.** The particles carry the source's colours, so run Section 0 first — extract the Design DNA, then check the particle version still reads as that palette at 236px feed width. If the particles scatter the palette, reduce the count or tighten the field.
- **One subject, one field.** A particle field works when the photo has one clear subject (a face, a diya, a chai glass). A busy photo becomes noise — crop tight first, same as Section 3.
- **Motion is the point.** A still particle field is a poster; an animated one (particles drifting, gathering, dispersing) is a reel visual. Animate the field slowly — a fast scatter reads as glitch, a slow gather reads as the image forming.

### Vox-style motion kit — three free sites

Source: @kewin.wav reel, Dec 10, 2026 ("3 Essential Websites for Vox Style Animations"). Vox-style explainers are clean motion graphics: flat shapes, one idea per beat, type that moves with the voice. Three free sites cover the kit:

- **resourceboy.com** — free textures and overlays. Use for paper grain, halftone, and subtle texture on flat vector shapes, so a flat explainer frame does not look digital-clean. Texture is a seasoning, not the dish — one texture per scene.
- **Quick Chromatic Aberration 3 (Gumroad)** — chromatic aberration effect (R/B offset, green as reference — same math as Section 5 above). Use it sparingly on a cut or a title hit: a brief RGB split on the beat sells the impact; aberration left on for a whole scene reads as a broken export.
- **sound-effects.bbcrewind.co.uk** — BBC Rewind free sound effects. Use for the small sounds a Vox-style piece needs: whooshes on transitions, pops on text reveals, a low thud on the drop. Sound is timed to the cut (Section 9's music map), never laid under the whole piece.

Rule for the whole kit: one effect per beat. Texture + aberration + sound all at once on one beat is noise; pick the one that sells that beat and leave the other two out.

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

## 7. Pinterest pipeline — ship the batch, not one pin

Source: `social-media-skills/pinterest-skill` (MIT, 0 stars, very new, Nov 2026). Pixxer designs the pin; this section ships it. A pin is a search result, not a post — its job is the save + outbound click, and it lives ~4 months, so treat it as an asset, not a post.

### The batch

- One page + your own photos → 3–5 genuinely different pins per page, each with its own picture. A colour swap is NOT fresh.
- Six layouts at 1000×1500: photo, split, grid, big-number fact, list, photo-only. Video pins from your clip/photos at 2:3 or 9:16, opening on the strongest frame.
- Workflow: read the page (final URL, headings, images) → plan distinct angles → render at 2× then scale down, fit the headline to its box, balance line lengths → write copy (Section 6) → check (below) → preview the batch in a home-feed mock at real size → schedule only after one clear yes → log every pin so a picture is never re-pinned to the same page.

### Copy rules (pipeline version)

- Search phrase first in every title; only ~40 chars show in the feed. Title ≤100 chars, description ≤800 (point in the first 500), alt text ≤500.
- No hashtags — dead on Pinterest. Link must be the page's final https URL — no shorteners or redirects.
- Pin → Board → Page must match: long clicks rank, bounces punish. Disclose AI imagery. Never fabricate engagement numbers.

### Spam-pattern checks — run before scheduling

- No look-alike pins for one page. No re-upload of an already-pinned picture (tracking params do not make it new).
- No one page to several boards in one day. ~1 pin/day/account. New pins for one page a week apart.
- Seasonal pins 90–45 days ahead.

### Scheduling and learning

- Schedule via WoopSocial (its approved Pinterest app, so pins are public from the start; free plan = 2 social accounts). WoopSocial does **not** send alt text — paste it manually in Pinterest after publishing.
- Needs a Pinterest business account with the website claimed; local Python 3.9+ and Pillow for the original scripts; no AI image generation, no Pinterest developer app needed.
- Judge only from day 30, ranked by outbound clicks per 1,000 impressions, then saves, vs your own pins — never vs other people's.

### Worked example

One blog page, "Linen shirts for slow mornings": pin 1 photo layout (hero photo, headline "Linen, Worn Soft"), pin 2 split layout (photo left, "3 easy outfits" right), pin 3 list layout ("3 shirts, one slow morning"), pin 4 big-number ("3 outfits"), pin 5 photo-only (texture close-up). Same link, five different pictures, five fresh titles/descriptions, scheduled a week apart, ~1/day.

### Section 7 checklist

- [ ] 3–5 pins per page, each a different picture and layout, not a colour swap.
- [ ] Title/description/alt text written, link is the final https URL, no hashtags.
- [ ] Spam checks pass: no look-alikes, no re-uploads, no same page to several boards in one day.
- [ ] Batch previewed at real feed size; scheduled only after one clear yes; judged from day 30 by clicks per 1,000 impressions.

## 8. Pin briefs and short-form video — SAVED, EDITS, and the hook

Sources: `social-media-skills/skills` — `pinterest-pin-design`, `capcut`, `reels-script` (MIT, 529 stars). These are planning/briefing skills: the agent plans and writes the brief, a human or an image tool renders the raster, the human executes the edit in CapCut.

### SAVED — the pin design brief (pinterest-pin-design)

- **S — Stop the scroll:** 1000×1500, 2:3 mandatory (other ratios get penalised/cropped); one focal point; lifestyle/in-context imagery beats product-on-white; parseable at ~236px feed width.
- **A — Anchor the keyword overlay:** the Pinterest-SEO keyword rendered large on the image (Pinterest OCR-reads it); ≤~6 words, bold, high contrast, readable at ~236px, top-third or centre; not a caption duplicate.
- **V — Visual brand system:** consistent template family (fonts/palette/layout); subtle logo/URL, **never bottom-right** — Pinterest's own icons cover that corner.
- **E — Every URL gets fresh variants:** 3–5 visually distinct designs per destination (Section 7); fresh pins drive ~90% of Pinterest website traffic.
- **D — Decide the format + hand off:** static pin = traffic workhorse (has the link); video pin 9:16, 6–15s = engagement; multi-slide/idea-style = awareness (historically no outbound link); board covers set the shelf aesthetic.

### EDITS — the CapCut edit plan (capcut)

- **E — Edit to the script:** load the beats; cut everything not in them; hook lands in the first seconds; last cut is the loop.
- **D — Drive the pace:** visual change every ~2–4s (jump cuts, punch-ins/keyframes, B-roll, text pops); beat-sync; scrub-test for dead stretches.
- **I — Ink the captions:** auto-captions + a mandatory accuracy pass (a wrong claim in a caption is a published error); style once, save the preset; sound-off first; SRT/VTT export when the copy travels.
- **T — Tighten sound + effects (the license gate):** license-check music BEFORE export — "Commercial use" tracks are reported cleared for TikTok/CapCut only; use platform-native audio, licensed tracks, or AI music; effects sparingly.
- **S — Ship safe + to spec:** right resolution/fps per destination; ToS hygiene (client/NDA work local-only, never synced); likeness/AI disclosure; export → schedule.

CapCut caveats, from the source skill: its June 2025 ToS grants ByteDance a perpetual, transferable, sublicensable licence to anything uploaded/synced (you keep copyright — it is a licence, not ownership). Free-library assets are personal-use only. Features migrate behind Pro over time — check the tier **before** building, or export may hit a paywall. **CapCut is banned in India since 2020** (stated in the skill) — plan the edit in CapCut's terms, execute it in an app Aseem can actually use (Alight Motion / AntiGem route, Section 4–5).

### Reels basics (reels-script)

- Reels are the discovery engine; most reach comes from non-followers. Hook window ~3s — verbal + on-screen text + striking first frame, layered, no intro/logo/"hey guys".
- Write the **muted version first** (most watch on mute). Watch-through is the top signal; sends-per-reach (DM shares) count ~3–5× likes for new reach.
- Length sweet spot ~15–35s, up to ~90s for tutorials. Front-load value, open a loop early, visual change every ~2–4s, engineer a loop/rewatch trigger. Plan the grid-safe cover frame — it cannot be edited after publish.
- Output is a production doc: shot – on-screen text – spoken – audio – timing. The hook must be true — bait-and-switch creates a mid-video retention cliff.
- Hook-writer / caption-writer specifics were **not** verified from the source (their SKILL.md files could not be opened directly) — only that they exist as "first line / first 3 seconds" and "captions for any platform". Do not quote rules from them.

### Worked example

Reel "3 linen outfits": hook in 3s — on-screen "3 shirts. One slow morning." + the terracotta wall in frame, muted-readable. Beats: outfit 1 (0–8s), outfit 2 (8–16s), outfit 3 (16–24s), loop cut back to the wall (24–25s). Visual change every 2–4s, captions checked word-for-word, music license-checked before export.

### Section 8 checklist

- [ ] Pin brief passes SAVED: 2:3, one focal point, keyword overlay ≤6 words readable at 236px, logo never bottom-right, 3–5 fresh variants per URL.
- [ ] Edit plan passes EDITS: cut to the script, pace 2–4s, captions accuracy-checked, music licensed before export, ship to spec.
- [ ] Reel hook lands in 3s, muted version works, loop/rewatch trigger planned, cover frame is grid-safe.

## 9. Measure a reference — reverse-engineer, then score the rebuild

Sources: `musknguyen-dev/rea-edit-media` (MIT, 0 stars, 1 commit, Dec 5 2026 — brand-new, unproven) and `NiazMorshed2007/reanimate` (MIT, 3,639 stars). Method, in both: measure, look, then name — never name a style before the frames are read.

### The loop

1. **Record** the reference: video + numbered frames at a fixed viewport/fps; for web animation, a headless browser at fixed viewport/fps, every CSS/Web Animations API animation found, per-frame position of tracked elements. Login-walled pages, YouTube and Loom cannot be recorded directly — hand it a screen recording.
2. **Spec:** one row per element per property — start, duration, from → to, easing, stagger. A row with "?" means the frames have not been read yet.
3. **Build** in the project's existing stack (CSS, Framer Motion, GSAP, three.js for web; CapCut / Premiere / After Effects / DaVinci / Final Cut / Alight Motion / VN / InShot / ffmpeg for video) — never introduce a new animation library for one rebuild.
4. **Verify:** film the copy the same way, compare timing/easing/pixels, produce side-by-side sheets.
5. **Repeat:** fix the biggest difference, re-film; usually 2–5 rounds. After 5, list residuals with reasons — never silently lower the threshold.

### What to measure (rea-edit-media, video/reel)

- **Music map:** tempo + beat grid, bass-weighted onsets, sections/breaks, drops located to ~5 ms with the exact frame at 24/25/30/60 fps, plus gap/riser lead-in.
- **Picture events:** cuts (including cuts hidden behind an effect), white flashes, inverted frames/strobes, cuts to black, dips/fades — each with offset from the nearest hit (ms) and beat index.
- **Motion:** per shot — push-in/pull-out, pan/tilt, shake, beat-synced zoom punches.
- **Colour:** blacks/mids/highlights, saturation, temperature/tint, crushed/clipped share per shot; compare vs your footage for slider directions; export the grade as a **.cube LUT**.
- **Text:** every line frame-accurate in/out, position, entry/exit animation (typewriter/wipe/pop/slide/fade), colour/stroke/shadow/box, font matched against bundled Google Fonts, WCAG contrast with concrete fixes; separate edit overlays from signs in the footage.

### Scoring the rebuild (rea-edit-media, target 85/100)

Events 30 (full points within half a frame, zero beyond 150 ms) · colour 20 · music 15 (accents within one frame of a real hit; every accented drop hit on its frame) · text 15 · motion 10 · pacing 10 · optional footage 15 (same-footage bonus). The report is a ranked "fix first" list, e.g. "nothing happens on the drop at 4.336s — put the cut there".

### Fidelity levels (reanimate, web animation)

- **Motion-faithful** (default): trigger, order, stagger, timing ±80 ms, easing family, distance; the look may differ.
- **Pixel-faithful:** adds fonts/sizes/colours/spacing/assets; ≤2% mean pixel mismatch.
- **Mixed:** cloned parts at one level, additions kept separate.
- Springs are fitted from overshoot/settle time, not read from source. A different fallback font changes every pixel in pixel-faithful mode.

### Limits — say them plainly

- rea-edit-media is a **desktop Python CLI** (Python 3.10+, ffmpeg, yt-dlp, numpy, Pillow, RapidOCR) — **not proven on Aseem's phone / AntiGem**. Its self-test renders a 10s synthetic edit with known ground truth (currently 16/16). Mirror effects with off-centre axis, masks, PiP and speed ramps are **not** detected. Colour score cannot reach 100 with different footage.
- reanimate needs Bun 1.1+ on macOS/Linux (Windows untested); first run installs static ffmpeg + Playwright Chromium (~250 MB). Workers' own clocks run real-time; canvases inside iframes need the iframe's own URL.
- Responsible use: learn/recreate a *style* with your own footage — do not re-upload someone else's reel, and downloaded music is usually copyrighted.

### Worked example

Reference reel, drop at 4.336s: measure — cut lands 120 ms after the drop, white flash on the beat, zoom punch in. Rebuild in Alight Motion: beat marker at 4.336s, cut on the frame, flash layer, zoom keyframes (Section 4). Score: events lost points (cut 120 ms late — beyond half a frame, within 150 ms), fix-first item is "move the cut to the drop frame". Re-film, re-score.

### Section 9 checklist

- [ ] Reference recorded at a fixed viewport/fps; spec written as one row per element per property before any building.
- [ ] Beat map, picture events, motion, colour, and text all measured — not guessed from watching once.
- [ ] Rebuild scored 0–100 with a ranked fix-first list; fix the biggest difference, re-film, repeat (max 5 rounds, then list residuals).
- [ ] Style recreated with Aseem's own footage; nothing re-uploaded, music rights checked.

## 10. Design anchors — pick one, commit to its tokens

Source: `Ilm-Alan/frontend-design` (MIT, 217 stars). Eight aesthetic anchors, each locking palette/typography/texture to specific tokens. For pins and posters, use the anchor as the style choice (Section 0 decision rule) — the anchor's tokens replace guessing.

### The rule

- Before any work: state the problem in one sentence → **pick exactly one anchor**, biased toward *unexpected* pairings (e.g. Swiss punk label, Brutalist luxury watchmaker, Aurora tax app) — safe pairings produce generic work.
- Define **one memorable differentiator** in one sentence (a signature interaction, typographic gesture, or layout motif); it must be visible in the output.
- **Match the anchor's tokens exactly** — picking Swiss means white + sans + grid, not "some flavour of clean". Hybridising ("Swiss with a Brutalist edge") is a category error.
- **Content discipline:** every on-screen string must name real information or be authored content that knows what it is. Forbidden: fabricated data posing as real, filler labels (mono-caps subtitles, `//` kickers), themed replacement of standard UI copy, unicode glyphs as icons, AI-slop register (twee subcopy, synth-sci-fi status strips).
- Pre-ship check: unexpected pairing? Token fidelity? Content discipline? Differentiator visible? Hybrid resisted?

### The 8 anchors (tokens, condensed)

- **Swiss:** pure white #FFFFFF/#F7F7F8, Akzidenz/Helvetica Neue/Söhne, one accent (Swiss Red #E4002B / International Orange / Yves Klein Blue), visible grid/hairlines, left-aligned, numerals as composition. Breaks if: the grid is hidden, or a second accent appears.
- **Industrial:** pitch black #000000/#0B0C0A, IBM Plex Mono/JetBrains Mono/Berkeley Mono throughout, one semantic signal colour (green/red/amber/acid lime), flat 1px borders, tabular numerics.
- **Brutalist:** pure primaries only (#FF0000/#0000FF/#FFFF00/#000/#FFF, 2–3 competing), system fonts only (Times/Helvetica/Courier), hard offset shadows `8px 8px 0 #000`, native unstyled browser controls, crushed margins. (See also Section 1A — same spirit, token-level here.)
- **Aurora Maximalism:** dark saturated gradient (violet #5D34D0 → magenta #FF006E → cyan #00F0FF), Inter/PP Neue Machina/Sharp Grotesk at 15–25vw display, mesh-gradient surface, neon glow, spring-physics + scroll parallax motion.
- **Chaotic Maximalism:** clashing pastels + neons together, 3+ colliding typefaces, patterns on every surface (squiggles/dots/zigzags/checker), oversized display.
- **Retro-Futuristic:** pitch black #0A0014/deep navy-black, period fonts (VT323, Orbitron, Space Mono, Monoton, Press Start 2P), neon pair (magenta+cyan or phosphor green+amber), CRT scanlines and/or chromatic aberration.
- **Organic:** earth tones (sage/clay/terracotta/ochre/moss; light = sand/oat — **never cream**), humanist serif or warm sans (Fraunces restricted to this anchor only), rounded corners 16–32px, grain 1–3% via SVG feTurbulence, gentle 300–500ms ease.
- **Lo-Fi:** paper-yellow #E8E0C0/#EDE4CF (more saturated than cream), mixed system fonts colliding, elements rotated 2–8°, halftone dot transitions, Risograph misregistration (2–4px RGB offset), tape/staple/torn-edge SVG elements.

Caveat: several named fonts are commercial/uncommon (Akzidenz, Söhne, PP Neue Machina, Sharp Grotesk) — availability/licensing is not addressed in the source skill; substitute a free grotesk/mono and say so.

### Worked example

Brief: a luxury watchmaker pin, unexpected pairing — **Brutalist anchor**. Tokens: white, black, one red #FF0000, Times for the price, Helvetica for the name, hard offset shadow on the watch cut-out, crushed margins, no gradient. Differentiator: the price set in Times at 120px, cropped by the top edge. Content discipline: real price, real model name, nothing fabricated.

### Section 10 checklist

- [ ] One anchor picked, stated in one sentence, with an unexpected pairing where the brief allows it.
- [ ] Tokens matched exactly — palette, type, texture, radius/shadow — no hybridising.
- [ ] One visible differentiator. Content discipline holds (no fabricated data, no filler labels).

## 11. Design Contract — no building before the contract

Source: `Fast4gc/craft-ui` (MIT, 1 star, 11 commits, Nov 2026 — very new/small; README in Portuguese, translated). Its rule, adapted from web builds to pins: **no building before a written Design Contract**. This sits between Section 0 (Design DNA) and Sections 1–6 (the build).

### The contract, in order

1. **Discover, in parallel, and write nothing yet.** (a) Product/site brief: what it is, who it is for, real copy, existing tokens — ~80 words. (b) Reference reading: Style DNA **only from references actually seen** — palette, typography, radii, shadows, density, grid, motion, mapped by image region. (c) Minimum extra work: the fewest extra steps/skills needed; terse by default (1–3 lines, ~35 words) vs full when Aseem asks for depth.
2. **Write the contract.** Merges (a)+(b)+(c); every section has a job, a source, and real content; every token/copy line cites its source; unknowns are marked, never invented; conflicts resolved by **one consolidated question (max 3 items)**. If a material fact is still unknown, ask and stop — do not guess it into the contract.
3. **Plan:** tokens + ASCII wireframe + real copy/data bank + the one motion moment with its trigger and reason.
4. **Build** in the chosen style (Sections 1–6), tokens as variables, real fonts with real fallbacks.
5. **Verify:** side-by-side vs the reference + the brief, at all sizes the pin will be seen (feed ~236px, opened pin, phone wallpaper); fix the largest visible difference first. One correction round when terse, up to three when full.

### Pattern transfer

**Tokens are portable, composition is not.** A hero pattern is adopted only with evidence from both the product (a) *and* the request (b); reject it if it would also fit an unrelated product. Recreate patterns, never assets — many Pinterest references point to commercial UI kits; never reuse logos/illustrations/brand names/exact copy. If a look hurts usability (low contrast, tiny type), keep the mood and fix the problem.

### Anti-slop

Each section must answer: what question does it answer, where did it come from, what real content does it hold. Reject: empty mid-page bands, random section piles, placeholder text, default gradients, identical cards, fade-up on every section, wrong language. **One memorable motion, not fade-up on everything.** Definition of done: real content, visual fidelity, responsive at all sizes, WCAG AA, clean handoff.

### Worked example

Brief: linen fashion pin (Section 0 source). Contract: tokens cream #F7EFE3 / ink #2B2118 / terracotta #B4552D (from the source image, cited), Fraunces + Inter (from the Editorial anchor, Section 10), one motion moment — the pull quote fading in like a page turning, triggered on open, because the pin must tell a story. Unknown marked: the shirt price — asked, not invented. Build, then verify side-by-side at 236px feed width: the headline still reads, the terracotta kicker still shows.

### Section 11 checklist

- [ ] Contract written before building: brief + Style DNA from seen references only + minimum extra work, every token cited, unknowns marked.
- [ ] One consolidated question (max 3 items) if anything conflicts; stop if a material fact is unknown.
- [ ] Pattern transfer checked: tokens portable, composition earned by both brief and reference.
- [ ] Verified side-by-side at feed size and full size; largest visible difference fixed first.

## 12. Alight Motion XML — deep rules (extends Section 4)

Source: `boiniArun2006/alight-motion-xml-schema` (9 stars; **license unclear — repo metadata says NOASSERTION, README says the docs are MIT; treat as unclear and do not copy its text, only its rules**). Reverse-engineered from Alight Motion 5.0.273; newer versions may drift. Section 4 stays the minimal valid example; this section is the depth behind it.

### Mental model

Three nested schemas: `<scene>` (the project file you generate) references `<effect>` and `<shape>` definitions. Default to scene XML, compose built-in effects/shapes, never author new effect/shape definitions unless nothing fits. Catalogued in the source: 315 effects, 20 shapes, 13 preset packs, 26 shared GLSL shaders, 29 blend modes, 9 easing classes, 12 effect categories (blur, color, distort, procedural, 3d, transform, drawing, matte, opacity, repeat, text, other).

### Pre-flight checklist (stop and ask if anything is unknown)

Canvas + export dims, FPS (30 safe), total duration ms, background colour, layer list in z-order with type/start/end/fill/position, keyframes + easing per animated property, text content/font/size/wrap/alignment, palette 3–5 colours, one font family, one easing family.

### Generation order

Lock the brief → pick palette → pick easing family → storyboard the timeline (4–6 beats of 3–5s per 20s scene) → compute normalised keyframe times → verify canvas positioning → write XML → self-review → validate → sanity-check values. Complex scenes in passes (static layout → timing → opacity keyframes → transform keyframes → effects → easings), validating each pass.

### Hard rules

- Colours are **alpha-first `#AARRGGBB`** (opposite of CSS `#RRGGBBAA`): opaque orange `#FFFF8800`, 50% white `#80FFFFFF`, opaque black `#FF000000`; 8 hex digits, UPPERCASE, `FF` prefix = fully opaque.
- Keyframes: `t` **strictly increasing** within a `<property>`, first `t="0.000000"`, last `t="1.000000"`, `t` **normalised** to the layer's startTime–endTime window (`t = (ms − startTime)/(endTime − startTime)`), 6 decimal places; never mix `value="…"` and `<kf>` children on one property; never leave a property empty; `t` never outside [0, 1].
- **Two time systems — the #1 silent bug:** scene `totalTime`, layer `startTime`/`endTime`, bookmarks = **milliseconds**; `<kf t>` = **normalised 0–1**.
- Layers: `startTime < endTime`, both ms, never beyond scene `totalTime`; scene child order = `<media>` → `<bookmark>` → layers; within a layer: `<transform>` → fill → `<blendMode>` → `<content>` (text only) → `<path>` → `<property>`/`<effect>`; document order = z-order (later = on top).
- References: shapes as short name `s=".rect"` (never the full ID); effects as full reverse-DNS `<effect id="com.alightcreative.effects.<name>">`; **never invent a shape/effect ID or a param name** — check the catalog; property `type` must match its definition (spinner/slider→float, switch→bool 0/1, point→vec2, color→color, selector→float, int→int; location/scale→vec2, rotation/opacity→float).
- Easing: `e` on a `<kf>` is the curve **into the next** keyframe (last kf's `e` ignored); omitted = linear; `cubicBezier x1 y1 x2 y2` (CSS-identical), e.g. ease-in-out `0.42 0.0 0.58 1.0`, ease-out `0.0 0.0 0.58 1.0`, overshoot `0.34 1.56 0.64 1.0`; one consistent easing family per scene.
- XML hygiene: `<?xml version='1.0' encoding='UTF-8' ?>` (single quotes = AM convention), all attributes quoted, `&` as `&amp;` (e.g. `font="googlefonts?name=Roboto&amp;weight=400"`), no trailing content after the root close.
- Style guide (from the source): max 4 colours/scene, no neon/pure primaries, ≥7:1 text contrast, one font family, ≤3 font sizes, ≤6 visible layers, ≤2 effects/layer, animations 400–3000 ms, holds ≥500 ms, 30–50% negative space, text wrapWidth ≤ canvas − 2×80px margin, no text overlap in time AND space.

### Validation

Validate before delivering (`tools/validate_xml.py --type=scene your-file.xml` in the source repo) and fix all errors. The validator catches structural errors only, not semantic ones — the most reliable test is still importing the XML into Alight Motion on a real device (Section 4 caveat stands: import not yet verified on Aseem's phone).

### Worked example

The Section 4 minimal example ("DOOM — Kinetic Title") re-checked against these rules: headline keyframes t 0.000000 → 1.000000 strictly increasing, colours #FF-prefixed, one easing family (cubicBezier power4.out), layers in z-order background → border → headline → meta-label, totalTime 2000 ms with keyframe `t` normalised, not in ms. A file that wrote `t="2000"` for a keyframe would fail the two-time-systems rule — that is the bug to watch for.

### Section 12 checklist

- [ ] Pre-flight done: dims, fps, duration, layers in z-order, keyframes + easing per property, palette, one font, one easing family.
- [ ] Colours #AARRGGBB uppercase; `t` strictly increasing 0→1, 6 decimals; ms and normalised time never mixed.
- [ ] No invented shape/effect/param IDs; property types match their definitions; one easing family per scene.
- [ ] XML validated, then imported on a real device and checked layers → text → fonts → effects → media → keyframes → timing.

## 13. Animated ASCII (extends Section 3)

Source: `ckorhonen/claude-skills` — `ascii-pixel-art` (MIT, repo 37 stars). Section 3 is plain-text ASCII; this section is its animated HTML output — an option, not the default.

### The 7-step pipeline

1. **Load/resize:** image to RGB, 900px wide, LANCZOS downscale.
2. **Blurred background:** Gaussian blur radius 14, darken ×0.65, desaturate 50% (blend with luminance greyscale), pixelate (BOX downscale + NEAREST upscale) — an atmospheric base layer.
3. **Subject detection:** `rembg` alpha mask; subject if mask mean > 0.25. **Critical rule: mask ONLY, no luminance supplement** — a bright background must not get ASCII characters.
4. **Pixel grid overlay:** white boxes at 24px intervals, 5% opacity, subject cells only (static layer).
5. **Character grid:** cell 11×14px; per-cell average RGB + luminance. Subject cells get a char from the density ramp with colour normalised (brightest channel → 255, hue preserved); background cells get `.` in dark blue (40, 65, 100).
6. **Composite:** 3 layers in one wrapper div — base64 blurred background, pixel-grid canvas, ASCII canvas.
7. **Animate (JS):** sine-wave pulse on bright subject cells; diagonal shine sweep; random flicker (0.25% chance per cell, 2–8 frames); hover ripple (cyan glow within 8 cells); character scatter on hover within 2 cells; dynamic glow (`shadowBlur` scales with luminance + pulse); background dots at 30% opacity.

Ramp used: `@#S08Xox+=;:-,. ` (inverted luminance, dark→light). Output: a single HTML file, no external deps, ~500KB–2MB, 60fps canvas animation, mouse-responsive.

### Limits — use it only where it fits

- Heavy processing (5–15s per image) — not for performance-critical use; visual-effects-only, not for accessibility-paramount output.
- Needs a clear subject — best for portraits/people/distinct objects; avoid landscapes, abstract patterns, busy backgrounds.
- Output is always animated HTML (no static mode). A v2 variant with a neutral grey background exists in the same repo.
- Prereqs: `pip install pillow rembg numpy`; Python 3.7+; ~500MB RAM; rembg model auto-downloads (~180MB).

### ASCII Magic Art — a ready library of animated pieces

Source: @repo.creative reel, Dec 10, 2026. ASCII Magic Art is a library of animated ASCII art — 634 pieces in 24 categories when the reel was posted (the site, ascii-magic.com, now lists 734). Repo: github.com/kailashsr38/ascii-magic-art, MIT, run with `npx ascii-magic-art`.

- **Use it as a reference shelf, not a generator to copy from.** Browse the categories, pick a piece whose motion fits the pin (a slow pulse for calm, a sweep for a reveal), then rebuild the motion in pixxer's own pipeline (Section 13's 7 steps) with Aseem's source image — do not lift a piece's exact characters and call it a pin.
- **Categories are the brief.** 24 categories means the library is organised by subject and mood; pick the category that matches the pin's rasa (Section 16E) before picking a piece.
- **Same rules as Section 3 apply.** Polarity, luminance (BT.601), width, ramp and dithering do not change because the output is animated — the animation is a layer on top of the mapping, never a replacement for it.

### Worked example

Portrait from Section 3 (120 wide, Bourke 70, Floyd–Steinberg) as an animated page: blurred pixelated background from the same photo, subject mask only on the face/hair, character grid 11×14px, pulse on the bright cheek cells, diagonal sweep every few seconds, hover ripple over the eyes. Same source, same polarity rule (Section 3) — the animation is a layer on top, not a different mapping.

### Section 13 checklist

- [ ] Clear subject present (portrait/object); mask-only detection, no luminance supplement.
- [ ] Polarity, luminance, width, ramp and dithering from Section 3 still applied — animation does not replace them.
- [ ] Output is HTML, stated as such; static/plain-text version offered separately if the destination needs it.

## 14. Indian creator pins — the sick ones

Source: Indian creators and design guides studied Dec 9, 2026 (full log: `training-log-indian-creators.md`). The rule underneath all of them: Indian creator pins win by density done with discipline — colour at full saturation, type that is itself the picture, one cultural motif repeated until it becomes the brand. The Western rule "one accent, lots of white" is inverted here: the ground is warm and full, the ornament is generous, and hierarchy comes from size + saturation, not from emptiness.

### 14A. The Indian palettes — use these, not a generic warm palette

- **Festive (Diwali / Holi):** ivory ground #fff8e7, vermilion #e63946, saffron #ff9f1c, gold #d4af37 generous on ornament lines and glow, royal violet #7b2d8e, peacock teal #2a9d8f (the one cool tone). Never cold blue-grey, never pure black ground, never sharp corners without rounding. Radius 12px, gradient bands exactly 3 stops.
- **Desi aesthetic (from Indian creators):** Marigold Red #CB2F10, Haveli Brick #B25E1C, Turmeric #F2B330, Jaipur Pink #C75B5E, Jodhpur Blue #2F4E86, Ghee Cream #F2D79B. Ratio 60% dominant / 30% supporting neutral / 10% accent. Neutrals: Warm Cream #F5ECE1, Deep Brown-Black #3A1207.
- **Bollywood poster (1970s):** Bengal red #b3121b ground, saffron orange #f28c1c, yellow #ffd23f ink, royal blue #1b6fa8, skin #e8a07f, near-black #1a1418. Every hue at maximum saturation — the poster had to sell from 30 paces in sunlight.
- **Mehndi / wedding:** henna reddish-brown / deep maroon stain, gold accents, green + gold, pink floral, red + brown.

### 14B. Devanagari type — the headline is the picture

- One Devanagari display face + one clean Latin sans (Inter / Hind) for the caption. Never two decorative Devanagari faces fighting.
- **Display:** AMS Shikha (bold publication, editorial), AMS Ganesha / AMS Aakash (calligraphic, festival, thick strokes), AMS Adiyogi (bold calligraphy, dominates), Khand (wide, bold, hoardings), Koyla (dramatic, posters/album covers), Brahmos (condensed, authority), Yatra One / Samarkan (cinematic, film/festival).
- **Warm / handwritten:** Kalam, Amita, Tillana, Rozha One, Modak, Alkatra.
- **Free modern defaults (Google Fonts):** Hind, Anek Devanagari, Noto Sans/Serif Devanagari, Teko Bold, Mukta Extra Bold.
- English + Hindi on the same pin is the norm: the Hindi word is the picture, the English is the small caption. Example: चाय लवर big, "chai lover" small underneath.

### 14C. The graphics — one motif, repeated until it is the brand

- **Mandala / paisley / jaali:** mandala card (ivory, 12px radius, 1px gold border, 96–160px mandala, vermilion core dot), paisley as the frame, jaali lace mesh as the fill. Ornament may fill and overlap — a festival is dense by nature.
- **Diya / petal / jewel:** diya lamp 32–64px with a saffron flame and gold glow, 2–4 per pin; petal scatter 8–20 petals at 40–80% opacity; 3-stop jewel gradient band 8–16px tall between sections.
- **Bollywood:** monumental faces bursting diagonally, floating star heads stacked above smaller vignettes, no frames, scenes dissolving into each other, background never neutral, hand-drawn 3D title logo with extruded + drop-shadowed capitals, Hindi + English + Urdu on the same sheet, visible brush strokes, grainy aged paper. Avoids: white space, modular grid, monochrome, flat.
- **Truck art / hand-painted signboard:** hand-painted typography, shopfront motifs, bold palettes, witty puns — the lettering is hand-painted, not typeset.
- **Mehndi trick:** hide a personal detail inside the pattern — initials, wedding date, hashtag tucked between paisleys. Guests hunt for it; the pin gets shared for it.

### 14D. The voices — who to steal from, and what

- **Alicia Souza (@aliciasouza):** happiness illustration — solid bright ground (yellow), flat comic figures, everyday Indian life (chai, "Sassy maasi"), bold pink arched lettering. Trick: the joke is the caption, the colour is the stop.
- **MeanCurry (Sabari Venu):** satire + illustration, bold colour, one uncomfortable truth drawn loud.
- **Srishti Guptaroy:** maximalist, loud, unapologetic — truck-art type, shopfront motifs, bold palettes, witty puns. Asian Paints Pujo yellow taxis.
- **Surabhi Banerjee:** archival detail, muted calming tones — the quiet one; storybook detail (jewellery, Theyyam, Chhau).
- **Shriya Murthy:** city tribute — one city, 12 iconic spots, whimsical playful colour.
- **Vini Chandrashekhar:** folk art + mythology, a familiar global frame filled with desi content (Dashavatar, Ghibli set in India).
- **Utkarsha Gaidhane:** bold unapologetic typography, 90s comic characters, exaggerated forms, nostalgia that never feels dated.
- **Nonisha Negi:** Gen Z desi — zany characters, unexpected colour combos, playful chaos, warm but strange.
- **Indian brands (Suta, Jaypore, Good Earth, Nykaa, Myntra, Asian Paints):** the brand is the storyteller, not the seller — tips, folklore, festival timing, craft process. The pin teaches one thing and the product is inside the lesson.

### 14E. Worked examples (Indian, not space)

- **Festive pin:** ivory #fff8e7 ground, mandala card centred, title "दिवाली" in AMS Aakash vermilion #e63946 96px, gold #d4af37 mandala behind it, diya lamps in two corners, 3-stop gradient band at the bottom. Title: "Diwali Decoration Ideas: 15 Mandala Diya Designs". Description: "Vermilion, saffron and gold — 15 diya and mandala ideas for a warm Diwali home. Save this festive inspiration."
- **Chai typography pin:** warm cream ground, "चाय लवर" in Khand bold, black, cropped by the top edge (brutalist rule, Indian type), one turmeric #F2B330 accent label "CHAI / 07" in Space Mono. Title: "Chai Lover Quotes in Hindi". Description: "Chai, but make it a poster — bold Hindi type for every chai lover. Save it for your morning."
- **Bollywood pin:** Bengal red #b3121b ground, one monumental face diagonal, yellow #ffd23f 3D title "SHOLAY" extruded with a hard shadow, saffron sunburst behind, small vignettes dissolving at the edges. Title: "70s Bollywood Poster Art: Hand-Painted Classics". Description: "Hand-painted Bollywood posters — saturated, dramatic, loud. The golden era, one frame at a time."

### Section 14 checklist

- [ ] Palette is one of the Indian systems above, with hex values written down — not a generic warm palette.
- [ ] At most one Devanagari display face; Hindi word is the picture, English is the caption.
- [ ] One motif repeated (mandala / paisley / diya / truck type) — not three motifs competing.
- [ ] Density is deliberate: ornament fills and overlaps, but the headline still reads at 236px feed width.
- [ ] No cold blue-grey, no pure black ground, no white-space minimalism dressed as "Indian".

## 15. Pin-making — render it, not just brief it

Source: pin-making skills studied Dec 9, 2026, methods in pixxer's own words, credited per method — nothing copied verbatim in full. Pixxer already briefs and designs (Sections 0–14); this section is how the pin becomes a real 1000×1500 file.

### 15A. Render with Pillow, free — the default route (pinterest-skill, MIT)

One page + your photos → 3–5 fresh pins, each a different layout: photo, split, grid, big-number, list, photo-only, all 1000×1500. Render at 2× then scale down for crisp text; subject kept in the crop; headline fitted to its box; video pins 2:3 / 9:16 opening on the strongest frame. Batch preview in the home feed at real size before anything is scheduled. Checks before shipping: JPEG/PNG ≤20MB, 2:3, title ≤100 chars with the keyword in the first 40, description ≤800 chars with the point in the first 500, alt text ≤500 chars, no hashtags, link = the page's final URL (no shorteners, no redirects), no look-alike pins for one page, no picture already pinned to the same page, one pin a day, new pins for one page a week apart. Judge from day 30, by outbound clicks then saves — never before.

### 15B. One locked design system, reused by reference (pinterest-writer, tylerprogramming/claude-skills — license not stated, check before reuse)

A proven winning system, not a new design per pin: warm cream #FAF7F2 ground with a barely-visible circuit texture, terracotta-orange gradient icons #D97757 → #C96342, 5 horizontal white cards with soft shadow, dark-navy ALL-CAPS headline (2 lines max), bold label + 1-line descriptor + 3 checkmarks per card, handle centred at the bottom. Consistency trick: pass the Day-1 pin as a reference image to the image model (Nano Banana Pro) so every new pin matches the system. For pixxer: lock Aseem's system the same way — one ground, one accent gradient, one card style, one headline rule — then re-skin it to his Brutalist/Editorial/DNA, never copy Tyler's system as-is.

### 15C. Safe zones — what the feed covers (designskills social-media-graphic, MIT)

Standard Pin 1000×1500 (2:3). Long Pin 1000×2100 (1:2.1) — hook in the top 1500px, the feed crops taller pins. Keep ~80px clear top and bottom: the Save button and icons overlay the corners. Logo small, bottom-centre or top-left. Headline readable at ~236px feed width — if it cannot be read there, it cannot be read on a phone. Bottom-right corner is covered by Pinterest UI; never put the key word there.

### 15D. Legible text in generated pins (content-image-suite infographic-generator — Proprietary, learn the approach, do not copy its text)

Image models mangle text. The fix used by the best legible-text maker: generate with a model that renders text well (gpt-image-2, not Gemini, for text), pick a composition from a fixed list (default for pins: `vertical-stack`), build the prompt with style + palette + composition locked, and run a quality gate that checks spelling before shipping. For pixxer: when a pin's headline must be spelled exactly, prefer a text-rendering model, or render the text with Pillow on top of the generated image instead of asking the model to draw it.

### 15E. Batch from a CSV, free (pin-maker-free, MIT)

The simplest batch route: a CSV of title / subtitle / link / price / image → one 1000×1500 pin per row, plus a second CSV with pin title + description per image, ready to paste. Layout: cover image blurred and darkened as the background, cover fitted on top, white panel at the bottom with the title (max 3 lines), subtitle, and price/brand/domain at the very bottom. Rows without an image get a plain pin in the brand colour with the brand name. Setup: `python3 -m venv pin-env`, `pip install Pillow`, `python3 pin_maker_free.py --csv sample-pins.csv --config config.json --out out`. Reported result behind it: 566 → 37,200 monthly views in 11 days, 0 followers — views are not clicks or sales, but the pins are why the account gets seen at all.

### 15F. A tiny composer for dark pins (pinforge, MIT, PyPI 0.1.1)

`pip install pinforge`, then `pinforge compose --image card.jpg --title … --footer example.com --brand Example --out pin.png`. Dark starfield-backed pin: brand at the top, image framed and glowing in the middle, title + subtitle below, site address at the bottom. Colours, size, star density and fonts are all on `PinStyle`; same seed = same starfield. Use it for dark/starfield pins only — one style, no Brutalist/Editorial range. It also ranks what to publish first per locale from a Search Console export — same item, different language, different demand — do not reuse one ranking for every audience.

### 15G. Finished images in every format, paid (eachlabs pinterest-pin-generation — license not shown, paid API)

Standard 2:3 (1000×1500), Idea-Pin cover 9:16 (1080×1920), Square 1:1, Long 1:2.1 (1000×2100) for infographics, plus product, recipe, DIY, quote, and board-cover pins. Prompt structure: aspect ratio, pin type, visual style, mood/lighting, and text space — reserve the top 20–30% for overlay text. Needs a paid `EACHLABS_API_KEY`. Use only when a finished raster in a long/infographic format is needed and the free Pillow route cannot do it.

### 15H. Official image path (anthropics/skills canvas-design)

Anthropic's official `canvas-design` skill generates static images at any aspect ratio — vertical 2:3 pins and long infographics — and `pptx` builds frames for idea pins / carousels. No Pinterest presets; dimensions are specified manually. Use as a renderer, not as a design brain — pixxer decides the design, canvas-design makes the image.

### 15I. The plaque overlay (pin-publisher, kubitt/cases-agents)

Fit the image to 1000×1500, draw a semi-transparent dark band across the bottom, wrap and draw the heading in white inside the band. A concrete making technique for photo pins where the headline must sit on the image and stay readable. Its publishing/API part is parked for later.

### Section 15 checklist

- [ ] Render route chosen before designing: Pillow free (default), pinforge for dark pins, canvas-design / image model for finished rasters, CSV batch for many pins at once.
- [ ] Safe zones respected: ~80px clear top/bottom, headline readable at 236px, nothing key in the bottom-right corner.
- [ ] Text spelled exactly: text-rendering model, or Pillow text on top — never trust a model to draw a long headline.
- [ ] Checks from 15A passed; batch previewed at real feed size; one pin a day, judged from day 30.
- [ ] Paid/proprietary routes flagged as such (eachlabs, content-image-suite) — never presented as free.

## 16. Desi design language — density with discipline

Source: desi design language training, Dec 9, 2026 (full log: `training-log-desi-design-language.md`, synthesised from `training-log-indian-creators.md`, `training-log-indian-edits.md`, `training-log-tfi-actor-pins.md`, and pixxer §14). Actors, films, pins and edits were examples only — the goal is the language underneath them, so Doom can recognise it, speak it, and build in it without copying any one actor, film, or pin. Aseem approved it Dec 9 ("Everything").

One sentence: desi design is density with discipline — full saturation, type that is itself the picture, one cultural motif repeated until it is the brand, and a feeling (rasa) chosen first, with hierarchy from size and saturation, never from emptiness. It is a language, not a look: the same language can speak festival, wedding, food, chai, truck, Bollywood, or a quiet storybook — the vocabulary stays, the sentence changes.

### 16A. Colour as meaning

- Colour is meaning first, decoration second. Saffron = auspicious / sacred / kingship, vermilion / Bengal red = energy / rage / celebration, marigold / turmeric = warmth / harvest / festival, gold = prosperity / divinity, green = fertility / freshness, pink = joy / youth, deep blue = depth / night / Krishna, ivory / cream = the ground that lets the rest shout.
- Colour is ritual code, not mood-board taste. Saffron+gold on a wedding card means blessing, on a food pin means richness, on a festival pin means Diwali. Change the context, keep the code.
- Hot-and-cool contrast, held deliberately: magenta against turquoise, saffron against blue, vermilion against teal — unified with gold, never softened by it. One cool tone maximum in a festival palette; the rest is warm.
- Ratio 60/30/10 — one ground (60%, usually warm ivory/cream or a deep saturated ground), one lead colour (30%), one shock accent (10%). Never 5–8 equal colours.
- Grounds are warm and full, never cold blue-grey, never pure black as a fill (except a truck bumper strip or a mass poster), never white-space minimalism dressed as "Indian".
- Palettes, exact: Festive — ivory #fff8e7, vermilion #e63946, saffron #ff9f1c, gold #d4af37, royal violet #7b2d8e, peacock teal #2a9d8f. Desi aesthetic — Marigold Red #CB2F10, Haveli Brick #B25E1C, Turmeric #F2B330, Jaipur Pink #C75B5E, Jodhpur Blue #2F4E86, Ghee Cream #F2D79B; neutrals Warm Cream #F5ECE1, Deep Brown-Black #3A1207. Truck art — marigold yellow #F2B705 ground, vermilion #D7261E, parrot green #00843D, cobalt #0A4DA2, adjoining blocks, body copy only on cream cartouches. Bollywood poster — Bengal red #b3121b, saffron #f28c1c, yellow #ffd23f, royal blue #1b6fa8, skin #e8a07f, near-black #1a1418, every hue at maximum. Kitsch — hot pink #ec1e79, yellow #ffcc00, teal #00a3a6, orange #f26522, green #3aa845, ink #151515.
- Regional, not singular: a Rajasthani truck, a Bengali sweet-shop sign, a Tamil temple and a Himalayan mural are different colour languages. Pick one region's system per piece; do not mix all of India into one pin.
- Worked example — colour, picture pin: a wedding mehndi pin. Ground: henna reddish-brown / deep maroon stain, 60%. Lead: gold #d4af37, 30% — paisley and peacock in gold line. Accent: green #00843D, 10% — one green bangle, one green leaf in the mandala. The colour says "wedding, blessing, prosperity" before a single word is read. Swapped to pastel mint + blush, it would still be a wedding pin — but it would stop being a desi wedding pin.

### 16B. Type as picture

- The word IS the picture. One huge Devanagari or Latin word, big enough to read from 30 paces, carries the pin. The headline is not a label on the image — it is the image.
- One Devanagari display face + one clean Latin sans. Never two decorative Devanagari faces fighting. Give each font one job.
- Hindi + English on the same pin is the norm: the Hindi word is the picture, the English is the small caption. Decide once which language leads and apply it everywhere.
- Bilingual sizing: set Devanagari at 110–120% of the English point size, and ~1.5× the leading English alone would use. Devanagari hangs from the shirorekha, with matras above and below the base, so at the same point size it looks smaller and busier. Same weight for both lines when they carry the same message. Same colour for both languages — colour signals zone/category, not language.
- Syllables, not letters: Devanagari letters change form inside clusters (reph, below-base forms, half forms). Space after each syllable; the joined letters stay joined. Never stack letter by letter — that breaks syllables. Never use legacy-encoded Hindi fonts (Kruti Dev style) — they break when files are opened elsewhere. Check matras and conjuncts in the final file, with a fluent reader.
- Which face, when: festival / film / cinematic — Yatra One, Samarkan, AMS Ganesha, AMS Aakash, AMS Adiyogi. Editorial / publication — AMS Shikha, Rozha One, Tiro Devanagari Hindi. Authority / hoarding / sport — Khand, Brahmos, Teko Bold. Dramatic / poster — Koyla. Warm / handwritten / quote — Kalam, Amita, Tillana, Modak (1–2 loud words only), Alkatra. One family for both scripts (safest) — Poppins, Mukta, Hind, Noto Sans/Serif Devanagari. Truck / signboard — Rozha One display (white on blue/red, black on yellow, hard 3–4px ink offset shadow), Hind Vadodara 700 for plaques, Mukta 500/700 for body, body only on a cream cartouche.
- Hand-painted, not typeset, when the voice is street: truck-art lettering, shopfront signboard lettering, hand-drawn 3D title logos with extruded + drop-shadowed capitals. The imperfection is the authenticity — but the spelling must be right.
- Hinglish is a language, not a mistake: "चाय लवर", "Horn OK Please". Use the Hindi people actually say in conversation, not a Sanskritised literal translation. Check puns before printing — several famous ones are vulgar double entendres, and sacred words must never sit on jokes or products.
- Worked example — type, picture pin: a chai pin, "चाय लवर". The Hindi word is the picture — Yatra One, huge, marigold #F2B330 on Bengal red #B3121B, cropped by the top edge. English caption underneath, small, in Poppins: "cutting chai, full feelings" — same family, same weight, ~85% of the Hindi size, so the two lines look like one design. No second decorative Devanagari face. A reader who knows no Hindi still gets the pin from the colour + the chai glass photo below; a reader who knows Hindi gets the joke first.

### 16C. Graphics — one motif, repeated until it is the brand

- Pick ONE motif per piece and repeat it: mandala, paisley, jaali, truck art, hand-painted signboard, diya, marigold, peacock, lotus, elephant. Three motifs competing is clutter; one motif repeated is a brand.
- Motifs carry meaning, they are not abstract ornament. Lotus = awakening, peacock = beauty/grace, paisley (boteh) = fertility/life, elephant = strength/blessing, mandala = wholeness, diya = light over darkness, marigold = festival/offering. Name the meaning before you place the motif; if you cannot name it, do not use it.
- Pattern fills the surface at several scales at once, inside layered borders. A mandala card, a paisley frame, a jaali fill — ornament may fill and overlap. Density is deliberate. The Western rule "one accent, lots of white" is inverted: the ground is warm and full, the ornament is generous, hierarchy comes from size + saturation, not emptiness.
- The street is the source: hand-painted shop signs in multiple scripts, truck tails, auto-rickshaws, cutting-chai glasses, nimbu-mirchi charms, old film stills. Choose one everyday icon every urban Indian recognises and make it the whole picture. Redraw it, do not reproduce it — turn the painted original into a clean, flat, saturated graphic.
- Bollywood poster grammar, as a graphic system (not a film system): monumental faces bursting diagonally, floating heads stacked by rank, no frames, scenes dissolving into each other, background never neutral, visible brush strokes, grainy aged paper. The same grammar works without a film: a monumental chai glass, a monumental thali, a monumental diya — bursting diagonally, no frames.
- Truck-art grammar: every surface covered, every edge dressed — scalloped roof valance, windshield banner, bordered panels, tailgate slogan, arched plaque, bumper strip of pendants. Flat enamel, hard offset shadow 4px, no blur; depth from white-edged highlights and offset lettering. An eye amulet beside every main action.
- Folk art is a system, not a filter: Madhubani (flat, line-filled, narrative), Warli (stick figures, triangles, village life), Kalamkari (hand-drawn, mythic), Pattachitra, Gond, Phad. Pick one folk system per piece and follow its line rules; do not mix Madhubani line with Warli figures.
- Hidden-detail trick: hide a personal detail inside the pattern — initials, a date, a hashtag tucked between paisleys (mehndi), a word inside a mandala. People hunt for it; the pin gets shared for it.
- Respect rules, non-negotiable: commission, credit and pay truck, sign and hoarding painters rather than lifting their panels. Do not put deities, Om, Khanda or Qur'anic phrases on footwear, underwear, ashtrays or toilet jokes. Laugh with the vernacular, not at the drivers, rickshaw pullers and chai sellers whose lives supply the icons.
- Worked example — graphics, picture pin: a Diwali pin. Ivory #fff8e7 ground. One motif: the mandala. A mandala card centred (12px radius, 1px gold border, 120px mandala, vermilion core dot), diya lamps in two corners (saffron flame, gold glow), a 3-stop jewel gradient band (vermilion → saffron → gold, 12px) at the bottom. No second motif — no paisley, no truck, no peacock. The mandala repeats in the border, in the diya glow, in the gradient: one motif, three scales. Title "दिवाली" in AMS Aakash vermilion sits inside the mandala, not on top of it.

### 16D. Layout — loud first, clever second

- The stop comes from colour + a word you already know, not from minimalism. One huge word + one Indian reference, in the top 40% of a 1000×1500 pin, one image below it.
- Indians do not let white space be. Every inch of visual real estate is used — signboards, panchang calendars, queues, conversations. The layout fills the frame, but with discipline: one headline, one image, one motif, one accent. Density is not randomness.
- Hierarchy from size + saturation, not from emptiness. Biggest = most important. Most saturated = most important. The title word is biggest, the name second, the detail third.
- No frames, scenes dissolving into each other (Bollywood poster rule), or bordered panels with plaques beside them (truck-art rule) — pick one layout grammar per piece, do not mix both.
- Face first, when there is a face — biggest face is the subject, dead centre, eyes at camera. When there is no face, the object is the face: a monumental chai glass, a monumental thali, a monumental diya — same size rule, same centre rule.
- Pin mechanics that never change: 1000×1500 (2:3), headline in the top 40%, nothing key in the bottom-right corner (Pinterest UI covers it), ~80px clear top and bottom, title ≤100 chars with the keyword in the first 40, one pin a day, new pins for one page a week apart.
- The brand is the storyteller, not the seller: the pin teaches one thing and the product is inside the lesson. A pin that only sells is ignored; a pin that teaches one thing gets saved.
- Worked example — layout, picture pin: a thali / food pin. 1000×1500. Top 40%: headline "थाली" in Rozha One, huge, saffron on Bengal red, one word only. Below it: an overhead brass thali, shot from directly above, the bowls arranged as a mandala — saffron yellows, ketchup red, emerald green, mustard gold. Nothing in the bottom-right corner. One small caption at the bottom, in Poppins: "one thali, seven tastes". The food is the colour — no cool grade, warm and saturated, steam visible. Loud, full, and disciplined: one word, one image, one motif (the mandala thali).

### 16E. Mood (rasa) — feeling first

- Rasa theory: art exists to produce one of nine emotional essences in its audience. Desi design chooses the feeling FIRST, then the colour, type and graphics follow it. Western design often chooses the look first; desi design chooses the rasa first.
- Nostalgia — faded film colour, hand-painted edges, 90s comics, old Bollywood, chai, local trains. Fits: chai, childhood, city tributes, "remember this" pins. Fails when it becomes kitsch without a real memory in it.
- Mass — face first, metallic type, saffron/gold, shake only on the drop. Fits: hero, festival, celebration. Fails on romance, on quiet subjects, on anything that needs softness.
- Festival — full saturation, mandala/diya/marigold, density, gold glow. Fits: Diwali, Holi, Navratri, weddings, Pujo. Fails when the density has no single motif holding it together.
- Devotion — face as darshan (beholding), gold, calm, archival detail, muted tones. Fits: jewellery, Theyyam/Chhau, temple, craft. Fails when devotion is used as decoration on a joke or a product — sacred images are not props.
- Humour — one uncomfortable truth, drawn loud; Hinglish pun as the joke; "Sassy maasi", truck slogans, satire. Fits: everyday Indian life, chai, autos, family. Fails when the joke laughs AT the people it borrows from, instead of with them.
- Wonder — monumental scale, gold, lion/tiger/eagle grafts, a face-to-face with something bigger. Fits: myth, epic, food as spectacle. Fails when the scale has no human anchor.
- Calm / peace — muted tones, storybook detail, negative space used on purpose. Fits: craft, jewellery, slow mornings. Fails when calm is mistaken for empty — calm in desi design still has one motif, one colour, one word.
- Mood decides colour and type: nostalgia = faded film + Kalam / Yatra One; mass = saffron/gold + metallic / Khand / Brahmos; festival = vermilion/saffron/gold + AMS Ganesha / Aakash; devotion = gold + muted archival + AMS Shikha / Rozha One; humour = hot pink + yellow + teal + Modak / truck lettering; wonder = gold + deep blue/black + Samarkan / 3D extruded logo; calm = muted + one gold accent + Hind / Anek Devanagari. Do not pick a mood and then a contradictory palette.
- Worked example — mood, picture pin: a monsoon chai pin (nostalgia). Feeling first: nostalgia — monsoon rain, a cutting-chai glass, a local train window. Colour: faded film, warm cream ground, marigold + Bengal red, hand-painted edges, grain. Type: "चाय" in Kalam (handwritten, warm), small English "monsoon chai" in Poppins below. Graphics: one motif only — the chai glass, steam drawn as a hand-painted swirl. Layout: headline top 40%, chai glass below, nothing in the bottom-right. If the same pin were graded mass (metallic type, saffron flash, shake), the nostalgia would die — the mood, not the subject, is what the pin is selling.

### What is NOT desi design

- Muted pastel minimalism with a tiny English caption — reads as a Western pin, no desi stop.
- A generic warm palette with no named system — "saffron + lotus + generic ethnic pattern" is flattening, not desi.
- Two decorative Devanagari faces fighting, or broken Hindi matras, or a legacy-encoded Hindi font.
- A filter slapped on a selfie with no cut-out, no background change, and a small caption — that is a filter, not an edit.
- A face altered/recoloured by AI — keep the face exactly, change the world.
- Sacred images used as decoration on jokes or products; deities, Om, Khanda or Qur'anic phrases on footwear, underwear, ashtrays, toilet jokes.
- Laughing AT the vernacular (drivers, rickshaw pullers, chai sellers) instead of with them.
- A clean Western one-sheet (one face, lots of empty space, tiny credits) passed off as Bollywood; a soft pastel grade on a mass subject; a mass grade shouted over a romance.
- Five to eight equal colours; cold blue-grey grounds; white-space minimalism dressed as "Indian".
- Copying another creator's exact layout without changing the subject, or lifting a truck/sign painter's panel without commission, credit and payment.

### Section 16 test — use this before building

Pick a subject that is NOT an actor and NOT a film — chai, a thali, a wedding, Diwali, a truck, a city. Then, in order:
1. Name the rasa (feeling) first — nostalgia, mass, festival, devotion, humour, wonder, calm.
2. Pick one colour system for that rasa (hex values written down).
3. Pick one Devanagari display face + one clean Latin sans.
4. Pick one motif and repeat it at three scales.
5. Lay it out loud-first: one huge word top 40%, one image below, nothing key in the bottom-right.
6. Check: does it still read as desi if you remove the subject? If yes, the language is working. If no, the subject was doing the work, not the language.

### Section 16 checklist

- [ ] Rasa named first, before any colour, type, or motif choice.
- [ ] Colour is a named system with hex values, 60/30/10 — not a generic warm palette.
- [ ] One Devanagari display face + one clean Latin sans; Hindi is the picture, English the caption.
- [ ] One motif repeated at three scales, meaning named before it is placed.
- [ ] Loud-first layout: one huge word top 40%, one image below, nothing key in the bottom-right.
- [ ] No sacred image as a prop, no laughing AT the vernacular, no filter-only edit, no AI-altered face.

## 17. Reel ASCII code — the picture is a program

Source: training-log-reel-ascii-code.md (Dec 12, 2026), after Aseem asked whether an
ASCII poster has only `@#*`. Core rule: **`@#*` is only the short poster ramp. Reel
ASCII is a program: field -> brightness -> ramp -> colour -> frame loop**, and the code
visible in the reel is the proof the picture is computed live, not pasted.

### 17A. Live generative ASCII
No source image: a brightness field `brightness(x,y,t,input) -> 0..1` per character
cell per frame. Shape by maths (ellipse/SDF distance, smoothstep edge, glow falloff),
aspect-correct coordinates or circles become ovals. Glyph from ramp by brightness,
polarity from Section 3 unchanged. Colour is a second channel chosen by zone (iris
crimson, sclera white, outside near-black), not by brightness alone. Input moves a
parameter: gaze target clamped, actual gaze lerps (`g += (t-g)*0.12`), pulse/dilate by
`sin(t)`, blink by scaling eye height. HUD (frame, glyph count, t, fps) is part of the
aesthetic and proves liveness. Grid is the perf knob: ~100x50 cheap, 200x100 with
per-glyph colour/glow drops phone frames; rows = cols x 0.5 x (height/width).

### 17B. Image/video-to-ASCII code
Same mapping, field sampled from pixels: resize-to-grid by area average, BT.601/709
luminance, ramp + per-cell colour, output ANSI terminal / canvas / `<pre>`. Video is
the still pipeline per frame with two reel rules: smooth auto-levels over time (no
brightness pumping) and **Bayer dither for video** (position-locked, stable) vs
**Floyd-Steinberg for stills** (sequential error boils on video).

### 17C. Animated effects
Effects modulate the field, never replace the mapping. Pulse `sin(t+phase)`, diagonal
shine sweep, ~0.25% flicker, touch ripple (~8 cells) + scatter (~2 cells), matrix rain
as column state with translucent-black fade, wave by distorting lookup coordinates.
One hero effect + one subtle. `shadowBlur` glow is the budget killer: keep it to a
small fraction of cells on phone, or fake glow with colour/alpha.

### 17D. Reel framing
Code on screen = proof + cause/effect + editor texture + loop/comment mechanic.
9:16 output ~58% / code ~42%, editor zoomed, short lines, filename visible, real HUD,
no cuts, periodic time so last frame = first frame. Output bigger than code; code that
needs scrolling fails the format even if the program works.

### 17E. AntiGem / phone route
Best: single-file HTML/JS canvas, 90-130 cols, DPR cap 2, ~30fps, auto-degrade grid/
glow, touch native. Second: Python ANSI in Termux/AntiGem, 80-110 cols, cursor-home
repaint one write (never clear-screen strobe). Heavy work pre-rendered to frames/MP4.
Does not transfer as-is: pygame window (no display), OpenCV webcam live, rembg per
frame, curses truecolour. Porting rule: keep field maths/ramp/zones/HUD, replace
drawing + input.

### Section 17 checklist
- [ ] Ramp named as a choice, not the art form; polarity/aspect/luminance from Section 3.
- [ ] Field source stated: maths, pixels, or column state.
- [ ] One hero effect + one subtle; glow budgeted.
- [ ] Bayer for video, Floyd-Steinberg for stills.
- [ ] Reel frame output > code, seamless loop, real HUD; phone route stated.

## 18. Design keywords AI understands — name the keyword + its tells

Source: @ux.rao reel "Design Keywords even AI Understands" (Dec 10, 2026),
training-log-design-keywords.md. Cross-keyword rules first: **name the keyword + its
tells** (keyword alone drifts); **one keyword per pin** (two effects fight, one is a
style); source-image-first still applies — keyword must suit the image DNA (riso wants
flat loud colour, infrared wants foliage, topographic wants terrain, fish-eye wants one
centre subject, emboss/deboss want quiet luxury). Type stays flat/readable for CRT,
fish-eye, dithering; type IS the effect for riso, emboss, deboss. Desi test: keyword
survives a desi subject (marigolds in riso, banyan in infrared, Ghats in topographic,
sitar in wireframe, local train in fish-eye) or it is only named, not learned.

### 18A. Risograph
Tells: 2-3 loud spot inks only (fluorescent pink/bright blue/yellow), layers slightly
misregistered with coloured edge fringes, inks multiply into a third colour, heavy paper
grain/mottled coverage, halftone-dot shading never smooth gradient, bold simple shapes,
warm off-white paper. Prompt: "risograph print, exactly three spot inks fluorescent
pink, bright blue and yellow, misregistered layers, coloured fringes, paper grain,
mottled ink, overlapping inks making darker third colour, bold shapes, halftone shading,
chunky sans knocked out of solid ink". Fits posters/zines/festival/editorial; desi
festival palettes already are 2-3 loud inks. Fails photographic accuracy, smooth skin,
>3 colours, tiny type, clean corporate. Grain overlay on clean flat design is not riso.

### 18B. Dithering
Tells: two palette colours patterned so eye reads a third. Bayer/ordered = fixed 4x4/8x8
threshold matrix, regular cross-hatch, 8/16-bit, frame-stable. Floyd-Steinberg = error
diffusion 7/16,3/16,5/16,1/16, irregular grain, smoothest tones. Prompt: "ordered Bayer
dithering, 4x4 matrix, checkerboard cross-hatch, limited palette of 4 colours, retro
16-bit, dithered gradient sky" or "Floyd-Steinberg dithering, irregular grain, smooth
tonal transitions, limited palette". Name matrix + palette size; "pixelated" gives blocks.
Fits pixel/retro/gradient texture. Fails small sprites, FS animation shimmer (Bayer safe),
photoreal skin. Dither only between neighbouring palette colours.

### 18C. CRT Distortion
Tells stacked: scanlines every 2-4px, RGB subpixel mask, phosphor bloom, barrel
curvature, vignette, chromatic aberration 1-2px, grain/flicker. 4-5 subtle defects
convince; one alone is a filter. Prompt: "CRT distortion, scanlines every 3 pixels,
barrel curvature bulging glass, chromatic aberration red/blue fringing 2px, phosphor
bloom, dark vignette, subtle grain, retro 90s television". Name >=3 defects. Text RGB
split <5px headings only. Fits retro gaming/90s nostalgia/VHS Bollywood re-grade. Fails
clean editorial/luxury/small legibility; all max reads broken screen.

### 18D. Infrared Photography
Tells: false-colour Aerochrome — green foliage magenta/crimson, sky/water deep indigo/
black, porcelain skin; mono Wood effect foliage pale white. Needs foliage or nothing
flips. Prompt: "false-colour infrared photography, Kodak Aerochrome, green foliage vivid
magenta/crimson, deep indigo sky, dark water, porcelain skin, surreal alien landscape".
Name Aerochrome + swap; "infrared" alone gives red filter. Variants classic/pastel/muted/
mono. Fits nature/travel/dream editorial; desi monsoon/Kerala/banyan green-to-pink.
Fails foliage-free cities, portraits uncanny, food, true colour. Pink-vs-dark contrast
is the image; never wash everything pink.

### 18E. Embossing
Tells: raised relief, same colour as ground, 1px light/dark shadow pair, one light
direction, blind emboss no ink vs registered ink+relief, tactile quiet premium on
cotton/leather/wax. Prompt: "embossed lettering, raised relief, same colour as
background, highlight top edge shadow bottom edge, single light, blind emboss, premium
letterpress, textured cotton paper". Name raised + shadow pair; "3D text" gives plastic
bevel. Fits luxury/wedding/book/monogram; desi initials blind-embossed gold on maroon.
Fails loud/thumbnail (needs raking light), small type, busy ground.

### 18F. Debossing
Tells: pressed INTO surface, recessed, shadow pooled inside strokes, same colour ground,
subtler/calmer than emboss, finer detail survives, thick paper/cloth/leather; letterpress
= deboss with ink, blind deboss impression alone; light reversed (shadow top, highlight
bottom). Prompt: "debossed typography, recessed pressed into surface, sunken impression,
same colour as background, soft shadow inside letters, blind deboss, NOT embossed,
letters sink into paper, luxury book cover". Models confuse direction — state it.
Large serif/bold sans short text. Fits book/luxury/stationery/minimal editorial; pair
emboss motif + deboss title. Fails thumbnail/loud festival/thin paper; never both on
same word, they cancel.

### 18G. Wireframe Render
Tells: 3D object edges only, topology lines following folds/joints/architecture, hidden
edges dashed/omitted, viewport-still form; variants pure lines, clay+wire overlay,
glowing neon wire. Line weight hierarchy outline heavy inner light. Prompt: "wireframe
render, topology mesh lines following form, 3D viewport still, clean edges, no shaded
faces, dark background, glowing cyan lines" or clay overlay variant. Name what lines
follow + faces shaded/absent; alone gives blueprint grid. Fits tech/sci-fi/concept/
product breakdown; desi gopuram/sitar heritage-technical contrast. Fails warm emotion,
photoreal, faces mask-like, busy mesh noise — one object one ground.

### 18H. Topographic Lines
Tells: contour lines equal elevation, dense steep/open flat, every 5th index contour
heavier, one colour contrasting ground, optional 2-3 elevation tints (7 = weather map).
Terrain shape matters: massif rings, coastline calm sea + piled edge, canyon parallel
walls empty cut. Prompt: "topographic contour lines, equal elevation, concentric rings
around peak, dense steep slopes, open flat, every fifth line heavier index contour,
white lines deep blue, survey map". Name terrain + interval; alone gives random waves.
Fits travel/outdoor/wallpaper/packaging; desi Ghats/Himalayas/Konkan-Kerala coast.
Fails invented structureless terrain, many colours, one weight, busy type over lines —
type in calm empty field.

### 18I. Fish-eye Distortion
Tells: ultra-wide ~170-180deg, barrel distortion edges bend outward, bulging spherical
centre, curved horizon, near subject huge, edges stretched/soft vignette/fringing;
full-frame vs circular. Strength dial subtle curve to extreme sphere. Prompt: "fish-eye
distortion, ultra-wide 180 degree lens, barrel distortion, straight lines bending
outward edges, bulging spherical centre, subject close exaggerated, curved horizon,
skate video". Name strength + centre subject; centre readable edges bend. Fits skate/
action/interior/landscape/music video; desi local-train doorway centre. Fails edge faces
uncanny, straight architecture, luxury joke bend, bent headline — keep type flat.

### Section 18 checklist
- [ ] One keyword only, tells named in prompt, source DNA suits it.
- [ ] Type flat or type-as-effect, per keyword, stated.
- [ ] Failure mode checked at thumbnail size.
- [ ] Desi subject test passed, not just keyword named.

## 19. Creative-coding reel code — live code, visible proof

Source: training-log-creative-coding-reels.md (Dec 12, 2026). Same grammar as Section
17 beyond ASCII: hook finished visual, code visible as proof, turn one knob/parameter
live, settled/loop frame doubles as pin still. Phone default single-file HTML canvas/
WebGL, DPR capped, Pointer Events + `touch-action:none`, idle motion carries reel
(no hover, finger occludes), seed everything liked, pre-render per-pixel heavy work,
export deterministic final size. Subject readable at thumbnail before any effect.

### 19A. Particles (Gather-type)
Photo -> particles -> scatter -> reform. Sample once: downscale offscreen (averages
colour), `getImageData` once never per frame, stride derived from target count, skip
transparent/background, particle = home/pos/velocity/RGB, sort by quantised colour to
batch `fillStyle`. Physics: spring home stiffness 0.03-0.09, pointer repulsion radius
80-120px falloff `(1-dist/radius)^2`, damping ~0.85, one overshoot settle. Render
squares `fillRect` not arcs, no shadowBlur; WebGL Points one draw call past ~10k.
Phone Canvas ~2,500 start / ~4,500 ceiling, DPR 1.5. Photo in via file picker object
URL or data URL; remote URL CORS-taints canvas. Fails busy/low-contrast source (density
cannot rescue), undamped jelly, 120Hz double-speed, resize homes, scroll hijack, moire.

### 19B. Shaders / GLSL
Fullscreen quad/triangle, fragment shader computes every pixel; vertex passthrough.
Uniforms uTime/uRes/uPtr/uTex/knobs are host contract. Aspect-corrected centred coords,
hash->value noise->fbm, SDF shapes smoothstep edge + exp rim glow, liquid domain warp
(fbm displaced by fbm, time inside warp flows not slides; warp texture UVs melts photo).
Post order: warp, CA during sampling radial centre-clean, scanlines anchored
`gl_FragCoord.y`, grain hash reseeded (animated) or fixed (print, hides banding),
vignette. Texture CLAMP_TO_EDGE+LINEAR or NPOT black WebGL1. Phone: render scale
0.6-0.75 DPR cap ~1.5, mediump + wrap time, downgrade fbm octaves/CA taps/scale,
locked 30fps beats stutter, thermal sustained test. Fails stretched shapes, native-res
fill death, mediump grain blocks, UV scanline moire, CA anaglyph, warp mush, pointer
Y unflipped, code too long for camera.

### 19C. p5 / canvas generative
setup once, draw loop; rule + seed, seed = reproducible sibling. Noise coherent
randomness scaled coords, time as third dimension; flow field angle grid or direct
sample, `noise*TWO_PI*2` curls, scale is zoom. Agents damped velocity segments, fade
alpha trails (most sensitive number) vs accumulate plotter mode, staggered lifespan.
Kinetic type per-letter home: sine bob phase wave + spring stiffness 0.03-0.06 damping
0.8-0.9; textToPoints low sampleFactor phone. Plotter freeze record polylines export
SVG paths by pen, contours/hatching density=tone, stroke only simplify points.
Plain canvas inline offline default; p5 CDN only textToPoints/WEBGL/plotSvg pinned
version. Phone particles 400-900 direct, batched stroke, DPR cap 2/1.5, no allocation
in loop, delta-time 120Hz, measure text/wait fonts. Fails Math.random confetti, noise
scale, fade saturation, spring explode/crawl, CDN blank offline.

### 19D. Glitch / pixel-sort (datamosh is different)
Clean hold -> hit on beat 2-8 frames -> decay -> clean return; glitch punctuation not
sentence, show amount/threshold/seed parameter one readable line. **True datamosh =
codec I/P-frame manipulation** (delete I-frame, motion vectors drag previous pixels,
unpredictable, upload may erase, offline then re-encode); simulated glitch = decoded
pixels canvas/shader, controllable seedable phone default. Keep terms separate.
Loop: clean buffer -> derive amount frame -> clean at 0, never cumulative unless smear
time-boxed. RGB split R/G/B offsets edge fringe; slice bands seeded wrap overflow;
pixel-sort intervals key in [lo,hi] breaks stay put outlines survive highlights melt,
hi protects text/sun; block corruption grid-aligned; scanlines low alpha fade clean.
Stack sort melt -> slices beat -> RGB -> scanlines, one hero + accent. Phone work
540x960 upscale export, read pixels once, pre-render sort steps cache animate slices
live, deterministic export not screen-record. Flash safety: <=3 flashes/sec WCAG,
displacement safer than inversion/strobe, no saturated-red strobe, warn if intense.
Fails hidden subject, no clean reference, off-beat, unseeded, preset constant intensity.

### 19E. Halftone / dither / risograph code
Connects Section 18A/18B as code. Reel proof: finished print -> split ink plates ->
live cell/angle/misregistration drag -> 400% dot/rosette zoom -> solid title snap back.
Halftone cell-average coverage, radius sqrt(coverage)*cell*0.62 area tracks tone,
rotated grid angles C15/M75/Y0/K45 or riso 15/75/45 coarse visible dots. Bayer matrix
threshold temporally stable video crosshatch; Floyd-Steinberg error diffusion organic
stills, boils video, float buffer serpentine. Riso choose 2-3 spot inks first, coverage
plate per ink, screen each own angle/grain, type solid channel, multiply warm off-white
paper (fails dark), misregistration consistent-direction 1-4px, per-plate seed/patchy
solids ~80%, overprint vs knockout. Phone still 1000x1500 fine; animate pre-rendered
plate offsets only or WebGL, crossfade cell sizes; print final size scale cell, PNG
lossless, video dither cell >=3-4px. Fails moire same angle, linear radius mud, dots
fine/coarse, pure white/black, FS boil, two-ink skin mud, same grain fake, halftoned text.

### Section 19 checklist
- [ ] One hero effect/knob, clean/settled reference, loop = pin still.
- [ ] Seed, budgets, DPR, touch, pre-render/export route stated for phone.
- [ ] Code visible proof readable, output bigger than code.
- [ ] Subject thumbnail-readable; flash safety checked for glitch.

## Sources

- method.ac games: type.method.ac (Kern Type), shape.method.ac (Shape Type), color.method.ac (Color Game), bezier.method.ac (Bézier Game), boolean.method.ac (Boolean Game).
- ASCII: vuiz.net, asciigenerators.com, station255.com, asciiartgenerators.com.
- Editorial / typography / kerning / Bézier / colour: agent-design-taste editorial-magazine guide, blunotech typographic-hierarchy guide, FontAtlas kerning guide, Ruby Midwest optical-vs-metric kerning, b2kit pen-tool trainer, Creatives Wall pen-tool curves, anonymous.com.sg palette-from-image, Tinta.
- Moodboard: Framekit moodboard guide (framekit.ai).
- Brutalist / Swiss: Webflow brutalism guide, Agence Wagner guide, Swiss grid references.
- Alight Motion: alightmotionsapp.org XML guide; real exported Alight Motion XML files (4.0–5.0, Android).
- Source image first: PhotoGenerAI style-reference guide (photogenerai.com), Vynoe image-to-prompt guide (vynoe.com), Lov Visual Clone Design DNA extractor (skillmd.com), Studio Matrx palettes-from-inspiration (studiomatrx.org), FreeAcademy style/mood/artistic reference (freeacademy.ai), Midjourney --sref / --sw via reupload.io.
- GitHub skills integrated Dec 9, 2026 (methods in pixxer's own words, with credit per section; nothing copied verbatim in full): social-media-skills/pinterest-skill (Section 7, MIT); social-media-skills/skills — pinterest-pin-design, capcut, reels-script (Section 8, MIT); musknguyen-dev/rea-edit-media (Section 9, MIT); NiazMorshed2007/reanimate (Section 9, MIT); Ilm-Alan/frontend-design (Section 10, MIT); Fast4gc/craft-ui (Section 11, MIT); boiniArun2006/alight-motion-xml-schema (Section 12, license unclear — NOASSERTION vs MIT in README, rules only, no text copied); ckorhonen/claude-skills ascii-pixel-art (Section 13, MIT).
- Training logs: `~/workspace/goals/creative-design-training-for-doom/hidden_files/training-log.md`, `training-log-2.md`, `training-log-ascii.md` (deep ASCII training; source skill `~/workspace/custom-skills/ascii-art/`), `training-log-pinterest-genres.md`, and `training-log-source-image.md` (source-image-first redo, Dec 7, 16:13 IST).
- Indian creator pins (Section 14, Dec 9, 2026): StyleKit Indian Festive; FiveElements Hindi font guides; FloraFountain art & culture influencers; Homegrown 6 illustrators; Sourav Manik Pinterest Trends 2026; Social Samosa Indian brands; Design by Curio / Stylogeny / Google Arts & Culture Bollywood posters; SheThePeople handicraft creators; HeenaStyle / Herzindagi / Manyavar mehndi. Full log: `training-log-indian-creators.md`.
- Pin-making (Section 15, Dec 9, 2026, methods in pixxer's own words, credited, nothing copied verbatim in full): social-media-skills/pinterest-skill (15A, MIT); tylerprogramming/claude-skills pinterest-writer (15B, license not stated — check before reuse); ArnavPuri/designskills social-media-graphic (15C, MIT); varuntyagi83/content-image-suite infographic-generator (15D, Proprietary — approach only); marketersalam-ux/pin-maker-free (15E, MIT); pinforge PyPI (15F, MIT); eachlabs/skills pinterest-pin-generation (15G, paid API, license not shown); anthropics/skills canvas-design (15H); kubitt/cases-agents pin-publisher (15I).
- Desi design language (Section 16, Dec 9, 2026): training-log-desi-design-language.md, synthesised from training-log-indian-creators.md, training-log-indian-edits.md, training-log-tfi-actor-pins.md, and pixxer §14; new research: Stylogeny Indian kitsch, Akanoodles Indian design systems, Branding in Asia "More is More", Choorma Indian design aesthetic, Indian truck art spec, Graphic Design Courses font pairing, Kreative Brain bilingual signage, Graven Reach bilingual logo.
- Dec 10, 2026 reel additions (methods in pixxer's own words, credited, nothing copied verbatim in full): be.of.dao Gather particle-photo tool (§5, @lorem.ipsum.designs); Vox-style motion kit — resourceboy.com, Quick Chromatic Aberration 3 (Gumroad), sound-effects.bbcrewind.co.uk (§5, @kewin.wav); ASCII Magic Art, github.com/kailashsr38/ascii-magic-art, MIT (§13, @repo.creative); the @aredotna curated-collections habit (§1D, @itsvicchang).
- Reel ASCII code (Section 17, Dec 12, 2026): training-log-reel-ascii-code.md; @heidi.ascii "Ascii Crimson Eye" reel 65 (pattern learned, code not copied); SDF/field, terminal repaint, curses sources cited in log.
- Design keywords (Section 18, Dec 10-12, 2026): @ux.rao reel "Design Keywords even AI Understands" (9 keywords in order); training-log-design-keywords.md with per-keyword sources.
- Creative-coding reel code (Section 19, Dec 12, 2026): training-log-creative-coding-reels.md; particle/Gather, Book of Shaders/WebGL precision, p5.js noise/flow/kinetic/plotSvg, pixel-sort/datamosh/WCAG flash, halftone/Bayer/Floyd-Steinberg/risograph sources cited per area in log. Original skeletons syntax-checked node --check; GLSL uncompiled.
