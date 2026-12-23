# 2. Materials, print orientation and strength settings

Back to the [entry point](../DESIGN-FOR-PRINT.md). Tags: *settled*, *disputed*, *untested here*.

## Published numbers

"X-Y" is a test bar printed lying flat (pulled along its layers); "Z" is printed standing (pulled across them).

| Source | Tensile | Modulus | Elongation | Flexural | Impact | Heat |
|---|---|---|---|---|---|---|
| Bambu PLA Basic, Bambu's TDS (X-Y / Z) | 35 ± 4 / 31 ± 3 MPa | (bending) 2750 ± 160 MPa | at break 12.2 ± 1.8 / 7.5 % | 76 ± 5 / 59 ± 6 MPa | Charpy unnotched 26.6 / 13.8 kJ/m², notched 7.9 | HDT 57 °C at 0.45 MPa |
| Bambu PETG Basic, Bambu's TDS V3.0 (X-Y / Z) | 32 ± 4 / 28 ± 4 MPa | — | 11.2 / 5.7 % | 65 / 48 MPa | 52.7 / 13.6 kJ/m² | HDT 69 °C at 0.45 MPa, Tg 68 °C |
| Prusament PLA, Prusa's TDS (horizontal / vertical XZ specimens) | yield 51 ± 3 / 59 ± 2 MPa | 2.3 / 2.4 GPa | at yield 2.9 / 3.2 % | 83 / 99 MPa | Charpy 13 / 14 kJ/m² | — |

Sources: Bambu PLA Basic and PETG Basic technical data sheets (PDFs linked from the store pages; PETG read from a
copy, and Bambu has revised that sheet since, so re-check before relying on a PETG figure), Bambu filament guide PDF
(HDT, ABS/ASA), prusament.com PLA TDS 2021-10. Prusament's "vertical XZ" is a specimen standing on its edge, not the
across-layers case.

## Layer lines: the weak direction

- **Across the layers is the weak direction.** Bambu's own sheets put PLA's across-layer tensile at 89 % of in-plane,
  bending 78 %, elongation 60 %, impact about half. Independent tests are harsher: CNC Kitchen's standing hooks held
  55 % of the flat ones in Prusament PLA, 46 % in PETG and 29 % in ASA, and standing tensile bars about half (*settled*
  that it is weaker; *disputed* how much: 50-90 % depending on the test and settings). Design for about 50 % across
  layers when it matters, and expect it to fail suddenly.
- **Orient the part so the load runs along the layers,** never pulling them apart or bending them open (peel). A part
  that splits across its layers can be several times stronger turned on its side; if no single orientation suits every
  load, split the part and join it (Prusa forum; Hubs; Rahix R1.1) (*settled*). Snap arms, hooks and clips lie flat on
  the bed so they bend in the plane of the layers (section 5).
- **Layer height**: up to about half the nozzle (0.2 mm on a 0.4 nozzle) costs little strength; 0.3 mm held about
  half the load between layers in CNC Kitchen's test and 0.4 almost nothing; one study measured about 11 % lost going
  from 0.1 to 0.2 (*disputed* below 0.2, *settled* that thick layers are weak).

## Matching pairs: the same side up

- **Parts seen side by side (a figure's two arms, a pair of handles) should show the same print face.** The bed side and
  the top side have different textures. A symmetric part printed twice and turned round for the other side shows its
  bed side on one and its top side on the other. Make the second one a mirror image, and print both with the visible
  face the same way up. Mirroring in the slicer works too, if the part has no lettering or handed feature. Check that
  any print-only feature (a peaked roof over a pocket) still points up. (2026-12-23, seen on a printed-figure design.)

## Choosing a material for a functional part on an open-frame A1 mini

- **PLA**: stiffest and strongest in short tests (flat hooks: PLA 73 kg, ASA 57, PETG 55; stiffness 3300 vs 2300 vs
  1900 MPa, CNC Kitchen), easy to print, accurate. Brittle: it snaps rather than bends. Creeps the worst of the common
  plastics under a sustained load (one short-term creep study, Strojniški vestnik; *untested here*). Softens from about 55-60 °C (a car in
  the sun, a hot enclosure, near a lamp). Good for: rigid parts, enclosures, anything at room temperature and lightly
  loaded.
- **PETG**: tougher (it bends and yields before it breaks; "never snapped through, just stretched"), takes about twice
  the snap-fit strain of PLA, about 12-15 °C more heat. Weaker across layers on an open printer (Bambu says enclosed
  printing improves it), strings more, and Bambu's PETG HF "must be dried before use". Good for: snap fits, clips,
  hinges, anything warm or knocked about.
- **ASA, ABS, PC, nylon**: Bambu does not recommend them on the A1 mini (open frame: warping, parts detaching, weak
  layers); small low-infill parts at most (Bambu wiki A1 mini FAQ and filament material table) (*settled*). So the
  practical choice on this printer is PLA or PETG (and TPU for flexible parts).
- **Heat, cold, sunlight**: PLA HDT about 54-57 °C, PETG 65-69 °C, ABS about 87, ASA about 100 (Bambu). At 0-10 °C
  PLA is a little more brittle and fits do not change.

## Design numbers for a back-of-envelope check (PLA)

Tensile 30 MPa, shear about 18 MPa (0.6 × tensile), bearing or compressive about 50 MPa, modulus 2.5 GPa, and keep
**sustained** stress under about 5-10 MPa because PLA creeps (a clamped screw loses preload over days; a press fit
relaxes; a latch held bent relaxes). Form holds, friction doesn't: teeth, ledges, screw heads on floors.

## Slicer settings that matter for strength

- **Walls before infill.** More perimeters raise strength more than more infill: hooks with 2 walls held 20 kg, 4 walls
  33 kg, at the same infill (CNC Kitchen) (*settled* direction; the numbers are one lab's). Thin features (snap arms, pins under about 4 mm) end up solid
  walls anyway; give them 3-4 walls.
- **Infill** matters for thick parts: PLA bars bent at 61 MPa with 30 % infill, 91 MPa at 100 % (PETG 49 vs 72; CNC
  Kitchen, "3D prints or wood"). Pattern matters less; gyroid or cubic at 15-30 % is the usual default (*disputed* in
  the details).
- **Hotter prints bond layers better**: standing PLA bars went from 20 MPa at 190 °C to about 40 MPa at 210-230 °C;
  PETG peaked near 230-245 °C (CNC Kitchen, 2020, one filament). Print at the upper half of the filament's range for
  strength, dry filament, and less part cooling helps layer bond (*settled* direction, one lab's numbers).
  Correction (2026-10-29, review): several one-lab results here were tagged settled without that qualifier.
- **Wider lines** (up to about 150 % of the nozzle) bond layers better (CNC Kitchen, 2019).
- **Brick layers** (Bambu Studio/Orca option that staggers walls) gained 10-14 % layer adhesion in one test (CNC
  Kitchen, 2024) (*untested here*).

## Painting printed parts (looked up 2026-11-22; nothing here is tested on our printer yet)

- **PLA takes water-based acrylic paint well, even with no primer.** A paint maker's adhesion tests (Golden Artist
  Colors, cross-cut tape test) found PLA and PETG "by far the easiest" printed plastics to coat, with excellent
  adhesion of thin acrylics on the bare print. Primer is still worth it for an even colour and to show flaws.
- **The usual order:** remove supports, sand only where layer lines matter (220-320 grit, then 400-600; go easy near
  fine detail), wash off dust, spray two thin coats of primer, paint in thin coats, finish with one or two thin coats
  of clear (matte or gloss). Start and end each spray pass off the part. Let it harden for days before handling hard.
- **Filler primer** (a thick spray primer, e.g. Rust-Oleum Filler Primer) hides layer lines but also fills engraved
  lines and small relief. On a part whose detail is fine relief, use ordinary thin primer instead.
- **Solvents:** avoid paints listing acetone, dichloromethane, tetrahydrofuran or ethyl acetate on bare PLA (All3DP).
  Solvent spray cans over a cured primer coat are the common practice; spray thin and test on a scrap print first.
  Keep drying parts away from heat: PLA softens from about 55 °C.
- **Filament colour under paint:** it matters little once primed; the primer colour sets the result (white under
  bright colours, grey as neutral, black under dark schemes). Grey filament or primer shows sanding flaws best.
  White filament needs the fewest coats under light colours; black needs the most.
- **Paint adds thickness: roughly 0.02 to 0.3 mm per surface** for primer plus paint (one finishing guide; sprayed is
  at the thin end). That is as large as a whole press-fit window. **Mask every fit surface** (pegs, sockets, stud
  cavities, snap arms, sliding faces) or leave them bare, and do the fit test on unpainted parts.
- **Shallow impressions for marker or paint-pen colour (a figure's face, a logo; 2026-12-19, not yet printed):** instead
  of a separate coloured insert, cut the shape about 0.5 mm into the surface and fill it with a marker or paint pen;
  the edge of the recess keeps the line clean. Cut the depth from the curved surface, not a flat floor: a flat floor
  is deep at one edge of the shape and shallow at the other. In a CSG library, cut `shape_prism - surface_offset_inward`
  (for a near-round part, the part scaled toward its axis by the depth). **Do not** cut
  `shape_prism ^ (part - part_shifted_by_depth)`: that solid shares the part's own surface, and subtracting it left
  zero-volume shards and a false tunnel (genus 1) on a real mesh. Check one solid, genus unchanged, and the wall left
  behind the recess.
- **A small part in a second colour, printed separately and pegged in (a hat's feather; 2026-12-19, not yet printed):**
  print it lying flat in its own colour and peg it into the main part, instead of tilting the main part for one colour
  change (that still left the root in the wrong colour and printed the main part's joint at an angle). Two traps:
  - **The peg must point the way the whole part slides in.** A peg angled off the part's own line drags the visible
    part sideways as it goes in, so the host needs a groove along that path, which shows. Sweep the whole part back
    along the insertion line and subtract that from the host; check the cut beyond the hole is near zero.
  - **Size clearance in the printable direction only.** Shrinking a flat-printed peg's thickness by 0.05-0.15 mm lifts
    it off the bed by less than a layer. Keep it flush with the part's bed face at full thickness, give the hole the
    thickness gap, and sweep the width. Label the sizes with bumps on a sprue runner; 0.25 mm dimples on a 2 mm peg
    tip don't print.
  - If the hole can't run through without hitting something, add a thin push-out channel from its end to an outside
    face, and check a pin of the planned size passes end to end against the finished mesh.
- **Game-asset meshes: thin parts are often alpha-textured cards.** A feather, leaf or strand of hair in a game model
  is usually a flat rectangle whose shape lives in the texture's alpha. Printing the mesh gives a slab. Trace the
  outline from the alpha (threshold 0.5, mapped through the card's UVs into its plane) and print that.
- **TPU:** the same tests found acrylics adhere poorly to bare TPU and a plastic adhesion primer was needed. Ordinary
  paint also cracks when the part bends. Use a flexible coating (leather paint such as Angelus, or a rubber dip
  coating), in thin coats, and flex a painted test piece before trusting it. Printing TPU in the final colour is the
  safer plan.
- **PETG and PETG-CF:** paint as PETG. Reports disagree: the adhesion tests above found bare PETG easy, while several
  hobby guides call it slick and recommend scuffing (about 220 grit), washing and a plastic primer. Do the prep; it
  costs little. The carbon-fibre fill leaves a matte, slightly rough surface, and nothing found says it hurts
  adhesion; no source tested PETG-CF itself.
- **Paint is not a wear surface.** Acrylic films scuff under handling; a clear coat helps. Edges and anything that
  rubs will show the filament colour, which argues for printing in a colour close to the final one.

## Sources

Painting: Golden Artist Colors "Hand-Painting 3D Prints with Acrylics"; Formlabs "How to Prime and Paint 3D Printed
Parts"; All3DP "Painting PLA"; kapycad painting and priming guide (coat thickness); QIDI flexible armor guide (TPU).

Bambu PLA Basic TDS, PETG Basic TDS V3.0 and filament guide; Prusament PLA TDS; Bambu wiki A1 mini FAQ and filament
material table; CNC Kitchen: "Comparing PLA, PETG & ASA", "What's stronger, 3D prints or wood", "The effect of
extrusion width", "Brick layers", temperature vs strength video; Strojniški vestnik short-term creep study (PLA, ABS,
CPE, PC, nylon); mechanics.ju.se creep chapter; University of Warmia and Mazury layer-height study; Springer review
(10.1007/s00170-023-11270-y); Rahix design guide; Hubs FDM design guide.

## Multicolour parts: one colour per height band

- Colour changes cost time per *layer that holds more than one colour*, not per copy. Design a small multicolour part as a
  flat stepped relief: each colour is one height band, each band's outline lies inside the band below, and small details
  (eyes, a logo) are holes down to a lower colour. Settled (Bambu wiki, "multi-color printing": fewer multicolour layers
  and more copies per plate mean less waste).
- Sliced example (A1 mini, AMS Lite, 2026-12; slicer estimates, not yet printed): a 33 x 54 x 6.2 mm four-colour figure
  keychain in five bands has 4 changes per plate. One copy 27 min and 6.7 g, eleven copies 2 h 4 min and 42.5 g.
- PLA is slightly see-through, yellow most of all: a thin light band over a dark one looks dull. In a single-colour band
  extra thickness costs no changes, so make it thicker (*untested here*: 1.4 mm yellow over blue, 0.8 mm blue over black).
