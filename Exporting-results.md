## Exporting results tables


## Exporting snapshots

*Snapshots* are basically equivalent to screenshots, but cropped to only include all or part of the QuPath window.  They are particularly useful for creating documentation (such as throughout this Wiki).

### Export window

*File &rarr; Export snapshot... &rarr; Window snapshot* will export a screenshot of the main QuPath window as it currently appears - including toolbar etc. if visible.

![Export window](images/ki67_export_window.jpg)


### Export viewer

*File &rarr; Export snapshot... &rarr; Window viewer* will export of a screenshot of whatever appears in the currently-active image viewer, but without all the other adornments of the *Window snapshot*.

![Export viewer](images/ki67_export_viewer.jpg)


## Exporting image regions

*Exporting image regions* provides a means to export pixel data as a new image, with control over the resolution of the export.  They are particularly useful for creating figures, or for extracting smaller regions from a whole slide image for use or analysis elsewhere.

> Note: It is currently only possible to export small image regions, and without pixel calibration data (i.e. pixel size in microns).  It is *not* possible to export a full whole slide image using QuPath.

![Export image dialog](images/ki67_export_dialog.jpg)


![Export image with overlay](images/ki67_export_with_overlay.jpg)


![Export image without overlay](images/ki67_export_no_overlay.jpg)