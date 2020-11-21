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
- 2nd generation devices with (new) **3Dconnexion VID = 0x256F**
  - SpaceMouse Pro Wireless
  - SpaceMouse Compact
- 1st generation 3Dconnexion devices with (original) **Logitech VID = 0x042D**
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
#### 3Dconnexion (SDK) attribution:
"3D input device development tools and related technology are provided under license from 3Dconnexion. © 3Dconnexion 1992 - 2018. All rights reserved."