*Currently (as of 2021-02-05) is not publicaly released.

- '**4**' key is currently reserved for CoderViz.

**CoderViz** lets you visually navigate, edit, compile and watch your code run. It is a stand-alone application that is built upon ANTz core and made available as free open source under the Apache 2 license.

Implement **CoderViz** companion tools for code editing, compiling and runtime analysis.
- **CoderViz** builds a visual representation of the code with heuristics as node attributes (eg. memory = size, cpu-time = rotate_rate, pagefault-rate = color, etc.)
- **Csync** directly edits the CoderViz source files through scene modifications (and vice versa).
- **lazyC** enables compiling all or parts of the code scene (hyeprglyphs) into encapsulated binary modules that can be runtime loaded and executed within the scene.

Considerations:
- OOP vs non-OOP (Java vs C)
- C subsets (OpenCL, PIC, etc.)
  - Recursion
  - Memory allocation
  - Special Functions (math, IO, etc.)

- [JetBrains IntelliJ IDEA](https://www.jetbrains.com/idea/) - ANTz Socket API with Java
- ANTz interspection

---
Related Issues:
- [#304 CoderViz with Csync and lazyC compile](../issues/304)
- [#255 JGIR library to bind our Java API using GObjects](../issues/255)
- [#244 CoderViz using FileViz, GitViz, Graphviz .DOT and Java Sockets](../issues/244)
- [#239 Socket API with Java applet example for coderviz support](../issues/239)
- [#182 Graphviz .dot support](../issues/182)
- [#179 Python scripting support for plugins and runtime functions](../issues/179)
- [#169 ANTz GitViz](../issues/169)

*Note that **CoderViz**:tm:, **Csync**:tm: and **lazyC**:tm: are trademarked by Saxon Digital.