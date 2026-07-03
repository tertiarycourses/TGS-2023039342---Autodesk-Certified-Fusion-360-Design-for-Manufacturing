# Lab 1 - Set Up Fusion Projects, Units, Parameters, and Design Intent

In this lab you will create the project structure for the course and set up a parameter-driven design environment.

---

## Step 1 - Create the training project

1. Open Autodesk Fusion.
2. Sign in with your training account.
3. Open the Data Panel.
4. Create a project named `TGS-2023039342 Fusion Manufacturing`.
5. Inside the project, create folders:
   - `01 Sketches`
   - `02 Parts`
   - `03 Assemblies`
   - `04 Drawings`
   - `05 Manufacturing`
   - `06 Exports`

Checkpoint: the project and folders are visible in the Data Panel.

---

## Step 2 - Start a new design

1. Create a new design.
2. Save it as `TGS2023039342_Lab01_<initials>`.
3. Confirm **Capture Design History** is enabled.
4. Set document units to millimeters.

Checkpoint: the design timeline is visible at the bottom of the screen.

---

## Step 3 - Create user parameters

1. Open **Modify** > **Change Parameters**.
2. Add user parameters:

| Name | Expression | Comment |
|------|------------|---------|
| `plate_length` | `120 mm` | Main base length |
| `plate_width` | `80 mm` | Main base width |
| `plate_thickness` | `8 mm` | Base thickness |
| `hole_diameter` | `8 mm` | Standard mounting hole |
| `edge_offset` | `12 mm` | Hole offset from edges |
| `fillet_radius` | `3 mm` | General edge fillet |

3. Save the parameters.

Checkpoint: parameters can be used in dimensions and features.

---

## Step 4 - Create a reference base plate

1. Start a sketch on the XY plane.
2. Draw a center rectangle.
3. Dimension the rectangle using `plate_length` and `plate_width`.
4. Finish the sketch.
5. Extrude the profile using `plate_thickness`.
6. Rename the body `Reference Base Plate`.

Checkpoint: the plate updates if you change `plate_length` or `plate_width`.

---

## Step 5 - Document design intent

1. Add a text note in your lab notes explaining:
   - What the part is for
   - Which dimensions are expected to change
   - Which dimensions are manufacturing constraints
2. Save the design.

---

## What you learned

- How to organize Fusion project data.
- How to enable design history and set units.
- How user parameters support design intent.
- Why naming and folder structure matter for manufacturing projects.

