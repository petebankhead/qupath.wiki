As described previously, objects can relate to very different things, e.g. cells, hand-drawn regions, tissue microarray cores.  Classifications can be used to distinguish between objects, but this doesn't deal with these kinds of distinctions.  For example, it might be desirable to hand-draw a region and classify it as tumor - but it's not comparable to a detected tumor cell with the same classification.  Therefore there needs to be another way to distinguish between types of object.


### Annotations, detections & TMA cores


Currently, there are four main object types within QuPath, which are:

| Type | Example | Description |
|------|---------|-------------|
| Annotation | Hand-drawn ROI, Tissue ROI | Usually hand-drawn by the user, but sometimes also created by a detection command where a larger region of interest is needed, e.g. to represent an entire region of tissue. |
| Detection | Nucleus | Usually something small and detected by running a QuPath command, e.g. a cell nucleus. |
| TMA core | TMA core | Used only for TMA analysis.  Has a extra *isMissing* property that is used to indicate a core that shouldn't be analyzed or included in output results. |

The distinction between objects is very important for how they are represented, behave and are displayed.

For example, in a whole slide image there can easily be millions of detected cells.  It's essential that these are stored and displayed efficiently.  They should also get smaller when zooming out to low magnifications.  They may be viewed as outlines, but are often displayed 'filled-in'.

Annotations are different.  There wouldn't typically be more than a hundred or so per image (and often far fewer).  They may be viewed as 'filled-in', but are more often displayed as outlines to avoid obscuring the image below.  Also, they represent larger regions of interest, which should remain visible when viewing the image at low magnification.  This means the thickness of their outlines needs to be adjusted depending on magnification to avoid them disappearing when zoomed out.

Generally, annotations are for defining larger regions, and detections are made inside them.  When this happens, detections are stored in the 'child list' of the annotation.  The annotation is stored in the 'parent' property of each detection.  That way, every annotation knows about the detections it contains, and every detection knows about the annotation it belongs to.  This is described in more detail in [[Object hierarchies]].

* SHOW DIAGRAM


It's possible to independently change whether TMA cores, annotations or detections are displayed, and also to independently change whether annotations or detections are shown as outlines or filled.  In terms of display, tiles more or less follow detections and use the same commands to control them, since you generally only have one or the other.

* SHOW ICONS


### Special examples of detections


| Type | Description |
|------|-------------|
| Cell | This has two ROIs - the main one represents the cell boundary, while a second (optional) ROI represents the nucleus. |
| Tile | Differs from a standard detection, in that a tile has less intrinsic 'meaning' in itself - i.e. it does not directly correspond to a recognizable structure within the image. Used to represent a (usually small) region of an image suitable for classification. Larger objects can be created by merging tiles with the same classification together. This is one way to automatically create annotations for regions of interest. |
