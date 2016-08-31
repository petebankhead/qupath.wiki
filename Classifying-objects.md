The [[Detecting objects]] section looked at computing Ki67 labelling indices by counting positive and negative cells within user-defined regions of interest.  These regions had to be drawn very carefully to try to ensure that they only included tumor cells, and excluded other cell types that should not contribute to conventional scoring of Ki67.

This section builds upon this by showing how QuPath can be trained to be able to distinguish between different cell types itself.  This provides an alternative method of analysis that avoids the requirement to laboriously draw around every region that should be scored.  Instead, all cells can be detected, and then QuPath can be requested to calculate scores based only on the cells that are relevant for the application - automatically identifying and excluding the others.

As before, the concepts described in this section are general within QuPath.  They can be applied for the *classification* of all *detections* within QuPath, and not only for classifying different cell types.

> It is a good idea to read through the [[Detecting objects]] section before this one.


## Calculation of Ki67 labelling indices using trainable cell classification

### Create annotation around main region of interest

The first step is to draw a generous annotation that corresponds to a region of interest within which cells should be detected.  This can be done very quickly, and should include a mixture of both tumor and non-tumor cells for the classification to be meaningful.

> Although it is possible to create an annotation for the entire image using *Objects &rarr; Create full image annotation*, this is not really advisable.  It will lead to a lot of unnecessary processing and memory use within areas of the image that are not relevant.  *Analyze &rarr; Preprocessing &rarr; Simple tissue detection* is another possible alternative, but is also likely to result in more processing being performed than necessary.

![Ki67 image](images/ki67_auto_original.jpg)


### Run *Cell detection* command

With the annotation selected, the *Analyze &rarr; Cell analysis &rarr; Cell detection* command can be used to detect cells.

> In [[Detecting objects]], the *Analyze &rarr; Cell analysis &rarr; Positive cell detection* command was used instead.  It does not really matter which command is used in this case.  *Positive cell detection* does exactly the same thing as *Cell detection*, but has the extra step of classifying all cells as positive or negative immediately according to DAB staining intensity.  This is most useful if all detected cells should be considered the same.  Since in this case we need to classify cells as tumor or non-tumor first, we will postpone considering staining intensity until the end, whenever we know the cell types.  Therefore there is no need to look at consider staining intensity now, and therefore I have used the slightly-simpler *Cell detection* command.

If the annotation is large enough, QuPath will break it into smaller regions that it can process in parallel.  This improves the speed and reduces the memory requirements.  In this case, QuPath will overlap the regions and then try to resolve cells detected on region boundaries to avoid weird artefacts in these areas (e.g. cells being cut in half, or detected twice).

![Ki67 parallel cell detection](images/ki67_auto_parallel.jpg)

The resulting cell detection is shown below.

![Detected cells](images/ki67_auto_cells_detected.jpg)


### Viewing cell measurements

QuPath's ability to distinguish between different cell types depends upon which measurements have been made.

One way to view the measurements is by generating a results table, as described in [Detecting objects](Detecting-objects#view-cell-by-cell-results).

![Results table showing cell features](images/ki67_auto_results_detections.jpg)

However, another way to visualize cell measurements is by using the *Measure &rarr; Show measurement maps* command.

This creates a kind of 'heatmap' visualization, in which each cell is color-coded according to its value for a particular measurement.  The measurement can be selected from a list, and sliders can be used to adjust how colors are mapped to measurement values.

A particularly useful measurement for the purposes of tumor cell identification is the *Nucleus/Cell area ratio*.  This tends to be higher for tumor cells, because tumor nuclei tend to be larger than non-tumor nuclei, and more densely packed.  The *Nucleus/Cell area ratio* incorporates both of these characteristics in a single measurement.

![Measurement map for Nucleus/Cell area ratio](images/ki67_auto_map_raw.jpg)


### Calculate additional features

![Smooth features dialog](images/ki67_auto_smooth_features.jpg)

![Measurement map for smoothed Nucleus/Cell area ratio](images/ki67_auto_map_smoothed.jpg)


### Annotate regions containing different cell types

![Training cell classification](images/ki67_auto_training_first.jpg)

![Training cell classification with right-click](images/ki67_auto_training_tumor.jpg)


### Train a cell classifier based on annotations

![Training cell classification with preview](images/ki67_auto_training_updated.jpg)


### Interactively improve classification performance

![Training cell classification with shift + right-click](images/ki67_auto_training_ring.jpg)


### Apply intensity classification

![Intensity classification](images/ki67_auto_training_intensity.jpg)


### View the results

![Ki67 analysis results with cell classification](images/ki67_auto_final_markup.jpg)