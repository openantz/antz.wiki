# ANTz at a Glance!

- [**Download ANTz**](http://openantz.com/software.html) app at [openANTz.com](http://openantz.com) and feel free to [**Contact Us**](http://openantz.com/contact.html).

**ANTz visualization engine bridges bio-cybernetics, digital arts & data science.**

- [**Viz your Data**](Data-Viz) to **gain greater insight!**
- OR use it build **agile** and lightning fast [Mixed Reality](https://en.wikipedia.org/wiki/Mixed_reality)....

[Cyberspace](Cyberspace) breaths [ultra-low-latency](Latency) to create that liquid-real experience. Our core engine is a [pseudo-state-machine](NPE), written from scratch in [plain C](http://openantz.com/docs/doxy/html/) to minimize **latency**, flow **bandwidth** and maximize **processing** power.  It's rock-solid, forged through [decades of hard work](http://saxondigital.com/about_us.html) in live [Visual FX](https://www.youtube.com/watch?v=54UBE7xrPjI), [Machine Control](http://tweezerslab.unipr.it/cgi-bin/mt/home.pl) and high-dimensional [Data Analysis](https://www.youtube.com/watch?v=kMWjxqBo4D0).

The [Architecture](Architecture) is based on the [Neural Physics Engine (NPE)](NPE) implementation of  [Hyperglyphs](Hyperglyphs).  With a **minimalist** [cross-platform](Cross-Platform-Guide) approach, it's inherently **adaptable** and **naturally future-proof**. [OpenGL](https://khronos.org/opengl/) is the greatest dependency, yet we may just switch it to Vulkan. The [Native Scene Graph](Scene-Graph) is **basic** to work with and uses standard [DB tables](Native-Tables) or common [CSV](Native-Tables) files.

- Report [**BUGS here**](https://github.com/openantz/antz/labels/bug) and make ['enhancement'](https://github.com/openantz/antz/labels/enhancement) requests!

# User Docs

### Quickstart
- [Download](http://openantz.com/software.html) unzip and simply run the 'antz' app.
  - OSX requires [authorizing the app in the System Preferences!](OSX-Install)
- Press '1' key to viz (in app) help docs.
- Click on a (3D glyph) doc object and press 'U' key to open it!
- Also, see the ['User-Commands'](User-Commands) PDF in the apps ['doc'](../tree/master/doc/) folder.

### User Guides

* [Tutorials](Tutorials) - Videos, step-by-step guides and data wrangling examples in C or Python.
* [User Manual](User-Manual) - Everything that nobody reads, a comprehensive reference.
  * [User Commands](User-Commands) - If you read anything, than read this!!!!
  * [Global Scene Graph](Native-Scene-Graph) - How our virtual world is organized.
  * [Transparency](Transparency) - It's not what you think, it's just an illusion!
  * [Texture Mapping](Texture-Mapping) - Formats, alpha tricks and memory constraints.

* ANTz Viz Presets
  - [Help Docs](Help) - press '1' key
  * [GaiaViz](GaiaViz) - press '2'
  * [WebViz](WebViz) - 3 key
  * [CoderViz](CoderViz) - 4
  * [FileViz](FileViz) - 5
  * [GitViz](GitViz) - 6
  - [7viz](http://7viz.com) - 7
* Hardware
  * [CPU+GPU](CPU+GPU) - Faster CPU clock = faster viz, big GPU's are good!
  * [Mixed Reality Video IO](Video) - Oh, perhaps you want cyberspace ;)
  * [zSpace VR](zSpace) - Comprehend more using a VR desktop or laptop!
  * [3D Mouse (6DOF)](3D-Mouse) - 3Dconnexion SpaceMouse, Navigator, Spaceball...

### Import & Export

* [Images](Texture-Mapping)
* [3D Models](3D-Models)
* [CSV, JSON & MySQL](Table-Storage)
* [Native Tables](Native-Tables)
  * [np_globals](globals)
  * [np_node](np_node)
  * [np_tag](np_tag)
  * [np_channel](np_channel)
  * [np_tracks](np_tracks)
  * [np_models](np_models)
  * [np_images](np_images)
  * [np_fileviz](np_fileviz)
  * [np_gaiaviz](np_gaiaviz)

# Developer

### Dev Guides

  * [Architecture](Architecture) - ANTz core engine described with key concepts.
  * [Code Workflow](Code-Workflow) - How to contribute, via git or email.
  * [Cross Platform Guide](Cross-Platform-Guide) - Avoid platform dependency, it's a nasty habit!
  * [Code Style Guidelines](Code-Style-Guidelines) - Keep your colleagues from going cross-eyed.
  * [Doxygen + Graphviz](Doxygen-with-Graphviz) - Inline code comments that generate API docs.
  * [IDE Setup](IDE-Setup) - Visual Studio, Xcode and Eclipse.

### API's

* [C](API-C)
* [OSC](API-OSC)
* [Python](API-Python)

### Roadmap
- [ANTz v1.0](ANTz-v1.0)
- Future API's
  * [API Java Socket](API-Java)
  * [API RESTful](API-RESTful)
- [Every Link Known to ANTz](Links)

### [3rd Party Libraries](Libraries)
- <a href="http://khronos.org">Khronos Group</a> - OpenGL, OpenCL, COLLADA
- <a href="http://freeglut.sourceforge.net">freeglut</a> - cross-platform application framework
- <a href="http://glew.sourceforge.net">GLEW</a> - GL extension wrangler
- <a href="http://www.assimp.org/">Assimp</a> - 3D model import
- <a href="http://freeimage.sourceforge.net">FreeImage</a> - image formats
- <a href="https://freetype.org">FreeType</a> - font rendering
- <a href="https://mysql.com">MySQL</a> - database connector
- <a href="https://curl.haxx.se">curl</a> - URL based data transfer
- <a href="http://digip.org/jansson">Jannson</a> - encode decode JSON
- <a href="http://rossbencina.com/code/oscpack">oscpack</a> - OSC networking
- <a href="https://python.org">python</a> - scripting language

### [Supported Hardware](Hardware)
- <a href="http://aja.com">AJA</a> - reliable video IO with <a href="https://developer.nvidia.com/gpudirect">GPUdirect</a>
- <a href="http://blackmagicdesign.com">Blackmagic Design<a> - affordable video IO
- <a href="http://intopix.com">intoPIX<a> - ultra low latency JPEG2000 FPGA core
- <a href="http://nvidia.com">nVidia</a> - low latency [GPUdirect](https://developer.nvidia.com/gpudirect) with Quadro series or [AGX](https://www.nvidia.com/en-us/self-driving-cars/drive-platform/hardware/)
- <a href="http://violin-memory.com">Violin Systems<a> - AV compliant SSA (Flash Storage)
- [3Dconnexion SpaceMouse](3D-Mouse)
- [zSpace](zSpace) desktop VR

Disclaimer: Hardware libraries often need to be obtained directly from the vendor. Also, you may need to get 'NON-public' ANTz source code by <a href="http://openantz.com/contact.html">contacting us</a>.
