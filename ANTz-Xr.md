# ANTz + Xreality™ (extension)

### "ANTz+Xr™ _pre-beta software officially released for free!_"
Saxon Digital, 11 Feb. 2021.

**ANTz+Xr** is **ANTz** plus **Xreality** (extension) by [Saxon Digital](https://saxondigital.com). It is a derivative of ANTz that supports AR, VR and Mixed Reality. A companion app to ANTz core that provides enhanced features which are not (yet) feasible for open source inclusion, (ie. utilizes **3rd party closed-source SDKs**). The **pre-beta** version is now **publicly available** (in object form) to provide access to early adopters and get developer feedback. So, if you have a **SpaceMouse** or **zSpace**, or want some ultra-low-latency video IO, then you may like to try the **free ANTz-Xr app!**

### ANTz+Xr supported HW (families):
  - **AR/VR devices:**
    - [**3Dconnexion SpaceMouse**](3D-Mouse)
    - [**zSpace AR/VR Desktop and Laptop**](zSpace)

  - **Ultra-low-latency Video IO:**
    - [**AJA Video Systems - Kona and Corvid**](Video)
    - [**Blackmagic Design - Intensity and DeckLink**](Video)
    - [**IntoPIX - JPEG2000 IP-cores for FPGA**](Video)
    - [**NVIDIA Quadro + Sync + GPUDirect**](Video)

Our strategy is to steadily migrate xReality methods into the open source! In general, their will be an ongoing desire and real world need to deploy closed source technologies. xReality will continue to serve ANTz as a bridge to closed domains and focus on tech that shows potential of becoming open source compatible.

If you need xReality customization (eg. new devices), or require access to the source, then feel free to contact the xReality team at: https://saxondigital.com/contact.html

### ANTz+Xr devices under consideration:
  - **AR/VR devices:**
    - [Looking Glass Factory - Holographic Display](https://lookingglassfactory.com/)
    - [Microsoft Halolens II](https://www.microsoft.com/en-us/hololens)
    - [Microsoft kinect 2](https://developer.microsoft.com/en-us/windows/kinect/)
    - [Sony Spacial Reality Display](https://www.sony.com/electronics/spatial-reality-display/)
    - [Tactical Haptics - Reactive Grip](https://tacticalhaptics.com/)
  - **Ultra-low-latency Video IO:**
    - [Matrox Imaging and Video](https://www.matrox.com/en)
    - [Bluefish444](https://bluefish444.com/)
    - [AMD Radeon Pro + S400 Sync + DirectGMA](https://www.amd.com/system/files/documents/ati-firepro-s400-data-sheet.pdf)
 

### Our (current) migration strategy from closed to open source:
- [**3Dconnexion SpaceMouse**](3D-Mouse) now works using our [**custom freeglut.dll patch**](3D-Mouse#freeglut-patch) with HID.
  - Supports all models with all button event types, (eg. SpaceMouse Enterprise with dual-function keys).
  - Does not (directly) support the LCD icons.
    - Their is a (Linux) project to control the LCD, (so we could port to MSW).
    - You can separately customize the 3Dx XML config file to set icons and menu(s).
- [**zSpace AR/VR systems**](zSpace) - Are working to support OpenXR, (hopefully very soon!).
- [**AJA Video Systems**](Video) - Has expressed that we may be able to get permission to open source our code that calls parts of their SDK, (not the full SDK, but enough for us to get the job done).
- [**Blackmagic Design**](Video) - SDK can be redistributed, but only in full, (BMD SDK is 427MB vs 25MB for ANTz), but perhaps we can find a workaround to the file size problem, (imagine if every library was this big, ANTz would be 4GB+.)
- [**IntoPIX**](Video) - They are an open source friendly group and we believe we can find an open source friendly solution  (of course, one will need to purchase and FPGA IPcore license for their HW). 
- [**NVIDIA (GPUDirect**](Video) - While NVIDIA GPUDirect is open source compatible, the example source code and (required) support is contingent on a 3rd party (eg. BMD or AJA).

----
### Khronos Group - Strategic Libraries

#### _The Khronos Group leads our charge to open source!_

Khronos helps guide us to our future ecosystem of open source xReality tools, a path that is practical today!

Historically, they have brough us excellent graphics standards (OpenGL, GLSL, GLES, COLLADA and Vulkan), in addition to OpenCL for heterogenous computing on the CPU and GPU (of non-graphics methods).

Their newer standards include OpenVX (vision processing), glTF (supercedes COLLADA), ANNARI (data viz, but not ready yet) and NNEF for neural networks could be helpful for our [Neural Physics Engine (NPE)](NPE).

But, first let's not forget everyone else, see our complete list of [ANTz 3rd party library dependencies](ANTz-libs) .

#### Khronos Libraries to Implement:
- [OpenVX - Vision Processing](https://www.khronos.org/openvx/)
- [OpenCL - Open Compute Language](https://www.khronos.org/opencl/)
  Parallel Programming of Heterogeneous Systems
- [ANARI - Analytic Rendering Interface for Data Visualization](https://www.khronos.org/anari)
  - [ANARI Press Release](https://www.khronos.org/news/press/khronos-to-develop-anari-analytic-rendering-interface-api-standard) - (2020-03-03)
- [NNEF - Neural Network Exchange Format](https://www.khronos.org/nnef)
  - [OpenVX Neural Network Extension](https://www.khronos.org/registry/OpenVX/extensions/vx_khr_nn/1.2.1/vx_khr_nn_1_2_1.html)
- [OpenXR - UNIFYING REALITY](https://www.khronos.org/OpenXR/)
  - [Khronos OpenXR Concept Image](https://www.khronos.org/assets/uploads/apis/OpenXR-After_2.png)
  - [Companies Publicly Supporting OpenXR - (including zSpace)](https://www.khronos.org/assets/uploads/apis/2019-openxr-logo-field_1_7.jpg)

_"OpenXR is a royalty-free, open standard that provides high-performance access to Augmented Reality (AR) and Virtual Reality (VR)—collectively known as XR—platforms and devices."_ - [The Khronos Group](https://www.khronos.org/OpenXR/)

We support OpenXR and encourage others to follow this path! OpenXR allows us to reach an ever growing range of 'Mixed Reality' (AR/VR/+) hardware, in a cross-platform an open source friendly manner.