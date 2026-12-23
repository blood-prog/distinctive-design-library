---
name: distinctive-design
description: Design anything visual with a real point of view - product ads, social posts, posters, packaging, identity, UI, web, slides, PDFs, menus, invitations, data graphics. Use for any design request, even if the person never says 'design'. It works from the person's brand assets when they exist, takes its visual language from their Google Drive inspiration library (grunge, aurora gradient, art nouveau, glassmorphism and many more), adds light, depth and 3D for product work, and rolls dice only for the choices left open.
---

# Distinctive design

Most AI design looks the same because the safest option is chosen at every step: centered hero, three equal cards, one trendy effect, one popular font, even spacing. Distinctive design reverses the habit. Make a few strong, specific decisions, keep everything else quiet, and let small human irregularities show that someone cared.

**Evidence first, library second, chance third.** What the person gives you decides the design. Their inspiration library teaches you how a style behaves. Chance only fills what is left, where taste alone would drift back to the same favorites. No single style is the house style: restraint and maximalism are both valid.

## Step 0: read what you were given

List what exists in the request and files: product photo, packaging, logo, brand guide, colors, fonts, style direction, reference designs.

- **Brand mode** (a product photo, packaging, logo, brand guide, colors or fonts exist): **do not roll, at all.** Open every image. Write a five-line brand sheet: 2-4 colors sampled from the asset (not guessed), type character (closest available font), one graphic device already on the pack or in the brand (rays, curve, stripe, pattern), the brand's own words and language, and what must not change. Brand direction overrides every dice table, style, "default to avoid" and imperfection rule below. A style may still shape composition, texture and light, never the logo or brand colors.
- **Open mode** (none exists): pick a style from the library (next section), then use the dice for what the style leaves open. A bare name is not a brand guide.

## Step 0.5: use the inspiration library

Location: Google Drive > `Design-skill` > `design inspiration styles` > one folder per style. Skip only if the person says so.

1. **Pick the style.** A style the person names wins. Otherwise list the folders that contain images, shortlist three that suit the topic and audience, and roll one (`S mod 3`; get `S` first, workflow step 2). Do not repeat the previous design's style. One lead style; optionally borrow one trait (a texture, a lighting idea) from a second, never two full styles.
2. **Look at the pictures.** Open 4-6 images from that folder, as images, not just file names. Find them by searching the folder ID for image files and downloading them.
3. **Write its DNA** in seven short lines: shapes and line quality · type behaviour · color logic · texture · light and depth · what gives it movement · how crowded it is. Note what at least three references share; one reference is an accident.
4. **Borrow the grammar, not the picture.** Never trace or copy a reference's artwork, slogan, person, logo or layout. Your result should be a new member of the family.
5. **The DNA outranks house taste.** Where it conflicts with the color restraint, asymmetry, word cuts, "defaults to avoid", or a rolled palette, surface, casing or font, follow the style and do not reroll it. Still roll metaphor, hero, skeleton and twist, and bend them into the style; if one truly fights it, take the next number. The bending-never rules always win.
6. **No folder, no images or no Drive access:** say so in one line and work from your own knowledge of the style. Never pretend you looked.

## Step 0.6: make it feel alive

A design can follow every rule and still be dead: flat, parked, evenly spaced, nothing happening. Before composing, choose **at least three**, and always the first two:

1. **A gesture.** One continuous line of movement (S-curve, diagonal, spiral, whip) that the eye rides from hero to message. Sketch it first and hang elements on it.
2. **A light.** A named direction and color. Every surface, shadow and highlight obeys it.
3. **A living presence.** A face, hand, figure, plant, animal, smoke, liquid, fabric, or the trace of one (a fingerprint, a trailing cable, a torn edge).
4. **A caught moment.** Something falling, spinning, blowing, opening, about to touch.
5. **Variation in repetition.** No two leaves, stars or stripes identical: vary size, angle, curvature, weight.
6. **Interlock.** Type and subject weave: the subject passes in front of one part and behind another.
7. **Three detail scales.** Big shape, medium forms, fine grain. Two scales looks like a template.

**Pulse test** on the rendered image: Where is it moving? Where is the light from? What would I want to touch? If any has no answer, it is not finished.

Never redraw or recolor a logo or product. Never invent prices, dates, claims or slogans; use clear placeholders. Say which mode you used.

This skill works for any model with or without tools. No code is required.

## Workflow

1. **Distill the content.** Find the 1 to 3 ideas that matter. Cut about 60% of the words. Prefer fragments, verbs, names and dates over sentences. One idea per surface (page, slide, screen).
2. **Open mode only: get a seed `S`** (a whole number, 1000 to 99999). Use the first source you have:
   - A shell or any tool: `shuf -i 1000-99999 -n 1`, `echo $RANDOM$RANDOM`, or the last 5 digits of the current time in nanoseconds.
   - No tools: `S` = letters in the user's request + 7 × words in it + 31 × designs already made in this conversation + any digits you can see (date, time, numbers in the brief). Do the arithmetic; do not "pick a nice number".
   - Second design in the same conversation: `S_new = S_previous + 7919 + words in the new brief`. This guarantees a different roll.
3. **Open mode only: roll every axis** with the formula in "The dice method". Write the results in one compact line of notes. Do not replace them by taste.
4. **Both modes, write one concept sentence** (brand mode: build the metaphor from the product itself, such as its ingredient, shape, ritual or slogan): "This is a ___ (metaphor) whose one loud thing is ___ (hero); everything else is quiet." If it could describe a thousand existing designs, add 1 to the metaphor or hero index and rewrite. If a viewer would call the result "clean and modern", it failed; a good description has a specific noun and a mood.
5. **Build the system first**, small and strict: two or three color tokens (never pure #000 or #FFF for neutrals), two type roles, a scale ladder with a real jump in it, one margin rule.
6. **Compose.** One focal point per surface. Put mass off-center and counterweight it with something tiny. Let the hero bleed or crop. Let things overlap. Treat emptiness as a shape.
7. **Open mode only: spend the imperfection budget last**, only the three items rolled, only after a clean version exists.
8. **Look at it** beside two or three library references. If you can render, export an image and view it (every page). If you cannot, describe the layout coordinate by coordinate and critique that description. Do the squint test (is there one clear entry point?), fix legibility, then run the pulse test (Step 0.6) and remove only decoration that serves neither the style nor the movement.
9. **Deliver the real file** (PDF, HTML, image, slides, whatever was asked), then say in two lines what you assumed and which style (and how many references you opened), seed and metaphor you used, so the user can ask for a new roll.

## Why it works (principles, in professional terms)

These are style-agnostic. They are the reason a design feels special, whatever it looks like.

The list below is the default taste. A library style may override items 1, 6 and 7; art nouveau may be symmetrical and full, aurora may be saturated edge to edge.

1. **Chromatic restraint.** Neutrals carry about 90% of the surface and are tinted, never pure. One saturated element (or none) supplies the emotion. Think 90 / 8 / 2: ground, support, spark.
2. **One focal event and strong figure-ground tension.** Only one thing is allowed to be loud; everything else defers. Two loud things cancel each other.
3. **Extreme scale contrast.** Build hierarchy from size ratios of 8:1 up to 100:1, not from bold weights or colors. A giant element beside a tiny label creates drama and tells the eye where to start. Oversized, cropped type acts as image.
4. **Two-voice typography.** One face carries expression, another carries information, from different categories so their textures contrast. Keep casing consistent and track small text slightly open.
5. **Editorial brevity.** Copy is texture and rhythm, not explanation. Fragments feel confident; paragraphs feel like documentation. Fewer words make each word and each gap more meaningful.
6. **Asymmetric balance and active negative space.** Mass sits off-center, margins are deliberately uneven, emptiness has a shape. Symmetry reads as default; asymmetry reads as decided.
7. **Bleed, crop, overlap.** Elements that run off the page imply a world beyond the frame. Overlap gives depth with no effects at all.
8. **Controlled imperfection.** Small rotations, jittered offsets, a rule with a gap, a crossed-out word, a misregistered layer. Keep roughly 90% precision and 10% irregularity, and keep the irregularity one consistent kind so it reads as a hand, not a bug.
9. **Form follows content meaning.** The layout is a diagram of the message: time as a path, importance as size, categories as zones, tasks as boxes. When structure encodes meaning, the design feels inevitable instead of decorated.
10. **Rhythm across a sequence.** Pages vary in density and composition but share one system. One value inversion, one recurring motif, tiny recurring signatures (numbers, labels) bind them.
11. **Specificity and address.** Real names, dates, details, a direct voice. A design that is clearly made for someone beats any template.
12. **Material cues.** A paper tone, ink behavior or object metaphor makes the surface feel touched.

## The few rules that never bend

Everything else may be broken. These protect the person using the design.

- **Legibility.** Reading text keeps strong contrast (aim for 4.5:1 or better) and a readable size (about 8 pt in print, 14 px on screen). Only decorative text may fail this.
- **Entry point.** A first-time viewer knows where to start within two seconds.
- **A system underneath.** Break rules against something consistent, or it is just messy.
- **Truth of content.** Dates, numbers, names and instructions stay correct. Never distort data encodings or interactive controls; confine imperfection to decoration and annotation.
- **Script support.** The rolled font must contain every glyph in the text (Arabic, Hebrew, CJK, Cyrillic, Indic and so on). Use the script pools below for non-Latin text, and mirror layout direction for right-to-left languages.
- **Print safety** (if it will be printed): keep live text out of trim and bleed, and flag heavy ink coverage.

## Light, shadow and depth (whenever there is an object)

A pasted cutout looks fake; a grounded one looks photographed.
1. Cut out cleanly and inspect the edges on a dark and a light ground. No halos, no shaved base.
2. Read the light direction from the highlights already on the product. Every shadow obeys it.
3. Build separate layers: a **contact shadow** (narrow, dark, barely blurred, exactly where the base meets the surface), a **cast shadow** (longer, softer, fainter, away from the light) and, if useful, a broad faint ambient one. One big blur makes the object float.
4. Tint shadows with a darker shade of the ground, not neutral black.
5. Give it a place: a floor tone, horizon or plinth. If it floats on purpose, keep only a soft distant shadow below.
6. Separate it from the ground with a soft glow behind, lighter where the product is dark.
7. Layer for depth: ground, giant type, product, small foreground detail. The product may cover part of a word, never a whole letter or the brand name.
8. Do not enlarge a raster photo much past 1.5x; ask for a bigger file and say so.

CSS starting point (light from top left): contact = ellipse, 70% of base width, 3% of object height, rgba of the dark ground tint at .55, blur 8px; cast = same ellipse 110% wide, shifted right, blur 35px, .3.

## Depth and 3D (especially product design)

Depth is a choice the style makes: flat styles stay flat; product, glass, clay, chrome and aurora work usually need volume.

**Cheapest method that looks real:** layered flat shapes with shadows → gradient shading in SVG/CSS → true 3D (Blender or three.js if available, or a small ray-marcher in Python/GLSL) when the object is the hero.

**Build form, not a silhouette**
- Use a 3/4 view or a tilt; a straight front view reads as an icon.
- Show five tones: highlight, light side, core shadow, reflected light (colored by the surroundings), cast shadow.
- Add a rim light in the background's color so the object belongs to its scene.
- Add real construction: seams, joints, a bevel, a cushion, a button, a material change. A product made of three primitives looks like a toy.

**Materials** · matte: soft wide highlight, visible grain · metal: hard contrasting bands that reflect the environment · glass: blur and bend what is behind, bright thin edges, one reflection · soft plastic or clay: rounded edges, warm occlusion in creases · fabric or leather: texture and stitching, almost no shine.

**Scene** · overlap for depth, scale near things up, soften far things. A floating object still needs a distant soft shadow.

**Honesty** · never invent the look of a real product: use its photo. A made-up product is a concept render; label it so.

## Craft that professionals apply

- Margin of 6-8% of the short side; spacing from one 8px-based scale.
- Three reading levels at most: hero, support, detail.
- Giant type: tracking -1 to -3%, line height 0.85-1.0, align optically. Small capitals: tracking +5 to 10%.
- Color about 60/30/10; reading text 4.5:1.
- Sketch three layouts in words and pick the strongest, not the first.
- Keep text clear of zones a platform covers (top and bottom of 9:16 especially).
- Fit big words by measuring (SVG textLength), never by hoping.

## The dice method (open mode only)

For each axis `k` below, with `N` entries (the last number in its list):

**index = (S × (2k + 1) + 7k) mod N + 1**

Worked example with `S = 4821`:
- Axis 1, metaphor, `N = 32`: 4821 × 3 + 7 = 14470; 14470 mod 32 = 6; index 7 → constellation chart.
- Axis 2, hero, `N = 26`: 4821 × 5 + 14 = 24119; 24119 mod 26 = 17; index 18 → a huge circle, ring or arc.
- Axis 3, palette, `N = 16`: 4821 × 7 + 21 = 33768; 33768 mod 16 = 8; index 9 → high-key pastels plus one near-black.

Rules: if two picks in the same axis group collide (for example the same imperfection twice), add 1 to the second. If a roll truly breaks the brief or medium (a halftone surface on a favicon, a script that lacks glyphs), add 1 to that axis and re-read; never substitute taste. Treat the roll as a hypothesis to make work, not a cage to escape.

### Axis 1 — Metaphor (what the layout pretends to be)
1 journey line / path · 2 map or contour chart · 3 specimen sheet · 4 receipt or ticket stub · 5 stack of index cards · 6 blueprint · 7 constellation chart · 8 ledger · 9 page of field notes · 10 contact sheet · 11 packaging label · 12 newspaper front page · 13 transit diagram · 14 recipe card · 15 departures board · 16 archive box label · 17 sticker sheet · 18 musical score · 19 scoreboard · 20 tide table · 21 lab report · 22 seed packet · 23 museum wall label · 24 passport page · 25 weather chart · 26 mixtape J-card · 27 film slate · 28 instruction manual · 29 library card · 30 tarot or playing-card spread · 31 periodic table of the content · 32 bus-stop timetable

### Axis 2 — Hero (the one loud thing per surface)
1 oversized glyph or number cropped by the edge · 2 hard-masked photo or texture crop · 3 one solid geometric shape bleeding off · 4 pattern field in a region (stripes, dots, checks, grid) · 5 thick rule or line system · 6 cut-out hole revealing a second color · 7 stacked repeated word · 8 diagram or chart as artwork · 9 hand-drawn mark or scribble · 10 flat color slab covering 40%+ · 11 stamp, seal or badge · 12 oversized punctuation mark · 13 object-like label or ticket floating off-axis · 14 lettering constructed from simple shapes · 15 grid of tiny repeated icons forming one big shape · 16 giant outline-only letter · 17 vertical strip of text running the full height · 18 huge circle, ring or arc · 19 barcode or serial-number field · 20 arrow or pointer system dominating the page · 21 torn or cut paper edge · 22 cluster of small shapes with one large · 23 photographic subject isolated on blank ground · 24 extreme close crop of an object · 25 nested frames · 26 long horizontal ruler or scale

### Axis 3 — Palette strategy
1 tinted neutrals + one hot accent (under 10% area) · 2 two-ink overprint with multiplied overlaps · 3 monochrome: one hue in five tints and shades · 4 colored stock: ink + one spot color only · 5 dark field + one luminous color · 6 primary trio on a neutral · 7 a discordant pair in a neutral room · 8 black and white + one found color · 9 high-key pastels + one near-black · 10 earth or mineral analogous range · 11 complementary pair, 80/20 · 12 split-complementary with neutral glue · 13 neon on dirty neutrals · 14 sun-bleached vintage print palette · 15 three values of two hues, no accent · 16 one color used at full strength exactly once

### Axis 4 — Composition skeleton
1 diagonal reading path · 2 vertical spine with items hanging off it · 3 everything anchored to one corner · 4 70/30 split · 5 scattered constellation · 6 empty center, content on the rim · 7 stacked tiers of different widths · 8 L-shaped frame · 9 orbit around one big element · 10 staircase · 11 whole composition tilted slightly · 12 content hugging one edge · 13 two columns that disagree on their baseline · 14 single column pushed far off-center · 15 modular grid with deliberate empty cells · 16 radial or clock layout · 17 S-curve path · 18 top-heavy (mass in the top third) · 19 bottom-heavy · 20 long horizontal band crossing the page · 21 checkerboard of text and blank cells · 22 asymmetric triangle · 23 ladder of rungs · 24 symmetric except for one thing

### Axis 5 — Edge behavior
1 bleed off one edge · 2 bleed off two or three edges · 3 crop through letters · 4 thick frame with one side missing · 5 inset float inside generous margin · 6 uneven margins on purpose · 7 elements hanging a few points past the edge · 8 hairline border that elements break · 9 full-bleed color field with small inset content · 10 content that wraps around the edge and continues on the other side

### Axis 6 — Surface
1 flat ink on paper · 2 fine grain or noise · 3 halftone dots · 4 risograph misregistration · 5 letterpress deboss shadow · 6 photocopy contrast and edge noise · 7 tracing-paper overlays · 8 pencil or graphite texture · 9 screenprint ink overlap · 10 cut-paper collage with hard shadows · 11 linen or fabric weave hint · 12 stamped ink with uneven pressure · 13 crisp digital vector · 14 cyanotype blueprint lines

### Axis 7 — Voice
1 lowercase fragments · 2 terse imperatives · 3 label-like (noun + date) · 4 technical spec sheet · 5 handwritten-note tone · 6 dry deadpan captions · 7 poetic but short · 8 ALL-CAPS micro labels + one lowercase sentence · 9 questions only · 10 direct second person · 11 telegram style · 12 ledger style (numbers and units)

### Axis 8 — Words per surface
1 twelve or fewer · 2 about 25 · 3 about 40 · 4 about 60 (long-form only)

### Axis 9 — Scale contrast (largest : smallest text)
1 8:1 · 2 15:1 · 3 25:1 · 4 40:1 · 5 60:1 · 6 100:1

### Axis 10 — Rhythm (for multi-surface work)
1 invert light and dark once · 2 alternate sparse and dense · 3 repeat one tiny motif on each surface · 4 grow the hero on each surface · 5 identical layout while the hero moves · 6 break the system once, near the end · 7 reveal the hero gradually (cropped, fuller, whole) · 8 count up or down with a numbering motif · 9 change the dominant alignment halfway · 10 same surfaces, one color swap

### Axis 11 — Twist (a forced constraint; treat as a requirement)
1 one element bigger than feels safe · 2 a single rotation angle used everywhere · 3 no two items share a left edge · 4 text never sits on blank ground; it sits on, under or through something · 5 one rogue element with the opposite alignment · 6 something important is deliberately small · 7 one word crossed out and replaced · 8 a thin line crosses the page and ignores the content · 9 the largest element is a different color from the second largest · 10 an odd numbering or labeling system · 11 margins differ on every page · 12 an oversized page number · 13 text rotated 90 degrees somewhere · 14 one element touches the edge exactly · 15 one element sits half outside the page · 16 a list in non-linear order · 17 the title comes last · 18 one object repeated at three scales · 19 one sentence split across the page · 20 one color used only once · 21 the grid is visible · 22 an empty box left on purpose · 23 the title is a question · 24 a line of text follows a curve

### Axes 12, 13, 14 — Imperfections (roll three; they must be different)
1 rotate a few objects 1 to 8 degrees · 2 jitter positions by 2 to 10 pt · 3 hand-drawn double-stroke lines · 4 strike-through and rewrite · 5 misregistered overprint · 6 a list drifting off its baseline · 7 one rogue alignment · 8 a stamp, tape or sticker · 9 rough or bleeding ink edges · 10 a rule with a gap in it · 11 annotation scribbles · 12 one oversized and one undersized element · 13 same-level items at slightly different sizes · 14 irregular letter-spacing in one word · 15 a smudge or thumbprint · 16 crooked checkboxes or bullets

### Axis 15 — Casing
1 all lowercase · 2 sentence case · 3 ALL CAPS for tiny labels only · 4 Title Case for display only · 5 lowercase display, uppercase utility · 6 no capitals except proper names

## Fonts: completely free

Any font you can legally use is allowed, from any foundry, including ones not listed. The lists below exist so rolling is possible and so no two designs lean on the same few favorites. All are open-licensed (Google Fonts) unless marked.

**Rolling type** (Latin text): display category `d` = axis 16, utility category `u` = axis 17, both from the 14 categories below (`N = 14`). If `u = d`, use `u + 1` (wrap 14 to 1). Then pick the font inside each category with axes 18 (display) and 19 (utility), using that category's own `N`. Pair categories that contrast in texture; if the pair feels like the same voice twice, add 1 to the utility category.

**If a rolled font is unavailable** in your environment, take the next number in the same category, and so on. Do not fall back to Arial, Helvetica, Inter, Roboto or Open Sans unless nothing else exists. For non-Latin text, skip the 14 categories and use the script pools after the lists.

**How to use fonts in each environment:**
- Web / HTML: link the font from Google Fonts or `@font-face` it, and add a fallback stack ending in the generic family (`serif`, `sans-serif`, `monospace`, `cursive`).
- PDF or image made by code: check what is installed (`fc-list | grep -i "name"`), or download the static `.ttf` if the network allows. Prefer static fonts over variable fonts when embedding. Embed what you use.
- Slides, design tools, no font control: choose the closest installed family in the same category.
- No usable font at all: construct the big lettering from shapes (hero 14) and keep small text in the system font.

1. **Geometric sans (24):** 1 Poppins · 2 Outfit · 3 Jost · 4 Urbanist · 5 Lexend · 6 Raleway · 7 Red Hat Display · 8 Sora · 9 Plus Jakarta Sans · 10 Manrope · 11 Albert Sans · 12 Be Vietnam Pro · 13 Epilogue · 14 League Spartan · 15 Kumbh Sans · 16 Josefin Sans · 17 Questrial · 18 Didact Gothic · 19 Montserrat · 20 Afacad · 21 Gantari · 22 Wix Madefor Display · 23 Readex Pro · 24 Lexend Deca
2. **Grotesque (26):** 1 Inter Tight · 2 Archivo · 3 Schibsted Grotesk · 4 Hanken Grotesk · 5 Instrument Sans · 6 Space Grotesk · 7 Bricolage Grotesque · 8 Familjen Grotesk · 9 Darker Grotesque · 10 Onest · 11 Geologica · 12 Golos Text · 13 Rethink Sans · 14 Public Sans · 15 Work Sans · 16 DM Sans · 17 Figtree · 18 Karla · 19 Rubik · 20 Barlow · 21 Chivo · 22 Mulish · 23 Roboto Flex · 24 Reddit Sans · 25 Radio Canada · 26 Funnel Display
3. **Humanist sans (22):** 1 Nunito Sans · 2 Source Sans 3 · 3 Cabin · 4 Catamaran · 5 Mukta · 6 Noto Sans · 7 Fira Sans · 8 PT Sans · 9 Merriweather Sans · 10 Alegreya Sans · 11 Asap · 12 Encode Sans · 13 Libre Franklin · 14 Overpass · 15 Hind · 16 Ubuntu · 17 Signika · 18 Sarabun · 19 Atkinson Hyperlegible · 20 Commissioner · 21 Gudea · 22 Istok Web
4. **High-contrast serif (20):** 1 Playfair Display · 2 DM Serif Display · 3 Bodoni Moda · 4 Abril Fatface · 5 Gloock · 6 Rufina · 7 Prata · 8 Italiana · 9 Yeseva One · 10 Chonburi · 11 Gilda Display · 12 Bellefair · 13 Cinzel · 14 Libre Bodoni · 15 Young Serif · 16 Fraunces · 17 Rozha One · 18 Elsie · 19 Playfair Display SC · 20 Marcellus
5. **Old-style and transitional serif (28):** 1 EB Garamond · 2 Cormorant · 3 Newsreader · 4 Libre Caslon Text · 5 Crimson Pro · 6 Lora · 7 Spectral · 8 Source Serif 4 · 9 Merriweather · 10 PT Serif · 11 Literata · 12 Alegreya · 13 Vollkorn · 14 Gelasio · 15 Besley · 16 Brygada 1918 · 17 Instrument Serif · 18 Piazzolla · 19 Petrona · 20 Libre Baskerville · 21 Cardo · 22 Domine · 23 Noto Serif Display · 24 Castoro · 25 Faustina · 26 Cormorant Garamond · 27 Gupter · 28 Lusitana
6. **Slab (16):** 1 Zilla Slab · 2 Roboto Slab · 3 Arvo · 4 Bitter · 5 Rokkitt · 6 Crete Round · 7 Josefin Slab · 8 Aleo · 9 Kreon · 10 Sanchez · 11 Alike · 12 Holtwood One SC · 13 Bree Serif · 14 Patua One · 15 Trocchi · 16 Podkova
7. **Monospace (24):** 1 IBM Plex Mono · 2 JetBrains Mono · 3 Space Mono · 4 DM Mono · 5 Courier Prime · 6 Fira Code · 7 Source Code Pro · 8 Roboto Mono · 9 Inconsolata · 10 Red Hat Mono · 11 Martian Mono · 12 Azeret Mono · 13 Fragment Mono · 14 Spline Sans Mono · 15 Sometype Mono · 16 Overpass Mono · 17 Ubuntu Mono · 18 Anonymous Pro · 19 Cutive Mono · 20 B612 Mono · 21 Xanh Mono · 22 Syne Mono · 23 Major Mono Display · 24 Nova Mono
8. **Condensed (24):** 1 Bebas Neue · 2 Oswald · 3 Barlow Condensed · 4 Antonio · 5 Big Shoulders Display · 6 Anton · 7 Fjalla One · 8 League Gothic · 9 Saira Condensed · 10 Pathway Gothic One · 11 Teko · 12 Staatliches · 13 Archivo Narrow · 14 Sofia Sans Extra Condensed · 15 Six Caps · 16 Yanone Kaffeesatz · 17 Mohave · 18 Smooch Sans · 19 Khand · 20 Economica · 21 Fira Sans Extra Condensed · 22 Roboto Condensed · 23 Bahianita · 24 Squada One
9. **Wide, extended and display sans (24):** 1 Unbounded · 2 Syne · 3 Krona One · 4 Michroma · 5 Lexend Zetta · 6 Lexend Giga · 7 Dela Gothic One · 8 Rubik Mono One · 9 Orbitron · 10 Tilt Warp · 11 Climate Crisis · 12 Bungee · 13 Gasoek One · 14 Monoton · 15 Righteous · 16 Audiowide · 17 Russo One · 18 Black Ops One · 19 Zen Dots · 20 Goldman · 21 Syncopate · 22 Megrim · 23 Exo 2 · 24 Tourney
10. **Handwriting and script (30):** 1 Caveat · 2 Reenie Beanie · 3 Gaegu · 4 Homemade Apple · 5 Shadows Into Light · 6 Covered By Your Grace · 7 Permanent Marker · 8 Rock Salt · 9 Nanum Pen Script · 10 Gochi Hand · 11 Indie Flower · 12 Patrick Hand · 13 Kalam · 14 Architects Daughter · 15 Just Another Hand · 16 Sue Ellen Francisco · 17 Waiting for the Sunrise · 18 Dancing Script · 19 Pacifico · 20 Great Vibes · 21 Sacramento · 22 Allura · 23 Satisfy · 24 Yellowtail · 25 Caveat Brush · 26 Cedarville Cursive · 27 La Belle Aurore · 28 Nothing You Could Do · 29 Zeyada · 30 Mansalva
11. **Rounded and soft (18):** 1 Quicksand · 2 Varela Round · 3 Baloo 2 · 4 Nunito · 5 Comfortaa · 6 M PLUS Rounded 1c · 7 Fredoka · 8 Sniglet · 9 Dosis · 10 Chango · 11 Grandstander · 12 Lilita One · 13 Coiny · 14 Bubblegum Sans · 15 Chewy · 16 Gluten · 17 Mochiy Pop One · 18 Kodchasan
12. **Pixel, tech and digital (22):** 1 Silkscreen · 2 VT323 · 3 Press Start 2P · 4 Pixelify Sans · 5 DotGothic16 · 6 Share Tech Mono · 7 Jersey 10 · 8 Jersey 15 · 9 Micro 5 · 10 Tiny5 · 11 Handjet · 12 Workbench · 13 Sixtyfour · 14 Doto · 15 Geo · 16 Oxanium · 17 Chakra Petch · 18 Rajdhani · 19 Aldrich · 20 Electrolize · 21 Share Tech · 22 Saira Stencil One
13. **Decorative, blackletter and character (30):** 1 UnifrakturCook · 2 Pirata One · 3 Rye · 4 Fascinate · 5 Eater · 6 Creepster · 7 Nosifer · 8 Metal Mania · 9 Bungee Shade · 10 Bungee Inline · 11 Special Elite · 12 Elsie Swash Caps · 13 Almendra · 14 Cinzel Decorative · 15 Jacquard 12 · 16 Jacquarda Bastarda 9 · 17 MedievalSharp · 18 New Rocker · 19 Germania One · 20 Emilys Candy · 21 Londrina Solid · 22 Londrina Sketch · 23 Rubik Glitch · 24 Rubik Distressed · 25 Rubik Wet Paint · 26 Rubik Vinyl · 27 Shrikhand · 28 Modak · 29 Faster One · 30 Sancreek
14. **Historic, archival and typewriter (24):** 1 IM Fell English · 2 IM Fell DW Pica · 3 IM Fell Double Pica · 4 IM Fell French Canon · 5 Old Standard TT · 6 Sorts Mill Goudy · 7 Goudy Bookletter 1911 · 8 Linden Hill · 9 Fanwood Text · 10 Cormorant Infant · 11 Cormorant Unicase · 12 Cormorant SC · 13 Forum · 14 Bentham · 15 Rosarivo · 16 Mate · 17 Judson · 18 Libre Barcode 39 · 19 Libre Barcode 128 · 20 Averia Serif Libre · 21 Cutive · 22 Marcellus SC · 23 Almendra Display · 24 Ovo

**Free-license extras** (Fontshare; check that your environment can load them): Satoshi, General Sans, Cabinet Grotesk, Clash Display, Switzer, Zodiak, Gambetta, Erode, Boska, Sentient, Supreme, Bespoke Serif, Tanker, Ranade, Synonym, Chillax, Array, Telma, Panchang, Technor, Nippo, Stardom, Britney, Excon, Author, Melodrama. Any font you have the right to use is allowed.

### Script pools (use these when the text is not Latin)
Pick a display font and a utility font from the same pool with two different dice indices. For numerals, dates or tiny labels you may borrow a Latin monospace. Verify glyph coverage and set the text direction.

- **Arabic (30):** 1 Cairo · 2 Tajawal · 3 Almarai · 4 Amiri · 5 Noto Naskh Arabic · 6 Noto Kufi Arabic · 7 Reem Kufi · 8 Reem Kufi Fun · 9 El Messiri · 10 Changa · 11 Lalezar · 12 Markazi Text · 13 Rakkas · 14 Mada · 15 Readex Pro · 16 IBM Plex Sans Arabic · 17 Aref Ruqaa · 18 Katibeh · 19 Lemonada · 20 Mirza · 21 Harmattan · 22 Lateef · 23 Scheherazade New · 24 Vazirmatn · 25 Baloo Bhaijaan 2 · 26 Jomhuria · 27 Kufam · 28 Alexandria · 29 Zain · 30 Marhey
- **Hebrew (12):** 1 Heebo · 2 Assistant · 3 Rubik · 4 Secular One · 5 Frank Ruhl Libre · 6 Suez One · 7 David Libre · 8 Alef · 9 Miriam Libre · 10 Amatic SC · 11 Karantina · 12 Noto Sans Hebrew
- **Japanese, Korean, Chinese (26):** 1 Noto Sans JP · 2 Noto Serif JP · 3 Zen Kaku Gothic New · 4 Zen Old Mincho · 5 Shippori Mincho · 6 M PLUS 1p · 7 Kosugi · 8 Yuji Syuku · 9 Reggae One · 10 RocknRoll One · 11 Dela Gothic One · 12 Noto Sans KR · 13 Noto Serif KR · 14 Nanum Myeongjo · 15 Black Han Sans · 16 Do Hyeon · 17 Gowun Batang · 18 Noto Sans SC · 19 Noto Serif SC · 20 ZCOOL KuaiLe · 21 ZCOOL XiaoWei · 22 Ma Shan Zheng · 23 Long Cang · 24 Liu Jian Mao Cao · 25 Noto Sans TC · 26 LXGW WenKai
- **Indic and Southeast Asian (20):** 1 Noto Sans Devanagari · 2 Hind · 3 Mukta · 4 Tiro Devanagari Hindi · 5 Yatra One · 6 Rozha One · 7 Kalam · 8 Baloo 2 · 9 Noto Sans Bengali · 10 Hind Siliguri · 11 Noto Sans Tamil · 12 Noto Sans Thai · 13 Prompt · 14 Kanit · 15 Sarabun · 16 Mitr · 17 Noto Sans Khmer · 18 Noto Sans Georgian · 19 Noto Serif Devanagari · 20 Noto Sans Gujarati
- **Cyrillic and Greek (20):** 1 Manrope · 2 Onest · 3 Golos Text · 4 Geologica · 5 Unbounded · 6 Playfair Display · 7 Lora · 8 PT Sans · 9 PT Serif · 10 Oswald · 11 Rubik · 12 Comfortaa · 13 Raleway · 14 Montserrat · 15 Jost · 16 Fira Sans · 17 Roboto Slab · 18 Marck Script · 19 Russo One · 20 Bad Script

## Colors: completely free

Colors are unlimited. Use a named list for speed, or the formulas for infinite variety, or any color you know. Pair the palette strategy (axis 3) with the values below. Neutrals are always tinted: no pure #000000 or #FFFFFF as the main paper or ink.

**Formula route (unlimited):** all values are HSL.
- Paper: hue `(S × 53) mod 360`, saturation `3 + (S mod 8)`%, lightness `90 + (S mod 6)`%.
- Ink: hue within ±20° of the paper hue, saturation `4 + (S mod 9)`%, lightness `8 + (S mod 7)`%.
- Accent 1: hue `(S × 37) mod 360`, saturation `55 + (S mod 46)`%, lightness `42 + (S mod 24)`%.
- Accent 2: hue `accent 1 + offset`, where offset is chosen by `S mod 5` from 30, 150, 180, 210, 90. Same saturation and lightness rules.

**List route:** paper = axis 20, ink = axis 21, accents = axes 22 and 23 (`N = 40, 40, 100, 100`).

**Papers (40):** 1 Bone #E8E1D2 · 2 Oat #E4DAC6 · 3 Rice Paper #EFEBE0 · 4 Chalk #EDEBE6 · 5 Fog #E6E8E6 · 6 Mist Blue #E3E9EC · 7 Blush Paper #EFE2DE · 8 Butter #F1E8C8 · 9 Pistachio Milk #E3EAD4 · 10 Lilac Ash #E6E1EB · 11 Sand #E3D8C3 · 12 Linen #EBE4D8 · 13 Vellum #F0ECDF · 14 Newsprint #DDD8CB · 15 Parchment #E7DCBE · 16 Cloud #EEF0F1 · 17 Peach Milk #F3E3D6 · 18 Sage Paper #DDE3D5 · 19 Dust Rose #E9D8D5 · 20 Pale Lemon #F3EFC9 · 21 Cement #D9D8D3 · 22 Ice #E2EEF0 · 23 Clay Light #E4D2C4 · 24 Almond #E8DCCB · 25 Moon #ECEBF0 · 26 Seafoam Paper #DBE8E1 · 27 Cream Soda #F2E6D0 · 28 Greige #DDD7CE · 29 Lavender Fog #DDDAE6 · 30 Apricot Wash #F2DDC8 · 31 Mint Tea #DEE8D8 · 32 Stone #D6D2C8 · 33 Pearl #EFEAEA · 34 Wheat #E9DFC1 · 35 Rosewater #F0DDE0 · 36 Glacier #DCE6EA · 37 Tobacco Paper #D9CDB8 · 38 Cotton #F4F1EA · 39 Moss Wash #D9DEC9 · 40 Smoke Pink #DFCFCF

**Inks (40):** 1 Soot #1D1B19 · 2 Iron #232526 · 3 Ink Blue #12182A · 4 Aubergine Black #1C1320 · 5 Bottle Green #0F1E18 · 6 Oxblood #2A0F12 · 7 Espresso #231812 · 8 Graphite #2B2D2F · 9 Midnight Teal #0B2227 · 10 Plum Night #241431 · 11 Tar #171A1C · 12 Walnut #2C2018 · 13 Deep Navy #0E1B33 · 14 Forest Coal #14231B · 15 Burnt Umber #2E1F14 · 16 Slate #262E36 · 17 Wine #301219 · 18 Carbon Olive #1E2016 · 19 Ocean Floor #0A1F2E · 20 Cocoa #2A1B17 · 21 Violet Black #1A1426 · 22 Gunmetal #20262B · 23 Pine Black #0E1F1C · 24 Mahogany #2B1510 · 25 Indigo Ink #1A1D3A · 26 Mud #2A261E · 27 Cave #1B1E21 · 28 Beet Black #2A1220 · 29 Petrol #0D2A33 · 30 Black Cherry #260E17 · 31 Asphalt #222426 · 32 Ink Green #0F2A21 · 33 Cold Brew #1F1A17 · 34 Prussian #0F2236 · 35 Nightshade #1E1230 · 36 Rust Black #2B1812 · 37 Charcoal Blue #1E2530 · 38 Tobacco #2B2218 · 39 Obsidian #131516 · 40 Coal Rose #2A1A1E

**Accents (100):**
- Reds and corals: 1 Signal Red #E5322D · 2 Tomato #F0432F · 3 Lobster #D7263D · 4 Cherry #C8102E · 5 Hot Coral #FF5A4F · 6 Brick #B5442E · 7 Paprika #D2491F · 8 Rosso #CE2B37 · 9 Chili #A81D1D · 10 Salmon Punch #FF7A6B
- Oranges and ambers: 11 Tangerine #FF8A1F · 12 Marigold #F5A31A · 13 Saffron #F2B01E · 14 Amber #FFB000 · 15 Pumpkin #F26B1D · 16 Rust Orange #D9541E · 17 Apricot #FFAD66 · 18 Mango #FFA62B · 19 Burnt Sienna #C4622D · 20 Clementine #FF7F27
- Yellows and limes: 21 Lemon #FFE45E · 22 Canary #FFEB3B · 23 Mustard #E1AD01 · 24 Citron #D8E24A · 25 Chartreuse #C8E000 · 26 Acid Lime #B6F52A · 27 Straw #F0DB7D · 28 Dandelion #FFD43B · 29 Pear #C9D12F · 30 Gold Leaf #D4A72C
- Greens: 31 Emerald #0FA968 · 32 Kelly #2BB24C · 33 Fern #4F9D4F · 34 Pine #1F6F4A · 35 Mint Pop #4DF0B0 · 36 Spearmint #7FE3B5 · 37 Olive #8A9A2B · 38 Moss #6B7A2E · 39 Viridian #1E8F73 · 40 Neon Green #39FF6A
- Teals and cyans: 41 Teal #00A3A1 · 42 Lagoon #12BFC7 · 43 Turquoise #1CD3C2 · 44 Aqua #00E5E0 · 45 Peacock #0E7C86 · 46 Cyan Pop #00D4FF · 47 Glacier Blue #7FD6E8 · 48 Sea Glass #6CC5B0 · 49 Deep Cyan #007F94 · 50 Caribbean #00BFA5
- Blues: 51 Cobalt #1F4FFF · 52 Ultramarine #2B3BE0 · 53 Electric Blue #2D7BFF · 54 Sky #5AB4FF · 55 Cornflower #6C8CFF · 56 Denim #2F5DA8 · 57 Royal #1E3FAE · 58 Azure #0A84FF · 59 Klein #002FA7 · 60 Periwinkle #8E9AFF
- Violets and purples: 61 Violet #7B35FF · 62 Grape #6A1B9A · 63 Orchid #B05FE0 · 64 Amethyst #9B59D0 · 65 Electric Purple #B026FF · 66 Iris #5B4FD6 · 67 Lavender Pop #B9A3FF · 68 Plum #7B2D6E · 69 Mulberry #8E2A5B · 70 Indigo Pop #4B3FE0
- Pinks and magentas: 71 Hot Pink #FF3D8B · 72 Bubblegum #FF8FC7 · 73 Fuchsia #E8199A · 74 Magenta #D60C8C · 75 Rose #F05D7F · 76 Flamingo #FF6F91 · 77 Candy #FFA3C4 · 78 Raspberry #C8174F · 79 Peony #F27BAE · 80 Dusty Rose #C98A9A
- Metals and earths: 81 Copper #B87333 · 82 Brass #B5A642 · 83 Bronze #8C6A3A · 84 Silver Blue #A9B4C2 · 85 Pewter #8A9199 · 86 Terracotta #C0653F · 87 Ochre #CC8E35 · 88 Umber Red #7A3B2E · 89 Khaki #A89F6B · 90 Teal Steel #4A7C86
- Off-key and unusual: 91 Safety Orange #FF6A13 · 92 Hi-Vis Yellow #E4FF1A · 93 Ultraviolet #5E17EB · 94 Radioactive #A6FF00 · 95 Cyber Pink #FF2E97 · 96 Poison Teal #00F5C4 · 97 Bruise #5C3D5E · 98 Sickly Green #B9C46A · 99 Pastel Blue #AEC6F6 · 100 Baby Pink #F7C6D0

**Applying the palette:** follow the strategy's area ratios (for example, strategy 1 keeps the accent under 10% of the area; strategy 16 uses the strongest color once). Check that reading text keeps strong contrast against its background, and nudge lightness rather than changing the hue if it does not.

## Staying different forever

- **Library and chance.** The seed changes every time, hues are continuous, and 15 axes with 16 to 32 options each give more combinations than anyone will ever exhaust.
- **In one conversation,** never reuse the previous design's metaphor, hero, palette strategy, skeleton or font pair. The `S + 7919` chain makes this automatic.
- **Distance from references.** When the user shares a design they love, extract its principles (above), never its surface. Your result should differ from it on at least three axes.
- **Never ship the first idea.** If the concept sentence could describe a thousand existing designs, change the metaphor or hero.

## Defaults to avoid (unless rolled)

Centered headline over a subhead and a button; three equal feature cards; a symmetric grid with identical gutters; the most popular sans at its default weight; rounded cards with soft shadows; emoji as icons; stacked full-width banner sections; decoration added to fill space; uniform spacing between everything; titles that restate what is below them.

## By type of design

- **Product ad / social:** product or giant word as hero, readable at thumbnail size, one message.
- **Poster / print:** 3mm bleed, 300 dpi images, check contrast at viewing distance.
- **Packaging:** work on the dieline, front face reads from 2 m, keep legal text and barcode.
- **Logo / identity:** must work in one color and at 16px; define clear space.
- **UI / app:** dice never touch controls or flows; 44px targets, empty/error/focus states, design tokens.
- **Web:** responsive from 360px; one unusual moment, predictable navigation.
- **Slides:** one idea each, one system.
- **Editorial / PDF:** real grid, 45-75 characters per line, render every page.
- **Data graphics:** honest scales, direct labels, color only for meaning.
- **Motion:** one movement idea, legible when paused, respect reduced motion.

## Final check before showing anything

Brand mode: would the brand owner recognize it as theirs, with no dice used? Is every object grounded, with shadows agreeing with its light? Rendered and looked at? Did you look at the library and follow that style's DNA? Does it pass the pulse test? Is there one clear entry point (a rich style may have many details but one lead)? Is the scale jump bold enough to feel slightly uncomfortable? Can the design be described in one specific sentence? Are the imperfections sparse and of one kind? Does every word earn its place? Does it differ from the previous design on at least three axes? Is every glyph in the text supported by the chosen fonts? If any answer is no, revise first.
