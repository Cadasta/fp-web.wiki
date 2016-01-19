There are X bits to this:

### Atlas representation

At the moment, the extent of an atlas is represented by `west`, `south`, `east` and `north` members in the `Atlas` model.  This works fine for non-rotated atlases, but it's not that helpful for rotated atlases.  As an alternative, I'd suggest the representation in the following diagram:

![Rotated atlas](https://github.com/Cadasta/fp-web/blob/master/notes/rotated-atlas.png)

This has a **base point** (*x*, *y*), a **rotation angle** &theta;, and two lengths, the **parallel length**, *L*<sub>&#x2225;</sub>, parallel to the direction of the rotated *x*-axis (used as the reference for the rotation angle) and the **orthogonal length**, *L*<sub>&#x27C2;</sub>, orthogonal to the rotated *x*-axis.

This parameterisation allows for representation of any rotated atlas in an unambiguous way.

The existing `west`, `south`, `east` and `north` values are then repurposed to represent the bounding box of the rotated atlas.  This has two benefits:

1. Migration of existing non-rotated atlases is easy: `west`, `south`, `east` and `north` are unchanged and the new *x*, *y*, &theta;, *L*<sub>&#x2225;</sub> and *L*<sub>&#x27C2;</sub> values are easily calculated.

2. The bounding box of the atlas is used to determine which base map tiles need to be downloaded to render the atlas, so we need to calculate and store this information somewhere anyway.


### UI behaviour


### Printing rotated maps


### Processing rotated snapshots


### Tiling rotated atlases