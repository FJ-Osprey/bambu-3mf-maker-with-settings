# 10. Solved mechanisms: reuse these before inventing a joint

Back to the [entry point](../DESIGN-FOR-PRINT.md). Every mechanism here was designed for a real build on this printer,
went round the print-fit-revise loop, and has its numbers written down. **Before designing a latch, lid, seam,
mount, coupling or hinge, look here first.** If one fits, start from its numbers and its failed versions, not from a
blank page; if you adapt one, scale the numbers that depend on size and keep the ones that came from the printer (gaps,
ramps, wall counts). If you solve a new one, add an entry in the same session.

Each entry says when to use it, the motion as the hands do it, the numbers, what failed on the way and why, and its
status:
- **worked in the hand**: printed and operated by a builder, result reported;
- **printed, not yet proven**: printed, but the result that matters has not been reported;
- **designed and checked**: modelled with geometry checks, not yet printed.

The long-form reasoning and the sources are in the section each entry links to.

| Mechanism | Use it for | Status |
|---|---|---|
| [Twist-lock seam for a two-half shell](#twist-lock-seam-for-a-two-half-shell) | closing a round or cylindrical shell from the inside, no hardware, opened now and then | worked in the hand (final lengths not yet printed) |
| [Printed hub on a micro-servo spline](#printed-hub-on-a-micro-servo-spline) | driving a printed arm, jaw or paddle from an SG90/MG90S | printed, not yet proven |
| [Side-entry micro-servo mount](#side-entry-micro-servo-mount) | holding a micro servo in a printed block when its lead leaves the end face | designed and checked |
| [Crush-rib socket](#crush-rib-socket) | pressing a printed part into a printed bore that has to stay put without glue | plug version seats flush but did not hold alone; lip version not reported |
| [Ear-and-post second mount inside a shell](#ear-and-post-second-mount-inside-a-shell) | anchoring a part already located by a hole, with no fastener showing outside | designed and checked |
| [Preloaded snap pin that turns](#preloaded-snap-pin-that-turns) | a limb or knob that pushes in once, stays in and turns stiffly | worked in the hand as test pieces (full parts and long-term hold not reported) |
| [Lay-in cable notch at a seam](#lay-in-cable-notch-at-a-seam) | letting cables with fat plugs leave a shell that closes by twisting | designed and checked |
| [Fold-out plate on a friction hinge](#fold-out-plate-on-a-friction-hinge) | a printed plate fixed to an existing hinge leaf (a stand, a flap) | designed and checked |

## Twist-lock seam for a two-half shell

**Use it when** two halves of a shell must close with nothing outside to grab (no screws, no clips showing), be
opened again for service, and stay shut when lifted by either half. Section 5 has the whole story; this is the
recipe.

**Motion**: hold the halves with the alignment ticks lined up at "entry", push them together (the rims locate), turn
about 12° (18 mm along the seam on a 170 mm ball) in the marked direction: a soft bump as each lug pushes a spring
finger aside, then a hard stop. Ticks line up at "locked". Reverse to open, same force. Pulling without turning does
nothing.

**Parts**, at each of three sites (one half carries the lug, the other the box, post and detent):
- **Lug**: a plain bar under the lip, 12 mm long along the seam, 2.0 mm thick along the shell's axis, about 2.2 mm
  deep radially, inside a 3 mm rim band.
- **Box** that the lug turns into, closed on every side but its mouth: a floor under the lug (floor top 0.1 mm below
  the lug at the nominal seat), a web 0.5 mm inside the lug's inner face, a roof 1.4 mm thick bridged out into the
  wall, and the post closing the far end. **Slot height = lug thickness + 1.0 mm** (3.0 for a 2.0 lug). The floor is
  what holds (pull the halves apart and the lugs land on it); the rims set the depth; the roof only closes the box, so
  nothing depends on how deep the rims really seat. Box 11.1 mm long, so 11 of the lug's 12 mm are inside when
  locked. Rooted to the wall along its whole length, not hung off a post.
- **Mouth**: a staircase ramp, floor 0.4 mm lower and roof 0.4 mm higher at the entry, stepping back over 1.2 mm in
  0.1 mm steps. Not a 0.3 mm step: at 90° that is a wall.
- **Post**: the stop, 6 mm long, bonded to the wall over a long height (not just above a chamfer).
- **Detent**: a cantilever along the seam bending radially, 1.68 mm thick (four 0.42 mm walls, no gap fill) × 8 mm
  tall, about 20 mm free, a barb with 0.6 mm engagement and 30° ramps both ways along the turn, 1.0 mm of twist play
  between the locked lug and the barb. Strain about 0.4 %, about 2.7 N tangential per site, about 0.7 N·m for three, 8 N
  at the equator of a 170 mm ball, the same to lock and unlock. Relaxed when locked (PLA creeps; section 5). Its tip
  stays 1.2 mm or more from the box mouth so the two print as separate pieces.
- **Sites at 0°, 120° and 250°**, not 240°: three equal sites let the half lock turned by a third.
- **Ticks**: one on the box half, two on the lug half (entry and locked), 0.8 mm proud, on the outside where the builder
  looks while assembling.
- Clearances: 0.45 mm radial under the lip for anything on the box half; 0.35 mm radial in the rim joint.
- Everything prints without support in both halves standing on their rims.

**Failed on the way** (each is a rule in section 5):
1. Push-on snap with three preloaded hooks: passed every check, needed about 47 N to close on a ring that cannot flex,
   resisted no twist, and was not the motion the builder pictured. Agree the motion first.
2. Twist-lock with an open channel whose floor was set from the model's seat depth (never measured): the lug stopped
   at the channel's mouth.
3. Closed box with a slot 0.3 mm over the lug and a 0.3 mm step as a lead-in: jammed at the mouth; the lug only fitted
   for seat depths in a 0.3 mm window. Give the part a millimetre, not tenths, when its position rides on an
   unmeasured number.
4. Box with the numbers above but 7 mm long for an 8 mm lug: the lug went in to the stop with nothing in its way,
   but most of it stuck out of the mouth. The final version lengthens both by 4 mm.

**Test before the halves**: two full-hoop coupons (a 12 mm band of each rim with every site, about an hour and 15-22 g
each). A one-site arc proves nothing: it pivots and flexes where the ring can't.

## Printed hub on a micro-servo spline

**Use it when** a printed arm, jaw or paddle must be driven by an SG90/MG90S and a stock horn won't fit. Full numbers
and the strength estimate: section 4.

Hub 16 mm across, 6 mm thick; a blind round pocket (4.6 mm modelled, picked from a 4.5 / 4.6 / 4.7 coupon printed in
the same orientation) pressed onto the spline so the teeth broach it; the pocket shallower than the spline so the
floor seats on the spline top; the bag's horn screw through a 2.2 mm hole in a 2.5 mm floor into the shaft, snug not
cranked. The teeth carry the torque, the screw only stops it working off. Measure the spline height first: one
servo's was 4.8 mm against the usual 4 mm. A bare press fit with no screw, and a printed 21-tooth socket, are the
versions not to use.

## Side-entry micro-servo mount

**Use it when** a micro servo sits in a printed block on its tabs and its lead leaves the middle of the end face (the
usual MG90S clone). Section 4 has the dimensions.

Leave one side wall off; the case slides in sideways over the tab ledge until it meets the far wall, with the lead
bent flat against the case end into a groove in the end wall's inner face below the pilot (about 3.5 deep × 7 wide,
45° roof, open to the entry side and out through the bottom). Pocket 0.4 mm a side; pilots for the bag's tab screws
(1.6-1.7 mm modelled for about 1.9 mm screws); the two tab screws stop it sliding back out. **Failed on the way**: a
top-entry pocket with a floor notch (the plug had to be threaded blind) and a slot down from the ledge (it either cut
the pilot or missed the lead). Model the lead as a ribbon and sweep it along the insertion path.

## Crush-rib socket

**Use it when** a printed lip (spigot) goes into a printed bore to locate two parts, must not rattle, and must push
home by hand whatever the print error. Here gravity held the parts together, so the joint only locates; for a joint
that must also hold against a pull, add a form feature (section 5). Section 1 (press fits).

An 8 mm lip, 2 mm wall, 0.4 mm radial clearance to the bore, so the lip itself never touches; twelve thin vertical ribs
on the lip's outer face (1.6 mm wide at the base, 0.6 at the tip) reaching 0.05 mm past the bore's modelled radius,
stopping short of the bore's first-layer flare, with a 0.8 mm chamfer on the lip's top as a lead-in. The ribs squash,
the wall doesn't; too tight, shave the ribs with a knife. Guides suggest ribs about 0.2 mm proud; this used 0.05
because printed holes already come out small (section 1). Report the fit (won't go / push / slides) when printed.

**Plug version (printed, did not hold without glue, 2026-10-31).** A plug pressed into an oval hole through a curved shell wall, where glue was
the alternative. The pin body sits 0.35 mm clear of the hole and never touches. Eight ribs (1.6 mm wide at the base, 0.6 at the tip,
0.8 mm lead-in, stopping 0.6 mm short of the face) do all the gripping. The flange behind the wall copies the wall's curve, so
seated means flush. Three plugs at rib gaps +0.15, +0.05 and -0.05 mm from the modelled hole, marked with 1, 2 and 3 notches through
the flange's rim (section 1, coupons). The -0.05 plug, 3 notches, fit best on the real shell, but a thumb bump pushed it out, so it was glued. Seating flush worked; retention
did not. It is the tightest size tried; tighter ones are modelled, not printed. If the part can be merged with something located
(section 0 of the entry point, "Don't have two parts"), do that: the next version of this design would put the eye on the bracket
that already seats behind the wall, with a little preload pushing it forward so tolerances can't leave it hanging back.

Failed version: a plain plug with a flat flange and no ribs stood proud of the sphere and needed glue. A flat flange on a curved
wall touches at one point, and in the model it would have seated flush, so the plug probably never went all the way in (not
measured).

## Keyed square peg with crush ribs (a part that lifts off and goes back one way only)

**Status: printed as test pieces at three rib sizes (2026-11-22). Rib interference 0.00 mm was a bit loose, 0.10 went
in well and then could not be pulled out, and 0.05 (printed as a slice cut from the real part) pushes on, seats and
is the size to use. The usable window is under 0.1 mm wide, so print the slice before the whole part. Not yet tried:
many on/off cycles, or the joint after painting (keep paint off the peg and out of the socket).**

**Use it when** one printed part sits on another under gravity, must come off by hand (swappable heads, lids, caps),
must not wobble, and must go on facing one way. It is the crush-rib socket above with a square peg and a key.

**Motion:** push straight down onto the peg, cut corner to cut corner; pull straight up.

A 7 mm square peg 8 mm tall, one corner chamfered 1.4 mm; a 7.8 mm square socket 9.2 mm deep with that corner left
solid, so the three wrong ways collide (checked with a boolean: 0 overlap the right way). The peg body is 0.4 mm clear
per side and never touches. Eight ribs, two per face (1.6 mm wide at the root, 0.6 at the tip, stopping 0.6 mm short
of the tip), do the gripping; 0.8 mm lead-in on the peg tip, 0.4 on the socket mouth. The peg prints tip up on its
part; the socket prints mouth down on the bed. The part lands on **one named seat**: a square ring round the peg
(12 mm outside, 9 inside); everything else under it sits 0.7 mm lower, so a first-layer bump can't hold it up. End the
socket in a 45 degree pyramid so no support grows into it (section 1, LEGO entry).

Rib reach past the socket wall, four pegs into one 12 mm socket block (2.1 mm wall), PLA, 0.2 mm layers:
**0.00 = a bit loose; +0.10 = went in well and could not be pulled out again; +0.20 and +0.30 not needed.** So the
window for "holds and still comes off" is narrower than 0.1 mm: sweep in 0.03 to 0.05 steps round +0.05, and make the
test peg's base big enough to grip, or the "can't get it out" result is partly a handle problem. A stuck peg also
uses up the only socket block: print two.

Failed on the way: a peg with no key fitted four ways; a flat-roofed socket filled with support.

## Ear-and-post second mount inside a shell

**Use it when** a part inside a shell is located by a plug in a hole, nothing may show on the outside, and glue alone
would be peeled. Section 5 has the reasoning.

**Motion**: the part goes in along its insertion axis, the plug seats, a thin ear lands beside a post grown from the wall,
two screws go in along the same axis from the open side.

Ear 3 mm thick, on a face that puts it on the bed so it needs no support; holes 2.6 mm for about 1.9 mm screws, no
counterbore (the first version had a 5 mm one, and the screw head turned out to be 5 mm: a head cannot sink into a bore its own
size that prints a few tenths small, it wedges at the mouth; measure the head first, and give a counterbore at least 0.6 mm
over it, or leave it out when the pilot is deep enough for the bag's screw). Post a plain prism along the insertion axis, 14 × 16 mm, its face in the same plane as the ear's
(no gap: see below), pilots 1.7 mm and 9 mm deep. With a rim-down shell the post's face points at the bed and hangs on tree supports (a
20-minute slicer penalty on a 9-hour half; confirm supports reach the whole face in the gcode). Scrape the face, clear
the pilots with a screw. Check by intersecting the screws with the piloted part, not the solid post; a screw test on
the solid post passes with the pilots missing.

**No nominal gap between ear and post.** The first version left 0.3 mm "so the post can't unseat the plug", to be closed
by the screws. A 3 mm ear a few millimetres from its root is about 2500 N/mm, so screws never bend it: they turn the whole
part about the top edge of its other seat. Probing the solids with that pivot (the seat's top, not the plug's centre)
gave 1.7 degrees for 0.3 mm, the seat's far edge lifting 0.7 mm off the wall and the driven part sitting 2 mm deeper.
Nothing collided, but the seat the design relies on was no longer touching. Two seats on one part that both fix the
same freedom must be modelled to land together; the one that prints long (a face on supports) is scraped to fit, and a
slit left after scraping is filled, never pulled shut. General rule: a clearance that screws are expected to close must
be closed by something compliant, or it moves the part off its other datum. A headless slice of the final file showed
support interface up to one layer under the face and the face's first layer printed as a bridge. **Not yet printed.**

## Fold-out plate on a friction hinge

**Use it when** a printed plate is fixed to an existing metal hinge leaf (a replacement stand or flap), so the hinge's
own friction holds it at any angle.

- Nothing nearer the hinge axis than the knuckle radius plus 0.5 mm.
- Material behind the axis sweeps an arc as the plate opens: bevel the near edge so nothing dips more than about
  0.6 mm into the surface beneath, checked through the full opening angle (125° in the worked case).
- **Preload**: model the plate tilted about 1.5° toward the closed position, so its tip lands first and the plate
  flexes flat when shut; it then holds itself closed. Undo the tilt for the print file so the top face lies flat on
  the bed.
- Fix to the leaf with keys into existing features and a 0.2 mm recess for epoxy (section 6); a glued plate must
  locate on a printed feature, never "where it lands".
- When there are no calipers, print a fit coupon of the leaf's width at three sizes (e.g. 13.0 / 13.4 / 13.8) before
  the part.

## Lay-in cable notch at a seam

**Use it when** cables leave a two-half shell and a plug may be too big for any hole you want to leave. Cables are laid in, so the
opening is sized for the cable, not the plug.

**Update (2026-10-31): put the exit on the side away from the viewer.** A ball head on a ring gets tilted in use, and tilting rolls the
bottom forward: on a 170 mm ball resting on a 107 mm ring, an exit 18 mm forward of the bottom pole showed at about 27° of tilt. Moved to the
back half with its near edge 25 mm behind the seam, a closed slot stays hidden to about 57° (model only, not printed). Check visibility at the
tilts the part will really be used at, not only level. The price: the lead now passes through the half that comes off, so a closed slot
tethers it, and a lay-in notch doesn't, which is another reason to prefer the notch. A closing check also caught that a half cannot be
fitted while its partner sits fully down in the ring: its lower edge overlaps the ring until about 4 mm up. Sweep the closing motion where the builder
will really do it, on the stand.


**Motion**: with one half off, lay the cables in the notch, press them clear of the seam, close the other half.

**Numbers** (170 mm twist-lock shell, not printed yet): a notch open to the rim in **one half only**, through the wall and the lip. Width
is the cables side by side plus 3 mm, depth is the thickest cable plus about 1.8 mm, then a 45-degree gable so the wall prints without a
flat roof. Half a hole in each half would close to twice the size needed.

**Failed versions**: a round hole half in each part could not line up at insertion on a twist seam, because the halves meet about 18 mm
from locked. A closed slot in one half fits only what can be threaded through it. Sized with 1 mm of slack and the cable faces 0.2 mm
from the seam, the closed half sat 0.15 mm into the cables and slid along them on the twist: a review found it, because the check had
swept the other half only away from the cables. Check the seated position, past nominal, on the side the part can actually go.

**Watch**: the lip is gone at the notch, so put it near a latch or test it on a hoop with the notch cut. The ring the part prints on is
now open at two ends: keep the brim and watch those ends. Trace the cable's whole route: a notch that exits above something tall has
nowhere to go.

**The same idea on a stand**: an arch open at the bottom edge of a part lowered onto a base is a lay-in slot too. Cables rest on the
base's rim and the part comes down over them.

## Preloaded snap pin that turns

**Use it when** a part must push in, stay in and turn with some friction, with no loose hardware. Treat it as one-way
if the space behind the wall is closed.

**Motion**: push straight in until the lips spread behind the wall; then turn.

**Numbers** (PLA, chosen by hand from a sweep):
- Hole 6.8 mm drawn, wall 8.0 from face to catch face, lying horizontal, with a flat clipped 45 degree roof.
- Two prongs, 1.6 thick, 5.2 wide, 16 long, rooted 7.5 deep in a pocket in the moving part; slot 3.1, round end.
- Each prong's outer face is an arc of radius 3.45 (the 7.0 hole less 0.05) shifted outward, so closed it matches the hole.
  Along the neck it is shifted in 0.3 (clear of the hole). At the wall's back edge it is shifted out 0.6: that is the
  preload. The lip is 0.8 further out, starts 0.2 past the wall, is hooked back 15 degrees, with a 35 degree entry ramp.
- The inner faces ease away toward the tips by 0.5, or the tips meet before the lips clear.
- Unslotted locating ring on the moving part: 12.0 across, 1.5 tall, in a counterbore 0.07 per side larger. Face gap 0.2.
- Calculated: 1.7 % strain going in, 0.7 % at rest, about 1.7 N push per prong (assumed modulus 3000 MPa).
- Looser pair that also held: hole 7.0, preload 0.4, ring 0.15 per side, margin 0.3.

**Printing**: pin horizontal, slot standing, so the prongs bend in the layer plane; prongs flat top and bottom, tree
supports from the plate only. Give the pocket a 45 degree peaked roof (a round one grew a support post between the
prongs) and a flat floor 0.6 below the prongs. Look at the sliced layers inside the pocket.

**Failed first**: a pin that filled its hole along its whole length, twice (section 5): the hole pinched the prongs near
the root and levered the lips in.
