# Generative TuneShrooms

This repository contains a Grasshopper3D definition for generating TuneShrooms - Fully 3D printed mushroom shaped midi-controllers.

This is Part of the [Printegrated Circuits](https://github.com/ollyoid/Printegrated-Circuits) Research Project as a demonstration of Customizable interactive object design. 

> [!WARNING]
> This is research code. It is not robust but merely meant to act as a proof of concept to encourage others to further explore these concepts.

## Overview of design Process
Tuneshroom design happens in several stages, informing the final model

### Profile Creation
The basic mushroom body is defined as a solid of rotation of two profiles; the cap and the stem. These can be modified directly in the rhino environment
![Profile specification](img/profile.gif)

### PCB Placement
A cavity for the embedded PCB is placed manually using a HumanUI element. This is done by specifying a point in the Rhino environment. This is the anchor and can be moved around
![Cavity Placement](img/placement.gif)

### Fan Out
After adding the PCB, points for each of the connections are defined, such that the tool knows that each point corresponds to a pad. This step makes sure that a conductive trace is printed within the layer so that the the pad can be connected to a vertical conductive trace routed in a later stage. If the contacts aren't fanned-out, then there wouldn't be enough clearance between traces for the vertical conductive pathways.

![traces](img/fanout.gif)

### Pad Placement
The TuneShrooms Pads are randomly positioned according to a specific seed. they are just defined as spheres. In order to make sure that adjacent pads are not touching, a Kangaroo Physics goal to avoid sphere collision is used
![Pad Placement](img/pads.gif)

### 3D Routing
Finally the ends of the fanout are connected with the centres of each of the touch pads. this is then dynamically relaxed in order to find the shortest path between the two such that adjacent traces have enough clearance from each other. This step is defined using a custom C# kangaroo goal.
![Routing](img/routing.gif)

