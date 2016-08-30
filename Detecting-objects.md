Previous sections described some of QuPath's tools for manually drawing regions and counting objects inside them.  While this approach may be fine for some applications, the laborious manual counting step does not scale well to handling large numbers of objects.  Here, we look at how QuPath's detection capabilities can be used to obtain results much more quickly and reproducibility - and often with higher accuracy, and less bias.

While this section focusses on detecting cells, the concepts introduced here are more general, and can be applied in QuPath for other kinds of tasks were 'detecting objects' is required.


## Semi-automated calculation of Ki67 labelling indices

The example used is the same [(Ki67 image from the OpenSlide freely-distributable test data)](http://openslide.cs.cmu.edu/download/openslide-testdata/Hamamatsu/) introduced for manual cell counting in [[Counting-cells]].  The overall goal is to determine the percentage of tumor cells that are positive for Ki67 (i.e. brown), while ignoring non-tumour cells.  This is sometimes referred to as the 'Ki67 labelling index'.

> For more information on Ki67, see for example

> Dowsett, Mitch, Torsten O Nielsen, Roger A’Hern, John Bartlett, R Charles Coombes, Jack Cuzick, Matthew Ellis, et al. 2011. “Assessment of Ki67 in Breast Cancer: Recommendations from the International Ki67 in Breast Cancer Working Group.” *Journal of the National Cancer Institute* 103 (22): 1656–64. doi:10.1093/jnci/djr393.

In this case, tumor cells are identified by manually drawing around them to create annotations, after which QuPath is able to very quickly detect the cells and calculate the positive percentage inside each annotation.

(In [[Classifying-objects]] we will look at improving on this by training QuPath to identify tumor cells itself.)

![Ki67 image](images/ki67_detecting_origin.jpg)


### Draw annotation around area of interest

![Ki67 image with annotation](images/ki67_detecting_annotation.jpg)


### Run *Positive cell detection* command

![Positive cell detection dialog](images/ki67_detecting_positive_dialog.jpg)


![Positive cell detection image results](images/ki67_detecting_final_markup.jpg)


### View cell-by-cell results

![Cell detection results table](images/ki67_detecting_results_detections.jpg)


### Analyze additional annotations if required

![Positive cell detection in parallel for multiple annotations](images/ki67_detecting_multiple_parallel_annotations.jpg)

![Multiple annotations for Ki67 image](images/ki67_detecting_multiple_rois.jpg)


### View results for each annotation

![Annotation results table](images/ki67_detecting_results_annotations.jpg)