# ME 2110 Competition Robot: Davy Jones' Heart

Team Arrrrrrrduino · Georgia Tech ME 2110 (Creative Decisions & Design) · Fall 2026
CAD in Onshape · renders in Blender · Teensy controller · laser-cut parts

![Blender render of the robot with mechanisms deployed](images/render-deployed.jpg)

## What this is

A 40-second autonomous robot for the ME 2110 head-to-head competition, built by a
4-person team that I led. It handles five scoring tasks on one chassis, and
competed on Nov 13, 2026 in the GTMI atrium.

This repo is a showcase: pictures, design decisions and what I'd change. It holds
no CAD files, code or course materials.

## Team

Built by Team Arrrrrrrduino: **Rylan Larson, Tyler Racek, Ethan Rester and
Willem Jaron**. The robot, its mechanisms and the poster are the whole team's work.

**My part:**
- **Team lead:** split the work into tasks, assigned owners, ran the meetings and kept the build plan on track.
- **Built:** the frame, drivetrain and Teensy mount, and the CAD in Onshape.
- **Designed:** the push-rod trigger (below).

## Push-rod trigger

When the robot hits the center tower, a rod is pushed back and releases a
rubber-band linkage. That one hit fires the mermaid arms and the Heart mechanism,
with no extra motor or solenoid. It replaced the original solenoid release.

| | |
|---|---|
| ![Onshape close-up of the push rod and hinged latch](images/pushrod-cad.jpg) | ![The same rod and latch on the built robot](images/pushrod-built.jpg) |
| CAD: the rod slides in two guide blocks and trips the hinged latch. | Built: the same rod and latch on the robot. |

![Push-rod mechanism latched and fired](images/pushrod-latched-vs-fired.jpg)

- **18 of 20** test fires triggered (90%).
- **2** mechanisms fired by one rod.
- **0** added actuators.

## Five functions, one chassis

![Labeled view of every subsystem on the final Onshape assembly](images/labeled-iso.jpg)

| Function | Mechanism | Key spec |
|---|---|---|
| Gold & jewels | Ramp + gem slide | 19 × 11 × 14 in, 23° ramp |
| Cannonballs | Solenoid drop gate | 5.5 × 4.5 × 2.25 in hopper |
| Flag | Telescoping mast, motor + winch | 55 in extended, 3:1 gearing |
| Mermaids | Push-rod linkage | 10.4 in span, rubber band |
| Davy Jones' Heart | Rack + spur-gear tongs | 5.24 in jaw closure |

| | |
|---|---|
| ![Robot folded to its starting size](images/cad-start-size.jpg) | ![Robot with the flag mast up and arms out](images/cad-deployed.jpg) |
| Start: folded to fit the starting box. | Deployed: mast up, arms out. |

![Cannonball hopper between the two towers](images/cannonball-gate.jpg)

Cannonball gate: a solenoid pulls a pin and the gate drops.

## Drivetrain decisions

| Decision | Chose | Trade-off |
|---|---|---|
| Gear ratio | Low | Less slip and stress, less speed |
| Wheel height | Low | More room for mechanisms, less clearance |
| Base shape | Rounded | Self-aligns on the center tower, less mounting space |

![Rear-quarter render showing the frame and drivetrain](images/render-rear-quarter.jpg)

## Four builds to the final robot

| | |
|---|---|
| ![Sprint 1 test rig](images/sprint1.jpg) | ![Sprint 2 plywood chassis](images/sprint2.jpg) |
| Sprint 1: solenoid and fishing-line release. | Sprint 2: plywood chassis, geared mechanism. |
| ![Sprint 3 laser-cut robot with hopper loaded](images/sprint3.jpg) | ![Final robot on the shop bench](images/final-build.jpg) |
| Sprint 3: laser-cut parts, hopper loaded. | Final: tabbed MDF towers and slides. |

![Front of the robot at the competition, controller and wiring](images/competition-front.jpg)

## Poster

![Team Arrrrrrrduino competition poster](images/poster.jpg)

## What I'd do differently

- **Worked:** the push rod fired every mechanism it was built to trigger.
- **Failed:** the flag broke mid-competition and the Heart slipped out of its frame. Both needed more full-run testing.
- **Next time:** less time in CAD and more time prototyping on the arena.
