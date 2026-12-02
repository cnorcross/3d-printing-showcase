---
title: Snake Proof Grommet
subtitle: A lockable, adjustable cord pass-through that keeps a hatchling corn snake inside its terrarium.
date: 2026-12-02
status: Printed
tags: [functional, reptile-keeping, openscad, parametric]

cover: /assets/images/snake-proof-grommet/render-assembled.png
cover_alt: OpenSCAD render of the assembled grommet from outside the terrarium, with two sliding blades closed around a black cord and two knurled locking knobs
cover_caption: Assembled, seen from outside the terrarium, with the blades set for an 8 mm cord. Render from the OpenSCAD model.

# The spec sheet in the sidebar shows only the fields that are filled in.
specs:
  printer: Anycubic Kobra X
  material: PETG
  layer_height: 0.2 mm
  walls: "4"
  infill: 25–30%
  supports: None
  designed_in: OpenSCAD
  printed_parts: "7"
  hardware: 2× M3×30 screws, 2× M3 nuts
  fits: 50 mm hole, 6.3 mm wall
  cord_range: 0–22 mm
  # nozzle: ""
  # print_time: ""

# Downloads shown under the spec sheet. Drop the files in assets/files/ and uncomment:
#   - name: snake_proof_grommet.scad
#     url: /assets/files/snake_proof_grommet.scad
#   - name: grommet_demo_stand.scad
#     url: /assets/files/grommet_demo_stand.scad
#   - name: STLs (zip)
#     url: /assets/files/snake_proof_grommet_stls.zip
files: []

# Photos of the real print go here, e.g.:
#   - src: /assets/images/snake-proof-grommet/installed.jpg
#     caption: Installed on the terrarium
gallery: []
---

Our young corn snake kept squeezing out through the stock rubber grommet on
its terrarium, so I designed and printed a replacement in OpenSCAD. It's
lockable and adjustable: it closes down snugly around a cord and can't be
pushed open from the inside.

<!-- EDIT ME: Add the snake's name, or the story of finding it out of its
     enclosure, if you'd like a more personal opening. -->

## The problem

The enclosure is a front-opening PVC terrarium with ¼-inch (6.3 mm) walls.
Cords for heating and sensors pass through a 50 mm hole fitted with a slit
rubber grommet. The slits flex open easily, and a hatchling corn snake is thin
enough to push straight through them.

I wanted a replacement that lets cords through but leaves no gap a small snake
can use, and that the snake can't push open from the inside.

## Design goals

- **Adjustable opening.** It closes down snugly around one cord or a small
  bundle, and closes fully when no cord is fitted.
- **Lock on the outside.** Everything that adjusts or unlocks is out of the
  snake's reach, and pushing from inside can't open it.
- **No path around the mechanism.** The opening has to be the only way
  through.
- **Plugs still fit through.** I should be able to open the full bore to pass
  a plug without removing the grommet.
- **Easy to print.** It has to print on an Anycubic Kobra X with no supports
  and very little hardware.
- **Fully parametric.** The hole size, wall thickness and tolerances can be
  changed in OpenSCAD for other enclosures.

## How it works

The opening is a square "diamond" formed by two sliding blades with V-notches,
the same idea as the two-blade aperture in old cameras. Two knobs on the
outside clamp the blades wherever you set them. The cord passes through the
gap between the two blades' notches. That gap is the diamond, and nothing else
connects the inside to the outside.

<figure>
  <img src="{{ '/assets/images/snake-proof-grommet/side-section.png' | relative_url }}" alt="Side-section diagram showing the stack of parts from inside to outside: sleeve, terrarium wall, housing, blade A, blade B, cover with boss, and two knobs, with the cord passing through the middle">
  <figcaption>Side section, not to scale. Everything that adjusts or locks sits outside the wall.</figcaption>
</figure>

There are seven printed parts:

- **Sleeve** (inside the terrarium): a smooth, chamfered 64 mm flange with a
  threaded tube that passes through the wall. Scallops around the rim let you
  tighten it by hand.
- **Housing** (outside face): screws onto the sleeve and clamps the wall
  between them. Its top has a track for the blades, open at both ends.
- **Two blades:** identical flat plates, printed twice. One rides in the lower
  layer from the right. The other is turned 180° and rides in the upper layer
  from the left. Their notches overlap to form the diamond.
- **Cover:** presses both blades down. A boss under one end fills the upper
  layer beside the lower blade, and a raised block in the housing floor fills
  the lower layer at the other end. Together they seal the track, so the
  diamond is the only way through. They also act as hard stops when the
  blades fully close.
- **Two knobs:** M3 thumb screws on diagonal corners, one per blade. Loosen,
  slide the blade to touch the cord, tighten.

**Why a diamond?** A round cord sits snugly in a square opening, so the corner
gaps are only about a fifth of the cord's diameter. Because the blades slide
sideways and are clamped from outside, pushing on them from inside can't move
them. Pulling both blades out leaves the full 40 mm bore free for passing a
plug.

**Why not an iris?** I considered one, but FDM iris blades are thin and
flexible, have many pins and tolerances to get right, and the overlapping
leaves could be pushed apart.

A scale engraved on each blade reads cord diameter in millimetres at the edge
of the cover. Set both blades to the same number and the diamond is centred.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/images/snake-proof-grommet/render-exploded.png' | relative_url }}" alt="Exploded render showing, from bottom to top, the green threaded sleeve, blue housing, orange and yellow blades, light blue cover, and two knobs on long screws">
    <figcaption>Exploded: sleeve, housing, two blades, cover, knobs.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/snake-proof-grommet/render-cutaway.png' | relative_url }}" alt="Cutaway render through the grommet showing the threaded sleeve inside the housing, the two blade layers, and the cover">
    <figcaption>Cutaway through the threads, blade layers and seals.</figcaption>
  </figure>
</div>

## Key dimensions and tolerances

These are the final defaults in the file. Every one is a Customizer parameter
or is derived from one.

| Feature | Value | Notes |
|---|---|---|
| Wall hole / wall thickness | 50 mm / 6.3 mm | ¼-inch PVC panel |
| Sleeve thread | 49.2 mm major, 4 mm pitch, 1.5 mm deep | 45° flanks, 0.5 mm crest; 0.4 mm radial gap to the hole |
| Thread clearance | 0.5 mm radial | About 0.35 mm normal to the flanks |
| Thread engagement | 8 mm | Sleeve stops 0.6 mm short of the housing floor |
| Bore (plug pass-through) | 40.2 mm | 3 mm wall under the thread root |
| Sleeve flange | 64 mm Ø × 3 mm | Chamfered edges, 1.2 mm chamfer into the bore |
| Housing | 60.2 × 71.7 × 18.8 mm | |
| Blades | 67.7 × 49.1 × 2.4 mm | 12 layers at 0.2 mm |
| Opening range | 0 to 22 mm cord | 90° notches; blades overlap 2 mm past centre when closed |
| Blade side clearance | 0.3 mm per side | |
| Blade proud of rails | 0.6 mm | So the cover clamps the blades, not the rails |
| Hard-stop clearance | 0.5 mm | Between a closed blade and the floor block or cover boss |
| Cover | 4 mm thick | |
| Nut slots | Nut + 0.8 mm (width and height) | Flared mouth; started at 0.4 mm |
| Knob head pocket | 6.0 mm Ø, six ribs to 5.5 mm | Light press on an M3 head; started at 5.8 mm with ribs to 4.9 mm |
| Knob | 18 mm Ø × 12 mm | |
| Demo stand | Panel 150 × 150 × 6.3 mm; base 170 × 106 × 14 mm | 0.2 mm slot clearance per side |

## CAD approach

Everything lives in one file, `snake_proof_grommet.scad`. A `part` selector
exports each part already in print orientation, or shows an assembly preview.

- **Customizer groups:** panel, opening, sleeve and thread, blades and fit,
  housing and cover, hardware, and quality. Preview controls set the cord
  size, an exploded view, a cutaway, and whether to show the cover.
- **Derived geometry:** I enter the largest cord diameter and the notch angle.
  The file works out the notch depth, blade width and length, track width,
  housing size, where the stops sit, and where the knob screws and nut slots
  go. It also works out the screw stack from the screw length.
- **Asserts** stop the render with a plain message for combinations that can't
  work, such as a screw too long for the housing, a diamond wider than the
  bore, or blades that don't cover the bore.
- **Threads without a library:** a `polyhedron` sweeps a trapezoidal 45°
  profile along a helix, unioned with a core cylinder and trimmed with
  chamfered ends. The internal thread in the housing is the same rod, enlarged
  by the clearance and subtracted. The 45° flanks print cleanly on a vertical
  axis.
- **Print-first geometry:** a 45° cone takes the housing from the thread down
  to the bore, so nothing overhangs. The nut slots enter from the side. The
  cover exports flipped so its boss faces up.

The core of the thread module:

```openscad
prof = [[r0, -hw], [r_major, -crest/2], [r_major, crest/2], [r0, hw]];
pts  = [for (i = [0:n]) for (p = prof)
          let(a = 360*i/seg, z = pitch*i/seg - pitch)
          [p[0]*cos(a), p[0]*sin(a), p[1] + z]];
// side faces as triangles (a,b,c),(a,c,d); end caps reversed to match
```

### Checking it before printing

I rendered every part as a watertight STL and checked the assembly by slicing
it in Python with trimesh and shapely:

- No part overlaps another with the blades fully closed, at 0 mm, at 8 mm, or
  fully open.
- At every setting, the open area through both blade layers exactly equals
  the diamond's area (2a²).
- The only gaps from the bore to the outside are under 1 mm, so the track is
  sealed.
- The sleeve and housing threads clear each other over a band of rotation,
  which works out to roughly 0.7 to 1 mm of axial play.

## Iterations

The design went through eight rounds. I caught the first four on screen before
printing anything. The last four came from fitting real hardware or from new
requests.

| # | What changed | Why |
|---|---|---|
| 1 | First full model: threaded sleeve, housing, stepped blades, cover, knobs | Starting point |
| 2 | Replaced the stepped blades with flat blades, a fixed floor block and a cover boss | The stepped blades left a 2.4 mm-tall tunnel under one blade that ran out the end of the track |
| 3 | Rebuilt the thread polyhedron: reversed the end caps, split each quad into two triangles | OpenSCAD 2021 rejected the mesh ("not closed", then a CGAL assertion), so the threads silently disappeared |
| 4 | Exported the cover with a 180° rotation instead of a mirror; removed an unneeded notch-tip chamfer | A mirrored cover, flipped over, puts the screw holes on the wrong diagonal |
| 5 | Default screw M3×20 → M3×30; knob 10 → 12 mm tall; nut slots moved down | My only M3 machine screws were 30 mm. The 20 mm ones were self-tapping, and their tip would have pressed on the wall |
| 6 | Nut slot clearance 0.4 → 0.8 mm with a flared mouth; new `nut_test` part; knob screws moved 2 mm inward | The printed nuts didn't fit. Moving the screws also took the housing end wall from 0.9 to 2.8 mm |
| 7 | Knob pocket 5.8 mm with ribs to 4.9 mm → 6.0 mm with ribs to 5.5 mm; chamfered entry; `head_clearance` and `crush_rib` parameters | The screw head wouldn't press in |
| 8 | Added a demo stand: a 150 mm mock wall section in a base, in its own file | For demonstration and photos |

## Problems I hit

**An escape tunnel in the first blade design.** Each blade was originally
thicker at its back end to fill the empty layer. Tracing every setting showed
a 2.4 mm-tall gap under the upper blade that ran out the open end of the
track. Moving the fillers into fixed parts (a floor block and a cover boss)
sealed it for good. It also made the two blades identical, so you print the
same part twice.

**Threads that vanished.** My hand-built helix polyhedron rendered in preview
but was quietly dropped in the final render. The fix was consistent face
winding and explicit triangles.

> **Lesson:** check STLs for watertightness instead of trusting the preview.

**Mirror versus rotate.** Flipping a part for printing with `mirror()` creates
its mirror image, not the same part upside down. For a cover with screw holes
on diagonal corners, that matters. Always use `rotate([180,0,0])`.

**Self-tapping screws.** Self-tapping screws won't thread into a nut, and
driving them into the plastic would wear the thread every time I adjusted a
knob. Since the knob is the lock, I used M3×30 machine screws and nuts, and
changed the design to fit them.

**Tight nut slots.** A 0.4 mm allowance wasn't enough. Horizontal slots print
undersized because the roof of the slot sags slightly. I raised it to 0.8 mm
and added a three-slot test block (0.5, 0.8 and 1.1 mm) so the value can be
tuned in a few minutes. A housing that's already printed can be saved by
heat-setting the nut with a soldering iron.

**A knob pocket that was too tight.** The grip ribs were meant to bite into
the screw head but overlapped it by 0.6 mm. Small printed holes also shrink,
which made it worse. Now the ribs touch the head's nominal 5.5 mm diameter
exactly, and the shrinkage gives a light press. A soldering-iron heat-set also
rescues an existing knob.

## Printing

**Material:** PETG. PLA softens around 55 °C, which is too close to heat lamps
for comfort.

<!-- EDIT ME: Confirm the filament you actually used (brand/colour too, if
     you like) and update `material` in the spec sheet above. -->

**Settings:** 0.2 mm layers, 4 walls, 25–30% infill, no supports. For the demo
stand, 3–4 walls and 15–20% infill.

**Hardware:** 2× M3×30 socket-head cap screws (DIN 912 / ISO 4762) and 2× M3
hex nuts. A drop of CA glue holds each screw head in its knob permanently.

**Test prints first:** `thread_test` (a short threaded ring pair) to check the
thread fit, and `nut_test` to pick the nut slot clearance.

| Part | Qty | Orientation | Notes |
|---|---|---|---|
| Sleeve | 1 | Flange down | Thread prints on a vertical axis |
| Housing | 1 | Wall face down | Track open on top; nut slots bridge about 6 mm |
| Blade | 2 | Flat | Identical parts; scale side up |
| Cover | 1 | Upside down, boss up | |
| Knob | 2 | Base down | Head pocket opens on top |
| Stand panel | 1 | Flat | Contrasting colour for photos |
| Stand base | 1 | Flat | Engraved label |

## Installing it

1. Screw the sleeve in from inside the terrarium.
2. Drop in the blades and put on the cover.
3. Slide each blade until it touches the cord, and match the scale readings so
   the diamond is centred.
4. Tighten the knobs.

For more than one cord, bundle them tightly first. Loose cords leave gaps
between them that the diamond can't close.

## The result

The finished grommet has seven printed parts and four pieces of hardware. It
closes from fully shut up to a 22 mm cord, opens to a 40 mm bore for plugs,
and locks from the outside with two knobs.

<figure>
  <img src="{{ '/assets/images/snake-proof-grommet/render-snake-side.png' | relative_url }}" alt="Render from inside the terrarium showing only the smooth green sleeve flange with the cord passing through its centre">
  <figcaption>The snake's side: just a smooth, chamfered flange with nothing to grip or push open.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/snake-proof-grommet/demo-stand.png' | relative_url }}" alt="Three renders of the grommet mounted on a demo stand: from the front, from the snake side, and with the housing rotated so the blade track runs vertically">
  <figcaption>The demo stand: front, snake side, and with the housing turned so the track runs vertically.</figcaption>
</figure>

<!-- EDIT ME: Before/after photos of the real print and the installed
     grommet go here (or in the `gallery:` list at the top of this file).
     Once it has been in service for a while, add a short note on how it's
     holding up with the snake. -->

### Files

- `snake_proof_grommet.scad`: the parametric model, with sleeve, housing,
  blade, cover, knob, thread test and nut test parts, plus the assembly
  preview.
- `grommet_demo_stand.scad`: the photo stand. It reads the hole size and wall
  thickness from the grommet file.
- STLs for every part, already in print orientation.

<!-- EDIT ME: Once the .scad and STL files are in assets/files/, uncomment
     the `files:` list at the top so they appear as download links. -->
