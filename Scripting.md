Scripting is one of QuPath's most useful features.


### Combining manual and automated analysis

Taking into consideration the above, in cases where the analysis can't be fully automated, and some manual steps are required, the process is usually as follows:

1. Create a [Project](Projects.md) containing all the images to analyze
2. Perform all the manual steps on the first image (e.g. to draw annotations in regions of interest)
3. Perform all the 'loggable' steps within the same image (e.g. to detect and score cells), and generate a script.  At some point near the beginning of the script you will probably need a line reading ```selectAnnotations();```.  This is where all the annotations are selected for processing.
4. Perform all the manual steps needed across the other images, e.g. drawing annotations as required.  Save the data.
5. Run the script generated in step (3) for all the other images in the project.

There can of course be variations on this approach, e.g. where several automated steps are applied first using one script, then some manual steps, and finally some more automated steps with another script.





## Alternative scripting languages
