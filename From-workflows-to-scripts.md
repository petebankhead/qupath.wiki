Being able to log commands in the form of a [workflow](Workflows.md) based upon the **Command history** is a reasonable first step towards achieving reproducibility in analysis, since at least it records what has been done to an image.  However, it would be rather unpleasant and slow to have to refer to this workflow and simply repeat all the same steps for every new image that should be analyzed.

Fortunately, there is a solution to this: turn the **Workflow** into a **Script**, and tell QuPath to run this script over all other images that should be analyzed in the same way.  This makes it possible to automate some or all of the analysis across multiple images.

## Generating scripts

#### An script generated from a *Workflow*
![A script generated from a Workflow](images/workflow_script_generated.jpg)

The **Command history** and any **Workflow panels** all have a **Create script** button below them.  Pressing this results in a script like that shown above to be generated.  If the **Workflow** has been edited, then these edits will be reflected in the script... otherwise, everything will be shown.


> **Why QuPath scripts are Groovy**

> The scripts produced by QuPath are created for a particular programming language: [Groovy](http://groovy-lang.org).  This was chosen because *Groovy* has a huge range of features, while closely matching the [Java](https://java.com/en/) programming language in which the majority of QuPath itself is written.  Programmers familiar with Java (or [similar](https://en.wikipedia.org/wiki/List_of_C-family_programming_languages)) languages should have little trouble learning *Groovy* quickly, while someone new to programming can also pick it up due to its support for lots of shortcuts and user-friendly features.

> Nevertheless, if someone *really* wants to use another language - perhaps *Javascript* or *Python* - then that can be done too.  See the [[Scripting]] section for more details.


### Running a script for a single image
To run a script for an image, it is simply a matter of opening both the image and the script, and selecting *Run &rarr; Run* from the menu above the **Script Editor** (i.e. the window in which the script appears).

If only part of a script should be run, rather than the entire thing, then this can be arranged by selecting the relevant part, and choosing *Run &rarr; Run selected* instead.


#### Running a script for a project
![Running a script for a project](images/workflow_run_for_project.jpg)


## Warnings for workflows
Workflows are an essential part of enabling reproducible analysis within QuPath - but be aware that they should be used with caution and attention.

**In particular, you should be aware that not every command that can possibly be run from within QuPath can (or even should) be logged.  If you want your analysis to be reproducible, you need to pay attention to which commands you use... and the order in which you use them.**

This might not be immediately obvious, but there are good reasons for it.

For example, whenever annotations are drawn by hand on an image, these are not logged because they are assumed to be only relevant for the current image.  The fact that the objects appear in the hierarchy means their existence is recorded in another way.  Commands that operate on such selected objects (e.g. to merge the annotations) are also generally not logged - because these are specific to whichever objects happen to be selected at the time.

This is usually what is wanted: the same specific annotations likely wouldn't make sense on any other image.  Steps that are manual in one image will also likely have to be manual on another image.

On the other hand, commands used for tasks such as setting stain vectors, detecting cells, computing textures or applying a classifier *are* logged.