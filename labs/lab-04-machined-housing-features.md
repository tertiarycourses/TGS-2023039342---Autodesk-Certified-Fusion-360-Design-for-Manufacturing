# Lab 4 - Design a Machined Housing with Holes, Fillets, Shells, and Draft

In this lab you will design a simple machined housing and review manufacturability concerns such as wall thickness, internal radii, tool access, and draft.

---

## Step 1 - Create the housing blank

1. Create a new design.
2. Save it as `TGS2023039342_Lab04_<initials>`.
3. Sketch a rectangle `120 mm` by `80 mm`.
4. Extrude it to `40 mm`.
5. Rename the body `Machined Housing`.

Checkpoint: the housing blank is created.

---

## Step 2 - Shell the housing

1. Use the Shell tool.
2. Select the top face as the open face.
3. Set wall thickness to `5 mm`.
4. Inspect the internal cavity.

Checkpoint: the housing has a uniform wall thickness.

---

## Step 3 - Add mounting bosses

1. Sketch four circles on the bottom interior face.
2. Dimension each boss diameter to `16 mm`.
3. Extrude bosses upward by `15 mm`.
4. Add through holes of `5 mm` diameter in each boss.

Checkpoint: the housing has internal mounting features.

---

## Step 4 - Add external and internal fillets

1. Add external fillets of `4 mm`.
2. Add internal fillets of `2 mm`.
3. Avoid fillets that consume thin walls.
4. Inspect the model for feature failures.

Checkpoint: the housing has manufacturable edge transitions.

---

## Step 5 - Add draft and review tooling direction

1. Use Draft on selected side faces.
2. Set draft angle to `2 degrees`.
3. Use the top or bottom face as the pull direction reference.
4. Discuss whether the part is machined, cast, or molded.

Checkpoint: you can explain when draft is required.

---

## Step 6 - Run a manufacturability review

Review:

1. Minimum wall thickness.
2. Tool access to internal corners.
3. Hole spacing from edges.
4. Fillet radius consistency.
5. Whether sharp inside corners are avoidable.

---

## What you learned

- How shell, hole, fillet, and draft features affect manufacturing.
- How internal bosses are modeled.
- How manufacturing method influences geometry decisions.
- How to review a part before drawing or CAM.

