# Developer Guide

http://openantz.com - homepage

ANTz is an immersive visualization engine written in C to be [Cross-Platform](Cross-Platform-Guide) friendly and future-proof. Its primary dependence is an OpenGL supported GPU for rendering. The [Architecture](Architecture) is based on a [Neural Physics Engine](http://neuralphysics.org) implementation running a psuedo-state-machine. Its [Native Scene Graph](Native-Scene-Graph) can be stored in database tables or CSV files. Optimized for a realtime IO experience with sub-frame latency.

### Useful Resources
- This Wiki provides a conceptual overview and API guides
- GitHub [issues track bugs](../issues) and [enhancements](../issues?q=label%3Aenhancement)
- Inline code comments using [Doxygen with Graphviz](Doxygen-with-Graphviz)
- Useful links: [sample datasets, video tutorials, etc.](http://openantz.com/links.html)
- See below for API's...
- [Contact Us](http://openantz.com/contact.html)

### In-App Docs
- Run the app and press '1' key to viz docs
- [CoderViz](CoderViz) - press '4' key
- [FileViz](FileViz) - press '5'
- [GitViz](GitViz) - press '6'
- Release notes and command 'cheatsheet' located in [app 'doc' folder](../tree/master/doc)

### Current API's
- [C](API-C)
- [OSC](API-OSC)
- [Python](API-Python)

### Planned API's
- [Java](API-Java)
- [RESTful](API-RESTful)
- [Socket](API-Socket)

### 3rd Party Libraries
- <a href="http://khronos.org">Khronos Group</a> - OpenGL, OpenCL, COLLADA
- <a href="http://freeglut.sourceforge.net">freeglut</a> - cross-platform application framework
- <a href="http://glew.sourceforge.net">GLEW</a> - GL extension wrangler
- <a href="http://assimp.sourceforge.net">Assimp</a> - 3D model import
- <a href="http://freeimage.sourceforge.net">FreeImage</a> - image formats
- <a href="https://freetype.org">FreeType</a> - font rendering
- <a href="https://mysql.com">MySQL</a> - database connector
- <a href="https://curl.haxx.se">curl</a> - URL based data transfer
- <a href="http://digip.org/jansson">Jannson</a> - encode decode JSON
- <a href="http://rossbencina.com/code/oscpack">oscpack</a> - OSC networking
- <a href="https://python.org">python</a> - scripting language

### Optional Hardware
- <a href="http://aja.com">AJA</a> - reliable video IO with <a href="https://developer.nvidia.com/gpudirect">GPUdirect</a>
- <a href="http://blackmagicdesign.com">Blackmagicdesign<a> - affordable video IO
- <a href="http://intopix.com">intoPIX<a> - ultra low latency JPEG2000 FPGA core
- <a href="http://nvidia.com">nVidia</a> - Quadro series with <a href="https://developer.nvidia.com/gpudirect">GPUdirect</a>, including <a href="https://developer.nvidia.com/embedded-computing">Jetson</a>
- <a href="http://violin-memory.com">Violin Systems<a> - AV compliant SSA (Flash Storage)
- <a href="http://zspace.com">zSpace<a> desktop VR

Disclaimer: Hardware libraries often need to be obtained directly from the vendor. Also, you may need to get 'NON-public' ANTz source code by <a href="http://openantz.com/contact.html">contacting us</a>.
