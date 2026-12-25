---
icon: file-cad
---

# Design

When designing a part, don't lose sight of the main goals - what is the design intent? Does the part have to be especially stiff? Does it need to have a certain range of motion? Outline the requirements and constraints.

If there are criteria that must be met (manufacturability, minimized weight, packaging constraints, range of motion, safety factor), find a way to quantify and record them for every design iteration. Keep your priorities straight: if weight savings are a nice-to-have, get a design that fulfills the basic requirements first before trying to optimize.

Designing is an iterative process. Never name a revision "final", because it is never final. (not Final\_final\_final either).

Have hardware in mind as well - at least a basic idea of what kind will be used (dimensions can be adjusted later).&#x20;

### CAD

CAD is computer aided design. Because designing is a process, you will constantly be making changes to your CAD. CADding well does not just mean creating models quickly - much like software, creating a good model means creating a model that can be understood and edited easily by yourself and others.

To avoid wasting time redoing a model later, it's important to make your part robust from the start. Follow the WAVE-linking guidelines in the [assembly structure doc](https://docs.google.com/document/d/15HrRm2HiU8R01lRwW0lauaZjhwGq3Oqzdrx-hO2FBW4/edit?tab=t.0), and base sketches and dimensions off of datums. Use expressions (Ctrl e in NX) to create variables for dimensions with descriptive names so they can be easily modified later without digging into the feature tree. Rename every extrude, sketch, and feature to be descriptive. A parameterized model takes practice to create, and you need to have an idea of what features/dimensions are likely to change and what aren't.&#x20;
