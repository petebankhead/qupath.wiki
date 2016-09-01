In [[Object-oriented analysis]] it was stated that all objects have their own measurement lists.  While this is true, these lists don't necessarily contain all the interesting measurements that they could... and again this depends on object type.

There are actually three main sources of measurements for individual objects within QuPath:

1. Measurement lists (static)
2. Shape statistics (dynamic)
3. Summary statistics (dynamic)

**Measurement lists** are static... basically just lists of measurement names and their numeric values.  These values are usually fixed when the detection is created, or added or updated by running a specific command (e.g. feature smoothing, or to add Haralick texture features).  They are mainly important as the features used to classify detections.

**Shape statistics** are calculated for each ROI.  QuPath can show the shape statistics for each annotation, adapted for the ROI type (e.g. length for lines, areas for areas, counts for numbers of points).  They are mainly important for manually measuring structures.

**Summary statistics** are calculated for each annotation or TMA core object based upon whatever is known about it.  This could be the number of child or descendent objects of a particular class, or the percentage of positive cells falling within it.  These are mainly important as the final output for biomaker scores, e.g. to provide Allred or H-scores.

When viewing a results table, the actual measurements can be pulled from any or all of these sources.  The end user generally doesn't have to care where the measurements came from, but the distinction is crucial when scripting or trying to decipher the details of what is going on.  Of particular importance, measurement lists need to be explicitly updated and so should be used for 'permanent' measurements.  The others need to be calculated dynamically.  In particular, it's essential that summary statistics are dynamic because it's usually the case that the numbers and classifications of descendent objects could change at any moment... and it's essential to ensure that when a parent object is asked for summary measurements, they are always up-to-date.