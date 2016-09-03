As described in [[Object-oriented analysis]], objects in QuPath have (among other things):

* A name
* A classification (e.g. tumor, stroma, artefact)

The **name** is optional and can be unique for the object.  It can be important for identifying **TMA cores** (e.g. by storing the grid position) or **annotations**, but otherwise the name, frankly, doesn't matter much from a QuPath point of view.  QuPath will display and export the name, but that is about all.

The **classification** is different, and really has an impact on the processing.  This is what can distinguish an object representing a tumor cell from an object representing an immune cell, for example.  Classifications are essential for many of the [Summary statistics](Object-measurements) that QuPath computes, and detecting correct object classifications is often one of the primary tasks in analyzing an image with QuPath.


## Classification basics

### Available classifications

**Screenshot of classification list**

### Classifying annotations
Classifications can be assigned to annotations directly.

**Screenshots of Set classification, right-click and shift + right-click**

### Classifying detections
The 'normal' way to classify detections within QuPath is by training up a **detection classifier**, as described in [[Classifying objects]].  This applies machine learning techniques to automatically assign classifications based upon:

* a number of example detections for which the classification is assigned manually (by creating annotations around them)
* the measurements of each detection

There are some other options, e.g. by scripting, or using the *Classify &rarr; Classify by specific feature* command.  This makes it possible to classify detections according to one specific measurement, e.g. immune cells based upon size alone.

**Screenshots of *Classify &rarr; Classify by specific feature* **


> The above descriptions apply to 'standard' applications to date.  Classifications of TMA cores are not included, because they are not generally used.  However, by understanding the principles by which object classifications work, it is quite possible to come up with inventive uses of object classification for new applications.


## Hierarchies of classification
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