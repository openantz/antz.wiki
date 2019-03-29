Live video capture supported using either [AJA Kona](https://www.aja.com/family/kona) or [Blackmagic Design Decklink](https://www.blackmagicdesign.com/) hardware.

Minimum video latency is ONLY* obtained using nVidia GPUdirect with compatible hardware.

*Currently we do NOT support ATI DirectGMA as we do not have a dev system to code on.

We test using two different (cost effective) systems.

Minimum System:
- AJA Kona LHi (GPUdirect)
- nVidia SDI Output Option II (SYNC)
- nVidia Quadro 4000 (GPUdirect)
- i7 CPU w/ 12GB

Mid-price System:
- AJA Kona 3G (GPUdirect)
- nVidia SYNC
- nVidia Quadro K6000 12GB (GPUdirect)
- i7 5930K 6-core CPU w/ 16GB DDR4-2400

In theory, the latest HW is directly compatible, and we would be happy to test any system you provide!

AJA Kona family is supported using the 'ntv2sdk' which includes Kona 5, 4, 3G, LHi, LHe Plus, IP and Corvid series.

Blackmagic Design Decklink capture has been tested using the Intensity Shuttle USB and Thunderbolt versions.

nVidia Quadro (4000 series and above) is required to use GPUdirect and/or house sync. Reference SYNC (genlock) tested using nVidia SDI Output Option II. In theory, the nVidia SYNC or SYNC II could be used in place of the SDI Output card. 
- nVidia SDI Output Option II (Quadro 4000, 5000, 6000, K4000, K4200, K5000, K5200, K6000)
- nVidia SYNC (Quadro 4000, 5000, 6000, K4000, K4200, K5000, K5200, K6000, M4000, M5000, M6000)
- nVidia SYNC II (Quadro P4000, P5000, P6000, GP100)

You can connect the reference input to either house sync or a pass through input from the video capture hardware.

*IMPORTANT READ BELOW!!!

Avoid frame tearing when using (non 60Hz) broadcast 59.94Hz standards (1080i, 720p, etc.) Check that nVidia Control Panel 'View system topology' shows 59.94Hz for all display outputs accept the one labelled 'NVIDIA-SDI' will show 60.00Hz (weird, but do not believe it, it's actually 59.94Hz if the rest of the GPU outputs are 59.94Hz). The 'SDI Output' should also show 59.94Hz for the 'Sync signal (External sync)'. You may need to connect ALL of your GPU display ports to a broadcast monitor, TV or HDMI -> SDI converter in order to expose the 59Hz option under 'Change Resolution'.

VSync should be Off, unless using DVI or Displayport Output. Can control V-Sync only if the V-Sync in the nVidia Conrol Panel is set to 'controlled by application'.