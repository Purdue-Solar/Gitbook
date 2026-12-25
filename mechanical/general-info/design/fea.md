---
description: Finite Element Analysis
---

# FEA

### What is FEA?

FEA stands for finite element analysis. When we want to check whether a part will break under specific conditions, the faster and cheaper alternative to actually manufacturing your part and taking a hammer to it is the use of simulations. There are multiple softwares for this: NX, Ansys ([set-up here](../../../readme/other-resources/ansys-installer-guide.md)), even Fusion 360 has it built-in. Ansys is considered best for complex parts like suspension uprights, whereas NX can do the job just fine for a bracket.

### Bracket FEA and Handling Singularities

Guide to setting up FEA for a bracket and how to model bolt heads to remove singularities that create misleading results - uses NX.

{% embed url="https://docs.google.com/document/d/1ML67wC6VBsNgy_kUBCfboLjE-vUDyzjcgVrQ9ti0Rt8/edit?tab=t.0" %}

### How-To FEA in Ansys with Trailing Arm

Mentioned towards the end of this doc is multi-part FEA, which involves modeling bolted connections in a simulation. In general we shy away from this and tend to use hand calculations on bolts and other hardware, then simulate multiple parts as one body for FEA.

{% embed url="https://docs.google.com/document/d/1dKy5kfcKcXjo2Dj3Jm0WrNR1NqdRMkksO7lTWpydrYE/edit?tab=t.0" %}
