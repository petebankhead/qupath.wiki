***This section is still in note form... and likely quite incomprehensible...***

Digital images are composed of pixels.  Pixels are essentially numeric values, often derived from 'amounts of detected light', which can be visualized as colors on a computer monitor.  When we *look at* these colors on the monitor, we don't *see* the numeric values of the individual pixels, but rather we *see* the shapes and structures that the colors suggest: the nuclei, glands, blood vessels, muscle, overall tissue, for example.

These shapes and structures are what QuPath represents as *objects*.  For a human, it's easy to see the objects in an image, since humans are rather good at pattern recognition.  For QuPath, it is not so easy.  However, if QuPath is able to find the objects then it is able to count, compare and quantify them with a speed and objectivity that is vastly better than that which a human could manage.

Consequently, the primary challenge of image processing and analysis using QuPath is to turn raw image data (pixel values) into objects.

## The objective of creating objects

The purpose in turning images into objects is that objects are easier to summarize, quantify and interpret.  This is what is needed for deeper understanding and new insights.

QuPath objects are quite simple in themselves.  Nevertheless, they form the building block of a complex representation of the contents of the image.  There is also a lot to be known about objects and their relationships to one another.

At the most basic level, each object in QuPath has:

* A name
* A classification (e.g. tumor, stroma, artefact)
* A region of interest (ROI)
* A list of measurements

The classification is often very important.  Taking the example where each object is a cell, the classification is what distinguishes between cells of different types, e.g. tumor and immune cells.  Knowing the classification makes it possible to do more interesting things, e.g. to count the numbers of each class of cell, or measure the distance from each cell to the closest cell of a different class.  This second example also needs to use the ROI, since this gives the positional information needed to determine distances.

In addition to the above, each object also has two other properties:

* A parent object
* A list of 'child' objects

These store the relationships between different objects, in a hierarchical (or 'family-tree-like') way.  This makes it possible to use simple objects as the building blocks for more complex structures within QuPath.  For example, an entire tissue section could be considered as one (large) object, and inside it there might be tens of smaller child objects representing different structures (e.g. glands, stromal regions), and inside each of these there may be hundreds of further child objects that are smaller still - the individual cells.  There might even be additional, subcellular structures.

Not every analysis application needs this hierarchy information, but QuPath provides the tools to represent it - just in case.

> To summarize the story so far, the first goal of using QuPath is to turn images into objects.  Classifications for objects, and relationships between objects, then also need to figured out.  Once that has been done, working with QuPath becomes a matter of exploring these relationships and answering whatever questions the analysis was originally intended to address.


## Seeing objects in action
Images might only be a means to an end for QuPath, but looking at pictures is still immensely important for us to be able to tell what QuPath is up to.  For this reason, QuPath contains extensive tools to display image data in different ways - including methods to convert objects into images that can help us to visualize them in new ways.

* GIVE EXAMPLE DATASET TO OPEN & VIEW

The ROI for each object is drawn on top of the image.

* *Show measurement maps*
* *Show measurement tables, and click*
 * *Sort by columns*


## Objects and their types

As described above, objects can relate to very different things, e.g. cells, hand-drawn regions, tissue microarray cores.  Classifications can be used to distinguish between objects, but this doesn't deal with these kinds of distinctions.  For example, it might be desirable to hand-draw a region and classify it as tumor - but it's not comparable to a detected tumor cell with the same classification.  Therefore there needs to be another way to distinguish between types of object.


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


## Working with objects

Generally, you want to create TMA cores or annotations first when analyzing an image.  You may then want to add detections within these.  Often, this is already be sufficient to generate the results that are needed.  For some more complex applications further steps might be included to add/remove objects of different types - e.g. by merging tiles to create new annotations, or identifying and removing detections that are not of interest.


### Editing & locking objects

Once created, detections can't be edited.  Annotations and TMA cores can usually be edited, for example by moving or resizing them.  However this isn't always the case, because sometimes editing an existing annotation or TMA core accidentally could confuse things.  The main example is if detections are made within a TMA core or annotation, then we normally want the parent to remain fixed in place from that point on - and not shifted arbitrarily to no longer coincide with the detection it contains.  For this reason, TMA cores and annotations can sometimes be locked.  Locking almost always takes care of itself without you needing to worry about it, but if you want more control then right-clicking on an annotation gives an option to lock or unlock it.

![Unlocked annotation](images/annotation_unlocked.jpg)

*The annotation on the left is selected and unlocked.  You can tell because the little squares are 'handles' useful for resizing.*

![Locked annotation](images/annotation_locked.jpg)

*The annotation on the right is selected and locked.  Note: no little resizing handles. It was locked because it was used as the ROI when creating the detections inside.*

![Unlocking an annotation](images/annotation_being_unlocked.jpg)

*Right-clicking on a locked annotation gives the option to unlock it...*

![Causing trouble by moving an unlocked annotation](images/annotation_unlocked_bad.jpg)

*...although you probably don't want to do this, since then moving the newly-unlocked annotation can be confusing.*


Finally, another important different between annotations/TMA cores and detections/tiles is in terms of measurements.  Summary measurements can be calculated from annotations and TMA cores.  Some of these measurements are computed based upon counting the detections contained within them, and looking at the classifications.

* GIVE EXPLORATORY EXAMPLE
* *Show annotation view*
* *Show hierarchy view*




## Creating & classifying objects

For example, suppose the goal of some analysis is to find and count all the immune cells within a fixed distance (say, 50 µm) of the nearest tumor cell.  To do this, it's necessary to first create a collection of objects, one for each cell.

, because an goal in the analysis might be to find and count all the tumor cells or immune cells.  So that means finding all the objects with the 'immune cell' classification


The way objects usually come about is by identifying a region of interest (either by drawing it by hand, or automatically detecting it), and then allowing QuPath to create a new object for that ROI.  At this point, the name and classification are probably not set.  Also, the list of measurements might be empty - or else QuPath may have made some measurements for you.  For example,



The name usually isn't very important - it can just be helpful for the user to identify between objects.




A type (e.g. detection, annotation, TMA core)





## Hierarchies of classifications
Unfortunately there is a hidden element of complexity when it comes to classifications, from which I would prefer to spare you - but we're in too deep now to go back.

As described above, objects each have a single classification.  This is fine for many applications, but sometimes it isn't enough.  For example, an epithelial cell might also need an intensity classification, or a designation as benign or malignant.  Assigning completely separate classifications ("Benign epithelial" and "Malignant epithelial") are possible, but there is something deficient in using separate classifications when there is a deeper relationship to preserve.

The solution QuPath gives is to allow classifications themselves to have parents and derived classes.  Therefore a cell could have the classification "Tumor: Positive".  Here, the base classification is "Tumor".  The sub-classification is "Tumor: Positive".  It's possible to count all the tumor cells by checking all the base classifications.  It's also possible to count all the positive tumor cells by comparing all the sub-classifications.

Note: I referred to the sub-classification as being "Tumor: Positive" and not just "Positive".  The reason is that a cell classified as "Stroma: Positive" has a completely different sub-classification, that derives from it being a "Stroma" cell in the first place.

In principle, it's possible to have longer lists of sub-classifications, e.g. "Tumor: Positive: Strong".  The object itself stores the sub-classification with the most information, but it's always possible to check the ancestors of the classification to see where it comes frome.


> It may have been a good idea to allow objects to have multiple classifications, but QuPath wasn't designed to allow this for two reasons:
* I didn't think of it at the start (the reason for many things)
* After I did think of it, I decided it would be too difficult to manage

> The approach that has been taken reduces risk of these issues by ensuring that each sub-classification has to be descended from the base.  This means same cell can't be both "Tumor" and "Stroma".  If the user really wanted to, there could be a "Tumor: Stroma" classification - but the base would still be "Tumor", and it wouldn't be the same as a "Stroma: Tumor" classification.

> In other words, there is still considerable flexibility with the current approach.  It can still be abused to result in meaningless classifications, but it's hard to do by accident than it would be if multiple classifications per object were allowed.



## Methods of measurements
At the beginning, I stated that all objects have their own measurement lists.  While this is true, these lists don't necessarily contain all the interesting measurements that they could... and again this depends on object type.

There are actually three main sources of measurements for individual objects within QuPath:

1. Measurement lists (static)
2. Shape statistics (dynamic)
3. Summary statistics (dynamic)

**Measurement lists** are static... basically just lists of measurement names and their numeric values.  These values are usually fixed when the detection is created, or added or updated by running a specific command (e.g. feature smoothing, or to add Haralick texture features).  They are mainly important as the features used to classify detections.

**Shape statistics** are calculated for each ROI.  QuPath can show the shape statistics for each annotation, adapted for the ROI type (e.g. length for lines, areas for areas, counts for numbers of points).  They are mainly important for manually measuring structures.

**Summary statistics** are calculated for each annotation or TMA core object based upon whatever is known about it.  This could be the number of child or descendent objects of a particular class, or the percentage of positive cells falling within it.  These are mainly important as the final output for biomaker scores, e.g. to provide Allred or H-scores.

When viewing a results table, the actual measurements can be pulled from any or all of these sources.  The end user generally doesn't have to care where the measurements came from, but the distinction is crucial when scripting or trying to decipher the details of what is going on.  Of particular importance, measurement lists need to be explicitly updated and so should be used for 'permanent' measurements.  The others need to be calculated dynamically.  In particular, it's essential that summary statistics are dynamic because it's usually the case that the numbers and classifications of descendent objects could change at any moment... and it's essential to ensure that when a parent object is asked for summary measurements, they are always up-to-date.



## Programming terminology

The following table is really only of use to anyone who will be scripting using QuPath.  It relates the different object types back to the Java classes where they are implemented.

| Java name | Description |
|-----------|-------------|
| PathObject | A general object.  This is 'abstract', meaning you can't make PathObjects directly - rather, you make one of the more specific types below. |
| PathDetectionObject | An 'detection PathObject'.  Usually something small and detected by QuPath itself, e.g. a nucleus or cell.  PathDetectionObjects are usually created inside some larger parent object, e.g. an annotation or TMA core. |
| PathAnnotationObject | An 'annotation PathObject'.  Usually hand-drawn by the user, but sometimes also created by a detection command where a larger region of interest is needed, e.g. to represent an entire region of tissue that contains cells (PathDetectionObjects) inside. |
| TMACoreObject | An 'TMA core PathObject'.  Used only for TMA analysis.  Has a extra *isMissing* property that is used to indicate a core that shouldn't be analyzed or included in output results. |
| PathRootObject | Generally not something to worry about.  This sits at the base of the hierarchy, so that every other object has a parent.  But otherwise is 'invisible' and doesn't have any other useful properties. |


| Java name | Description |
|-----------|-------------|
| PathClass | Represents a classification. |
| PathClassFactory | Where PathClasses are made.  The reason to visit the factory, rather than make PathClasses directly, is because the factory ensures that you end up with the same PathClass as the one you ask for - and duplicates aren't allowed.  For example, if you ask for a 'Tumor' PathClass from the factory, it will always provide the same one.  This makes it easier to compare if two objects have the same or different classifications.  |