# Lab 06 — Create a Top-Down Mechanism, Motion Study, and Exploded View

**Level:** Advanced  
**Objective:** Coordinate component interfaces from master geometry, validate motion, and produce an exploded assembly view (A5, A6).  
**Tools:** Fusion Components, Joints, Motion Study, Animation, and Inspect tools

## Scenario

A top-down mechanism with master layout, controlled components, motion study, and service-ready exploded view.

## Supplied assets

- `5-2 Exercise file.f3d`
- `5-3 Exercise File.f3d`
- `5-5 Export STL.stl`

## What to submit

- Current Fusion file or instructor-approved evidence export
- Completed REQUIREMENTS.csv and EVIDENCE-LOG.csv
- Completed CHECKLIST.docx
- Updated sample design-review presentation and PDF

## Detailed instructions

1. Open the supplied mechanism starter and save it as Lab06_Top_Down_Mechanism.
2. Create a Master_Layout component containing interface axes, envelopes, and motion boundaries.
3. Drive dependent component interfaces only from the master layout and approved parameters.
4. Audit projected geometry and remove references to transient model edges.
5. Create the required joints and limits, then run a Motion Study through the operating range.
6. Check contact, interference, and service clearance at critical positions.
7. Switch to Animation and plan the assembly or service sequence before transforming components.
8. Create a final exploded state with functional spacing and selective trails.
9. Change one master parameter and verify assembly, motion, and exploded views remain valid.
10. Capture the master layout, motion study, critical state, and exploded view.

## Acceptance test

A master-parameter change updates the mechanism without circular references, unintended motion, or invalid exploded relationships.

## Sample presentation

Open the supplied sample PPTX/PDF to see a concise evidence story. Replace all example statements with current verified Fusion evidence.
