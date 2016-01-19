### Atlas representation

At the moment, the extent of an atlas is represented by `west`, `south`, `east` and `north` members in the `Atlas` model.  This works fine for non-rotated atlases, but it's not that helpful for rotated atlases.  As an alternative, I'd suggest the representation in the following diagram:

![Rotated atlas](https://github.com/Cadasta/fp-web/blob/master/notes/rotated-atlas.png)

This has a **base point** (*x*, *y*), a **rotation angle** &theta;, and two lengths, the **parallel length**, *L*<sub>&#x2225;</sub>, parallel to the direction of the rotated *x*-axis (used as the reference for the rotation angle) and the **orthogonal length**, *L*<sub>&#x27C2;</sub>, orthogonal to the rotated *x*-axis.

This parameterisation allows for representation of any rotated atlas in an unambiguous way.

The existing `west`, `south`, `east` and `north` values are then repurposed to represent the bounding box of the rotated atlas.  This has two benefits:

1. Migration of existing non-rotated atlases is easy: `west`, `south`, `east` and `north` are unchanged and the new *x*, *y*, &theta;, *L*<sub>&#x2225;</sub> and *L*<sub>&#x27C2;</sub> values are easily calculated.

2. The bounding box of the atlas is used to determine which base map tiles need to be downloaded to render the atlas, so we need to calculate and store this information somewhere anyway.


### UI behaviour

There are two aspects to this: the control or controls used to rotate atlases, and the way that rotation of atlases interacts with the display of the page composer grid overlay.

The first thing to consider is what constraints we're imposing on the grid display.  In Lindsey's "locked" mode, the whole of the page composer grid is always visible; in the "unlocked" mode, the grid may only be partially visible.  *It turns out that I have the description of these modes wrong &ndash; the rest of the ideas here should be understood as being based on these theoretical "locked" and "unlocked" modes...*

If we want to maintain the behaviour of the "locked" mode when we have atlas rotation, then we need to impose the constraint that the whole of the page composer grid remains visible as it's rotated.  Suppose that the page composer grid nearly fills the map viewport; we then rotate the atlas by 45&deg;.  It's likely that this will lead to the bounding box of the grid spilling out of the map viewport.  If we want to maintain the "all visible" constraint, we thus need to zoom the map viewport out to accommodate the rotated page composer grid.  We may also want to zoom the map viewport in if the page composer grid is rotated so its bounding box becomes smaller &ndash; perhaps we should maintain a fixed margin around the bounding box of the page composer grid when we're in "locked" mode? 

In "unlocked" mode, there's no effective constraint on the view of the page composer grid, so we should be able to rotate without needing to zoom.

A second and related constraint is that the "rotate" control should *only* rotate the page composer grid, it should *not* resize it.  In this context, the most natural conception of "size" is the size in map coordinates, not the size in screen coordinates, so it makes sense that the size of the page composer grid on the screen should be able to change as the map zooms.

From these considerations I draw the following conclusions about the UI controls that we should use:

Because the map viewport may zoom in "locked" mode, and because the portion of the page composer grid that's visible in "unlocked" mode is arbitrary, the UI control to rotate the grid should *not* be an affordance on the page composer grid, since it has the potential to move around as the grid rotates and the viewport zooms.  The only way this wouldn't the case is if the affordance is fixed in the centre of the map viewport and we rotate around it.  But that means having some sort of rotator control stuck right in the middle of the map viewport, which doesn't seem like a good solution.

The alternative is to have an off-map UI control, as is currently done for the row and column counts.  I'd probably make this a range slider from -90&deg; to 90&deg; (using icons to show which sign is clockwise and which is counterclockwise!) with a "sticky" zero to help with resetting to a non-rotated state.

We should rotate about the centre of the page composer grid, to simplify the calculations needed to maintain the "all visible" constraint in "locked" mode.


### Printing rotated maps


### Processing rotated snapshots


### Tiling rotated atlases