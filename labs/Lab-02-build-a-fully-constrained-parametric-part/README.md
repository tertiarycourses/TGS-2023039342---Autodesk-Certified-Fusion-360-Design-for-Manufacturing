# Lab 02 — Build a Fully Constrained Parametric Part

**Level:** Foundation  
**Objective:** Generate a machine part using sketches, curves, dimensions, constraints, and primitive/solid features (A1, A2).  
**Tools:** Fusion Sketch and Solid tools

## Scenario

A parameter-driven mounting plate and cylinder feature that survives a controlled size change.

## Supplied assets

- `2-9 Sketching Dimensions Sample file v1.f3d`
- `2-14 Sample File v1.f3d`
- `2-15 Sample File.f3d`

## What to submit

- Current Fusion file or instructor-approved evidence export
- Completed REQUIREMENTS.csv and EVIDENCE-LOG.csv
- Completed CHECKLIST.docx
- Updated sample design-review presentation and PDF

## Detailed instructions

1. Open the supplied sketch-dimensions file and save a controlled copy in 01-Parts.
2. Create named parameters plate_w, plate_h, plate_t, hole_pitch, hole_dia, and corner_r.
3. Create a centre rectangle at the origin and dimension it with plate_w and plate_h.
4. Add one mounting hole and constrain it from the origin using half of hole_pitch.
5. Mirror the hole across the horizontal and vertical axes to create a four-hole pattern.
6. Confirm all required geometry is fully constrained before finishing the sketch.
7. Extrude the plate by plate_t, then create the cylinder/boss from a constrained circle.
8. Apply corner fillets using corner_r after the functional features are stable.
9. Change plate_w and hole_pitch to the challenge values and resolve any failed feature.
10. Capture the parameter table, constrained sketch, and final orthographic views.

## Acceptance test

Two parameter changes regenerate the part without warnings and preserve symmetry and hole-location intent.

## Sample presentation

Open the supplied sample PPTX/PDF to see a concise evidence story. Replace all example statements with current verified Fusion evidence.
