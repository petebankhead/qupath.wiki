The previous sections described the nature of objects, why they exist, and how to use them.

This section provides some practical advice for working with objects.


## Creating objects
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