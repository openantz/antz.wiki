# Developer Guide

http://openantz.com - homepage

ANTz is a [Cross-Platform](Cross-Platform-Guide) visualization engine written in C to run on MSW, OSX and Linux. Its primary dependence is OpenGL for drawing, (though this could be made optional). The immersive environment is represented by our [Native Scene Graph](Native-Scene-Graph) which is stored using CSV files or (alternately) database tables. Its [Architecture](Architecture) is based on the [Neural Physics Engine](http://neuralphysics.org), a psuedo-state-machine.

### Online Resources
- This Wiki provides a conceptual overview and API guides
- GitHub [issues track bugs](../issues) and [enhancements](../issues?q=label%3Aenhancement)
- Inline code comments using [Doxygen with Graphviz](Doxygen-with-Graphviz)
- Useful links: [sample datasets, video tutorials, etc.](http://openantz.com/links.hmtl)
- See below for API's...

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
ANTz runs on most laptops and desktops, it also has (optional) hardware support:
- <a href="http://aja.com">AJA</a> - reliable video IO with <a href="https://developer.nvidia.com/gpudirect">GPUdirect</a>
- <a href="http://blackmagicdesign.com">Blackmagicdesign<a> - affordable video IO
- <a href="http://intopix.com">intoPIX<a> - ultra low latency JPEG2000 FPGA core
- <a href="http://nvidia.com">nVidia</a> - Quadro series with <a href="https://developer.nvidia.com/gpudirect">GPUdirect</a>, including <a href="https://developer.nvidia.com/embedded-computing">Jetson</a>
- <a href="http://violin-memory.com">Violin Systems<a> - AV compliant SSA (Flash Storage)
- <a href="http://zspace.com">zSpace<a> desktop VR

Disclaimer: Hardware libraries often need to be obtained directly from the vendor. Also, you may need to get 'NON-public' ANTz source code by <a href="http://openantz.com/contact.html">contacting us</a>.
