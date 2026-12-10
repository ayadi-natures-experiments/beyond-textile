# Textile web apps: handover

Written 27 November 2026, to carry this project into a new chat. Attach this file and `textile-tools-light-dark.zip` (all 20 tools as standalone HTML) when you start the new chat. The zip is the only copy of the source the new chat will have.

---

## 1. Intent

Build a family of textile and fibre-craft web apps, one at a time, in the user's own design system (DSGN). Each tool must be:

- **Useful, not basic.** It has to solve the part that is slow or error-prone by hand. Easy calculators are rejected.
- **Deep.** Many options, room to play, recalculation when something changes.
- **Accurate.** The output is a pattern someone could work from. A drawing that looks right but could not be made is a failure.
- **Original where it can be.** The assistant's own designs are wanted ("not everything needs to be human made"). Anything taken from a source is cited, with the specific pattern named and linked.

Priority order the user stated: novelty and usability first, sources second, and "how complicated we can do while keeping the visualisation simple".

---

## 2. Standing rules from the user

1. Build table-one tools first, then the rest. One tool at a time.
2. For every tool, check all UI elements, the methods, and the sources, and report them in the roll-up.
3. If something is unclear, ask. Do not guess the intent of a feature.
4. When the user points at a problem, restate the problem in chat first, then rebuild.
5. Every stitch has a place it is worked into and a place its top sits. If a stitch or chain does not connect, it does not connect. Never draw a line through a gap.
6. A shape that is called a square must be a square. Check at full size, not thumbnails.
7. Designs must be findable by shape and number. Always show the design number.
8. Group similar designs together so the user can see where novelty holds and where it breaks.
9. White background by default on every tool, with an optional dark view.
10. Tell the user what changed, what was checked, and what was not.
11. Artifact comments are handled in session: fix, reply in the thread, one line in chat.

---

## 3. What exists

Twenty tools, all published as private artifacts and all in the zip. All are light by default with a "Dark view" switch (bottom right).

### Built in this chat (need-ranked list)

| Tool | Link | Status |
| --- | --- | --- |
| Motif and Mosaic Builder | https://claude.ai/artifact/QjKbV7fs2pgdLfyfqmxV1A | Main tool. Under review, see section 6 |
| Doily and Mandala Builder | https://claude.ai/artifact/ErbFV45Y77xENJ2J9jkSqt | Built |
| Edging Corner and Fit Solver | https://claude.ai/artifact/FsiR87pMKVADHbvtFjtMWH | Built. Known flaw: drops rounds above an incompatible change |
| Shape to Pattern | https://claude.ai/artifact/UYrm5UTRUegh2ijGTbsAYp | Built |

### Built earlier

| Tool | Link |
| --- | --- |
| Fancy Netting Studio | https://claude.ai/artifact/MQHRrHt7BYA3cfLwHKmRqe |
| Filet Lace Designer | https://claude.ai/artifact/TLCboRoSyb6pPzhXmyR4PW |
| Teneriffe Wheel Generator | https://claude.ai/artifact/KVLU9CDGskgfEJnD76KaCR |
| Darning Loom Mend Planner | https://claude.ai/artifact/MffrkvetR3Hfozo7SPWibj |
| Tactile Chart Maker | https://claude.ai/artifact/7qk9txt1q68s7g3QwsBFbq |
| Bobbin Lace to Crochet | https://claude.ai/artifact/Siv7kd49tXfRTz8kgnxRj7 |
| Nålbinding Studio | https://claude.ai/artifact/3zLKDc79ZXGjRUrY4ooo9y |
| Stitch Swap Roulette | https://claude.ai/artifact/UTB5GAjJBiR1F5f2DFQY8M |
| Freeform Scrumble Composer | https://claude.ai/artifact/EZyTFkhx1YgnW8MFGeobBq |
| Goldwork Couching Planner | https://claude.ai/artifact/W1R8bH6Hez5wwa4WjqdJcb |
| Embroidery and Bead Fill Planner | https://claude.ai/artifact/JKioA1GNz3r1rXpAQpdpkV |
| Tapestry Crochet Colour-Carry Preview | https://claude.ai/artifact/TiAM6XZoNsptyvXaNup713 |
| Shifu Paper Thread Planner | https://claude.ai/artifact/4rmzzofpBTpET23q47ZE9d |
| Joomchi Layer Planner | https://claude.ai/artifact/N11Tfr6VsX5JNg5BG8P5SY |
| Pulp and Inclusion Planner | https://claude.ai/artifact/FDvuXFgQEc6yhDMHM986Q8 |
| Netting Studio (old) | No live page. In the zip only. Replaced by Fancy Netting Studio |

### Reference documents

- **Textile Web App Compendium** (Docs): https://claude.ai/artifact/GeZvRL3qy2URYkwMT5fVBK. Holds the full idea compendium and the need-ranked list.
- **DSGN design system:** https://claude.ai/artifact/ScFaRKyqvt3QqAn7f2xX6z.

---

## 4. The idea lists

Need mark: ◆◆◆ = makers hit this on ordinary projects and solving it by hand is slow or error-prone. ◆◆ = real problem, narrower audience. The need ratings are the assistant's judgment, not a survey.

### Table one: high need, room left

| № | Idea | What it does | Status |
| --- | --- | --- | --- |
| 1 | Edging corner and fit solver | Fits any lace repeat round a blanket, collar or hanky and writes out the corner rows | Built |
| 2 | Doily and mandala builder | Round-by-round pattern and symbol chart, with increases checked so it lies flat | Built |
| added | Motif and mosaic builder | Design motifs of any shape, join them, fill an outline with them | Built, under review |
| 3 | Gauge rescuer | Paste a pattern and enter your swatch; every stitch and row count is rewritten for your gauge | **Next** |
| 4 | Mosaic and overlay crochet charter | Draw a design; the tool enforces the one-colour-per-row rule and writes the rows | To do |
| 5 | Profile to amigurumi | Draw a side profile; get round-by-round increases and decreases for the 3D shape. Sister of Shape to Pattern | To do |
| 6 | Colorwork float fixer | Flags floats that are too long in a chart and proposes the smallest change that fixes each | To do |
| 7 | Smocking previewer | Draw the stitch grid, see the pleated relief, print the dot pattern with fabric needed | To do |
| 8 | Macramé cord planner | Stack knots into a design; cord length per strand and a knot-by-knot order | To do |
| 9 | One motif, every craft | One drawing exported as cross stitch, filet, knit colorwork, peyote and loom charts, each corrected for its cell shape | To do |
| 10 | Vintage pattern moderniser | Paste an old or UK pattern; modern terms, yarn weight, hook size, one instruction per line | To do |
| 11 | Symbol chart to written rows, and back | Crochet lace symbols turned into written rows with counts, and the reverse | To do |

### Table two: real need, narrower audience

| № | Idea | What it does |
| --- | --- | --- |
| 12 | Handwriting to embroidery path | A signature or child's drawing as a stitch path with stitch lengths, printable to size |
| 13 | Hardanger block validator | Checks kloster blocks before you cut threads, the one mistake that cannot be undone |
| 14 | Sashiko and hitomezashi generator | Printable stitch grid and stitching order from simple on/off sequences |
| 15 | Tatting ring-and-chain composer | Written tatting pattern with picot counts, checked that the motif closes |
| 16 | Tablet weaving designer | Threading card and turning sequence with a preview of the band |
| 17 | Kumihimo disk planner | Slot-by-slot thread setup for a braid pattern you choose |
| 18 | Visible mending planner | Photo of the hole in; a darn or patch pattern sized to it. Extends the darning loom tool |
| 19 | Bead crochet rope designer | A flat repeat shown wrapped as a rope, with the stringing order |
| 20 | Thread-path optimiser for cross stitch | Stitching order that wastes least thread on the back |
| 21 | Pleat translator | An origami tessellation as a fabric pleating plan with fold lines to mark |
| 22 | Stencil bridge finder | Finds islands that would fall out of a stencil and adds bridges |

### Dropped (low need)

Fade and wear forecaster, paper-strip basket explorer, fold-aware paper circuit planner, work-song treadling metronome, paper-yarn count calculator, kombucha leather calculator, humidity curl predictor, quipu maker, knot theory explorer, fibre footprint, music to cloth, text ciphers. Shifu, joomchi and pulp were built before this ranking and belong here.

### Left out (good free tools exist)

Weave drawdown, planned pooling, quilt cutting layouts, sock and short-row calculators, photo to cross-stitch chart, temperature blankets.

---

## 5. The Motif and Mosaic Builder: how it works

### What the user sees

- **Step 1, Motifs.** Up to eight motifs. Shapes: round, flower, triangle, square, pentagon, hexagon, octagon. Each motif is a list of rounds; changing a round recalculates the rounds above it. A named-design list, a Generate button, and a "Design №" box. A roll-up "Generate your own" holds: full or lower symmetry, a mirror-line picker, "Generate with a mirror line here", and "Mix two halves".
- **Step 2, Join.** Only the ticked motifs. Ways to meet: side by side, in a row, alternating patch, first one in the middle, shuffle. Size comparison with a resize button. Drag, turn, snap, copy, remove, change a piece to another motif. A closed "Swap in a different motif" section with suggestions (add beside, or replace and resize).
- **Step 3, Layout.** Outline first (rectangle, triangle, hexagon, circle) with width and height in cm. Then a tiling. The board draws the outline and reports how many pieces fit. The tool adds its own plain motif only if a box is ticked.
- **Views.** "Pattern" (stitch symbols) and "What it looks like" (line drawing: faint line per stitch, firm line for each round's edge). A key under the chart. Mirror lines as dashed blue lines.
- **Gallery, at the very bottom.** Named designs, then generated designs grouped by family (first layer) and group (full sequence of layers), or in number order. Each group names a published pattern with the same construction, or says none was found.

### Engine, in short

- Every stitch is drawn from a base point to a top point. Points are stored as angle, radius and kind.
- Stitch heights come from the flat-circle rule (sc 6, hdc 8, dc 12, tr 16, dtr 20 stitches per circle, divided by 2π). Chain width is 1.
- Three round engines: `solid` (works into every point), `motif` (repeats at anchors: posts, clusters, popcorns, V-stitches, shells, fans, petals, chain petals, loops), `poly` (straight-sided rounds: shape, solid, granny, corner-loop arches, join edge).
- `resolve()` auto-fits every parameter the user has not pinned.
- A design number is only a random seed. In order it picks a centre, one to three layers, and how the corners and edge are made.

### What a design must pass to be offered

1. Every round's flatness verdict is OK.
2. Repeat counts divide evenly into the shape, and the points are evenly spaced.
3. For straight-sided shapes: the last shaping round's stitch tops sit on the outline (within 0.4 of a stitch) and the corner gap is under 6 to 8%. Shaping rounds are added automatically, up to four, to get there.
4. No loose pieces: every drawn mark must be within 0.7 of a stitch width of the connected body.
5. No chain loop longer than 8 chains.
6. No stitch drawn more than about 1.5 times its real length.
7. Between 4 and 14 rounds for straight-sided shapes.

The results for all 63,000 numbers are stored in the page as a pre-filter, and each design is checked again live when it is shown or generated.

### Counts after the last tightening

| Shape | Numbers that pass, of 9,000 | Named designs that pass |
| --- | --- | --- |
| Flower | 4,700 | 19 |
| Round | 2,614 | 30 |
| Square | 539 | 3 (Granny, Solid, Daisy) |
| Hexagon | 442 | 6 |
| Octagon | 359 | 4 |
| Triangle | 304 | 2 |
| Pentagon | 65 | 4 |

Lower-symmetry designs exist for rounds (516) and flowers (243) only.

---

## 6. Where the review stands

The user asked for a full self-check of the Motif and Mosaic Builder: render each design, check every function, read the code once more. **This was started and not finished.**

### Done

- Rendered 12 passing squares at full size. All are real squares with closed corners.
- Earlier, at full size: 6 other squares, 4 hexagons, and the named squares.
- Scripted run through steps 1 to 3, the gallery, the mirror-line generator, the two-halves generator, the suggestions panel and the dark switch, with no script errors.
- Contrast audit passes on every tab.

### Seen and not yet fixed

- **Thin edge designs.** A few small squares end in a sparse round of single crochet with two-chain corners. They pass the checks but look weak (for example square №8881, and the named Daisy square).
- **Rounded corners.** Designs that end on a shaping round with no join edge have slightly splayed corners (for example square №8141).
- **Mirror lines.** The test is strict at stitch level, so most visibly symmetric designs report "no mirror line".

### Not yet checked

- Triangles, pentagons, octagons, rounds and flowers at full size after the last tightening.
- Every layout in step 3 with the shapes it needs (hexagon field, octagon and square, hexagon and triangle, circles).
- The written pattern text against the drawing, round by round.
- Saved projects from older versions loading into the new step 2 and step 3.
- Print layout. Narrow phone widths.
- Whether the stored pass list still matches when the flat-circle number is changed from 12.

### Code problems known

- `generate()` has an old fallback path, used when the flat-circle number is not 12, that does not run the full checks.
- "Open this number" opens any number, including ones that fail, without saying why they fail.
- Suggestions in step 2 draw only on named designs, which are now few for straight-sided shapes.
- The two-halves motif matches halves by size and round heights only. The seam is not checked.
- Fillers in layouts are plain single crochet rows. Join text is generic, not rewritten per piece.

### Proposed next steps, in order

1. Add a visible "why this motif fails" line and draw loose pieces in red, for any motif including hand-edited ones.
2. Finish the full-size review for the five unchecked shapes and fix what it shows.
3. Reject thin edge designs with a rule on the final round.
4. Render every step 3 layout with real motifs.
5. Then move to the gauge rescuer.

---

## 7. Learnings

- **Thumbnails hide faults.** Several sets were approved from small pictures and were wrong at full size. Review at 500 pixels or more per design.
- **A check that was not written does not exist.** Each round of user complaints matched a missing check: uneven counts, stretched stitches, unreached corners, loose chains. Write the check, then show the count that fails.
- **Do not show unchecked output.** The gallery once showed every raw number. Only checked designs should ever be shown.
- **Do not claim a shape the stitches do not make.** The tool used to draw an ideal outline and report its size. It now measures.
- **Forcing asymmetry into a polygon fails.** An off-count centre never completed its corners. Lower symmetry only works for rounds and flowers with this engine.
- **Restate before rebuilding.** Steps 2 and 3 were built twice because the intent was assumed.
- **Fewer true designs beat many wrong ones.** The square list went from 2,441 to 539 and is better for it.
- **Nothing has been crocheted.** Every design is checked by geometry only.

---

## 8. How the tools are built

- Each tool is one self-contained HTML file: inline CSS and JavaScript, no outside libraries.
- Colours follow DSGN: signal orange `#FF4F1F`, ink `#141414`, white page. Fonts Geist Mono and Jura where available.
- The light theme was applied by a colour map over the old dark palette plus one appended style block. Dark view is a full-page invert filter, so its colours are approximate.
- Checks used on every publish: syntax check of the script, a scripted browser run with no page errors, and a contrast audit of every button, dropdown and summary on every tab.
- The pass list for the motif tool takes about 20 minutes to recompute for all shapes. It must be recomputed whenever the generator or the checks change.

---

## 9. Sources used in the Motif and Mosaic Builder

### Method

- CrochetPop, flat circle tool: https://learn.crochetpop.app/tools/flat-circle
- Yarnspirations, how to square a crochet circle: https://www.yarnspirations.com/blogs/how-to/how-to-square-crochet-circle
- Lullaby Lodge, turning circles into granny squares: https://www.lullabylodge.com/2019/05/how-to-turn-your-circles-into-granny.html
- Make & Do Crew, basic crochet hexagon: https://makeanddocrew.com/basic-crochet-hexagon-pattern/
- ReveDreams, single crochet shaping, polygons: https://www.revedreams.com/crochet/yarncrochet/single-crochet-shaping-3-polygons/
- Patchwork Posse, granny triangle: https://www.patchworkposse.com/crochet-granny-triangle/
- Joy of Motion, African flower hexagon: https://joyofmotioncrochet.com/crochet-african-flower-hexagon/
- Janel Was Here, openwork octagon square: https://www.janelwashere.com/crochet-openwork-octagon-square-motif/
- Yarnspirations, guide to granny squares: https://www.yarnspirations.com/en-ca/blogs/how-to/guide-to-granny-crochet-squares-circles-hearts-stripes-and-more

### Joins

- I Like Crochet, join-as-you-go: https://www.ilikecrochet.com/daily/crochet-techniques/basic-techniques/join-as-you-go-method-to-join-crochet-motifs/
- Edie Eckman, flat join: https://www.edieeckman.com/2019/08/15/join-as-you-go-crochet-flat-join/
- Cypress Textiles, flat braid join: https://cypresstextiles.net/2013/04/19/flat-braid-join/
- Simple and Sensational, joining motif corners: https://simpleandsensational.com/2015/12/28/joining-granny-square-or-motif-corners/
- Yarnspirations, join-as-you-go guide: https://www.yarnspirations.com/en-row/blogs/how-to/the-ultimate-guide-to-join-as-you-go-crochet
- Edie Eckman, Connect the Shapes Crochet Motifs (book): https://www.goodreads.com/book/show/15777838-connect-the-shapes-crochet-motifs

### Layouts

- Knit-a-Square, Diamond in a Square: https://knit-a-square.com/free-crochet-pattern-diamond-in-a-square/
- Kim Guzman, Octagon Lace Throw: https://makeitcrochet.com/octagon-lace-throw-free-crochet-pattern/
- Divine Debris, Florence hexagon blanket: http://divinedebris.com/free-florence-hexagon-blanket-crochet-pattern-by-divine-debris/
- Sara Palacios, JOY hexagon and triangle blanket (layout not yet checked against the pattern): https://www.ravelry.com/patterns/library/joy-hexagon-and-triangle-blanket
- Cypress Textiles, Heart Mandala octagon to square: https://cypresstextiles.net/2014/08/15/heart-mandala-octagon-to-square/
- Smart-Knit-Crocheting, crochet motifs: https://www.smart-knit-crocheting.com/crochet-motifs.html

### Published patterns that generated designs are matched against

A match means the same sequence of round types. Counts are recalculated, so each is a relative, not a copy. These were matched from pattern text in search results; the pattern pages were not each read in full.

- 1 Dog Woof, 5 petal crochet flower: https://www.1dogwoof.com/2013/01/5-petal-crochet-flower.html
- Priscilla Irish Crochet Book, the roses: https://www.antiquepatternlibrary.org/pub/PDF/6-JA034PrisIrish1.pdf
- Daisy Farm Crafts, crochet daisy flower motif: https://daisyfarmcrafts.com/crocheted-daisy-flower-motif/
- Annie Design Crochet, how to crochet a daisy flower: https://www.anniedesigncrochet.com/how-to-crochet-a-daisy-flower-free-easy-pattern/
- Repeat Crafter Me, cherry blossom flower: https://www.repeatcrafterme.com/?p=257
- Whistle and Ivy, crochet daisy: https://www.whistleandivy.com/?p=7793
- Daisy Cottage Designs, daisy crochet flower: https://daisycottagedesigns.net/easycrochetflowerpattern/
- Annie Design Crochet, blooming crochet flowers: https://www.anniedesigncrochet.com/2018/12/30/blooming-crochet-flowers-free-crochet-pattern/
- Crochet Leaf, five petal flower: https://www.ravelry.com/patterns/library/five-petal-flower-10
- Sarah Maker, sunburst granny square: https://sarahmaker.com/crochet-sunburst-granny-square/
- Hooked by Robin, puff flower circle in a square: https://hookedbyrobin.com/blog/2019/09/crochet-puff-flower-circle-in-square.html
- Annie Design Crochet, flower granny square with popcorns: https://www.anniedesigncrochet.com/how-to-crochet-a-flower-granny-square-free-pattern/
- Craftorator, vintage wheel square: https://www.craftorator.com/11783-crochet-vintage-wheel-square.html
- Naztazia, daisy granny square: https://www.ravelry.com/patterns/library/daisy-granny-square-14

Sources for the other 19 tools are listed inside each tool, under "Method and sources".

---

## 10. Questions still open with the user

1. Should layout fillers be matching part-motifs instead of plain single crochet rows?
2. Should the last round of each piece be rewritten with its joins, piece by piece?
3. Is free placement (Irish crochet style, with a mesh ground) wanted, or more tilings?
4. Should the edging tool be fixed so it stops dropping rounds above an incompatible change?
5. For "mix two halves": is a checked seam needed before this is useful, or is the visual mix enough for now?
6. Should thin edge designs be removed, or kept and labelled?

---

## 11. How to resume in a new chat

1. Attach this file and `textile-tools-light-dark.zip`.
2. Say which to do first: finish the Motif and Mosaic Builder review (section 6), or start the gauge rescuer.
3. The tools republish at the links in section 3. The new chat will need to list the artifacts to find them again.