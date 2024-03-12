Prizm
=====

Prizm is a tool for debugging computational geometry algorithms using a simple workflow:

1. Write debug files using the [obj format](https://paulbourke.net/dataformats/obj/)
2. Inspect the files to find bugs

There are many tools which can be used to implement this workflow (e.g., [MeshLab](https://www.meshlab.net/), [Polyscope](https://polyscope.run/), [ParaView](https://www.paraview.org/), [Meshmixer](https://meshmixer.com/), [Graphite](https://github.com/BrunoLevy/GraphiteThree), [VisIt](https://github.com/visit-dav/visit)). Prizm differs from these tools in the following ways:

* **Narrower scope**. Other tools have modeling features or geometry processing features or are platforms for _developing_ geometry processing algorithms.  Prizm is hyperfocussed on debugging and ships with only a small number of geometry processing features which directly help with debugging.

* **Simpler to extend**. It is common for other to be written in C++ and allow scripting using Python. The binding code complicates the code making the program harder to change/extend, also users are required to use different languages and accept the corresponding performance tradeoffs.  Prizm is implemented using [Jai](https://youtube.com/playlist?list=PLmV5I2fxaiCKfxMBrNsU1kgKJXD3PkyxO&si=WBp0cEltcc6PuWS5), a new systems programming language with powerful metaprogramming features and super fast compile times, this enables scripting to implemented via regular Jai functions tagged with a `@RegisterCommand` [note](https://github.com/Jai-Community/Jai-Community-Library/wiki/Metaprogramming#notes) which the [build program](source/first.jai) can inspect to generate the boiler plate code so that the function can be called in the console*

* **Simpler/faster UI/UX**. The narrow scope of Prizm means that all the effort/iteration around improving UI/UX has been focussed on the singular debugging use case and this has (hopefully) resulted in a tool which enables users to identify and fix problems very quickly, even when diagnosing problems requires sifting through or transforming large number of files.  Still, this point is of course very subjective.

* **Stand-alone**

Other tools can be embedded directly in your C++ program, which is helpful to log data as you step through your program.  Prizm is not a library and cannot be directly embedded in another program but has other features to support the same convenience, in particular see the hot-reloading, window manipulation, obj authoring API and color selection features mentioned in the [manual](docs/MANUAL.md).

## Brief feature overview:

* Load `.obj` geometry from files/folders via drag/drop or via the command line
* Identify bugs in your algorithms by inspecting geometry using a UI designed to help you work quickly
* Attach text annotations to points/segments/triangles and view them in the Prizm to help you debug
* Use console commands to process loaded geometry to help you figure out more complicated bugs
* Use a convenient header file API to log .obj files from anywhere in your C++ program

For more details [see the manual](docs/MANUAL.md).




 * Jai is currently is closed beta so, for now, Prizm will hopefully be useful in binary form, but when the compiler is publically released C++ users will find it very easy to pick up.














These tool are different in to Prizm in various ways: they have a wildly larger scope including modeling or geometry processing (Prizm is narrowly focussed on computational geometry debugging, and out of the box, has only very minimal modeling/processing features which help with debugging). Many of these tools are written in C++ but expose a console or scripting features using other languages (particularly Python), Prizm's perspective is that this increases complexity and it is better to use a single language, we choose Jai because of its simple/powerful feature set and ultra-fast compile-times, which means its feasible to write . Ironically not many people know Jai, or have access to it, but hopefully this changes soon when the language is publically released, in the meantime we hope Prizm is useful in its binary form.


  It is not a general `.obj` model viewer.


