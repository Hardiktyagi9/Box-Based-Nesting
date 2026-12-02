# Box-Based-Nesting
Nesting combines multiple parts of the same orientation in a custom insert to cut wasted box space. Each selected orientation is tested on its own against every box, and the solution with the most components per box at the lowest cost is recommended.
Nesting is the packaging approach where several parts of the same orientation are grouped together and placed in a custom insert inside the box. The insert is built from horizontal layers, vertical cavity walls and slotting, and the aim is to use the box space better than packing one part per cell.

How it works in the tool

The engineer uploads a 3D file or enters dimensions, and the tool reads the maximum X, Y and Z. These can be edited.
The tool generates the stable orientations, and the engineer can add manual ones at other angles. The engineer picks the orientations to test.
For each selected orientation, the tool nests that orientation on its own. It does not mix orientations, so each result is named "Nesting · Orientation 1", "Nesting · Orientation 2" and so on.
Each nested layout is tested against every standard box and the engineer's own box. The tool applies wall and part clearances, insert styles (rectangular and diamond cut, with slotting), layers and separators, and the payload and quantity limits.
The solutions are ranked by components per box, then lowest cost per component. The top one is marked Recommended.

What the engineer sees

A 3D box diagram with the nested parts, layers, separators and cavity walls.
Metrics: components per box, box space utilisation and cost per part.
A recommended truck with its loading diagram, truck utilisation and total emissions.
The option to open the layout in the 3D Custom Studio to move parts, add layers, change separators, and set slotting and cut-outs.

When it fits
Parts that leave unused space around them, such as parts with shafts, brackets or loops, and parts that can interlock in a custom insert. Compact, near-uniform parts are better served by single-piece packaging.

Current limits

Bounding boxes only: the prototype counts bounding boxes, with two parts of the same orientation per nested unit. It therefore shows no extra benefit over single-piece packaging. A real nesting gain needs geometry-based interlocking, which is out of scope for this release.
Part categories: the part categories in the PRD are target logic and are not implemented.
