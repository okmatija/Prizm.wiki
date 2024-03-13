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