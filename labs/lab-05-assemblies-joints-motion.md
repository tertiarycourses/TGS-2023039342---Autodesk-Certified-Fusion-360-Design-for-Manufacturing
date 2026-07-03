# Lab 5 - Build an Assembly with Components, Joints, Interference Checks, and Motion

In this lab you will create a small clamping assembly, apply joints, test motion, and check for interference.

---

## Step 1 - Create assembly components

1. Create a new design.
2. Save it as `TGS2023039342_Lab05_<initials>`.
3. Create components:
   - `Base Plate`
   - `Sliding Jaw`
   - `Fixed Jaw`
   - `Lead Screw`
   - `Knob`

Checkpoint: each part is a component, not just a body.

---

## Step 2 - Model simple component geometry

1. Model the base plate as a rectangular block.
2. Model the fixed jaw as a vertical block on one side.
3. Model the sliding jaw as a separate block.
4. Model the lead screw as a cylinder.
5. Model the knob as a cylinder or simple extruded profile.

Checkpoint: the components are visually distinct.

---

## Step 3 - Ground the base

1. Right-click the `Base Plate` component.
2. Select **Ground**.
3. Confirm it cannot move.

Checkpoint: the assembly has a stable reference.

---

## Step 4 - Apply joints

1. Use a rigid joint between `Fixed Jaw` and `Base Plate`.
2. Use a slider joint between `Sliding Jaw` and `Base Plate`.
3. Use a revolute joint for the `Lead Screw`.
4. Use a rigid joint between `Knob` and `Lead Screw`.

Checkpoint: components move according to intended function.

---

## Step 5 - Add joint limits

1. Edit the slider joint.
2. Set minimum travel to `0 mm`.
3. Set maximum travel to `50 mm`.
4. Animate the joint.

Checkpoint: the sliding jaw moves within a realistic range.

---

## Step 6 - Check interference

1. Use **Inspect** > **Interference**.
2. Select all components.
3. Run the check.
4. Record any interference.
5. Modify geometry if required.

---

## What you learned

- How components differ from bodies.
- How joints define assembly behavior.
- How joint limits represent mechanical constraints.
- How interference checks support design validation.

