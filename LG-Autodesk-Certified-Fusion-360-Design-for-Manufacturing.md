# Learner Guide - Autodesk Certified Fusion 360 Design for Manufacturing

> **Course Code:** TGS-2023039342  
> **Course:** WSQ - Autodesk Certified Fusion 360 Design for Manufacturing  
> **Provider:** Tertiary Infotech Academy Pte Ltd  
> **Registration:** https://www.tertiarycourses.com.sg/wsq-autodesk-certified-fusion-360-design-for-manufacturing.html

This learner guide contains the hands-on exercises for the Autodesk Fusion 360 Design for Manufacturing course. The labs progress from setup and constrained sketching to parametric parts, assemblies, drawings, GD&T, exploded views, CAM setup, and certification-style design review.

---

## Before you begin

You need:

1. Autodesk Fusion installed or instructor-approved browser access.
2. A training Autodesk account.
3. A mouse with a scroll wheel.
4. Permission to save files in a training Fusion project.
5. A PDF viewer for exported drawings and setup sheets.

Use millimeters for all labs unless your instructor specifies otherwise.

---

## Naming convention

Save each file using this pattern:

```text
TGS2023039342_Lab##_YourInitials.f3d
```

Export drawings and setup sheets as PDF where instructed.

---

## Lab 1 - Set Up Fusion Projects, Units, Parameters, and Design Intent

### Objective

Create the training project and a parameter-driven reference part.

### Steps

1. Open Autodesk Fusion.
2. Sign in with your training account.
3. Open the Data Panel.
4. Create project `TGS-2023039342 Fusion Manufacturing`.
5. Create folders:
   - `01 Sketches`
   - `02 Parts`
   - `03 Assemblies`
   - `04 Drawings`
   - `05 Manufacturing`
   - `06 Exports`
6. Create a new design.
7. Save it as `TGS2023039342_Lab01_<initials>`.
8. Confirm **Capture Design History** is enabled.
9. Set document units to millimeters.
10. Open **Modify** > **Change Parameters**.
11. Add:

| Name | Expression | Comment |
|------|------------|---------|
| `plate_length` | `120 mm` | Main base length |
| `plate_width` | `80 mm` | Main base width |
| `plate_thickness` | `8 mm` | Base thickness |
| `hole_diameter` | `8 mm` | Standard mounting hole |
| `edge_offset` | `12 mm` | Hole offset from edges |
| `fillet_radius` | `3 mm` | General edge fillet |

12. Start a sketch on the XY plane.
13. Draw a center rectangle.
14. Dimension it with `plate_length` and `plate_width`.
15. Finish the sketch.
16. Extrude it by `plate_thickness`.
17. Rename the body `Reference Base Plate`.
18. Change `plate_length` to `140 mm`.
19. Confirm the part updates.
20. Change `plate_length` back to `120 mm`.
21. Save the design.

### Checkpoint

You should have a saved project, organized folders, and a parameter-driven base plate.

### Review questions

1. Why should design history stay enabled?
2. Why are user parameters useful for manufacturing design?
3. Which dimensions are design intent and which are manufacturing constraints?

---

## Lab 2 - Create Fully Constrained Manufacturing Sketches

### Objective

Create a fully constrained sketch for a manufacturing plate.

### Steps

1. Create a new design.
2. Save it as `TGS2023039342_Lab02_<initials>`.
3. Set units to millimeters.
4. Start a sketch on the XY plane.
5. Draw a center rectangle from the origin.
6. Dimension it to `100 mm` by `60 mm`.
7. Add a horizontal construction line through the origin.
8. Add a vertical construction line through the origin.
9. Add one circle in the upper-left quadrant.
10. Dimension the circle diameter to `8 mm`.
11. Dimension the circle center `15 mm` from the left edge.
12. Dimension the circle center `15 mm` from the top edge.
13. Mirror the circle across the vertical construction line.
14. Mirror both top circles across the horizontal construction line.
15. Use the slot tool to create a center slot.
16. Set slot length to `40 mm`.
17. Set slot width to `10 mm`.
18. Constrain the slot center to the origin.
19. Inspect sketch color and constraint state.
20. Add missing constraints until the sketch is fully constrained.
21. Finish the sketch.
22. Save the design.

### Checkpoint

The sketch should be fully constrained and symmetric.

### Review questions

1. Why is origin-based sketching useful?
2. What is the difference between a dimension and a geometric constraint?
3. Why should manufacturing sketches be fully constrained?

---

## Lab 3 - Model a Parametric Mounting Bracket

### Objective

Create a parameter-driven L-bracket with holes, patterns, and fillets.

### Steps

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
4. Sketch a center rectangle on the XY plane.
5. Use `base_length` and `base_width`.
6. Extrude to `base_thickness`.
7. Rename the body `Bracket`.
8. Start a sketch on the top face.
9. Draw a rectangle along one long edge.
10. Set wall thickness to `wall_thickness`.
11. Set wall length equal to `base_length`.
12. Extrude upward to `wall_height`.
13. Join the wall to the base.
14. Use the Hole tool on the base.
15. Create a through hole near one corner.
16. Set diameter to `hole_diameter`.
17. Use rectangular pattern to create four base holes.
18. Add two holes through the vertical wall.
19. Add external fillets using `fillet_radius`.
20. Add smaller internal fillets where appropriate.
21. Change `base_length` from `100 mm` to `120 mm`.
22. Confirm patterns and wall update correctly.
23. Save the design.

### Checkpoint

The bracket should remain valid after parameter edits.

### Review questions

1. Why use the Hole feature instead of only sketch cuts?
2. How do patterns reduce design maintenance?
3. What makes a fillet manufacturable?

---

## Lab 4 - Design a Machined Housing with Holes, Fillets, Shells, and Draft

### Objective

Create a simple housing and review manufacturability.

### Steps

1. Create a new design.
2. Save it as `TGS2023039342_Lab04_<initials>`.
3. Sketch a rectangle `120 mm` by `80 mm`.
4. Extrude it to `40 mm`.
5. Rename the body `Machined Housing`.
6. Use Shell.
7. Select the top face as the open face.
8. Set wall thickness to `5 mm`.
9. Sketch four circles on the bottom interior face.
10. Dimension each boss diameter to `16 mm`.
11. Extrude bosses upward by `15 mm`.
12. Add through holes of `5 mm` diameter in each boss.
13. Add external fillets of `4 mm`.
14. Add internal fillets of `2 mm`.
15. Use Draft on selected side faces.
16. Set draft angle to `2 degrees`.
17. Discuss whether the part is machined, cast, or molded.
18. Review wall thickness.
19. Review tool access.
20. Review hole spacing.
21. Review fillet consistency.
22. Save the design.

### Checkpoint

The housing should have realistic wall thickness, bosses, holes, fillets, and draft.

### Review questions

1. When is shell useful?
2. Why are sharp internal corners difficult to manufacture?
3. When is draft required?

---

## Lab 5 - Build an Assembly with Components, Joints, Interference Checks, and Motion

### Objective

Create a small clamping assembly and validate motion.

### Steps

1. Create a new design.
2. Save it as `TGS2023039342_Lab05_<initials>`.
3. Create components:
   - `Base Plate`
   - `Sliding Jaw`
   - `Fixed Jaw`
   - `Lead Screw`
   - `Knob`
4. Model the base plate as a rectangular block.
5. Model the fixed jaw as a vertical block.
6. Model the sliding jaw as a separate block.
7. Model the lead screw as a cylinder.
8. Model the knob as a cylinder or simple extruded profile.
9. Ground the `Base Plate`.
10. Add a rigid joint between `Fixed Jaw` and `Base Plate`.
11. Add a slider joint between `Sliding Jaw` and `Base Plate`.
12. Add a revolute joint for the `Lead Screw`.
13. Add a rigid joint between `Knob` and `Lead Screw`.
14. Edit the slider joint.
15. Set minimum travel to `0 mm`.
16. Set maximum travel to `50 mm`.
17. Animate the joint.
18. Use **Inspect** > **Interference**.
19. Select all components.
20. Run the check.
21. Modify geometry if required.
22. Save the assembly.

### Checkpoint

The assembly should move predictably and have no unintended interference.

### Review questions

1. Why should assembly parts be components?
2. What is the difference between rigid, slider, and revolute joints?
3. Why should interference be checked before drawings?

---

## Lab 6 - Create Manufacturing Drawings with Dimensions, Tolerances, and GD&T

### Objective

Create a manufacturing drawing from the bracket model.

### Steps

1. Open the bracket from Lab 3.
2. Save a copy as `TGS2023039342_Lab06_<initials>`.
3. Select **Drawing** > **From Design**.
4. Choose the drawing standard specified by your instructor.
5. Choose sheet size A3 or A4.
6. Place a base view.
7. Add projected views.
8. Add an isometric view.
9. Add overall length, width, and height.
10. Dimension hole diameters.
11. Dimension hole locations.
12. Dimension wall thickness.
13. Avoid duplicate dimensions.
14. Add a general tolerance note.
15. Add a tighter tolerance to one hole location.
16. Add a surface finish note if instructed.
17. Identify datum features A, B, and C.
18. Add position tolerance for a hole pattern if available.
19. Add flatness or perpendicularity where relevant.
20. Save the drawing.
21. Export as `TGS2023039342_Lab06_<initials>.pdf`.

### Checkpoint

The drawing should communicate the part clearly enough for manufacturing and inspection.

### Review questions

1. Why should drawings avoid duplicate dimensions?
2. What do datum features establish?
3. How does GD&T reduce ambiguity?

---

## Lab 7 - Produce Exploded Views, Animations, Renders, and BOM Review

### Objective

Create assembly communication outputs.

### Steps

1. Open the assembly from Lab 5.
2. Save a copy as `TGS2023039342_Lab07_<initials>`.
3. Confirm all components are named clearly.
4. Switch to the Animation workspace.
5. Move each component along a clear axis.
6. Separate jaws, lead screw, and knob.
7. Keep explosion distances consistent.
8. Capture the exploded state.
9. Add timeline actions for component movement.
10. Sequence disassembly logically.
11. Add camera movement if useful.
12. Preview the animation.
13. Adjust timing for clarity.
14. Switch to the Render workspace.
15. Apply simple materials.
16. Set a neutral environment.
17. Render a view of the exploded assembly.
18. Create a drawing from the assembly.
19. Add a parts list if available.
20. Add balloon callouts.
21. Confirm part names and quantities.
22. Save outputs.

### Checkpoint

The exploded view, animation, and BOM should communicate assembly structure.

### Review questions

1. What makes an exploded view readable?
2. Why is component naming important for BOM output?
3. When would a render be useful in manufacturing communication?

---

## Lab 8 - Prepare CAM Toolpaths, Setup Sheets, and Certification-Style Design Review

### Objective

Prepare a basic CAM setup and complete a design review checklist.

### Steps

1. Open the bracket from Lab 3 or housing from Lab 4.
2. Save a copy as `TGS2023039342_Lab08_<initials>`.
3. Switch to the Manufacture workspace.
4. Create a new setup.
5. Choose milling operation type if available.
6. Set the work coordinate system.
7. Define stock size.
8. Set model orientation.
9. Add a facing operation if appropriate.
10. Add a 2D pocket or adaptive clearing operation.
11. Add a drilling operation for holes.
12. Add a 2D contour operation for the outside profile.
13. Choose instructor-approved tools from the tool library.
14. Run simulation.
15. Check for collisions.
16. Check remaining stock.
17. Review tool reach and setup direction.
18. Adjust operations if needed.
19. Generate a setup sheet if available.
20. Review tools, feeds, speeds, stock, and operations.
21. Export the setup sheet as PDF if instructed.
22. Complete the certification-style checklist:
    - Sketches are fully constrained.
    - Parameters control key dimensions.
    - Features are named and timeline is clean.
    - Components are separate where needed.
    - Joints and motion are valid.
    - Drawings include required dimensions and tolerances.
    - Manufacturing setup has correct WCS and stock.
    - Toolpaths simulate without collision.

Safety note: do not run generated NC code on a machine without instructor review and post-processor validation.

### Checkpoint

The part should be reviewed from design intent through manufacturing setup.

### Review questions

1. Why is WCS setup critical in CAM?
2. Why must toolpaths be simulated?
3. What should be checked before a design is certification-ready?

---

## Final course checklist

| Skill | Can you do it? |
|-------|----------------|
| Set up Fusion project folders | Yes / No |
| Create user parameters | Yes / No |
| Create fully constrained sketches | Yes / No |
| Build parametric solid models | Yes / No |
| Use holes, fillets, shells, draft, mirrors, and patterns | Yes / No |
| Build assemblies from components | Yes / No |
| Apply joints and joint limits | Yes / No |
| Run interference checks | Yes / No |
| Create manufacturing drawings | Yes / No |
| Add dimensions, tolerances, and GD&T annotations | Yes / No |
| Create exploded views and animations | Yes / No |
| Review BOM output | Yes / No |
| Create CAM setup and basic toolpaths | Yes / No |
| Generate setup sheets | Yes / No |

---

## Cleanup

At the end of training:

1. Save all Fusion designs.
2. Export required PDFs.
3. Confirm file names include your initials.
4. Upload submissions to the instructor-specified location.
5. Sign out of Autodesk Fusion on shared computers.

