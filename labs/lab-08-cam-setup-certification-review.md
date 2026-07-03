# Lab 8 - Prepare CAM Toolpaths, Setup Sheets, and Certification-Style Design Review

In this lab you will prepare a basic manufacturing setup, create simple CAM toolpaths, review manufacturability, and complete a certification-style design checklist.

---

## Step 1 - Open the bracket model

1. Open the bracket from Lab 3 or the housing from Lab 4.
2. Save a copy as `TGS2023039342_Lab08_<initials>`.
3. Confirm the part is final for manufacturing review.

Checkpoint: the part is ready for CAM setup.

---

## Step 2 - Create a manufacturing setup

1. Switch to the Manufacture workspace.
2. Create a new setup.
3. Choose milling operation type if available.
4. Set the work coordinate system.
5. Define stock size.
6. Set model orientation.

Checkpoint: stock and WCS are clearly defined.

---

## Step 3 - Create basic toolpaths

1. Add a facing operation if appropriate.
2. Add a 2D pocket or adaptive clearing operation.
3. Add a drilling operation for holes.
4. Add a 2D contour operation for the outside profile.
5. Choose instructor-approved tools from the tool library.

Checkpoint: the toolpath sequence follows a logical manufacturing process.

---

## Step 4 - Simulate toolpaths

1. Run simulation.
2. Check for collisions.
3. Check remaining stock.
4. Review tool reach and setup direction.
5. Adjust operations if needed.

Checkpoint: the simulated toolpaths are plausible and collision-free.

---

## Step 5 - Generate a setup sheet

1. Generate a setup sheet if available.
2. Review tools, feeds, speeds, stock, and operations.
3. Export the setup sheet as PDF if instructed.

Safety note: do not run generated NC code on a machine without instructor review and post-processor validation.

---

## Step 6 - Complete certification-style review

Check:

1. Sketches are fully constrained.
2. Parameters control key dimensions.
3. Features are named and timeline is clean.
4. Components are separate where needed.
5. Joints and motion are valid.
6. Drawings include required dimensions and tolerances.
7. Manufacturing setup has correct WCS and stock.
8. Toolpaths simulate without collision.

---

## What you learned

- How to define CAM setup, stock, and WCS.
- How to create basic milling and drilling operations.
- How to simulate toolpaths before manufacturing.
- How to review a Fusion design for certification readiness.

