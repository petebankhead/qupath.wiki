[Python](https://www.python.org) is an extremely popular programming language, for both full applications and quick scripts.  With the help of the [Scipy stack](https://www.scipy.org/), and various deep learning libraries, it is also becoming increasingly popular for scientific programming and image classification.


## Scripting with Jython
The easiest way to use Python with QuPath is through [Jython](http://www.jython.org).  This an implementation of Python for the Java Virtual Machine.  What this means in practice is that it lacks support for extensions written for the version of Python written in C, i.e. 'CPython'.  Unfortunately, these extensions include very useful things like Numpy and Scipy.  You can't use these with QuPath via Jython.

Consequently, Jython is of somewhat limited use in terms of linking QuPath with the outside world.  Still, it provides good scripting and file handling functionality for anyone already familiar with Python.

To get started with Jython, it may already be available under *Automate &rarr; Show script editor*, and then change the language to *Jython* under the *Language &rarr;* menu.

If Jython isn't available, you can install it simply be downloading *Jython-standalone.jar* from the [Jython downloads page](http://www.jython.org/downloads.html) and drag it onto QuPath while it is running.  The next time QuPath is restarted and the script editor is opened, the Jython menu option should appear.


## QuPath and CPython
There are several options for connecting a Java application (such as QuPath) and a full CPython installation, to enable the best of both worlds.

At this point, none of these solutions have been fully developed for QuPath/CPython integration, but below there are some suggestions regarding how to get started.  If anyone has a better solution, or has time to work on more complete integration, please do get in touch on the **forum** to share your method.


### Py4J - A Bridge between Python and Java

As the [Py4J website](https://www.py4j.org) states,

> Py4J enables Python programs running in a Python interpreter to dynamically access Java objects in a Java Virtual Machine. Methods are called as if the Java objects resided in the Python interpreter and Java collections can be accessed through standard Python collection methods. Py4J also enables Java programs to call back Python objects.

To get started, you will need to follow the Py4J [download instructions](https://www.py4j.org/install.html).  Then ensure the py4j-0.x.jar file can be seen by QuPath - if it isn't already there, drag this onto QuPath to install it as an extension.

Then you can run the following script within QuPath (once!) to start the GatewayServer used to communicate between Python and Java:
```java
import py4j.GatewayServer;
import qupath.lib.gui.QuPathGUI;

QuPathGUI qupath = QuPathGUI.getInstance();
GatewayServer gatewayServer = new GatewayServer(qupath);
gatewayServer.start();
print('GatewayServer address: ' + gatewayServer.getAddress())
```

After doing this, you can go into Python and being interacting with QuPath as follows:
```python
from py4j.java_gateway import JavaGateway
gateway = JavaGateway()
qupath = gateway.entry_point
image_data = qupath.getImageData()
path = image_data.getServer().getPath()
print('Current image path: ' + path)
n_objects = image_data.getHierarchy().nObjects()
print('Current hierarchy contains %d objects' %  n_objects)
```

(Note from Pete: This works nicely for me, except that I ran into major performance issues when trying to pass an image or anything reasonably large... I'd be happy if anyone has a better way, or can show something I did wrong...)


### Alternatives
Alternative approaches to connect QuPath with Python, which might address some of the issues above, include [JEP](https://github.com/mrj0/jep) and [JavaBridge](https://pypi.python.org/pypi/javabridge).
