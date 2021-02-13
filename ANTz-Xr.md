# ANTz + Xreality™ (extension)

### "ANTz+Xr™ _pre-beta software officially released for free!_"
_- Saxon Digital_, 11 Feb. 2021.

**ANTz+Xr** is **ANTz** plus **Xreality** (extension) by [Saxon Digital](https://saxondigital.com), a derivative of ANTz that supports AR, VR and Mixed Reality. A companion app to ANTz core that provides enhanced features which are not (yet) feasible for open source inclusion, (ie. utilizes **3rd party closed-source SDKs**). The **pre-beta** version is now **publicly available** (in object form) to provide access to early adopters and get developer feedback. So, if you have a **SpaceMouse** or **zSpace**, or want some ultra-low-latency video IO, then you may like to try the **free ANTz-Xr app!**

### Where were headed next:
- **ANTz +** [**PODmind**™](https://podmind.com) environments for [**GaiaViz**™](https://gaiaviz.com) back-end system:
  - [**DGX SuperPOD**](https://www.nvidia.com/en-us/data-center/dgx-superpod/) for Enterprise.
    - [IBM Reference Architecture](https://images.nvidia.com/content/data-center/resources/IBM-ESS-3000-DGX-POD-RA-v13.pdf)
  - **[Aurora](https://www.alcf.anl.gov/aurora)** - Exascale Science for Everyone!
    - [Porting to Aurora](https://www.alcf.anl.gov/support-center/aurora/porting-aurora)
    - [Node Level Overview](https://www.alcf.anl.gov/support-center/aurora/node-level-overview)
    - [Cray Interconnect](https://www.alcf.anl.gov/support-center/aurora/interconnect)

### ANTz+Xr Hardware Support:
  - **AR/VR/XR devices:**
    - [**3Dconnexion SpaceMouse**](3D-Mouse)
    - [**zSpace AR/VR Desktop and Laptop**](zSpace)

  - **Broadcast Video IO:**
    - **Key Features:**
      - **Low-latency** SDI to GPU with (**genlock**) Sync.
        - Supports **display walls at 16K+**.
      - **Ultra-low-latency**
        - **JPEG2000** encode -> transmit -> decode.
        - SDI pass-through with **3D/CG keyer**.
      - **8K/UHD2, 4K/UHD or 2K/HD** with **12G/6G/3G/1.5G-SDI**.
        - **HFR 12-bit, 10-bit or 8-bit** (4:4:4 or 4:2:2) with **Deep Color** and **HDR**.
        - See [Wiki - Video Specs](Video#Specs) for details.
      - Formats: J2K, ProRes, DnX, MPEG2/4, H.264/7...
      - Standards: SMPTE, DCI (option for DCP encryption).
      - **GPUDirect** DMA transfer between **GPU-GPU and Video IO**.
      - **Display Wall** with multi-GPU systems and/or parrallel cluster.
        - **16K Unified Video IO** (all video streams available to each node).
    - **Vendor Support:**
        - [**AJA Video Systems - Kona and Corvid**](Video)
          - 2 frames of latency with Sync (ingest to playout).
            - eg. Low-latency = **33.3ms** (@59.94Hz).
        - [**Blackmagic Design - Intensity and DeckLink**](Video)
          - 2 frames of latency with Sync (ingest to playout).
            - eg. Low-latency = **33.3ms** (@59.94Hz).
        - [**IntoPIX - JPEG2000 IP-cores for FPGA**](Video)
          - **Sub-frame** latency from **SDI Ingest -> network -> SDI Playout** 
            - Ultra-low-latency < 3ms (all framerates).
        - [**NVIDIA**](https://nvidia.com)
          - [GPUDirect + TPU + GPU + Sync**](Video)
            - [**Tesla and Quadro 4000+**](Video) (series) Keplar, Maxwell, Pascal and Turing (RTX).
            - [**Quadro Sync**](Video) (series) provides GPU **genlock**.
          - [**Mellanox Ethernet and InfiniBand**](https://www.mellanox.com/products) End-to-End HPC (40/56/100/200 Gb/s).

Our strategy is to steadily migrate xReality methods into the open source! In general, their will be an ongoing desire and real world need to deploy closed source technologies. xReality will continue to serve ANTz as a bridge to closed domains and focus on tech that shows potential of becoming open source compatible.

If you need xReality customization (eg. new devices), or require access to the source, then feel free to contact the xReality team at: https://saxondigital.com/contact.html

### ANTz+Xr under consideration:
  - **AR/VR/XR devices:**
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
  - **ANTz core** can support most buttons with **our direct HID implementation**.
    - But not the **Dual-Function** key events, nor the **LCD menu**.
  - **ANTz+Xr** supports all models with **all button event types** and the **LCD menu**.
    - eg. **SpaceMouse Enterprise**.
- [**zSpace**](zSpace) - Planning to support OpenXR, (hopefully very soon!).
- [**AJA Video Systems**](Video) - Discussions with them suggest that maybe we can work something out.
- [**Blackmagic Design**](Video) - SDK can be redistributed, but only in full, (BMD SDK is 427MB vs 25MB for ANTz), but perhaps we can find a workaround to the file size problem, (imagine if every library was this big, ANTz would be 4GB+.)
- [**IntoPIX**](Video) - Supports [OpenJPEG](https://www.openjpeg.org/), though software is not generally fast enough for realtime JPEG200 video, (and why we use their licensed FPGA IPcore). 
- [**NVIDIA GPUDirect**](Video) - While NVIDIA GPUDirect is open source compatible, the example source code and (required) support is contingent on a 3rd party licensing, (eg. AJA SDK).

----
### Khronos

#### _The Khronos Group leads our XR charge to open source!_

Khronos helps guide us to our future ecosystem of open source xReality tools, a path that is practical today!

Historically, they have brought us excellent graphics standards (OpenGL, GLSL, GLES, COLLADA and Vulkan), in addition to OpenCL for heterogenous computing on the CPU, GPU and FPGA.

Their newer standards include OpenVX (vision processing), glTF (supercedes COLLADA), ANNARI (data viz, but not ready yet) and NNEF for neural networks could be helpful for our [Neural Physics Engine (NPE)](NPE).

But, first let's not forget everyone else, see our complete list of [ANTz 3rd party library dependencies](ANTz-libs) .

#### Khronos Libraries of Interest:
- [OpenVX](https://www.khronos.org/openvx/) - Vision Processing
- [OpenCL](https://www.khronos.org/opencl/) - Open Compute Language
  - Parallel Programming of Heterogeneous Systems.
- [SPIR](https://www.khronos.org/spir/) - Intermediate language for Vulkan, OpenGL or OpenCL.
- [SYCL](https://www.khronos.org/sycl/) - Sits on top of OpenCL and other backends.
- [ANARI](https://www.khronos.org/anari) - Analytic Rendering Interface for Data Visualization.
  - [ANARI Press Release - (2020-03-03)](https://www.khronos.org/news/press/khronos-to-develop-anari-analytic-rendering-interface-api-standard)
- [NNEF](https://www.khronos.org/nnef) - Neural Network Exchange Format
  - [OpenVX Neural Network Extension](https://www.khronos.org/registry/OpenVX/extensions/vx_khr_nn/1.2.1/vx_khr_nn_1_2_1.html)
- [OpenXR](https://www.khronos.org/OpenXR/) - UNIFYING REALITY
  - [Khronos OpenXR Concept Image](https://www.khronos.org/assets/uploads/apis/OpenXR-After_2.png)
  - [Companies Publicly Supporting OpenXR](https://www.khronos.org/assets/uploads/apis/2019-openxr-logo-field_1_7.jpg) - (eg. zSpace).

_"OpenXR is a royalty-free, open standard that provides high-performance access to Augmented Reality (AR) and Virtual Reality (VR)—collectively known as XR—platforms and devices."_ - [The Khronos Group](https://www.khronos.org/OpenXR/)

We support OpenXR and encourage others to follow this path! OpenXR allows us to reach an ever growing range of 'Mixed Reality' (AR/VR/+) hardware, in a cross-platform an open source friendly manner.

----
### Useful References:

["Nvidia Offers A Turnkey Supercomputer -- The DGX SuperPod."](https://www.forbes.com/sites/tiriasresearch/2019/06/19/nvidia-offers-a-turnkey-supercomputer-the-dgx-superpod/?sh=2ade97dc3ee5) _Forbes_, 19 Jun. 2019. Press release.

### Aurora Programming Models:
![Aurora Programming Models](https://www.alcf.anl.gov/sites/default/files/styles/965_wide/public/2020-06/Aurora%20programming%20models.png)

----
### OpenXR API Concept:
![OpenXR API Concept](https://www.khronos.org/assets/uploads/apis/OpenXR-After_2.png)