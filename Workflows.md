QuPath uses **Workflows** to represent sequences of steps that are run whenever an image is being analyzed.

This includes not only the commands that are run (e.g. *Cell detection*), but also the parameters that are used.

Workflows provide a method to record and standardize how an image is (or should be) analyzed - both so that it is possible to see how the results were generated, and so the same steps can be applied to other images.


## Workflows and the *Command history*

If you have run any kind of analysis within QuPath, you will already have done most of the work involved in creating a workflow - even if you didn't intend to.  This is because QuPath automatically logs many of the commands that are run in a **Command history**, to keep a record of what has been done within an image.

The **Command history** can be found by opening the **Workflow** tab of the **Analysis panel**.


## Logging commands

While an image is being analyzed within QuPath, many of the commands are being logged in the background - along with the parameters that were used in running the commands.

These logged commands can be seen by opening the **Workflow** tab of the **Analysis panel**.  The log is seen under the title **Command history**.

#### The *Command history* within QuPath.
![Command history within QuPath](images/workflow_window.jpg)

The **Command history** contains a list of commands that were previously run on the current image.  Whenever a command is selected within this list, a table below updates to show any relevant parameters that are associated with the command, along with the values that were used.

Double-clicking on a command within the list (usually) results in its dialog box being opened with the same parameters - so that the command can be run again interactively if required.

> At the time of writing, not all commands can be re-run by double-clicking in the **Command history**... but this limitation should be addressed in a future software update.


### Creating workflows

Below the **Command history** is a button **Create workflow**.  This generates a panel that (currently) looks remarkably similar to the **Command history** itself, but differs in one important way: it can be edited.

> Because it is designed to be a log of the commands that were actually run, the **Command history** itself cannot be edited... otherwise the log wouldn't be very trustworthy.

#### A *Workflow* panel
![A workflow panel](images/workflow_panel.jpg)

Right-clicking on an entry within a **Workflow** allows some minor editing, e.g. to remove an entry or shift it up or down.


## Generating scripts

Being able to log commands is a reasonable first step towards achieving reproducibility in analysis, since at least it records what has been done to an image.  However, it would be rather unpleasant and slow to have to refer to this log and simply repeat all the same steps for every new image that should be analyzed.

Fortunately, there is a solution to this: turn the **Workflow** into a **Script**, and tell QuPath to run this script over all other images that should be analyzed in the same way.  This makes it possible to automate some or all of the analysis across multiple images.

> Since **scripts** are written in the form of code that is much more computer-friendly than it is human-friendly, they aren't particularly appealing - especially to non-programmers.  Future versions of QuPath might try to hide scripts from view more, so that **Workflows** can be run directly... but currently, I'm afraid it's necessary to go through the process of creating a script to achieve automation.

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


### Combining manual and automated analysis

Taking into consideration the above, in cases where the analysis can't be fully automated, and some manual steps are required, the process is usually as follows:

1. Create a [Project](Projects.md) containing all the images to analyze
2. Perform all the manual steps on the first image (e.g. to draw annotations in regions of interest)
3. Perform all the 'loggable' steps within the same image (e.g. to detect and score cells), and generate a script.  At some point near the beginning of the script you will probably need a line reading ```selectAnnotations();```.  This is where all the annotations are selected for processing.
4. Perform all the manual steps needed across the other images, e.g. drawing annotations as required.  Save the data.
5. Run the script generated in step (3) for all the other images in the project.

There can of course be variations on this approach, e.g. where several automated steps are applied first using one script, then some manual steps, and finally some more automated steps with another script.
