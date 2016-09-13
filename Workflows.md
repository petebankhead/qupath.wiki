QuPath uses **Workflows** to represent sequences of steps that are run whenever an image is being analyzed.

This includes not only the commands that are run (e.g. *Cell detection*), but also the parameters that are used.

**Workflows** therefore provide a way to record and standardize how an image is (or should be) analyzed - both so that it is possible to see how the results were generated, and so the same steps can be applied to other images.


## Workflows and the *Command history*

If you have run any kind of analysis within QuPath, you will already have created a workflow - even if you didn't intend to.  This is because QuPath automatically logs many of the commands that are run in a **Command history**, to keep a record of what has been done within an image.

The **Command history** can be found by opening the **Workflow** tab of the **Analysis panel**.

#### The *Command history* within QuPath
![Command history within QuPath](images/workflow_window.jpg)

The **Command history** is an example of a workflow that reflects all (or almost all - see below...) of what has been done to the currently-open image.

Whenever a particular command is selected within this list, a table below updates to show any relevant parameters that are associated with the command, along with the values that were used.

However this is useful not only as a record: double-clicking on a command within the list (usually) results in its dialog box being opened with the same parameters - so that the command can be run again interactively if required.  It is therefore very useful when trying out a command with various settings, by making it possible to go back and revisit previous settings if needed.

> At the time of writing, not all commands can be re-run by double-clicking in the **Command history**... but this limitation should be addressed in a future software update.


### Creating new workflows

Below the **Command history** is a button **Create workflow**.

This makes it possible to create a new workflow based on the **Command history**, but differing from it in one important way: the new workflow can be edited.

> In QuPath, as in life, it is neither easy nor wise to rewrite history... because the **Command history** is supposed to be an accurate log of what was actually applied to an image.

#### Editing a *Workflow*
![A workflow panel](images/workflow_panel.jpg)

The new workflow is shown in its own panel.  Right-clicking on any entry within a **Workflow** allows some minor editing, e.g. to remove an entry or shift it up or down.


## Working with workflows

At this point, workflows may seem a bit underwhelming.  The **Command history** is useful for reproducibility, but beyond that it is not actually possible to do very much with workflows directly, or even to save edited workflows for posterity.  This will hopefully change with a future software updated.

However, even now workflows are already extremely important within QuPath because of one important feature: workflows can be turned into scripts.  This is the subject of the next section.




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
