---
title: Snake Proof Grommet
subtitle: A printed seal for the gap where a cable or pipe passes through a wall, so nothing can slither in after it.
date: 2026-12-02
status: Printed
tags: [functional, outdoor, pest-proofing]

# Swap this for a photo of the real print, e.g. /assets/images/snake-proof-grommet/installed.jpg
cover: /assets/images/snake-proof-grommet/cover.svg
cover_alt: Illustration of an orange printed grommet sealing around a cable where it passes through a wall
cover_caption: Concept illustration. Photos of the real print are coming soon.

# The spec sheet in the sidebar shows only the fields you fill in.
# Add, rename, or remove fields as you like.
specs:
  printer: ""
  material: ""
  nozzle: ""
  layer_height: ""
  infill: ""
  walls: ""
  supports: ""
  print_time: ""
  designed_in: ""

# Downloads / links shown under the spec sheet, e.g.:
#   - name: STL file
#     url: /assets/files/snake-proof-grommet.stl
#   - name: Printables
#     url: https://www.printables.com/model/...
files: []

# Extra photos shown at the end of the post, e.g.:
#   - src: /assets/images/snake-proof-grommet/test-fit.jpg
#     caption: First test fit
gallery: []
---

Every time a line goes through a wall, whether it's a power cable, a water
line, an air conditioner set, or a run of conduit, someone drills a hole
that's bigger than the thing passing through it. The ring of empty space left
over is easy to ignore. To a snake, it's a door.

This grommet closes that door.

<!-- EDIT ME: Add your own backstory here. Where was the gap (shed, coop,
     crawlspace, garage, house)? Did you actually find a snake, or was this
     preventive? A sentence or two of the real story makes the post. -->

## The problem

Snakes are very good at finding small gaps. Wildlife-control guidance
generally recommends sealing anything wider than about **¼ inch (6 mm)**,
because small and young snakes can get through openings that narrow. Gaps
around wall penetrations are a classic entry point. They're usually low,
often hidden behind equipment, and give an animal a sheltered path toward
warmth or food.

The usual fixes all fall short:

- **Expanding foam** fills the gap, but it's messy and hard to remove when the
  line needs servicing. Some animals will chew through it.
- **Caulk alone** doesn't bridge a large gap well and cracks as the line moves.
- **Off-the-shelf grommets** rarely match both the hole size and the line
  diameter at the same time.

Since I can model a part to fit the exact hole and the exact line, a printed
grommet was the obvious answer.

## Design goals

1. **Zero gap.** It should fit snugly around the line and fill the hole in the
   wall, with nothing a snake could push through.
2. **Cover the rough edge.** A flange on the outside hides the ragged cut and
   gives the part a large surface to seal against.
3. **Survive outdoors.** It has to handle sun, heat, rain, and the occasional
   bump without cracking or warping.
4. **Removable.** If the line ever has to come out, the grommet shouldn't have
   to be destroyed to do it.

## Design

The part is two simple features. A **boss** sits inside the hole and fills
the space between the wall and the line. A **flange** sits flat against the
wall surface. The bore through the middle matches the line's diameter, and
the outside of the boss matches the hole.

<!-- EDIT ME: Describe how you actually modeled it.
     - What CAD tool did you use? (also fill in `designed_in` above)
     - Key dimensions: line diameter, hole diameter, flange size, wall thickness
     - Is it one piece or split so it can go around an existing line?
     - How many iterations / test fits did it take?
     A screenshot of the model works well here:
     ![CAD model]({{ site.baseurl }}/assets/images/snake-proof-grommet/cad.png)
-->

Measuring matters more than modeling here. Measure the line and the hole with
calipers in a few places, since neither is perfectly round, and design to the
largest reading. A quick test print of just the bore and boss saves a lot of
filament before you commit to the full part.

## Printing

Material choice matters for an outdoor part. PLA softens in summer heat and
breaks down in direct sun, so it's a poor fit for anything mounted on an
exterior wall. PETG and ASA hold up far better outdoors. ASA has the best UV
resistance of the common filaments.

<!-- EDIT ME: What did you print it in, and with what settings? Fill in the
     `specs:` block at the top of this file and they'll show up in the
     sidebar spec sheet. Mention anything that went wrong or needed tuning:
     warping, supports, bridging over the bore, first-layer issues, etc. -->

## Installation

1. Clean around the hole and knock off any loose material.
2. Slide the grommet over the line and seat the boss in the hole until the
   flange sits flat against the wall.
3. For a weatherproof seal, run a bead of exterior silicone around the flange
   and where the line exits the bore.

<!-- EDIT ME: Adjust these steps to match how yours actually went in. -->

<!-- EDIT ME: Add a "## Results" section once it's been in service. How has
     it held up? How long has it been installed? Anything you'd change in
     version 2? Before/after photos are great here. Add them to the
     `gallery:` list at the top of this file. -->
