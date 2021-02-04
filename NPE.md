# Neural Physics Engine (NPE)

A **Neural Physics Engine** or **NPE** is a realtime immersive system designed to close the human-computer cognitive loop based on the principles of Neuralphysics. A multi-disciplanary approach that combines the fields of physics, biology and computer science.

- [Origins of the Neural Physics Engine](NPE#origins-of-the-neural-physics-engine)
- [NPE Principles]()
  - [NPE System = user+IO+compute]()
    - [Neural - Hybrid (A)NN = bio+compute]()
    - [Physics - nD Topologies, Fractals, Kinematics]()
    - [Engine - Computer Engineering]()
      - [Latency, Bandwidth & Processing]()
  - [Neuralphysics.org Community]()
- [ANTz implementation of the NPE](NPE#antz-current-methods-for-npe)
  - [Hyperglyphs with IO channels]()
    - [Software]()
      - [IO Channels  - Internal & External]()
      - [nD Physics]()
        - [Classical to QED]()
        - [Hyperglyphs - Kinematic Topo's]()
      - [Universal Translator - Data and IO]()
    - [Hardware]()
      - [User IO]()
      - [Heterogenous Computing]()
        - [CPU, GPU, FPGA, DSP, ANN, PIC]()
        - [NUMA, Cluster, Desktop, Embedded]()
      - [Network - local and remote]()
  - [Roadmap to the next NPE](NPE#antz-roadmap-to-the-next-npe)
- [Other NPE like projects (disambiguation)](NPE#other-npe-like-projects-disambiguation)
  - [Subspace Neural Physics]()
  - [Another project called NPE]()


NPE
 - Engineering
   - HW principles (latency, bandwidth, processing)
     - Universal Translator (IO data transcoding)
     - User environment (XR, video, haptic, audio, bio-eeg...)
     - Processing & IO
     - Algorithms
 - Theory
   - Hyperglyphs & Neurocosmology (dave)
   - Digital Arts
   - Math - fractals, matrices for nD basis (eigen)
 - Experiments
   Laser Tweezer
   Bio-Viz
   Hyperglyphs data visualization
   - Proposed:
    - hard science
    - Fusion
    - CERN
    - Quantum (optical trap, afm..)
    - Astrophysics (Solar Flares, Galaxy simulation..)
    - Scale Relativity.
    - soft science (fringe or not)
      - Bio-feedback (individual and group)
      - Telekinetics and Pre-cognition
gaiaviz (bucky -> tomorrow)
galaxy class computing
  - heterogenous computing
   - mobile -> desktop -> cluster -> HPC -> net
   - scaling
   - fault tolerance
   - redundacy (think fail over with parity)
   - graceful degradation (eg. J2K)

Neuralphasics.org
  - Key areas of science (bio, neuro, phys, cs, em, qu...)
  - Human perception (spatial reasoning, noise filtering, perceptual assumptions, light, sound, haptic, em, qu

Light
  - screens - crt (4k radar to HD), lcd, dlp
  - color frequency visible (humans differ)
    RGB CMYK, RGBA, YUVA, XYZ, HDR
     laser vs black body (discrete Hz vz led/xenon/halogen..)
  - camera's mono, ir, rgb+, depth (TOF)
  - projection mapping
  - video formats

Audio
  - spatial modeling
  - interference (calit2 directional R&D)
  - data streams (XLR, AES, analog)

Haptics
  - robots, piezo, acoustic

#### Latency & Sync
  - video
  - audio
  - haptic
  - data (net, osc, numa, cluster, ram, cache)
  - Sync - audio, video, gps, heterogenous computing (NUMA -> PIC)

#### Bandwidth
  - Networking
    - LAN/WAN/NET

#### Processing


nodes - nuerons glyphs xcoders g/cpu/tpu/fpga/ann system cluster
channels - tracks audio video position eeg synapse osc
  feedback loops (internal external-IO bio hybrid/whole system is one npe
### Origins of the Neural Physics Engine
The term '**Neural Physics Engine** and **NPE**' was first publicly used by Shane Saxon in 2009 when creating a community site **NeuralPhysics.org** to decribe his methods for implementing [Cyberspace](https://en.wikipedia.org/wiki/Cyberspace). His approach began in 1993 to solve extreme technical challenges for creating the [Billy Idol Cyberpunk](https://en.wikipedia.org/wiki/Cyberpunk_(album)) experience. It is fundamental that you cannot experience cyberspace by watching a video. Cyberspace is a realtime world, part synthesized (algorithms) and part physical (people and device HW). By definintion, to experience cyberspace one must directly interact as a neural component of the live system!

[Billy Idol Cyberpunk on the Tonight Show with Jay Leno](https://vimeo.com/27068469) (Live 1993-08-12)

The realtime visual FX are live jammed with the band, which helps create a key ingredient for cyberspace: spontaneous group synergy. A few interesting facts about this event: first, it was planned in less then 48 hours, the team was at Siggraph 93' when they got the invitation to bring their gear over to the studio for show the next day. Brett Leonard (Billy's director and creator of '[Lawnmower Man](https://www.imdb.com/video/vi2360607257?playlistId=tt0104692&ref_=tt_ov_vi)') had the wisdom to grab a video wall and they opened up part of the studio for the gear to be setup, (video switchers, Amiga Video Toasters and SGI machines). On stage are quite a few key people from the cybertribe, Allan & Sun Lundell (orignators of the 'blendo' concept being used), Marc Buchanan (ANTz contributor amongst other things). Note that Shane Saxon architected the system on-stage, but was not present (it was short notice and he was literally in the middle of desert about 3 days from the nearest communications).

In 1994 the group (unsucessfully) predicted that cyberspace would be ubiquitous in 10 years. In 2004, Shane Saxon realized the HW was now capable, but the software simply didn't exist. So he started to code the first implementation of the NPE concepts as the core engine for a Bio-Physics instrument ('[Laser Tweezers]()') used for DNA experiments. Effectively a combination of live video, 3D graphics, photonic force (lasers), and real-time physics feedback loop (at 5kHz with custom PIC firmware).
 - _"The miniTweezers is a compact and cost-effective analytical optical trap capable of picoNewton, sub-nanometer, millisecond resolution."_ - [TweezersLAB](http://tweezerslab.unipr.it/cgi-bin/mt/home.pl)

The project was forkted to a Bio-Visual Feedback (FX) system in 2005 and used for several group immersion experiments (in USA, Mexico and France). In 2008, a funding proposal titled "Bio-Visual Feedback" was written with the help of [William Gough](https://fusiontorch.com/team-1). Co-inventor of the [Fusion Torch](https://fusiontorch.com/technology) concept, DOE site manager for high-energy physics at the [Stanford Linear Accelerator Center (SLAC)](https://www.slac.stanford.edu/vault/pubvault/bln19801989/bln1983may.pdf), founder of [Foundation for Mind Being Research](https://fmbr.org/fmbr-history-bill-gough/) and Shane's primary research mentor since he was a kid. NPE has been architected to enable human interactive machine control, such as Laser Tweezers and Fusion Torch systems.

 In 2010, ANTz became the 2nd implementation of these concepts and publicly using the **NPE** term.

**Neural Physics Engine** or **NPE**s may also refer to:

----
### ANTz roadmap to the next NPE

----
### ANTz current methods for NPE

----
### Other NPE like projects (disambiguation)

- ANTz first released on December 14th, 2010.
  - _"ANTz - 3D data visualization software for the mind. Architected to enhance spatial reasoning of complex datasets combined with realtime IO. Based on the **Neural Physics Engine (NPE)**, antz is aimed at improving the human-computer cognitive loop. ANTz software and source code is free to the world!"_ - [TemporalZone.com](https://temporalzone.com/) (2010-12-14)

Note that ANTz current license is Apache-2, but it was originally published by Shane Saxon as dedicated to the Public Domain with a Creative Commons Zero (CC0) license. This means that **anyone can use** the term '**Neural Physics Engine**', worldwide without restriction (by the author, some countries require attribution, eg. Germany.) 

----
- A Compositional Object-Based Approach to Learning Physical Dynamics (04 Nov 2016)
  - _"We present the **Neural Physics Engine (NPE)**, a framework for learning simulators of intuitive physics that naturally generalize across variable object count and different scene configurations. ...physical scene into composable object-based representations and a neural network architecture.... Like a symbolic physics engine, the NPE is endowed with generic notions of objects and their interactions; realized as a neural network, it can be trained.. to adapt to... dynamics of different worlds._" - [OpenReview.net](https://openreview.net/forum?id=Bkab5dqxe)
  - https://github.com/mbchang/dynamics
  - http://mbchang.github.io/npe/


### History of the Neural Physics Engine (NPE) and Neuralphysics.
The earliest (known) reference to Neuralphysics is in the book '' published in 1981.

The next (and first known) usage was by Shane Saxon, when he registered the domain neuralphysics.org in 2009. The site (originally) contained information on the related fields of science and the term 'Neural Physics Engine' (NPE) to describe the implementation of Neuralphysics theory.

Best to our knowledge, Shane Saxon coined the phrase '**Neural Physics Engine**' (NPE) in 2009 and registered the domain neuralphysics.org t in order to promote the concept of a new type of multi-disciplanary science that combines several fields of research. The name is derived from two of the core fields, Physics and Artificial Neural Networks (ANN). The primary purpose of this proposed branch of science is to close the human to computer cognitive loop. The Neural Physics Engine is a synthesized environment based on physics, biology and computer engineering. It is important to consider that the underlying concepts of ANN systems are derived from concepts of Neuroscience, but differ substantially in terms of practical implementations. Keep in mind that the NPE is aimed at building a practical implementation, and hence draws primarily upon traditional greek logic (Turing machine HW) and modern methodologies (C libraries). However as technolgy and science evolves, so will the methods. Progress in ANN (aka AI) code and chips will likely help:

http://theorangeduck.com/page/subspace-neural-physics-fast-data-driven-interactive-simulation

ANTz is an imlementation of 'a' Neural Physics Engine (NPE). Previously the antz code headers stated

between biology and technology that is intuitive to the biology, 

 The underlying concepts were developed through a series of bio-visual feedback experiments starting in 1993. The methods draw 

He 

THIS is the (hopefully temporary) landing page!

Please pardon the delay... if you like you can listen to this rambling about NPE here:

http://openantz.com/docs/audio/20120316%20134822_NPE.m4a
