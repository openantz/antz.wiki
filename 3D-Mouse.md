### 3D Mouse support for 3Dconnexion

ANTz supports (6DOF) 3Dconnexion 3D Mouse family using **freeglut 3.2.0 Spaceball** API.

Tested working **3Dconnexion** models:
- **SpaceMouse Compact**
- **SpaceMouse Pro**

Tested **NOT** working:
- **SpaceMouse Enterprise** (issue related to freeglut 3.2.0)

### Installation
- Download and install device driver from: https://www.3dconnexion.com/
- Run ANTz and configure 3Dconnexion settings (see below).

*Note that the OS will see a 'Logitech SpaceNavigator' device driver.

### Untested 3D Mouse Devices
- In 2014, **freeglut version 3.2.0** updated the support for **3Dconnexion** devices, which now works up to the **SpaceMouse Pro**. The API is based on the traditional **glutSpaceBall()** event callbacks.
- Likely works, but **untested** on other models, listed here: https://en.wikipedia.org/wiki/3Dconnexion#Products

### Controls

Navigation:
- **mode: Camera**
- **tool: Orbit, Fly & Look**

Edit Tools:
- **mode: Edit**
- **tool: Combo, Move, Rotate, Scale & Color**

**SpaceMouse Compact** buttons:
- Left-button switches between Camera modes: **Orbit** and **Fly**.
- Right-button switches to **'mode: Edit'**.

### IMPORTANT 3Dconnexion SETTINGS!!!!

TO AVOID strange behavior (like scrollwheel from the SpaceMouse), you MIGHT NEED to config the 3Dconnexion settings.

- 1st - MAKE SURE that 'antz' app is running and IS the MOST RECENT active window (will be displayed within the 3Dconnexion dialog) when changing the settings.  This is because 3Dconnexion settings are NOT global, but instead specific to each app.

- 2nd - Deselect ALL 'Navigation' checkboxes in the 3Dconnexion 'Advanced Settings' preferences (to prevent unwanted scrollwheel behavior.)

- 3rd - Set both L&R buttons to 'Disabled' (to prevent floating utility dialogs from popping up).

*Default settings for 3Dconnexion button vary with the model.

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
- 6dof camera plane object movement.
- 6dof manipulate current selection set.
- 6dof HLS color control, (custom user pallete?)
- 6dof separate tool mode?
- 6dof Single (up/down) axis for scale XYZ/XY/Z.
- 6dof remove proprietary lib, (solve 3dconnexion scrollwheel issue).
- 6dof bug: on start displays 'Orbit' mode w/ no objects and IS in fly mode. If you create an object, it diplays camera mode, but acts as if in edit mode, until 6dof click.
- Selection highlight (wireframe) for cam mode (spacebar toggles ON/OFF).