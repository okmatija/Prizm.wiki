# Manual

TODO Make sure to mention the things mentioned in the README.md RE alternatives to embedding the program. i) files can be automatically reloaded when they change so you can see updates as you step through your program, ii) the Prizm window can also be made transparent and always on top so you can see the updates with side-by-side windows on with one window on top of the other (useful on laptops/small screens), iii) colors are selected based on filenames .  Also, by being a standalone program reading files on the file system makes it easy to use it in all of your projects

### Brief feature overview:

* Load `.obj` geometry from files/folders via drag/drop or via the command line
* Identify bugs in your algorithms by inspecting geometry using a UI designed to help you work quickly
* Attach text annotations to points/segments/triangles and view them in the Prizm to help you debug
* Use console commands to process loaded geometry to help you figure out more complicated bugs
* Use a convenient header file API to log .obj files from anywhere in your C++ program

For more details [see the manual](docs/MANUAL.md).

These tool are different in to Prizm in various ways: they have a wildly larger scope including modeling or geometry processing (Prizm is narrowly focussed on computational geometry debugging, and out of the box, has only very minimal modeling/processing features which help with debugging). Many of these tools are written in C++ but expose a console or scripting features using other languages (particularly Python), Prizm's perspective is that this increases complexity and it is better to use a single language, we choose Jai because of its simple/powerful feature set and ultra-fast compile-times, which means its feasible to write . Ironically not many people know Jai, or have access to it, but hopefully this changes soon when the language is publically released, in the meantime we hope Prizm is useful in its binary form.

It is not a general `.obj` model viewer.

### Loading .obj Files

Hot-reloading
Using * wildcards

Note: Prizm is not a general `.obj` model viewer. The [.obj file format](https://paulbourke.net/dataformats/obj/) is quite extensive but most of these features are not useful when debugging computational geometry algorithms and thus Prizm does not support them.  Prizm aims to load/display only vertex/point/segment/triangle geometry from .obj files, other data like curves is ignored.  By using Prizm's .obj writing API you can ensure you write files Prizm will understand.

### Inspecting .obj Files

Camera mouse controls
Focussing
Clipping sphere
Shortcuts for render modes


### Creating .obj files

The C++ API is conveniently accessed/configured via the UI and a button copies required #includes to your clipboard, absolute paths are used so that if you're using Prizm with a project with a  cannot forget to remove your debug code your


### Annotations

The annotation feature is implemented by parsing comments in the `.obj` file, carefully designed to be compatible with the obj file format

### Console commands

 by tagging functions with a `@RegisterCommand` [note](https://github.com/Jai-Community/Jai-Community-Library/wiki/Metaprogramming#notes).

 Mention it collects documentation

### Tips/Tricks

Window resizing
Window transparency + Debugger

Mimic embedded application workflows via auto-reloading, window manipulation, obj authoring API and color initialization features. Reference the README here too

# Roadmap

Prizm aims to be a carefully designed tool with a fixed architecture that you can get to know well and thus modify easily.  The following is a list, in a roughly prioritized order, of the remaining work before Prizm can be called "complete".  Once everything listed below is implemented Prizm should change with only bug fixes and minor features

- [ ] Linux platform support
- [ ] Refactor the rendering architecture to handle multiple passes and implement depth peeling
- [ ] Asynchronous file loading
- [ ] Add ability to send data between processes, perhaps via TCP sockets so this also works over the internet and between Prism instances (useful for pair programming debug sessions)
- [ ] Implement a obj writing library for Python which knows about Prizm extensions
- [ ] Refactor memory management and ensure internal datastructures are super clear/simple
- [ ] Enable toggling of window topmost state at runtime (requires updating SDL2 version >= 2.0.16)
- [ ] Add perspective cameras and various coordinate systems (left or right handed, y or z up)
- [ ] Implement hot code reloading so that the Prizm application can be modified while its running. Alternatively implement a way to save/load program state.
- [ ] MacOS platform support