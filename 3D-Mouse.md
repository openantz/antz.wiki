## 6DOF Spacemice - Spaceball to SpaceMouse (1988-2020)

The **Spacemice** (family) are a type of 3D Mouse (6DOF) device that we use to operate the camera and modify glyphs. When a Spacemice device (driver) is detected the **[3Dmouse: (mode) ]** indicator will appear in the ANTz GUI. 

We support the current [**3Dconnexion**](https://www.3dconnexion.com) **SpaceMouse** devices and some legacy ones too.

----
### Quick Setup
- Download and install device driver from: https://www.3dconnexion.com
- Run **ANTz** and if needed [configure 3Dconnexion Properties](3D-Mouse#3dconnexion-properties).

For older devices and general info you may want to see:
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
### Developers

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
## 3Dconnexion HID Data Packets

- Logitech VID = 0x042d (Legacy 3Dconnexion)
- 3Dconnexion VID = 0x256f (New SpaceMouse family) 

#### 6DOF - Spacemice Families (USB)
VID | PID | Name
| --- | ---- | :---- |
0x046D | 0xC603 | Spacemouse Plus XT
0x046D | 0xC605 | CADman
0x046D | 0xC606 | Spacemouse Classic
0x046D | 0xC621 | Spaceball 5000
0x046D | 0xC623 | Space Traveller 3D Mouse
0x046D | 0xC625 | Space Pilot 3D Mouse
0x046D | 0xC626 | Space Navigator 3D Mouse
0x046D | 0xC627 | Space Explorer 3D Mouse
0x046D | 0xC628 | Space Navigator for Notebooks
0x046D | 0xC629 | SpacePilot Pro 3D Mouse
0x046D | 0xC62B | Space Mouse Pro (original)
0x256F | 0xC62E | SpaceMouse Wireless (cabled)
0x256F | 0xC62F | SpaceMouse Wireless Receiver
0x256F | 0xC631 | SpaceMouse Pro Wireless (cabled)
0x256F | 0xC631 | SpaceMouse Pro Wireless
0x256F | 0xC632 | SpaceMouse Pro Wireless Receiver
0x256F | 0xC633 | SpaceMouse Enterprise
0x256F | 0xC635 | SpaceMouse Compact

#### NOT Spacemice:
VID | PID | Name
| --- | ---- | :--- |
0x256F | 0xC651 | CadMouse Wireless
0x256F | 0xC652 | Universal Receiver
0x256F | 0xC654 | CadMouse Pro Wireless
0x256F | 0xC657 | CadMouse Pro Wireless Left

The 1st byte of all (multi-axis 0x08) 3Dconnexion HID data packets are the (ReportID) 'Event' number.

Logitech (legacy 3Dconnexion) VID=0x046d devices PID (Space Pilot / Navigator / Explorer / Pilot Pro and Space Mouse Pro (wired):
Event | Data Packet Bytes | Data Format | Details
| ---- | ---- | ---- | :---------- |
0x01 | 1 + 6 | X,Y,Z | Translate motion.
0x02 | 1 + 6 | rX,rY,rZ | Rotate.
0x03 | 1 + 2, 3 or 4 | buttons BITWISE | Space Pilot = 24bits, Space Pilot Pro = Space Mouse Pro = 32bits.

*Need to verify the (bitwise) button data bits for all devices with VID=0x046d:
Bits | Buttons | Devices
| ---- | ---- | :---------- |
16bits | 2-?  | Space Navigator (and all other VID=0x046d devices).
24bits | 15   | Space Pilot (only)
32bits | 31   | Space Pilot Pro (original) and Space Mouse Pro.

VID=0x256f devices (SpaceMouse Pro Wireless (2nd Gen) / Wireless / Enterprise / Compact):
Event | Data Packet Bytes | Data Format | Details
| ---- | ---- | ---- | :---------- |
0x01 | 1+12| X,Y,Z,rX,rY,rZ (6X - 2 bytes) | SM Enterprise and maybe all VID=0x256f?
0x02 | n/a | Verify this does not exist?
0x03 | 1+4 | bitwise buttons (32bits)| SM Pro and Enterprise.
0x16 | 1+? | button (? bytes) | Is ONLY the V3DK_VIRTUALLCD key for SpaceMouse Pro Wireless?
0x1c | 1+4 | 2X int16 buttons (hi, low) | All VID=0x256f devices?
0x1d | 1+4 | 2X int16 buttons (hi, low) | Dual function (HELD) buttons for SM Pro and Enterprise.

#### Button Event Behavior for VID=0x256f devices:
Note that BITWISE data values (for event 0x03) include the current key state of ALL standard keys (non-dual function). For single key presses (or if you mask them) you get the same INTEGER value(s) as event 0x1c (from the defined key constants). However There are the following notable exceptions:
- Key combo's with the special 'dual function' keys can generate odd results (see BUG below).
- Event 0x1c will alternate up to 4 different key codes:
  - Press 2 keys and you get alternating values every 1 sec with a value in the lower (int16) word.
  - Press 3 keys and you get an alternating events every 1 sec. The first event has a pair of (int16) key values (low and high word). Then it is followed in the next second by an event with a single (3rd) key in the low word, (may not always be the low-word, more testing needed!) In general, the order appears to be related to key value, (not the order in which keys are pressed).
  - Press 4 keys and you get a pair of alternating dual events.
  - Press 5+ keys and same as 4 keys (the highest value key(s) will not show up).
  - The BITWISE key event 0x03 doe NOT seem to have a limit on the number of keys.


A set of device specific key events are defined in the 'Base.xml' file found within the 3DX Windows driver folder at '../Program Files/3Dconnexion/3DxWare/3DxWinCore64/Base.xml'. These are device subsets of the complete key list defined in the 'virtualkeys.hpp' SDK header file. This information is a from a (helpful) discussion here:

https://forum.3dconnexion.com/viewtopic.php?f=19&t=39870

BUG:
There appears to be a HW bug with the SpaceMouse Enterprise, where if you press and hold 3 (or 4) of the dual function keys (eg. ROTATE + T + F), you get the event = 0x03 and 0x1c with (partial = some, but not all related) key values. The usual behavior (with 1 or 2 keys held) is that a key-down (HOLD) event = 0x1d is followed by a pair of 'clear-all' key-up events 0x03 and 0x1d (with value = all zero's). Note that this is a corner case, but the app developer should know to ignore any event = 0x03 values during event = 0x1d, (until the all clear-all key-up event 0x1d with all zero's).

----
#### 3Dconnexion (SDK) attribution:
"3D input device development tools and related technology are provided under license from 3Dconnexion. © 3Dconnexion 1992 - 2018. All rights reserved."