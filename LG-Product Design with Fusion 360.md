# Learner Guide — Product Design with Fusion 360

**Course Code:** TGS-2021005540  
**Version:** v12.0  
**Duration:** 2 days · 16 hours

## How to Use This Guide

Detailed procedures are kept here and in the lab folders; the trainer deck remains concept-led.

## Learning Outcomes

- LO1: Conceptualise and generate product parts.
- LO2: Create CAD models and top-down design.
- LO3: Design assemblies using Fusion 360.
- LO4: Create animation and rendering.
- LO5: Create drawings using Fusion 360.
- LO6: Perform product simulation for review.

## Topic 01 — Product Design Fundamentals

Design intent · CAD/CAM · standards · sketches · primitive features

### From need to product requirement

Measurable design intent gives every modelling decision a reason.

- **User:** Identify who uses, assembles, services, or inspects the product.
- **Function:** State what the part must support, locate, transmit, protect, or allow.
- **Constraint:** Capture interfaces, envelope, load, process, cost, and safety boundaries.
- **Evidence:** Define the measurement, inspection, or test that will prove success.

### The product-design loop

Product design converges through controlled learning, not a single perfect idea.

- **Discover:** Clarify users, context, risks, and the current problem.
- **Define:** Convert needs into requirements and acceptance criteria.
- **Develop:** Explore alternatives, model candidates, and test assumptions.
- **Deliver:** Validate, document, release, and learn from feedback.

### CAD, CAM, and the digital thread

The model is valuable when downstream teams can trust its meaning and revision.

- **CAD:** Creates controlled geometry, assemblies, drawings, and design evidence.
- **CAE:** Tests behaviour using analytical or simulation models.
- **CAM:** Plans manufacturing operations and toolpaths from released geometry.
- **Data:** Links versions, approvals, drawings, and collaboration around one design.

### Drawing and design standards

Standards turn geometry into information another person can manufacture and inspect.

- **Projection:** Use the organisation's first-angle or third-angle convention consistently.
- **Units:** Declare the unit system and avoid silent conversion.
- **Line language:** Visible, hidden, centre, cutting-plane, and dimension lines carry distinct meaning.
- **Revision:** Title blocks and controlled versions connect geometry to approval.

### Fusion interface and design history

A readable model is easier to change, review, and reuse.

- **Data Panel:** Organises projects, designs, versions, and collaboration.
- **Browser:** Shows components, bodies, sketches, origins, joints, and visibility.
- **Toolbar:** Changes with the active workspace and contextual task.
- **Timeline:** Records feature order so design intent can be edited and audited.

### Sketch geometry and profiles

Sketch quality controls the reliability of downstream features.

- **Open profile:** Supports paths, surfaces, thin features, and selected loft operations.
- **Closed profile:** Defines bounded regions for solid features and boolean operations.
- **Construction geometry:** Carries references without becoming part of the profile.
- **Projected geometry:** Associatively brings existing edges or profiles into a sketch.

### Constraints, dimensions, and parameters

A robust sketch behaves correctly when a requirement changes.

- **Geometric constraints:** Control relationships such as coincident, tangent, equal, parallel, and symmetry.
- **Dimensions:** Control size and position with explicit values.
- **Named parameters:** Replace repeated magic numbers with meaningful variables.
- **Change test:** Edit governing values and check whether the model regenerates correctly.

### Primitive and feature strategy

Feature choice should express the part's governing geometry.

- **Primitive:** Use boxes, cylinders, spheres, tori, coils, and pipes for quick controlled volume.
- **Extrude/Revolve:** Use when a dominant profile or axis defines the part.
- **Sweep/Loft:** Use when sections change along a path or between profiles.
- **Pattern/Mirror:** Encode repetition and symmetry rather than drawing duplicates.

### Lab 01 — Tour the Fusion Interface and Establish a Controlled Project

**Goal:** Navigate the Data Panel, Browser, toolbar, ViewCube, navigation bar, and timeline, then create a controlled project structure (A1).

**Deliverable:** A named Fusion project with a saved design, readable browser, named version, and interface evidence.

#### Detailed procedure

1. Launch Autodesk Fusion and sign in with the account approved for class use.
2. Open the Data Panel and create a project named TGS-2021005540-Fusion-Product-Design.
3. Create folders named 01-Parts, 02-Assemblies, 03-Drawings, 04-Render-Animation, 05-Simulation, and 06-Evidence.
4. Upload or open the supplied IntroCube.f3d file and save a copy inside 01-Parts.
5. Set Document Settings > Units to millimetres and expand the Origin folder.
6. Identify the Browser, toolbar, ViewCube, navigation bar, canvas, and timeline; capture one labelled screenshot.
7. Rename the component and key body so their purpose is understandable.
8. Create a named version called Lab01_Interface_Setup and add a concise version description.
9. Complete the evidence log and export the sample design-review presentation to PDF.

#### Acceptance checklist

- [ ] Project and design names are meaningful
- [ ] Browser and timeline are visible
- [ ] Units and origin are confirmed
- [ ] Named version is saved

**Verification:** A reviewer can identify the current project, unit system, component, timeline, and named version from the evidence.

### Lab 02 — Build a Fully Constrained Parametric Part

**Goal:** Generate a machine part using sketches, curves, dimensions, constraints, and primitive/solid features (A1, A2).

**Deliverable:** A parameter-driven mounting plate and cylinder feature that survives a controlled size change.

#### Detailed procedure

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

#### Acceptance checklist

- [ ] Sketch is fully constrained
- [ ] Critical values use named parameters
- [ ] Pattern or mirror replaces duplicate geometry
- [ ] Timeline is warning-free

**Verification:** Two parameter changes regenerate the part without warnings and preserve symmetry and hole-location intent.

## Topic 02 — Sculpting and Modelling

Form · T-Splines · solids · surfaces · feature order · top-down modelling

### Choose the right representation

Representation determines which edits and downstream tools remain reliable.

- **Solid:** A precise closed volume suited to dimensions, drawings, simulation, and machining.
- **Surface:** Controls complex skins and boundaries before stitching or thickening.
- **Form:** Uses T-Splines for smooth shape exploration and organic transitions.
- **Mesh:** Represents faceted scan or print geometry, commonly as reference or exchange data.

### T-Spline topology

Simple topology produces smoother forms and cleaner conversion.

- **Faces:** Define the editable surface patches.
- **Edges:** Control loops, flow, and local transitions.
- **Vertices:** Provide precise local handles for shape adjustment.
- **Symmetry:** Keeps paired edits consistent and reduces modelling effort.

### Create and edit Form bodies

Form modelling works from broad proportions toward controlled detail.

- **Create:** Start from a box, cylinder, plane, face, quadball, revolve, or pipe.
- **Edit Form:** Translate, rotate, and scale selected topology with falloff control.
- **Insert/Extrude:** Add topology only where the form needs more definition.
- **Finish Form:** Validate and convert the T-Spline for solid or surface operations.

### Solid modelling from sketches

Feature order is part of design intent and change resilience.

- **Base feature:** Establish the main mass with a stable sketch and feature.
- **Secondary features:** Add ribs, pockets, bosses, holes, and patterns.
- **Finishing features:** Apply fillets, chamfers, and cosmetic detail after function is stable.
- **Boolean operations:** Join, Cut, and Intersect combine or remove controlled volumes.

### Surface modelling workflow

Surface quality depends on boundary quality and continuity control.

- **Create:** Extrude, revolve, sweep, loft, patch, or offset surfaces.
- **Guide:** Use rails, centre lines, and continuity controls to shape transitions.
- **Trim/Extend:** Resolve boundaries deliberately before closing the volume.
- **Stitch/Thicken:** Convert a valid skin into a manufacturable body when appropriate.

### Construction geometry and top-down control

Stable references let a top-down design change predictably.

- **Origin:** Use permanent axes and planes as stable anchors.
- **Construction planes:** Create controlled offset, angled, tangent, or path-normal references.
- **Master sketch:** Own shared interfaces, envelopes, axes, and motion boundaries.
- **Context:** Reference only geometry that should drive the dependent part.

### Model health and inspection

A clean viewport is not proof of a clean model.

- **Timeline:** Resolve warnings and inspect feature dependencies.
- **Section:** Check hidden wall, clearance, and internal intersections.
- **Measure:** Confirm critical dimensions, angles, area, and volume.
- **Change test:** Edit a governing parameter and verify every dependent feature.

### Lab 03 — Create a Lofted Surface and T-Spline Form

**Goal:** Use surface and Form workflows to generate controlled free-form geometry and convert it for downstream modelling (A3, A4).

**Deliverable:** A lofted surface and a finished T-Spline form with clean topology and a documented conversion decision.

#### Detailed procedure

1. Open the supplied lofting example and save a copy as Lab03_Loft_Form_v01.
2. Inspect the profile sketches, construction planes, and guide geometry before creating the loft.
3. Create or edit the loft and compare the result with and without the supplied guide rail.
4. Use curvature or zebra analysis where available to review the transition.
5. Open the supplied surface-model example and identify open edges and intended stitch boundaries.
6. Create a Form body from a box or plane with the minimum topology needed for the silhouette.
7. Enable symmetry and use Edit Form to control broad proportion before local detail.
8. Add topology only where the shape needs more definition, then Finish Form.
9. Inspect for self-intersection, gaps, and conversion warnings; repair any issue.
10. Capture the profile/rail relationship, topology, finished form, and conversion outcome.

#### Acceptance checklist

- [ ] Sections and rails are intentional
- [ ] Topology is sparse and symmetric
- [ ] No self-intersection is present
- [ ] Finished geometry converts cleanly

**Verification:** The loft and Form body update without gaps or warnings, and the learner can explain why each representation was used.

### Lab 04 — Create a Robust Solid Model from Sketches

**Goal:** Generate a detailed CAD model with stable feature order, construction references, and reusable pattern logic (A3, A4).

**Deliverable:** A warning-free solid part with primary form, pockets, ribs, patterned features, and finishing detail.

#### Detailed procedure

1. Open the supplied sample model and create a new controlled version.
2. Identify the primary form, functional interfaces, repeated features, and finishing features.
3. Create the main body from a constrained profile using Extrude or Revolve.
4. Add construction planes or axes only where origin references are insufficient.
5. Create pockets, holes, ribs, or bosses in a feature order that reflects function.
6. Replace any manually duplicated features with a pattern or mirror.
7. Add fillets and chamfers after the geometry they finish is stable.
8. Use Section Analysis and Measure to verify hidden wall and critical dimensions.
9. Change one governing dimension and repair any fragile reference.
10. Capture the feature plan, timeline, section, and change-test evidence.

#### Acceptance checklist

- [ ] Primary form precedes detail
- [ ] References are stable
- [ ] Repeated geometry uses pattern/mirror
- [ ] Section and change checks pass

**Verification:** The part regenerates after the challenge change, remains dimensionally correct, and has no timeline warnings.

## Topic 03 — Assembly Design

Components · hierarchy · top-down/bottom-up · joints · contact · motion

### Bodies versus components

Use components whenever identity, reuse, motion, or documentation matters.

- **Body:** One contiguous 3D region inside a component.
- **Component:** A part container with origin, sketches, bodies, identity, and relationships.
- **Motion:** Joints and assembly constraints act between components.
- **Documentation:** Components support parts lists, drawings, reuse, and revision.

### Bottom-up assembly

Bottom-up assembly is strong when parts own clear, stable interfaces.

- **Independent parts:** Each component is designed and versioned separately.
- **Insert:** Place internal or external components into the assembly.
- **Relate:** Use joints or constraints to position and move parts.
- **Reuse:** Standard parts can serve multiple products.

### Top-down assembly

Top-down assembly trades part independence for coordinated system change.

- **Skeleton:** A master layout defines shared interfaces and envelopes.
- **Context:** Parts reference controlled system geometry.
- **Change:** A master dimension can update related components.
- **Control:** Limit cross-component references to avoid fragile dependencies.

### Positioning and alignment

A correct assembly explains why every component is where it is.

- **Ground:** Fix one appropriate reference component to the assembly frame.
- **Align:** Use functional faces, axes, points, or origins.
- **Capture Position:** Record a deliberate component location when required.
- **Degrees of freedom:** Know what translation and rotation remain after each relationship.

### Joints and joint limits

Joint type and limits encode the mechanism's intended behaviour.

- **Rigid:** Removes relative motion between components.
- **Revolute/Slider:** Allows one controlled rotation or translation.
- **Cylindrical/Pin-slot:** Combines selected rotational and translational behaviour.
- **Planar/Ball:** Allows broader planar or spherical movement when function requires it.

### Rigid groups, contact, and interference

Motion is credible only when interfaces and collisions are reviewed.

- **Rigid Group:** Keeps multiple components fixed relative to one another.
- **Contact Set:** Prevents selected components from passing through each other during motion.
- **Interference:** Finds overlapping solid volumes at a design state.
- **Clearance:** Confirms space for motion, tools, cables, and service access.

### Motion studies and exploded views

Exploded views should explain how the assembly is built or serviced.

- **Motion Study:** Coordinates joint values over a timeline for kinematic review.
- **Storyboard:** Sequences component transforms for assembly or service communication.
- **Trails:** Show the path of selected exploded components.
- **Key state:** Captures the view that best explains function or sequence.

### Lab 05 — Build a Bottom-Up Component Assembly

**Goal:** Combine controlled components and define their functional relationships in an assembly (A5).

**Deliverable:** A bottom-up assembly with named components, one grounded base, correct joints, limits, and interference evidence.

#### Detailed procedure

1. Open the supplied component designs and confirm their units, origins, and names.
2. Create a new assembly design named Lab05_Bottom_Up_Assembly.
3. Insert or derive the supplied parts as components and organise them in a readable hierarchy.
4. Ground the fixed base component at the assembly origin.
5. Create rigid relationships for parts that do not move independently.
6. Create revolute, slider, or other required joints from functional axes and faces.
7. Apply motion limits from the design brief and drive every joint through its range.
8. Inspect for interference at minimum, nominal, maximum, and service positions.
9. Resolve any clash or unintended degree of freedom and save a named milestone.
10. Capture the browser tree, joint table, motion range, and interference result.

#### Acceptance checklist

- [ ] Every moving part is a component
- [ ] One correct component is grounded
- [ ] Joint types match function
- [ ] Critical positions are interference-free

**Verification:** The assembly has only intended degrees of freedom, no critical interference, and an intelligible component tree.

### Lab 06 — Create a Top-Down Mechanism, Motion Study, and Exploded View

**Goal:** Coordinate component interfaces from master geometry, validate motion, and produce an exploded assembly view (A5, A6).

**Deliverable:** A top-down mechanism with master layout, controlled components, motion study, and service-ready exploded view.

#### Detailed procedure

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

#### Acceptance checklist

- [ ] Master geometry owns shared interfaces
- [ ] Cross-component references are controlled
- [ ] Motion is plausible
- [ ] Exploded sequence follows access

**Verification:** A master-parameter change updates the mechanism without circular references, unintended motion, or invalid exploded relationships.

## Topic 04 — Rendering and Animation

Physical material · appearance · environment · cameras · storyboards · output

### Physical material versus appearance

A realistic render is not evidence of correct material properties.

- **Physical material:** Controls density and properties used by mass calculations and analysis.
- **Appearance:** Controls visible colour, texture, reflectivity, and finish.
- **Assignment:** Apply at component, body, or face level with deliberate scope.
- **Audit:** Check that appearance does not disguise an incorrect physical assignment.

### Rendering ingredients

Every render should communicate a specific product or design message.

- **Geometry:** Clean model, purposeful detail, and correct visibility.
- **Material:** Plausible surface response, scale, and texture mapping.
- **Lighting:** Environment and local highlights reveal form and finish.
- **Camera:** Framing, focal length, and depth support the communication goal.

### Environment and exposure

Lighting should reveal geometry before it creates mood.

- **Environment:** Provides image-based lighting and background context.
- **Brightness:** Balances readable shadows with retained highlights.
- **Ground plane:** Adds scale, contact shadow, and visual stability.
- **Background:** Supports contrast without competing with the product.

### Render quality and output

Rendering effort should follow communication risk, not habit.

- **Preview:** Use fast local checks for composition and materials.
- **Final:** Increase quality only after geometry, camera, and lighting are approved.
- **Resolution:** Choose pixel dimensions for screen, print, or presentation use.
- **Transparency:** Use when the product must be composited into another layout.

### Animation storyboards

A storyboard converts movement into a clear technical explanation.

- **Purpose:** State the assembly, service, motion, or review question.
- **Actions:** Transform components or change visibility along the timeline.
- **Pacing:** Use holds and duration to let critical relationships read.
- **Camera:** Maintain orientation unless a camera move adds necessary evidence.

### Orthographic evidence and visual truth

Visual polish must never obscure geometry, evidence, or uncertainty.

- **Orthographic views:** Show shape and alignment without perspective distortion.
- **Isometric view:** Provides an intuitive overall relationship.
- **Detail view:** Focuses attention on an interface or failure risk.
- **Labelling:** Separate verified model properties from concept styling.

### Lab 07 — Assign Materials and Produce Product Renders

**Goal:** Apply physical materials and appearances intentionally, then create honest product-review renders (A7, A8).

**Deliverable:** A material audit, verified mass-property comparison, and three rendered JPEG views.

#### Detailed procedure

1. Open the supplied model and create a milestone named Before_Material_Render.
2. Record the baseline physical material, appearance, volume, and mass.
3. Assign the approved physical material and verify the updated mass properties.
4. Apply appearances separately and correct any scale or mapping issue.
5. Switch to Render and choose a neutral environment that reveals geometry.
6. Set an isometric camera and adjust exposure until highlights and shadows remain readable.
7. Create a detail camera for the critical interface and an orthographic evidence view.
8. Render previews first; correct composition and material before final quality.
9. Export three JPEGs with clear filenames and record verified properties separately.
10. Update the evidence log with the material decision and remaining validation need.

#### Acceptance checklist

- [ ] Physical material and appearance are distinguished
- [ ] Mass is read from the current model
- [ ] Lighting reveals form
- [ ] JPEG renders are labelled as concept visuals

**Verification:** The submitted JPEGs are readable and consistent, while measured mass and material evidence remain distinct from visual appearance.

### Lab 08 — Animate an Assembly and Export an Evidence Story

**Goal:** Create a storyboarded technical animation that explains assembly sequence and validates motion (A7, A8).

**Deliverable:** A controlled animation, key-state JPEG evidence, and concise design-review presentation.

#### Detailed procedure

1. Open the supplied assembly and create a copy named Lab08_Animation_Story.
2. Write a five-state storyboard: assembled, access, separation, critical relationship, and final exploded state.
3. Set a stable opening camera and hide any geometry that does not support the story.
4. Transform components according to physical access and assembly precedence.
5. Move rigid subassemblies as groups where their internal relationship does not change.
6. Adjust action duration so complex relationships move more slowly than simple travel.
7. Insert holds at the critical evidence frames and keep camera changes purposeful.
8. Compare the story with live joint motion and inspect for clashes or trapped components.
9. Export the animation and three key-state JPEGs with controlled filenames.
10. Complete the design-review presentation with finding, recommendation, and next check.

#### Acceptance checklist

- [ ] Animation has a stated purpose
- [ ] Transforms follow assembly axes
- [ ] Critical states pause
- [ ] Key frames support a verified finding

**Verification:** A new reviewer can explain the sequence and identify the verified motion or access finding without additional narration.

## Topic 05 — Drawing Creation

Views · dimensions · annotations · GD&T · parts lists · controlled release

### Drawing from design

A drawing should remove ambiguity without duplicating information.

- **Base view:** Establishes orientation, scale, representation, and projection.
- **Projected view:** Creates aligned orthographic views from the base.
- **Section view:** Reveals internal geometry through a defined cutting plane.
- **Detail view:** Enlarges a local feature that needs clear communication.

### Templates, sheets, and title blocks

Document control is part of technical communication.

- **Template:** Standardises sheet size, projection, units, styles, border, and title block.
- **Sheet:** Organises one readable page of views and annotations.
- **Title block:** Carries identity, material, scale, author, date, and revision.
- **Update:** Associativity keeps views current when the model changes.

### Dimension strategy

Dimensioning should describe how the part functions and will be inspected.

- **Size:** Controls feature magnitude such as diameter, thickness, and width.
- **Location:** Controls where a feature sits relative to functional references.
- **Baseline/ordinate:** Reduces tolerance accumulation for related features.
- **Avoid duplication:** Do not repeat or conflict with dimensions already defined.

### Annotation geometry and notes

Annotation must be unambiguous at the intended print scale.

- **Centre marks/lines:** Identify circular and symmetric feature axes.
- **Leaders:** Connect notes and symbols to the intended feature.
- **Text and notes:** State material, finish, deburr, process, and general requirements.
- **Revision:** Record approved change without overwriting design history.

### Datum reference frames

Datums create the coordinate system for geometric control.

- **Primary datum:** Stabilises the part against the largest functional contact.
- **Secondary datum:** Controls the next degree of freedom using a functional edge or axis.
- **Tertiary datum:** Completes orientation and location.
- **Sequence:** The datum order describes how inspection or assembly establishes the part.

### GD&T controls

GD&T communicates permissible variation, not ideal geometry alone.

- **Form:** Straightness, flatness, circularity, and cylindricity control individual features.
- **Orientation:** Parallelism, perpendicularity, and angularity relate features to datums.
- **Location:** Position controls the allowable location of a feature or pattern.
- **Profile/runout:** Controls complex surfaces or rotating behaviour when function requires it.

### Assembly drawings and parts lists

A good assembly drawing supports build, service, and verification.

- **Assembly view:** Shows component relationships in the built state.
- **Exploded view:** Clarifies precedence and access.
- **Balloon:** Connects a visible component to an item identifier.
- **Parts list:** States item, quantity, part identity, and description.

### Lab 09 — Create a Controlled Part and Assembly Drawing Pack

**Goal:** Produce orthographic part and assembly drawings with dimensions, datum strategy, GD&T, balloons, and a parts list (A9, A10).

**Deliverable:** A revision-controlled PDF drawing pack with part sheet, assembly sheet, exploded view, and release checklist.

#### Detailed procedure

1. Open the supplied design and create a Drawing from Design using the approved template.
2. Set sheet size, units, scale, projection convention, and title-block identity.
3. Place a base view, aligned projected views, an isometric view, and required section/detail views.
4. Select functional primary, secondary, and tertiary datums.
5. Add critical size and location dimensions without duplication or conflicting chains.
6. Apply appropriate GD&T controls for the mounting face, hole pattern, and critical orientation.
7. Add centre marks, centre lines, material, finish, deburr, and general-tolerance notes.
8. Create the assembly sheet with an exploded view, balloons, and parts list.
9. Change one model parameter and update every affected sheet; resolve any mismatch.
10. Complete the release checklist and export the complete drawing pack to PDF.

#### Acceptance checklist

- [ ] Views are sufficient and readable
- [ ] Dimensions derive from function
- [ ] Datums and GD&T are inspectable
- [ ] Parts list matches the assembly

**Verification:** An independent reviewer can manufacture, assemble, and inspect the design without inventing geometry or measurement references.

## Topic 06 — Simulation and Review

Study intent · materials · loads · constraints · mesh · results · collaboration

### Simulation begins with a decision

A simulation is useful only when its question and acceptance criteria are explicit.

- **Decision:** State what choice the study must support.
- **System boundary:** Define what is included, simplified, or omitted.
- **Failure mode:** Name yielding, excessive deflection, buckling, heat, vibration, or another risk.
- **Acceptance:** Set the value or condition that separates pass from further work.

### Study types and evidence

Study type determines which claims the results can support.

- **Static Stress:** Estimates stress, strain, displacement, reactions, and safety factor under static loading.
- **Modal/Buckling:** Examines natural frequencies or instability modes.
- **Thermal/Thermal Stress:** Examines temperature distribution and thermally induced response.
- **Event/Nonlinear:** Addresses time-dependent impact, large motion, contact, or nonlinear behaviour when required.

### Materials, loads, and constraints

Incorrect boundary conditions produce confident but irrelevant results.

- **Material:** Use appropriate elastic, strength, density, and thermal properties.
- **Load:** Represent force, pressure, moment, gravity, bearing, or other applied effects.
- **Constraint:** Represent how the part is supported without artificially stiffening it.
- **Reaction:** Check that supports can balance the applied load and direction.

### Mesh quality and convergence

Mesh refinement should follow the load path and decision sensitivity.

- **Global size:** Sets the overall balance between solve cost and resolution.
- **Local refinement:** Adds resolution near holes, fillets, contacts, and load transfer.
- **Quality:** Checks element shape and distorted regions.
- **Convergence:** Compares key results as the mesh is refined.

### Interpret results responsibly

A contour plot is evidence only when its setup and limitations are understood.

- **Deformation:** Check direction, scale, and plausibility before focusing on stress.
- **Stress:** Inspect peaks, discontinuities, and whether the model can represent them.
- **Safety factor:** Use criteria and material data appropriate to the design basis.
- **Reactions:** Confirm force balance and constraint behaviour.

### Design review and improvement

Review is complete only when improvements are verified and documented.

- **Traceability:** Connect each issue to a requirement and evidence item.
- **Prioritisation:** Rank findings by safety, function, manufacturability, cost, and uncertainty.
- **Change:** Modify the smallest set of features that addresses the root cause.
- **Re-test:** Repeat the relevant geometry, motion, drawing, or simulation checks.

### Collaboration and release

Design communication depends on version identity and evidence traceability.

- **Version:** Create named milestones before major changes or reviews.
- **Comment:** Anchor feedback to the relevant design and decision.
- **Share:** Give only the access required and identify the current review state.
- **Release pack:** Keep model, drawings, render, analysis, assumptions, and approvals aligned.

### Lab 10 — Run a Static Stress Study and Complete a Design Review

**Goal:** Review the final design against machine specifications and recommend a controlled improvement (A11).

**Deliverable:** A static-stress study definition, result interpretation, mesh-sensitivity check, improvement, and design-review report.

#### Detailed procedure

1. Open the supplied mechanism component and create a version named Before_Simulation_Review.
2. State the design decision, failure mode, load case, and acceptance criteria before creating the study.
3. Create a Static Stress study and simplify only geometry that does not affect the load path.
4. Assign the approved physical material and verify required properties.
5. Apply constraints that represent the real mounting interfaces without over-constraining the model.
6. Apply the supplied load magnitude, direction, and location; check that reactions can balance it.
7. Generate the mesh and add local refinement near holes, fillets, and load-transfer regions.
8. Solve and inspect deformation, stress, safety factor, reactions, units, and result plausibility.
9. Refine the mesh and compare the decision-relevant values for sensitivity.
10. Make one controlled improvement, re-run the required checks, and record recommendation, uncertainty, and next physical test.

#### Acceptance checklist

- [ ] Study question and acceptance criteria are explicit
- [ ] Loads and constraints are defensible
- [ ] Mesh sensitivity is checked
- [ ] Recommendation separates evidence and assumptions

**Verification:** The study can be audited from question to recommendation, and the design improvement is supported by re-tested evidence.

## Assessment Flow

1. Complete assessment attendance.
2. Sit the WA for 60 minutes.
3. Sit the PP for 90 minutes.
4. Submit on the LMS and sign the summary record.
