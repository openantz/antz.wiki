## 6DOF Spacemice - Spaceball to SpaceMouse (1988-2020)

The **Spacemice** (family) are a type of 3D Mouse (6DOF) device that we use to operate the camera and modify glyphs. When a Spacemice device (driver) is detected the **[3Dmouse: (mode) ]** indicator will appear in the ANTz GUI. 

We support the current [**3Dconnexion**](https://www.3dconnexion.com) **SpaceMouse** devices and some legacy ones too.

----
### Quick Setup
- Download and install device driver from: https://www.3dconnexion.com
- Run **ANTz** and if needed [configure 3Dconnexion Properties](3D-Mouse#3dconnexion-properties).

For general info on all devices you may want to see:
- http://spacemice.org

*Tested with [antz-xr_2020-11-20.zip](https://openantz.com/download/msw/proto/antz-xr_2020-11-20.zip) which has a custom patched freeglut.dll (v3.2.0x) which adds support for the 2nd generation of 3Dconnexion devices, which now use VID=0x256F (ie: SpaceMouse Wireless & Enterprise). We expect that this patch will be rolled into future versions of FreeGLUT.

----
### Tested (working) 3Dconnexion Spacemice:

Tested **working** models:
- 2nd Generation
  - **SpaceMouse Wireless**
  - **SpaceMouse Enterprise**
- 1st Generation
  - **SpaceMouse Pro**
  - **Space Navigator 3D Mouse**

----
### Un-tested (may work):
- 2nd generation devices with (new) **3Dconnexion VID = 0x256f**
  - SpaceMouse Pro Wireless
  - SpaceMouse Compact
- 1st generation 3Dconnexion devices with (original) **Logitech VID = 0x046d**
  - Spacemouse Plus XT
  - Spacemouse Classic
  - Spaceball 5000
  - Space Traveller 3D Mouse
  - Space Pilot 3D Mouse
  - Space Explorer 3D Mouse 
  - Space Navigator for Notebooks
  - SpacePilot Pro 3D Mouse
- Vintage Spacemice may work, perhaps as far back as the first **Spaceball 1003** in 1988.
  - Find '**Spacemice**' info at: http://spacemice.org

----
### Controls

- **[3Dmouse: (mode) ]** GUI indicator is (**ONLY**) visible when a 3D mouse device driver is installed.

The indicator is either BLUE in camera mode or RED in glyph edit mode. Edit mode will apply to all glyphs selected by the keyboard, system mouse/trackpad/touchscreen or zSpace Stylus.
- **LEFT button** - toggles between **Camera** (**blue**) and glyph **Edit** (**red**).
- **RIGHT button** - changes **tool** type:
  - Camera mode (**blue**) has two navigation tools:
    - **[3Dmouse: Orbit ]** - around (**Twist/Tilt**) and zoom in/out (**Forward/Back**) of currently selected object.
    - **[3Dmouse: Fly   ]** - around the scene (6DOF).
  - Glyph mode (**red**) has several tools:
    - **[3Dmouse: Combo ]** - rotate (**Twist/Tilt/Roll**) and translate (**Push XYZ**).
    - **[3Dmouse: Move  ]** - translate (**Push XYZ**).
    - **[3Dmouse: Rotate]** - rotate (**Twist/Tilt/Roll**).
    - **[3Dmouse: Size  ]** - uniform scale (**Up/Down**), non-uniform (**Left/Right**) & (**Forward/Back**).
    - **[3Dmouse: Color ]** - **alpha** (**Up/Down**) or **RGB** color (**Twist/Tilt/Roll**).

Hint: can also **L/R-click** on GUI indicator to change modes with (2D) mouse or zSpace Stylus.

For how multiple devices (keyboard, mouse, 6DOF, etc) interact together, you may want to see:
- [**User Commands**](User-Commands)
 
**Important**, you may need to disable the 3Dconnexion GUI overlay, described below.

----
### 3Dconnexion Properties!!!
You may observe strange behaviour like the SpaceMouse acting as a scrollwheel or the buttons launching popup menus. While some Spacemice models work fine with the default settings, others require configuring the **3Dconnexion Properties** to get proper behavior with our app.

#### Two things you may NEED TO KNOW:
- Button behavior **VARIES** from one device to another.
- Property settings are **APPLICATION SPECIFIC**, (not global). That is, the properties have to be individually configured for each application.
  - Run **ANTz** and make sure it is the **CURRENTLY** active window.
  - Open the **3Dconnexion Properties** (or '**Settings**' from the **3Dconnexion Home** utility).
  - Ascert that the '**ANTz**' app name is displayed within the 3DX properties window, (see picture below). If not, you can click on the ANTz window and then click on the 3DX window (and ANTz should now appear in the 3DX dialog).
  - Disable menu actions associated with the LEFT and RIGHT buttons used by ANTz. To set to '**Disabled**' you will need to:
    - From the 3DX Properties/Settings window, click on 'Buttons' to get a list of all avialable buttons.
    - For each button (needed by ANTz), click its rollout, then select '**3Dconnexion**' (sub-rollout) and select the option '**Disabled**'. See below for some device specific examples.

#### Example Device Configurations:
- Space Navigator
  - For ANTz LEFT mouse action, set [Buttons] -> [Left] -> [Disabled]
  - For ANTz RIGHT mouse action, set [Buttons] -> [Right] -> [Disabled]
  - And perhaps to prevent unwanted scrollwheel behavior, deselect ALL 'Navigation' checkboxes in the 3Dconnexion Properties 'Advanced Settings'.
- SpaceMouse Enterprise
  - For ANTz LEFT mouse action, set [Buttons] -> [MENU] -> [Disabled]
  - For ANTz RIGHT mouse action, set [Buttons] -> [FIT] -> [Disabled]

*Default settings for 3Dconnexion buttons vary with the model.

-----
### Space Navigator
<img width="1440" alt="ANTz-3Dconnexion-config" src="https://user-images.githubusercontent.com/8144433/67290416-e53f9f80-f494-11e9-86ff-8955976683e7.png">


-----
### Space Navigator - PROBLEM: Floating Dialog is triggered by pressing a button.
![3dconnexion_Radial-Menu](https://user-images.githubusercontent.com/8144433/67290745-6ac34f80-f495-11e9-93dc-723d987a4568.png)

-----
### Space Navigator -  SOLUTION: Disabled both LEFT and RIGHT **'Buttons'**.
<img width="920" alt="3Dconnexion_Disable-Buttons" src="https://user-images.githubusercontent.com/8144433/67289891-2e432400-f494-11e9-8c48-bb82bfd7b72b.png">

-----
### SpaceMouse Enterprise - SOLUTION: Disabled 'MENU' and 'FIT' buttons.
![3Dconnexion Disable 'MENU' and 'FIT' Buttons Enterprise](https://openantz.com/docs/images/3Dconnexion_Disable-Buttons-Enterprise.jpg)

-----
# Developers

***Developers**: The 3DX SDK license requires [attribution](3D-Mouse#3dconnexion-attribution) and allows for distribution of (compiled) 'object code' **ONLY**. So feel free to [contact us](http://openantz.com/contact.html) for the relevant ANTz (np3dx.c file) source code in order to compile the app with 3DX support.  Also, we are happy to assist folks (ie: freeglut community, etc) with creating an open source solution that works with current devices (and on Windows too).

You can activate the 3Dconnexion lib by:
- Comment back-in: #define NP_ADDON_3DX' located in 'nptypes.h'
- Configuring your (OS specific) build environment.

MSW Visual Studio (2013) project settings:
- vcproj...->C/C++->General->Additional Include Directories
   '../../libs/3dx/Inc'
- vcproj...->Linker->General->additional library directories
   '../../libs/3dx/Lib/x86'
- vcproj...->Linker->Input->Additional Dependecies
   'siapp.lib'
- vcproj...->Linker->General->Output File
   'inherent...'

Linux:
- See the 3Dconnexion SDK docs to configure your makefile.

OSX:
- See the 3Dconnexion SDK docs on adding the framework to Xcode.

*3Dconnexion SDK can be found at https://www.3dconnexion.com/

----
Bugs:
- Continual drift occurs if the scope of the current object(s) change while manipulating them.  This is due to the velocity rates (move/rotate/scale) not being reset to zero when another object is selected.  This can also be used as a feature, such as setting a continual rotation rate.

Related Issue:
- [#165 - VR support for 6DoF interaction](../issues/165)

ToDo:
- 6dof camera plane object movement for sub-nodes (non-root glyph).
- 6dof HLS color control, (custom user pallete?)
- 6dof remove proprietary lib, (solve 3dconnexion scrollwheel issue).
- SpaceMouse doesn't work when connected via a USB hub in ANTz (works in 3DX viewer).
- Figure how to handle the various data packet sizes for different Spacemice:
 - https://forum.3dconnexion.com/viewtopic.php?t=3721
 - https://forum.3dconnexion.com/viewtopic.php?f=19&t=10653&p=39060&hilit=packets#p39060
 - https://forum.3dconnexion.com/viewtopic.php?f=20&t=488&p=69509&hilit=packets#p69509

----
# 3Dconnexion HID Data Packets

### Two Vendor ID's:
- **Logitech VID = 0x042d** (legacy 3Dconnexion).
- **3Dconnexion VID = 0x256f** (new SpaceMouse family).

### Device List:
Table with the event (0x01...03) data content sizes (excluding the 1st packet byte) and Buttons (physical + virtual).
| VID | PID | Name | 0x01 Bytes | 0x02 Bytes | 0x03 BITS | Buttons 
| --- | ---- | ---- | ---- | ---- | ---- | :---- |
0x046d | 0xc603 | *Spacemouse Plus XT | ? | ? | ? | 10
0x046d | 0xc605 | CADman | 6 | 6 | 16 | 4
0x046d | 0xc606 | Spacemouse Classic| 6 | 6 | 16 | 8 
0x046d | 0xc621 | Spaceball 5000| 6 | 6 | 16 | 12 
0x046d | 0xc623 | Space Traveller 3D Mouse | 6 | 6 | 16 | 8
0x046d | 0xc625 | Space Pilot 3D Mouse | 6 | 6 | 24 | 21
0x046d | 0xc626 | Space Navigator 3D Mouse | 6 | 6 | 16 | 2
0x046d | 0xc627 | Space Explorer 3D Mouse | 6 | 6 | 16 | 15
0x046d | 0xc628 | Space Navigator for Notebooks | 6 | 6 | 16 | 2
0x046d | 0xc629 | SpacePilot Pro 3D Mouse | 6 | 6 | 32 | 31
0x046d | 0xc62b | Space Mouse Pro (original) | 6 | 6 | 32 | 15+4
0x256f | 0xc62e | SpaceMouse Wireless (cabled) | 12 | n/a | 16 | 2
0x256f | 0xc62f | SpaceMouse Wireless | 12 | n/a | 16 | 2
0x256f | 0xc631 | SpaceMouse Pro Wireless (cabled) | 12 | n/a | 32 | 15+4
0x256f | 0xc632 | SpaceMouse Pro Wireless | 12 | n/a | 32 | 15+4
0x256f | 0xc633 | SpaceMouse Enterprise | 12 | n/a | 32 | 31+20
0x256f | 0xc635 | SpaceMouse Compact | 12 | n/a | 16 | 2

*Spacemouse Plus XT likely uses a different schema, (need to verify).

#### Physical + Virtual
- SM Pro's have 4 virtual (Dual Function) keys 1-4 that are used for VIRTUALLCD.
- SM Enterprise has two categories of virtual keys:
  - Virtual keys 1-12 are akin to the SM Pro's and are also used for VIRTUALLCD.
  - There are 8 keys mapped by the (vendor) button ID key codes:
    - RIGHT -> LEFT
    - TOP -> BOTTOM
    - FRONT -> BACK
    - ROLL_CW -> ROLL_CCW
    - ISO1 -> ISO2
    - VIEW_1 -> SAVE_VIEW_1
    - VIEW_2 -> SAVE_VIEW_2
    - VIEW_3 -> SAVE_VIEW_3

### NOT Spacemice:
| VID | PID | Name |
| --- | ---- | :--- |
0x256f | 0xc651 | CadMouse Wireless
0x256f | 0xc652 | Universal Receiver
0x256f | 0xc654 | CadMouse Pro Wireless
0x256f | 0xc657 | CadMouse Pro Wireless Left

### Data Packet Structure
The 1st byte of a data packet is the 'Event' ID number (ReportID). This is followed by 'n' bytes of the data contents (parameter values). The valid button data packet size = 1+n, and can be: 3, 4, 5, 7 or 13 Bytes.

Note that the reported (button) data packet size with (MSW hid.dwSizeHid) is not the valid data packet size: eg. Space Navigator event 0x03 will report a size of 7 bytes, but it is only has 3 bytes of valid data and the extra bytes will contain garbage, (leftover bits from the motion data).

----
### 6DOF Motion Events

**Logitech VID 0x046d** devices use 2 separate motion events: 
| Event | Packet Bytes | Word Bytes | Type | Range | Description |
| ---- | ---- | ---- | ---- | ---- | :--- |
0x01 | 7 | 1+2+2+2 | INT16 | -512 to 511 | XYZ Translate
0x02 | 7 | 1+2+2+2 | INT16 | -512 to 511 | rXrYrZ Rotate

Avoid mixing up VID families, eg:
- Space Mouse Pro (original) VID = 0x46d and therefore has 2 separate motion events (above).
- SpaceMouse Pro Wireless (2nd Gen) VID = 0x256f has a combined 6DOF motion event (below).

----
**3Dconnexion VID 0x256f** devices combine the 6DOF motion event:
| Event | Packet Bytes | Word Bytes | Type | Range | Description |
| ---- | ---- | ---- | ---- | ---- | :--- |
0x01 | 13 | 1+2+2+2+2+2+2 | INT16 | -512 to 511 | XYZrXrYrZ Translate & Rotate

All devices use 'Right Handed Coordinates' (Translate) and the 'Right Hand Rule' (Rotate).

----
### Button Events

There are 4 device specific button event types:
- All devices:
  - Event ID = 0x03 - Bitwise buttons.
- Space Mouse Pro and SpaceMouse Pro Wireless:
  - Event ID = 0x16 - Bitwise 'Dual Function' keys: 1, 2, 3, 4.
- SpaceMouse Enterprise:
  - Event ID = 0x1c - Integer key code for all keys, including non-bitwise keys.
  - Event ID = 0x1d - Integer key code for 'Dual Function' keys (described below).

----
**ALL devices** have the BITWISE button Event ID 0x03: 
| Event | Packet Bytes | Button Bits | Type | Bit Range | Devices |
| ---- | ---- | ---- | ---- | ---- | :--- |
0x03 | 3 | 16 | BITWISE | 0-14 | See [Device List](3D-Mouse#device-list) for 16bit models
0x03 | 4 | 24 | BITWISE | 0-20 | Space Pilot
0x03 | 5 | 32 | BITWISE | 0-30 | SpacePilot Pro, SpaceMouse Pro's & Enterprise

***Button Bits** do not include the 1st byte of the packet (event report ID). **Bit Range** is defined as bit position (eg. 0-31), vs the corresponding (key code) button number 1-32 (offset by +1).

The valid button data packet size can be 3, 4 or 5 bytes and depends on the device. The number of valid bits is described in the [Device List](3D-Mouse#device-list) (table above). 

The buttons are represented BITWISE, as follows:
- Each bit represents one button, UP = 0 and DOWN = 1.
- Key-combos are allowed, therefore you must mask each bit to determine the button states.
  - Devices are NOT '**N-key Rollover**' capable, meaning that there is a limited range of key combo's that generate valid events. eg. On SME if you press **T+F+FIT** you will get an erroneous button event, (value = 105, the 'V3' button). In general, we have found that 2 keys are always safe, 3-4 works for most cases, and up to 8 keys for a few cases.
- Some devices have gaps in the buttons, in use buttons include:
  - SpaceMouse Pro's: 0-9, 12-15, 22-26.
  - SpaceMouse Enterprise: 0-2, 4-5, 8, 10, 12-26 (and non-bitwise keys up to 176).
  - Space Pilot: 0-30 (no gaps).
- SpaceMouse Enterprise has a special 'Dual Function' key event (0x1d) that when held down will generate an 'all buttons UP' event 0x03 (all bits = 0), regardless of the actual button state(s).
  - Space Mouse Pro and SpaceMouse Pro Wireless (2nd gen) also have a 'Dual Function' key event (0x16) that may behave similary, TESTING NEEDED.
- No known device uses bit 31, the last bit position (0x80000000).

----
**Space Mouse Pro and SpaceMouse Pro Wireless** have a unique event for 'Dual Function' keys:
| Event | Size | Word Bits | Type | Bit Range | Description |
| ---- | ---- | ---- | ---- | ---- | :--- |
0x16 | 5 | 8+32 | BITWISE | 12-15 | For HELD keys 1, 2, 3 and 4.

Event 0x16 occurs when you HOLD down a number key (1-4) and it generates the same bitwise value as the short key press (event 0x03).

----
**SpaceMouse Enterprise** has two additional INTEGER key events:
| Event | Size | Word Bytes | Type | Valid Range | Description |
| ---- | ---- | ---- | ---- | :--- |
0x1c | 13 | 1+2+2+2+2+2+2 | UINT16 | 1-176 | Key constants (up to 6 key values in a packet).
0x1d | 13 | 1+2+2+2+2+2+2 | UINT16 | 1-176 | **Dual Function** key HELD down.

There are a total of 31 physical keys, which include 20 Dual Function (long-press) keys, for a total of 51 keys, (sort of). Event 0x1d is ONLY generated for these long-press keys.

The 3 separate button events (0x03, 0x1c and 0x1d) are related:
- Short key presses generate both a 0x03 and 0x1c button DOWN event and a button UP event (with the current state of all keys UP or DOWN).
- Integer based events (0x1c and 0x1d) have values that match the bitwise bit position (offset by +1), but not all keys codes are within range:
  - eg. An integer key value of 15  = bit position 14 (mask 0x00004000).
  - eg. ENTER = 36 = 0x000000000 (is outside the 32bit range).
- The first Dual Function key DOWN event (0x1d) is immediately followed by an 'all buttons UP' 0x03 and 0x01c event (with all zero's regardless of current key states).
  - The the Dual Function key UP event does not (usually) generate the secondary events 0x03 and 0x1c.

--- BELOW IS UNDER CONSTRUCTION ---
- Buttons are not contiguous there are gaps in the numbering sequence.
- Event 0x1c occurs for ALL keys as follows:
  - A key code integer value that ranges from 1 to at least 176 (possibly 192).
  - For short key presses you get the same INTEGER value(s) from event 0x1c. The first 31 key codes match the bit position of event 0x03 bitfield.
  - Key combos up to 2 keys, will use both the low (default) and high word, (3+ keys can cause undefined behaviour).
  - An 'all clear' key up event occurs with the special 'Dual Function' keys as outlined below.
- Key combo's with BITWISE key(s) and 'Dual Function' key(s) can generate odd results, (similar to below).

- Event 0x1d Dual Function keys will alternate up to 4 different key codes:
  - This event ONLY happens after holding one of the dual function keys for 1+ seconds.
  - A hold down key event (0x1d) is immediately followed by a pair of 'clear all' key events (0x03 and 0x1c) which have all zero's.
  - The event is repeated once a second while the key is held down.
  - The keys codes can occupy either the low and/or high word.
  - The keys have the same integer value as a short press of the same key (event 0x1c).
  - Press 2 keys and you get alternating values every 1 sec with a value in the lower (int16) word.
  - Press 3 keys and you get an alternating events every 1 sec. The first event has a pair of (int16) key values (low and high word). Then it is followed in the next second by an event with a single (3rd) key in the low word, (may not always be the low-word, more testing needed!) In general, the order appears to be related to key value, (not the order in which keys are pressed).
  - Press 4 keys and you get a pair of alternating dual events.
  - Press 5+ keys and same as 4 keys (the highest value key(s) will not show up).
  - There appears to be two types of **Dual Function** keys for the SM Enterprise: 
    - Keys that **ALWAYS** behave as Dual Function keys:
      - TOP[BOTTOM], RIGHT[LEFT], FRONT[BACK], ROLL_CW[CCW], ISO1[ISO2], V1[SAVE V1], V2[SAVE V2], V3[SAVE V3].
    - Keys that **SOMETIMES** behave as Dual Function:
      - 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.
      - They will NOT generate a Dual Function (event 0x1d) if you 
        - Check '[X] Disable On-Screen Display' in the Buttons properties dialog.
        - VERIFY!!! 3DxWare service is stopped (or not installed at all)?
        - You WILL get this HID event if the 3DxWare driver is NOT installed, (LCD and LED's will be off).

*There is a bug where 3DxWare Properties 'Buttons' lose the ability to set the LCD buttons (1-12) to 'Application -> Cmd 1, 2, 3...).

----
### Useful Resources
We plan to add device specific key lists with each event type, but meanwhile:

- A set of (current) device specific key HID event ID types and key values are defined in the 'Base.xml' file found within the 3DX Windows driver folder at '../Program Files/3Dconnexion/3DxWare/3DxWinCore64/Base.xml'
  - Note that Base.xml does NOT include all devices, nor the event 0x03 bitmask values for the SpaceMouse Enterprise. However, you can interpret the integer value (event 0x1c) as the bitmask bit position. Also, the 'SpacePilot Pro' schema (same file) lists the key 'Mask' values for event 0x03, and they are the same values as the (subset of) keys used by SM Enterprise.
  - Also, the Base.xml file contains reference to a 'V3DK_VIRTUALLCD' key ID (V3DKID) that does NOT appear in any enumerated lists in any of the header files (eg. virutalkeys.hpp). Also, that if you hold such keys (eg. SM Pro or SM Enterprise 1, 2, 4...), that you will get the same behavior as other Dual Function keys (eg. SM Pro event 0x16 or SM Enterprise event 0x1d) with the same key value as a short press event (0x03 and/or 0x1c). Further there is no clear.

- A complete list of all keys per device is defined in the 'virtualkeys.hpp' header file, provided with 3Dconnexion SDK (..\sdk\Inc\vurtualkeys.hpp'
  - This includes the (different) key ordering used by older devices (eg. Space Explorer).
  - Space Pilot button list only has 20 buttons, but the marketing docs says 21+. Perhaps someone can (or has) test this device and provide information, (perhaps is related to the 'CONFIG' and/or 'PANEL' buttons).

- There is also a related discussion here:

https://forum.3dconnexion.com/viewtopic.php?f=19&t=39870

----
### 3Dconnexion ISSUES 

SpaceMouse Enterprise HW BUG:
- There appears to be a HW bug with the SpaceMouse Enterprise, where if you press and hold 3 (or 4) of the dual function keys (eg. ROTATE + T + F), you get the event = 0x03 and 0x1c with (partial = some, but not all related) key values. The usual behavior (with 1 or 2 keys held) is that a key-down (HOLD) event = 0x1d is followed by a pair of 'clear-all' key-up events 0x03 and 0x1d (with value = all zero's). Note that this is a corner case, but the app developer should know to ignore any event = 0x03 values during event = 0x1d, (until the all clear-all key-up event 0x1d with all zero's).

3DxWare:
- Lost functionality, missing config button 'App Cmd 1...':
  - Using W10 Pro 64bit, we observed with 3DxWare64_v10-6-5_r3156 that in the Properties 'Buttons' dialog, you could set the keys to a type 'Application -> App Cmd 1, 2... '. However, this option disappeared and did not come back (tried 'Reset all settings' and rebooting.)
- Load previously saved Settings (FIXED):
  - We observed that with 3DxWare64_v10-6-5_r3156 the ability to load saved Property settings did not work. This appears to be fixed with 3DxWare64_v10-7-0_r3248.
- Functionality Request:
  - It would be very useful if you could load the Property settings to a different app. A common use case is that every time you compile you have to manually setup all the settings for the new binary. Another thing, is that it would be helpful if you could provide the end-user with a settings file that would work on deployment (perhaps this is already possible?)
- The 'Base.xml' file does not specify that the SM Enterprise also generates the BITWISE key event (0x03) for all keys presses, (note that the data will be all zero's for the out-of-range keys values > 32).

SDK:
  - The 'Space Pilot' key list in 'virtualkeys.hpp' only defines 20 keys (bits 0-19), but there are 21 keys. The last (missing) key is the 'CONFIG' button (bit 20).

----
#### 3Dconnexion (SDK) attribution:
"3D input device development tools and related technology are provided under license from 3Dconnexion. © 3Dconnexion 1992 - 2018. All rights reserved."