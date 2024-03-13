# Features

TLDR; brief feature summary:

* Load `.obj` geometry from files/folders via drag/drop or via the command line
* Identify bugs in your algorithms by inspecting geometry using a UI designed to help you work quickly
* Attach text annotations to points/segments/triangles and view them in the Prizm to help you debug
* Use console commands to process loaded geometry to help you figure out more complicated bugs
* Use a convenient obj writing API to log .obj files from anywhere in your C++ program

These are discussed in detail in the following sub-sections.

### Loading .obj Files

* Files and directories can be loaded into Prizm using drag and drop or by passing arguments to the Prizm executable via the command-line (the wildcard `*` is supported and matches any sequence of characters).
* Loading directories will open a popup where you can select which files in the directory should be loaded. When a directory is loaded it will (by default) auto-load any newly created or modified file, this enables a handy workflow where Prizm monitors and loads files in the directory where your C++ program writes files.
* Loaded items are added under an appropriate folder name to the item list window in the top left. The checkbox to the left of the filename indicates visibility.
* Files which have changed on disk since they were loaded are marked with an asterisk and changed visible items can be reloaded with  F5  or via the item context menu accessible via RMB on the item name.
* Only .obj  files are supported. We attempt to handle errors in the obj file gracefully while reporting errors/warnings in the [Console](#Console commands), details can be found in the "Release Notes" section accessible via Help in the menu bar.
* You can try loading the examples in the `Prizm/shapes/` folder. Alternatively you load preset shapes which are baked into the executable using `Tools > Create`.
* Prizm can work with large (250MB+) files representing scanned geometry which cause some other viewers to crash or load extremely slowly.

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

TODO Make sure to mention the things mentioned in the README.md RE alternatives to embedding the program. i) files can be automatically reloaded when they change so you can see updates as you step through your program, ii) the Prizm window can also be made transparent and always on top so you can see the updates with side-by-side windows on with one window on top of the other (useful on laptops/small screens), iii) colors are selected based on filenames .  Also, by being a standalone program reading files on the file system makes it easy to use it in all of your projects


# Contributing

Prizm supports annotations by making comments in .obj files semantically significant, this should be the only way we extend the format i.e., do not add features that encourage users to generate .obj files for Prizm which are not loadable in other viewers.  The coding style is non-dogmatic but sticking to the following conventions would be appreciated

- Using a single space between an identifier and the :: or : and don't use backslashes in identifiers. This convention is intended to make searching easier. If explicit types are used use single spaces ie : Type =
- But to improve readability avoid using := for assignments unless the type can be trivially inferred from the context (unfortunately there is a lot of code that doesn't do this, but it can be gradually fixed). Note that with explicit types its a bit harder to search for declarations (unless you also know the type)
- When you implement a feature adding a comment explaining the user-facing motivation for it next to the implementation is useful, so that we are not tempted to remove an obscure looking feature because we forgot why it was useful. Perhaps start such comments with "Feature documentation:"
- Naming convention: function_names, Structs_And_Types, MacroNames, COMPILE_TIME_CONSTANTS (including enum names)
- Naming convention: Use _model/_world postfix for geometry in model/world space
- Consider using a g_ prefix for global variables
- Consider using a t_ prefix for variables in temporary storage e.g., functions returning strings in temporary storage, or maybe _t postfix for functions returning results in temporary storage
- Consider a naming convention init_Type_Name makes it easier to find the function?
- Consider a naming convention new_Type_Name for functions which internally call New(Type_Name) and init_Type_Name
- Consider a naming convention make_Type_Name for functions which return a copy of a struct?
- init(thing : *Thing)/deinit(thing : *Thing) functions should work on stack instances as well as values on the head. Hence they shouldn't call free. Look up what New does (allocate, init, cast?), we want a placement new type thing
- Consider using `thing_kind` for `enum` variables, `thing_type` for `Type` variables and `thing` otherwise
- When you rename a function, particularly a console command, search all .jai and .obj files for the name so you can fix all the references, we think good, unambiguous user documentation is important!
- Don't indent line with the case keyword in a switch statement (`if ==`), but do indent the case body, this makes the switch statement indent in a similar way to if-else statements


# Release process

This tool is intended to be hackable and compiled from source as you use it. So it doesn't really make sense to release binaries, however, this is what we do while Jai is in closed beta:

1. Update `changelog.jai` with the release date. Update `EXPECTED_COMPILER_VERSION_INFO`

2. Compile using: `jai first.jai - release`

3. Select the following then do `RMB > 7-zip > Add to archive...`, use the naming convention `Prizm_X.Y.Z_Platform_Architecture` and set the archive format to zip
    api/
    shapes/
    Prizm.exe
    SDL2.dll

4. Test the release
    a. Unzip the release zip and launch Prizm.exe
    b. Test all the files in the shapes/ folder load correctly
    c. Test a large obj file (>200MB) file
    d. Test the C++ API works by calling the Prizm::documentation and Prizm::DocumentationForUnreal functions

5. Use the GitHub UI to complete the release: Upload the release zip and copy the new section in the changelog to the description and set the git tag

6. Post a release message:
    a. Write a changelog summary with a SCREENSHOT
    b. Post the zip in a followup message on the thread
    c. Post the full changelog in a further followup

Note: Delete tags using: `git tag --delete vNNN && git push --delete origin vNNN`