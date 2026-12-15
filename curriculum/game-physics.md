# Game physics curriculum

How to use: take the FIRST unchecked item, top to bottom. After publishing its lesson, change `- [ ]` to `- [x]` and append ` (published <YYYY-MM-DD>, <slug>)` to that line. If you discover something worth teaching that is not listed, append it to the Backlog section.

## Track 1: Time and motion

- [x] **Fix your timestep** — Why physics driven by a variable frame time behaves differently on every machine and how a fixed timestep with an accumulator makes it consistent. Demo: two simulations of the same bouncing balls run side by side, one variable and one fixed, while a frame-rate slider shows them drift apart. (published 2026-09-27, fix-your-timestep)
- [x] **Position, velocity, and acceleration** — How the three quantities relate and how a game updates them once per step. Demo: drag arrows to set the velocity and acceleration of a ball and watch its path and live graphs. (published 2026-09-27, position-velocity-acceleration)
- [x] **Forces and mass** — How force, mass and acceleration connect and why heavier objects respond more slowly to the same push. Demo: click to push three boxes with the same force while sliders change their mass and the size of the force. (published 2026-09-28, forces-and-mass)
- [x] **Explicit Euler integration** — How the simplest integrator works and why it slowly adds energy to a system. Demo: a step size slider drives an orbiting body that spirals outward while an energy graph climbs. (published 2026-10-17, explicit-euler-integration)
- [x] **Semi-implicit Euler integration** — Why updating velocity before position is far more stable for the same cost. Demo: an A/B view runs the same orbit with explicit and semi-implicit Euler at a shared step size slider. (published 2026-10-17, semi-implicit-euler)
- [x] **Verlet integration** — How storing the previous position instead of the velocity gives a stable integrator that is easy to constrain. Demo: choose between three integrators for a swinging pendulum and compare their energy graphs. (published 2026-10-18, verlet-integration)
- [x] **Gravity and free fall** — How constant acceleration produces a parabola and how to choose a gravity value in pixels per second squared. Demo: drop and throw a ball with a gravity slider and see its trail and fall time. (published 2026-10-18, gravity-and-free-fall)
- [x] **Jump arcs from height and time** — How to calculate gravity and launch speed from the jump height and time to peak that you want. Demo: sliders for height and time to peak redraw the jump arc and show the derived gravity and launch velocity. (published 2026-10-19, jump-arcs-height-time)
- [x] **Ground friction** — How friction slows a sliding object and how to bring it to a clean stop at zero instead of jittering back and forth. Demo: flick a box across the floor with a friction slider and a toggle between constant and proportional deceleration. (published 2026-10-20, ground-friction)
- [x] **Drag and terminal velocity** — How air resistance grows with speed until it balances gravity. Demo: drop objects with a drag slider and a toggle between linear and quadratic drag while a speed graph levels off. (published 2026-10-21, drag-terminal-velocity)

## Track 2: Collision detection

- [x] **AABB overlap tests** — How to test two axis-aligned boxes for overlap by comparing their intervals on each axis. Demo: drag two boxes and watch their shadows on the x and y axes light up when they overlap. (published 2026-10-22, aabb-overlap-tests)
- [x] **Circle against circle** — How comparing the distance between centres with the sum of the radii detects overlap and why squared distances avoid a square root. Demo: drag two circles with radius sliders and see the distance line change colour on contact. (published 2026-10-23, circle-circle-collision)
- [x] **Circle against box** — How clamping the circle centre to the box gives the closest point and the overlap test. Demo: drag a circle around a box and watch the closest point and contact normal update. (published 2026-10-24, circle-box-collision)
- [x] **Raycasts** — How to find the first thing a ray hits, the distance to it and the surface normal, as exposed by RayCast2D in Godot and Physics2D.Raycast in Unity. Demo: drag the origin and direction of a ray through a scene of boxes and circles to see the hit point and normal. (published 2026-10-25, raycasts)
- [x] **Tunnelling** — Why fast or small objects can skip through thin walls between two steps. Demo: sliders for bullet speed and wall thickness show the discrete positions jumping over the wall. (published 2026-10-26, tunnelling-through-walls)
- [x] **Swept AABB tests** — How to calculate the time of impact of a moving box so that it cannot tunnel. Demo: drag the velocity vector of a box towards an obstacle and see the entry time on each axis and the stopping position. (published 2026-10-27, swept-aabb-tests)
- [x] **Separating axis theorem** — How two convex polygons are separate if any one axis shows a gap between their projections. Demo: drag and rotate two polygons while every tested axis shows its projections and gaps. (published 2026-10-28, separating-axis-theorem)
- [x] **Minimum translation vector** — How the axis with the smallest overlap gives the direction and distance needed to push two shapes apart. Demo: overlap two polygons to see the push-out arrow, with a button that applies it. (published 2026-10-29, minimum-translation-vector)
- [x] **Contact points and normals** — What information a collision must report so that the response can be calculated. Demo: drag one box onto another at different angles and see the contact points, normal and depth drawn. (published 2026-10-30, contact-points-normals)
- [x] **Collision layers and masks** — How layers and masks decide which objects are tested against each other, as in the collision layers of Godot and the layer matrix of Unity. Demo: tick boxes in a layer matrix and watch which groups of bouncing shapes collide or pass through each other. (published 2026-10-31, collision-layers-masks)

## Track 3: Collision response

- [x] **Resolving penetration** — How to push overlapping bodies apart and how to split the correction by mass. Demo: drop boxes into each other with a toggle for equal or mass-weighted correction and a slider for correction strength. (published 2026-11-01, resolving-penetration)
- [x] **Restitution and bouncing** — How a restitution value controls the energy kept after a bounce. Demo: drop balls with a restitution slider from 0 to 1 and compare their bounce heights. (published 2026-11-02, restitution-and-bouncing)
- [x] **Impulses and momentum** — How an instant change in velocity conserves momentum when two bodies collide on a line. Demo: launch two carts at each other with mass and speed sliders and read the momentum before and after. (published 2026-11-03, impulses-and-momentum)
- [x] **Impulse resolution in 2D** — How to apply an impulse along the contact normal so that circles bounce off each other correctly. Demo: shoot a cue ball into a rack of balls with sliders for restitution and mass. (published 2026-11-04, impulse-resolution-2d)
- [x] **Contact friction** — How an impulse along the contact tangent stops objects from sliding forever. Demo: tilt a ramp with an angle slider and adjust friction until the box starts to slide. (published 2026-11-05, contact-friction)
- [x] **Sliding along walls** — How removing the part of the velocity that points into a surface lets a body slide instead of stopping. Demo: drag a velocity arrow into a wall and see it split into a removed part and a sliding part. (published 2026-11-06, sliding-along-walls)
- [x] **Tile collisions one axis at a time** — Why moving and resolving on x and then on y gives reliable collisions against a tile map. Demo: steer a box through a tile map with a toggle between separated and combined resolution to expose corner snagging. (published 2026-11-07, tile-collisions-per-axis)
- [x] **Slopes** — How to move along an angled surface and how to limit the steepest slope a character can climb. Demo: walk a character over slopes with sliders for slope angle and maximum walkable angle. (published 2026-11-08, walking-on-slopes)
- [x] **One-way platforms** — How to let a body pass up through a platform but land on it from above. Demo: jump through platforms from below with a drop-through key and a view of the rule that decides each collision. (published 2026-11-16, one-way-platforms)
- [x] **Stacking and solver iterations** — Why stacks of boxes jitter or sink and how repeated solver passes make them stable. Demo: an iteration slider from 1 to 20 changes how steady a tower of boxes stands. (published 2026-11-17, stacking-solver-iterations)

## Track 4: Character controllers and kinematic bodies

- [x] **Static, kinematic, and dynamic bodies** — How the three body types differ and when to use each, with the matching node and component types in Godot and Unity. Demo: switch a box between the three types and push it with the mouse and with other bodies. (published 2026-11-18, static-kinematic-dynamic)
- [x] **Move and slide** — How a kinematic character moves, collides and slides over several passes, like move_and_slide in Godot and CharacterController.Move in Unity. Demo: steer a character around a room while each slide pass is drawn as a coloured arrow, with a slider for the maximum number of passes. (published 2026-11-19, move-and-slide)
- [x] **Ground detection** — How to decide reliably whether a character is standing on the floor using contact normals or short downward casts. Demo: walk over ledges and slopes while toggling between ray, box cast and normal-based checks. (published 2026-11-20, ground-detection)
- [x] **Snapping to the ground** — Why characters launch off the top of slopes and how a snap distance keeps them attached. Demo: run down a hill with a snap toggle and a snap distance slider. (published 2026-11-21, snapping-to-ground)
- [x] **Steps and stairs** — How a character can climb small ledges without jumping. Demo: walk into steps of different heights with a step height slider. (published 2026-11-22, steps-and-stairs)
- [x] **Moving platforms** — How a rider is carried by a platform and keeps the velocity of the platform when jumping off. Demo: ride horizontal and vertical platforms with toggles for carrying and velocity inheritance. (published 2026-11-23, moving-platforms)
- [x] **Pushing crates** — How a kinematic character passes motion to dynamic bodies. Demo: push crates of adjustable mass with a slider for push force. (published 2026-11-24, pushing-crates)
- [x] **Triggers and sensors** — How overlap areas detect entering and leaving without blocking movement, as with Area2D in Godot and trigger colliders in Unity. Demo: drag a character through zones and watch enter, stay and exit events appear in a log. (published 2026-11-25, triggers-and-sensors)

## Track 5: Springs, constraints, and soft bodies

- [x] **Springs and the law of Hooke** — How a spring pulls back in proportion to how far it is stretched. Demo: drag a weight on a spring and release it with sliders for stiffness and rest length. (published 2026-11-26, springs-hookes-law)
- [x] **Damping** — How damping removes energy and what under-damped, critically damped and over-damped motion look like. Demo: a damping slider changes the motion of a spring and its position graph. (published 2026-11-27, spring-damping)
- [x] **Stiff springs and instability** — Why very stiff springs explode at large timesteps and how substeps tame them. Demo: raise a stiffness slider until the system blows up and then add substeps to make it stable again. (published 2026-11-28, stiff-springs-substeps)
- [x] **Distance constraints** — How moving positions directly keeps two points a fixed distance apart. Demo: drag one end of a rigid stick with a slider for constraint iterations. (published 2026-11-29, distance-constraints)
- [x] **Ropes and chains** — How a line of Verlet points joined by distance constraints behaves like a rope. Demo: drag the end of a rope with sliders for segment count and iterations and a toggle to pin one end. (published 2026-11-30, ropes-and-chains)
- [x] **Cloth** — How a grid of points and constraints forms cloth that hangs and swings. Demo: drag a hanging cloth with a wind slider and a toggle that lets it tear. (published 2026-12-01, cloth-grid-tearing)
- [x] **Soft bodies** — How a ring of points with springs and internal pressure makes a squashy blob. Demo: drop and drag a blob with pressure and stiffness sliders. (published 2026-12-02, pressure-soft-bodies)
- [x] **Rotation, torque, and moment of inertia** — How forces applied away from the centre of mass make a body spin. Demo: click anywhere on a floating box to apply an impulse and see the resulting spin and movement. (published 2026-12-03, rotation-torque-inertia)
- [x] **Joints and angle limits** — How pin and hinge joints connect bodies and how limits restrict their swing. Demo: drag a chain of linked bars with sliders for the minimum and maximum joint angle. (published 2026-12-04, joints-angle-limits)
- [x] **Ragdoll basics** — How a character made of limbs, joints and limits collapses believably. Demo: drag and drop a stick figure ragdoll with a toggle for joint limits. (published 2026-12-05, ragdoll-basics)

## Track 6: Scale, special simulations, and determinism

- [x] **Broad phase with a uniform grid** — How sorting bodies into grid cells avoids testing every pair. Demo: a slider sets the number of balls and a toggle switches between brute force and grid while a counter shows the pair tests. (published 2026-12-06, broad-phase-grid)
- [x] **Quadtrees** — How a tree that subdivides crowded areas speeds up spatial queries. Demo: click to add points and drag a query box to see which nodes are visited. (published 2026-12-07, quadtrees-spatial-queries)
- [x] **Sweep and prune** — How sorting box edges along one axis finds overlapping pairs quickly. Demo: drag boxes and watch their sorted intervals on the x axis and the list of candidate pairs. (published 2026-12-08, sweep-and-prune)
- [x] **Sleeping bodies** — How resting bodies are put to sleep to save work and what wakes them up. Demo: drop boxes that turn grey when asleep, with a sleep threshold slider and a click to wake them. (published 2026-12-09, sleeping-bodies)
- [x] **Projectiles and ballistic aiming** — How to calculate the launch angle needed to hit a target at a given speed. Demo: drag a target and adjust the launch speed to see both the low and the high arc. (published 2026-12-10, ballistic-aiming-angles)
- [x] **Orbits and gravity wells** — How inverse-square attraction produces orbits, slingshots and crashes. Demo: drag to launch a satellite around a planet with a slider for the mass of the planet. (published 2026-12-11, orbits-gravity-wells)
- [x] **Buoyancy** — How the submerged volume of a body produces an upward force and how water drag settles it. Demo: drop boxes into water with sliders for density and water drag. (published 2026-12-12, buoyancy-floating-boxes)
- [x] **Top-down car basics** — How separating forward and sideways velocity gives grip, drift and steering. Demo: drive a car with the keyboard and a grip slider that moves it from rails to ice. (published 2026-12-13, top-down-car-grip)
- [x] **Particle systems** — How thousands of simple bodies with short lives create sparks, smoke and debris cheaply. Demo: an emitter that follows the mouse has sliders for rate, gravity, drag and bounce. (published 2026-12-14, particle-systems-emitters)
- [x] **Interpolating render state** — How blending the last two physics states removes stutter when the render rate and the physics rate differ. Demo: a toggle turns interpolation on and off for a moving object with sliders for physics rate and display rate. (published 2026-12-15, interpolating-render-state)
- [ ] **Determinism and replays** — What makes a simulation repeat exactly from the same inputs and what breaks it. Demo: record your inputs and replay them with toggles for fixed timestep and seeded randomness to see when the replay diverges.
- [ ] **Network-friendly physics** — How client prediction and server reconciliation hide latency by using a deterministic step. Demo: move a character with sliders for latency and packet loss and toggles for prediction and reconciliation.

## Backlog

- **Asymmetric jumps** — A stronger gravity on the way down and cutting the jump short when the button is released, each derived from a designed height and time. Demo: compare a symmetric and an asymmetric arc with sliders for fall gravity and a hold-to-jump-higher button.
