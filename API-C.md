You can derive a new app or integrate the ANTz core into your existing code base. ANTz is written mostly in C with occasional wrapper functions to access other languages, primarily C++, Java and Python.

ANTz is basically written from scratch (for hyper-portability, longevity, reliability, maintainability), and hence has little to no essential dependencies, and even the (freeglut) app framework can easily be replaced (some have used Qt, but why who knows.) The heaviest dependency is OpenGL (you could switch this too, but why... perhaps you like getting your head into Vulkan!).

All core code is located in the main 'sdk/src' folder, libraries are in the 'sdk/libs' folder. The best way to get familiar is to start experiment with code, hack -> compile -> run.... There are extensive comments in the code and some (usually out-dated) auto-generated doxy docs here:

- https://openantz.com/docs/doxy/html/

If you like the doxy docs, we suggest you generate your own (it's surprisingly easy!)

- [Doxygen docs with Graphviz .DOT plugin](Doxygen-with-Graphviz)

If you wish to contribute to the core code, then perhaps skim:

- [Code Style Guidelines](Code-Style-Guidelines)
- [Code Workflow](Code-Workflow)

You are welcome to ask any hard or silly questions, a good place to start looking for us is: https://openantz.com/contact.html
