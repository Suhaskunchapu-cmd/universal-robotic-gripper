[README.md](https://github.com/user-attachments/files/36096485/README.md)
# ☕ Universal Robotic Gripper (Granular Jamming with Coffee Grounds)

MSc Robotics & Autonomous Systems dissertation · Aston University, UK (2023–2024)

A low-cost **universal soft gripper** that can pick up objects of almost any shape without fingers or complex control. A latex membrane filled with ground coffee is pressed over an object so it moulds around it; a vacuum pump then pulls the air out, the coffee grains **jam** together and turn solid, and the gripper locks onto the object.

![Gripper demo: picking up a cube and an AirPods case](images/gripper_demo.gif)

▶️ [Watch the full demo clip](images/gripper_demo.mp4)

## The project brief

A team of two was asked to build a **universal gripper for a Kinova robotic arm** that could pick up objects of irregular shapes on its own. The work was split into two parts:

- **Gripper design and build (my part):** design a gripper that mounts directly on the Kinova arm and can hold any shape.
- **Automatic picking code (my teammate's part):** software so the arm finds and picks objects by itself. This worked in simulation but wasn't completed on the real robot, so the gripper was tested on its own.

The project was assessed individually, and this repository covers my part.

![Concept animation: the gripper on a Kinova arm picking a rock, an egg and a cube](images/concept_animation.gif)

*3D concept animation of what the full system was designed to do.* ▶️ [Watch the full 25-second animation](images/gripper_kinova_animation.mp4)

## How it works

1. **Soft state:** the coffee-filled membrane is loose and flows around the object's shape.
2. **Vacuum on:** the pump removes the air from the membrane.
3. **Jammed state:** the grains lock together, the membrane becomes rigid and grips the object.
4. **Vacuum off:** the grains loosen again and the object is released.

## My design

- **Gripper body and base designed in Fusion 360**, focused on vacuum-seal integrity, easy membrane attachment, low material use and a mount designed to fit the **Kinova robotic arm**.
- **3D printed in PETG** on a Prusa i3 MK3S+ (0.4 mm nozzle, 0.2 mm layers, 20% cubic infill, 240 °C), with light sanding and acetone-vapour treatment for better air-tightness.
- **Membrane:** tested latex, silicone and TPU; latex was chosen for its flexibility and durability.
- **Granular medium:** dark-roast ground coffee, ground to a medium-fine setting, dried and stored with silica gel to control moisture.
- **Vacuum system:** 12 V DC diaphragm pump (max -80 kPa, 4 L/min), 6 mm polyurethane tubing with push-fit connectors, an inline filter to protect the pump, and a vacuum gauge to monitor pressure.

| CAD: gripper body | CAD: base | CAD: top |
|---|---|---|
| ![](images/cad_gripper_body.png) | ![](images/cad_gripper_base.png) | ![](images/cad_gripper_top.png) |

| Printed gripper | Coffee-filled membrane |
|---|---|
| ![](images/printed_gripper.jpg) | ![](images/coffee_membrane.jpg) |

## Testing

Test objects: a 40 mm cube, a mug, a smartphone, an AirPods case, an egg and a wire. Gripping force was measured by slowly lifting each object until release, repeating each test three times.

## Key results

| Measure | Result |
|---|---|
| Durability | **100 grip cycles** with only a **3.5%** drop in gripping force |
| Repeatability score (std. dev. / mean force) | **0.04**, very consistent |
| Average conformability index | **0.85**, best on curved and irregular objects |
| Most efficient vacuum | around **-50 to -60 kPa** (peak efficiency 0.28 N/kPa) |
| Success rate by object type | **75–92%** (cubic 92%, irregular 88%, fragile 85%) |
| Total build cost | **about £145** |

A key finding: gripping force levels off beyond about -70 kPa, so running at a moderate vacuum gives nearly the same grip with much less energy.

## What I'd improve next

- Add force or tactile sensors for closed-loop control of the vacuum
- Test beyond 100 cycles and on moving objects
- Improve performance on porous and wet/slippery objects
- Combine jamming with fingers or suction cups in a hybrid gripper

## Skills used

Fusion 360 CAD · 3D printing (PETG) · pneumatics & vacuum systems · experimental design & testing · data analysis · soft robotics

---
Based on the jamming-gripper concept by Brown et al. (2010) and Amend et al. (2012). Full references are in my dissertation.
