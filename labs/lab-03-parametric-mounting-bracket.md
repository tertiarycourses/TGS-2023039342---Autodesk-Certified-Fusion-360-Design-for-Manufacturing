# Lab 3 - Model a Parametric Mounting Bracket

In this lab you will create a parametric mounting bracket using extrude, holes, fillets, patterns, and timeline edits.

---

## Step 1 - Create design parameters

1. Create a new design.
2. Save it as `TGS2023039342_Lab03_<initials>`.
3. Add parameters:
   - `base_length = 100 mm`
   - `base_width = 50 mm`
   - `base_thickness = 8 mm`
   - `wall_height = 60 mm`
   - `wall_thickness = 8 mm`
   - `hole_diameter = 8 mm`
   - `fillet_radius = 3 mm`

Checkpoint: all key dimensions are parameter-driven.

---

## Step 2 - Model the base

1. Sketch a center rectangle on the XY plane.
2. Use `base_length` and `base_width`.
3. Extrude to `base_thickness`.
4. Rename the body `Bracket`.

Checkpoint: the base feature appears in the timeline.

---

## Step 3 - Add the vertical wall

1. Start a sketch on the top face of the base.
2. Draw a rectangle along one long edge.
3. Set thickness to `wall_thickness`.
4. Set length equal to `base_length`.
5. Extrude upward to `wall_height`.
6. Join the feature to the base.

Checkpoint: the part forms an L-bracket.

---

## Step 4 - Add mounting holes

1. Use the Hole tool on the base.
2. Create a through hole near one corner.
3. Set diameter to `hole_diameter`.
4. Use a rectangular pattern to create four base holes.
5. Add two holes through the vertical wall.

Checkpoint: holes are feature-based rather than sketch-only cuts.

---

## Step 5 - Add manufacturable fillets

1. Add fillets to external edges using `fillet_radius`.
2. Add smaller internal fillets where appropriate.
3. Avoid overly large fillets that break adjacent features.

Checkpoint: the bracket has softened edges suitable for manufacturing.

---

## Step 6 - Test parametric edits

1. Change `base_length` from `100 mm` to `120 mm`.
2. Confirm patterns and wall update correctly.
3. Change it back if instructed.
4. Save the design.

---

## What you learned

- How to create a parametric part.
- How to use feature-based holes and patterns.
- How fillets support manufacturability.
- How timeline and parameters support design changes.

