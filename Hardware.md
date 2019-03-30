### Supported Hardware  (as of 2019-03-30)

#### Currently, we test Blackmagic devices and AJA Kona 3G on both PC's and Mac's.
#### Base Systems:
  - MBP 15" mid 2012 (Retina) GT-650M 16GB
    - BMD (only)
    - Windows 7
    - OSX 10.11.6
  - MBP 15" mid 2014 GT-750M 16GB 
    - BMD & AJA (with HighPoint Thunderbolt 2 PCIe cardcage)
    - Windows 10
    - OSX 10.13.6
  - ASUS P9X79 Pro i7-3930K 16GB
    - AJA & BMD (USB only)
    - Windows 7
  - ASUS X99-M i7-5930K 16GB
    - AJA & BMD (USB only)
    - Windows 10
    - CentOS 7

#### Video IO:
  - <a href="http://aja.com">AJA</a> - reliable video IO with [GPUdirect](https://developer.nvidia.com/gpudirect)
    - Kona 3G (tested)
    - Kona LHi (tested)
    - Current [Kona, IO & Corevid series](https://www.aja.com/category/developer) should/could work (un-tested).
    - Feel free to [contact us](http://openantz.com/contact.html) for source code (AJA NDA required).

- <a href="http://blackmagicdesign.com">Blackmagicdesign<a> - affordable video IO with [GPUdirect](https://developer.nvidia.com/gpudirect)
  - [Intensity Shuttle](https://www.blackmagicdesign.com/products/intensity) (Thunderbolt & USB tested)
  - [Ultrastudio Mini Recorder](https://www.blackmagicdesign.com/products/ultrastudio) (tested)
  - [Decklink](https://www.blackmagicdesign.com/products/decklink) should/could work (un-tested)

- <a href="http://nvidia.com">nVidia</a> - low latency [GPUdirect](https://developer.nvidia.com/gpudirect) with Quadro series or [AGX](https://www.nvidia.com/en-us/self-driving-cars/drive-platform/hardware/)
  - Quadro SYNC
    - Quadro K6000 12GB
  - Quadro Output Option II (sync)
    - Quadro 4000

- <a href="http://intopix.com">intoPIX<a> - ultra low latency JPEG2000 FPGA core

#### Other HW:
- <a href="http://violin-memory.com">Violin Systems<a> - AV compliant SSA (Enterprise Flash Storage)
- <a href="http://zspace.com">zSpace<a> Desktop VR

Disclaimer: Hardware libraries often need to be obtained directly from the vendor. Also, you may need to get 'NON-public' ANTz source code by <a href="http://openantz.com/contact.html">contacting us</a>.
