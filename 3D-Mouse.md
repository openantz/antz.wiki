## 6DOF Spacemice - Spaceball to SpaceMouse (1988-2020)

We support the current [**3Dconnexion**](https://www.3dconnexion.com) **SpaceMouse** devices and some legacy ones too.

----
### Installation (3Dconnexion)
- Download and install device driver from: https://www.3dconnexion.com/
- Run ANTz and [configure 3Dconnexion settings](3D-Mouse#important-3dconnexion-settings).

For older devices and general info you may want to see:
- http://spacemice.org

----
### Tested (working) 3Dconnexion Spacemice:

Tested **working** models:
- **SpaceMouse Navigator**
- **Space Mouse Pro**
- **SpaceMouse Wireless**
- **SpaceMouse Enterprise**

*Works with current ANTz-xr_2020-11-20 using a custom patched freeglut.dll (v3.2.0x) with added support the new 3Dconnexion VID=0x256F based devices (ie: SpaceMouse Wireless & Enterprise). We expect that the patch will be rolled into future versions of FreeGLUT.

----
### Un-tested (may work):
- Current (2020-11-20) 3Dconnexion devices with VID = 0x256F:
  - SpaceMouse Pro Wireless
  - SpaceMouse Compact
- Former 3Dconnexion devices with Logitech VID = 0x042D:
  - Spacemouse Plus XT
  - Spacemouse Classic
  - Spaceball 5000
  - Space Traveller 3D Mouse
  - Space Pilot 3D Mouse
  - Space Explorer 3D Mouse 
  - Space Navigator for Notebooks
  - SpacePilot Pro 3D Mouse
- Older Spacemice may work, perhaps starting with the first **Spaceball 1003** in 1988.
  - Find '**Spacemice**' info at: http://spacemice.org

----
### Controls

For how multiple devices (keyboard, mouse, 6DOF, etc) interact together, you may want to see:
- [**User Commands**](User-Commands)

The **3Dconnexion SpaceMouse** (family) are 6DOF devices that operate the camera and modify glyphs (currently selected by the keyboard, system mouse/trackpad/touchscreen or zSpace Stylus).
- The **[3Dmouse: (tool) ]** GUI indicator is visible (**ONLY**) when a [3Dconnexion driver is installed](3D-Mouse#spacemouse).
- **L button** - changes mode between **Camera** (**blue**) and **Glyph** (**red**).
- **R button** - changes **tool** type:
  - Camera mode (**blue**) has two navigation methods:
    - **[Orbit]** - around (**Twist/Tilt**) and zoom in/out (**Forward/Back**) of currently selected object.
    - **[Fly]** - around the scene (6DOF).
  - Glyph mode (**red**) has several tools:
    - **[Combo]** - orientation (**Twist/Tilt/Roll**) and translate (**Push XYZ**).
    - **[Move]** - translate (**Push XYZ**).
    - **[Rotate]** - orientation (**Twist/Tilt/Roll**).
    - **[Size]** - Uniform scale (**Up/Down**), non-uniform (**Left/Right**) & (**Forward/Back**).
    - **[Color]** - **Alpha** (**Up/Down**) or **RGB** color (**Twist/Tilt/Roll**).
  
Hint: can also **L/R-click** on GUI indicator to change modes with (2D) mouse or zSpace Stylus.

**Important**, you may need to [disable the 3D connexion GUI overlay](Space-Mouse) to prevent popping up on top of the app.

----
### IMPORTANT 3Dconnexion SETTINGS!!!!

TO AVOID strange behavior (like scrollwheel from the SpaceMouse), you MIGHT NEED to config the 3Dconnexion settings.

- 1st - MAKE SURE that ANTz is running and IS the MOST RECENT active window when changing the settings, (the app name 'antz' will be displayed in the 3Dconnexion settings dialog, see picture below).  This is because **3Dconnexion settings are specific to each app**.

- 2nd - Deselect ALL 'Navigation' checkboxes in the 3Dconnexion 'Advanced Settings' preferences (to prevent unwanted scrollwheel behavior.)

- 3rd - Set both L&R buttons to 'Disabled' (to prevent floating utility dialogs from popping up).

*Default settings for 3Dconnexion buttons vary with the model.

-----
### SpaceMouse (standard edition) - Uncheck ALL boxes in **'Advanced Settings'**
<img width="1440" alt="ANTz-3Dconnexion-config" src="https://user-images.githubusercontent.com/8144433/67290416-e53f9f80-f494-11e9-86ff-8955976683e7.png">

-----
### SpaceMouse (standard edition) -  Disable both L&R **'Buttons'**
<img width="920" alt="3Dconnexion_Disable-Buttons" src="https://user-images.githubusercontent.com/8144433/67289891-2e432400-f494-11e9-8c48-bb82bfd7b72b.png">

-----
### SpaceMouse (standard edition)
### Example of Floating Dialog triggered by button config.
![3dconnexion_Radial-Menu](https://user-images.githubusercontent.com/8144433/67290745-6ac34f80-f495-11e9-93dc-723d987a4568.png)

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
- 3Dconnexion Spacemouse Enterprise does not work. Related to the freeglut support for Spaceball done in 2014.

Related Issue:
- [#165 - VR support for 6DoF interaction](../issues/165)

ToDo:
- 6dof camera plane object movement for sub-nodes (non-root glyph).
- 6dof HLS color control, (custom user pallete?)
- 6dof remove proprietary lib, (solve 3dconnexion scrollwheel issue).

----
#### 3Dconnexion (SDK) attribution:
"3D input device development tools and related technology are provided under license from 3Dconnexion. © 3Dconnexion 1992 - 2018. All rights reserved."