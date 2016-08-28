It's possible to work with QuPath profitably for a while without knowing too much about the underlying concepts, and rely instead on it being (reasonably) intuitive for many common uses.

However, eventually you may encounter more complex analysis problems, or times when QuPath doesn't behave as you expect. Then it can be very helpful to have a deeper idea of the principles upon which it is based.  This section aims to explain these.

To give an overview of what follows, there are really two essential ideas to understand:

### The main idea: Working with objects
QuPath works with *objects*.

An *object* is a very general thing.  An example of an object would be a cell.  Or a region you have drawn.  Or a tissue microarray core.


### The second idea: Working with images
QuPath also works with *images*.  But this isn't the main idea, because QuPath doesn't particularly care for images in themselves.  They may be useful and pretty to look at, but when presented with an image the goal for QuPath is generally to turn it into a collection of objects.

For example, taking an input image of tissue, QuPath can try to take the pixels in the image and find where the cells are... and then create objects to represent each cell.

So *images* are a means to an end.  *Objects* are fundamental.

---

The following three sections expand on these ideas.  The first two deal with objects, and the third looks at images.

* [[Object-oriented analysis]]
* [[Object hierarchies]]
* [[Image processing]]

> Despite how it may seem at times as you look through this section, please be assured: nothing is willfully complex! If something here doesn't seem important, then it may help to ignore it for now and return to this page after using QuPath for longer... by which time the explanations may be clearer.