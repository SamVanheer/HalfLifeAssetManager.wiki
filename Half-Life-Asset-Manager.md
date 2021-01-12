Half-Life Asset Manager is a brand new tool based on [[Half-Life Model Viewer 2|Half-Life-Model-Viewer]]. Unlike Half-Life Model Viewer this tool is designed to support multiple asset types. This allows the tool to be updated to support other Half-life 1 assets in the future.

The change in executable name also has the advantage that associations with `HLMV.exe` made by other versions of the program no longer affect this program.

## Minimum requirements

* Operating system: Windows 7 or newer
* OpenGL version: 3 or newer

## Download

See the releases for a download link: https://github.com/Solokiller/HL_Tools/releases

## Installation

The installer will take care of most of the installation process. Simply run the installer, change the install location if desired, choose which file extensions to associate the program with, and the installer will do the rest.

If you already have file associations set up for one or more of the file types supported by Half-Life Asset Manager then you will have to manually change the association in the [control panel](https://www.thewindowsclub.com/change-file-associations-windows).

The installer will also install the Visual Studio re-distributable. If it has already been installed then no changes will be made.

## Uninstalling

To uninstall Half-Life Asset Manager, simply run the program `maintenancetool.exe` located in the Half-Life Asset Manager install directory. Choose the option "Uninstall all components" to uninstall the program.

## Updating

To update Half-Life Model Viewer, first uninstall the current version and then install the new version. User configuration files are not removed by the uninstaller so you will not lose any settings.

## Options

Asset manager provides a number of options that allow for customization and enables it to provide a more complete representation of the assets it has.

### Game configurations

Game configurations allow asset manager to access game content located in both the main game directory, as well as SteamPipe directories. It also supports mod directories. See [[Game configurations|Game-configurations]] for more information.

## Differences between Model Viewer and Asset Manager

Asset manager is based on model viewer and as such has the same functionality. However asset manager has a completely rebuilt user interface designed using Qt instead of wxWidgets, and incorporates many improvements and new features.

### Changes in Beta 002

* Make shift+left mouse drag move the camera consistently regardless of angles
* Make mouse 3 button (back button) enable SHIFT dragging behavior
* Allow moving camera forward/backward using scroll wheel, with configurable speed setting in options dialog
* Save off last path used by load & save dialog actions

### Changes in Beta 001

* Update UI when eye position change is undone or redone
* Fix models always having eye position modified on load
* Add tooltips to timeline buttons
* Account for studiomodel texture file ending with lowercase T (for case sensitive filesystems) (Thanks Shepard)

### Changes in Alpha 006

* Use qDebug instead of message box to log unhandled exception (message boxes not available at this point in time)
* Validate studio model header length member to prevent corrupt models from loading and crashing the program
* Increase maximum vertices limit to 65535 from 2048 to support models that use increased limits
* Add model name edit box, mesh, vertex & normal count labels to body parts panel
* Set texture view scale range to [0.1, 20] with single step of 0.1. This makes viewing very large textures (> 512 width and/or height) possible without exceeding the viewport size
* Clean up main gitignore file
* Add missing GLM files
* Fix most issues preventing compilation on Linux (thanks to Shepard for providing these):
    * Add missing header includes, use correct header filename case
    * Add missing typename keywords
    * Make pure virtual destructors regular virtual
    * Use strncasecmp instead of _strnicmp on non-Windows platforms
    * Remove forced 32 bit compile flag for Linux, use correct exclude libs argument
* Add eye position edit control
* Implement custom style sheet support. See the [Qt documentation](https://doc.qt.io/qt-5/stylesheet.html) for information on how to use style sheets

### Changes in Alpha 005

* Rework max fps to be tick rate instead. Setting does not affect frame rate, only the frequency at which objects update
* Enable debug OpenGL context in debug builds only. This should result in much higher maximum framerates

### Changes in Alpha 004

* Fix render mode not initializing to texture shaded on load
* Add keyboard shortcuts for load, save as and exit
* Fix crash when changing game environments or configurations
* Add --portable command line parameter to use local settings file. The settings file will be created next to the executable
* Disable default game combo box when empty
* Clean file path before loading to ensure consistency when loading from different sources. This prevents the same file from being added multiple times to the recent files list
* Added portable installation archive to the releases

### Changes in Alpha 003

* Treat error codes 3010 and 5100 as expected when installing redistributable
* Properly adjust model position in first person camera view
* Ensure ShowUVMap setting is always synchronized
* Render scene at vertical refresh rate
* Update info bar when scene has finished drawing. This ensures the FPS value is representative of the scene redraw rate, rather than the tick rate which affects how often the animation frame is updated
* Only apply texture offset if mouse input started in 3D view

### Changes in Alpha 002

* Fix bone controller type being handled incorrectly
* Ensure bone controller values are set when bone controller index is changed
* Add checkbox to control whether filtered files are hidden or disabled in File List panel
* Add Browse button to change current root in File List panel
* Disable auto-sync with active game configuration in File List panel
* Set initial File List filename column width to 250 to ensure filenames are easier to read
* Fix crash when removing selected environment

### Changes since Half-Life Model Viewer V2.9

#### Project wide changes

* Replaced wxWidgets GUI library with Qt
* Compiled using the Visual Studio 2019 toolset
* Multiple assets can now be loaded at the same time and are accessible through tabs
* Generalized asset management to support file types other than Studiomodel version 10 (work in progress)
* Undo/redo support
* Standardized source code conventions (work in progress):
    * Header file extensions: .hpp
    * `#pragma once` instead of include guards
    * Simplified naming scheme for types and variables:
        * Type names, constants, global and public member variables: Pascal case
        * Private and protected member variables: lower camel case, prefixed with underscore
    * No mutable global variables (work in progress)
* Removed cvar system
* The maximum framerate is a bit lower than version 2 due to limitations on how often the window can be updated. With more updates on the graphics code stable 100 FPS should be perfectly possible, currently the framerate is still fairly good but may be affected by larger models, different hardware, etc, due to the use of OpenGL immediate mode. More work will be done to improve this.
* Implemented drag 'n drop support for multiple files. A single drop action that contains multiple local file URLs will open each file in its own tab, provided the file format is supported.
* Added File List dock panel. This panel lists the files in the active game configuration's game directory and allows opening of files in the viewer.
* Pressing F11 while the fullscreen window is active toggles between fullscreen and maximized.
* An option to disable audio playback has been added. If the loading of audio libraries causes problems that prevent you from opening the Options dialog, it is possible to manually disable loading by editing the settings file in `FOLDERID_RoamingAppData/Half-Life Asset Manager/Half-Life Asset Manager.ini` and adding this:
    ```
    [audio]
    EnableAudioPlayback=false
    ```
    Where `FOLDERID_RoamingAppData` is the location of the `Roaming` directory, usually located at `Users/AccountName/AppData/Roaming`.

#### Studiomodel

* Fixed the coordinate system so that all positions and angles work on the correct axes. The coordinate system as used by model viewer from its first incarnation up until now rotated the world instead of applying a view matrix, which resulted in incorrect calculations elsewhere.
    * Fixed the studio model renderer inverting the view right vector when calculating chrome. This still worked because the coordinate system was broken.
* Added the option to autodetect viewmodels. When enabled, any model whose filename starts with `v_` will default to the first person camera.
* Added ground texture scrolling. The texture scrolls at the ground speed set by the animation, both in the X and Y axes depending on the values in the linear movement vector.
* Moved lighting controls from CTRL + left mouse button drag to its own panel. 2 dials allow changing the X and Y axis angles to adjust the lighting vector.
* Reworked the compiler and decompiler frontends to use a single dialog design and to add the command line options for vanilla studiomdl as convenience settings. The executable paths can be configured from this dialog as well, eliminating the need to go to the Options dialog first.

##### Cameras

* The Arc Ball camera (previously called "Free View") now orbits around the target position instead of the world origin. This position is calculated based on the size of the model and centers the camera on it. As before, holding Shift while dragging with the left mouse button moves the camera in the YZ plane. This means dragging left and right moves the model left and right, dragging up and down moves the model up and down.
* A new camera has been added: Free Look. This camera starts at the same position as the Arc Ball camera but moves freely in the world. Dragging with the left mouse button turns the camera, dragging with the right mouse button moves the camera forward and backward, allowing you to move around and view the model from angles that the Arc Ball camera cannot reach. Holding Shift while dragging with the left mouse button moves the camera left, right, up and down.
* The First Person camera works as before. The field of view setting can now be found in the Cameras panel.
* Added a mouse sensitivity slider in the range 1 to 20 and defaulting to 5, which is the original movement speed.

#### Options Dialog

* Navigation uses a tree with categories and category entries. This allows grouping related options together without putting them all on the same page.
* Moved "Power Of 2 Textures" option from the General page to the Textures Panel.

#### Menus

* Added "Unload Background Texture" command
* Added Assets menu containing asset type-specific actions
* Added "Previous Camera" and "Next Camera" actions to cycle between cameras. These also have keyboard shortcuts (CTRL+U and CTRL+I respectively)
 
#### Control panels

* The main control bar, which contained camera, fullscreen and light vector controls has been removed. FPS and drawn polygons info is now displayed above the control panel area. Camera and light vector controls will be moved to another panels and fullscreen is a menu button. This allows control panels to use the full width of the program window
* The frame playback controls have been moved from the Sequences panel to its own separate area below the control panel area. This includes the current frame, speed, play/pause, restart and frame skip buttons
* Control panel height has been optimized to use as little space as possible to ensure controls are still visible on low resolution displays. testing is required to verify that this does indeed work as intended
* The Global Flags panel has been merged into the Model Data panel
* Added new panel: Cameras. This panel lists all available cameras for an asset and allows switching between them. Additionally, the field of view setting has been moved from Model Display to this panel, associated with the camera it belongs to.
* Added new panel: Lighting. This panel lists all available lights in the scene for an asset and allows changing lighting parameters.
    * Currently only the "Sky Light" light is available. This is the light that was used in previous versions of model viewer. The light vector controls that used CTRL+ left mouse dragging are now available as 2 angle dials for the X and Y axes, which control the light angles. These work much like Hammer's angle dials do: an X value of 270 (the initial value) points the light straight down. The Y value is the yaw angle.

##### Model Display

* Added ground texture size setting. This setting determines the tile size of the ground texture, in units. This allows the texture to repeat instead of stretching to cover the ground. This option can be disabled and is disabled by default, which causes the texture to cover the entire ground.

##### Sequences

* The panel layout has been greatly simplified due to many controls being moved to a separate area

##### Body Parts

* All bone controller settings have been added to the Body Parts panel and can be modified. Modifications are displayed in real-time for the current model. This includes the bone that the controller is attached to, the range it operates on, the controller index and which linear or rotational axis it affects
* Fixed a bug that caused the submodel combo box to always reset to the first value when changing the selected body
* Moved model info text to its own panel called Model Info

##### Textures

* The UV map export has been reworked to allow the user to configure the image being generated for export:
    * Output format: When selecting a filename to save the UV map to the user can select a format as well. All image formats supported by Qt are available: https://doc.qt.io/qt-5/qimage.html#reading-and-writing-image-files
    * Image scale: the image scale can be configured as a percentage value of the original image to allow for greater resolution
    * UV Line Width: the width of the UV lines can be configured to make them more visible
    * Overlay on texture: the UV map can be overload on top of the original texture
    * Anti-alias lines: Anti-aliasing smooths the lines
    * Add alpha channel: An alpha channel is added. If the image format supports alpha channels it will be included
* The UV line width can be configured for normal UV map display as well
* It is now possible to import textures from and export textures to any supported image format. See here for a list of formats supported by Qt: https://doc.qt.io/qt-5/qimage.html#reading-and-writing-image-files

    Note that if a texture being imported is not an indexed 8 bit image it will be converted. Conversion may cause a loss of color depth.

    For best results users should manually convert images in image editing programs to avoid problems like this, but basic cases should work fine using built-in conversion.

    Additionally textures exported as any format that supports indexed 8 bit with a palette should retain the palette, with index-specific colors intact (e.g. transparent color for masked textures).
* Added texture filters options. Texture minifying and magnifying settings can be switched between point (pixel-perfect) and linear (interpolated). Mipmap settings can be switched between none (mipmapping disabled), point (pixel-perfect) and linear (interpolated). These options are initialized with the default settings configured in the options dialog and do not change when those settings change. Only newly loaded assets will use the new settings automatically to preserve asset-specific settings.
* Added "Power Of 2 Textures" option. When changed all textures are re-uploaded with the new setting, which can affect texture blending and pixelation. This option is initialized with the default setting configured in the options dialog and does not change when that setting changes. Only newly loaded assets will use the new setting automatically to preserve asset-specific settings.
* Added "Flat Shade" texture flag. This is set by the compiler for chrome textures but was not provided in model viewer. It can now be set separately.
* Added "Mipmaps" texture flag. This enables mipmap generation. Mipmaps are only used when the mipmap filter is set to any option other than none.
* Added edit box to change the name of a texture.

##### Bones

* Added a checkbox to toggle bone highlight drawing
* Made bone settings editable. Note: settings pertaining to position and rotation are in relative space, relative to the bone parent

##### Attachments

* Added a checkbox to toggle attachment highlight drawing
* Made attachment settings editable. Note: settings pertaining to position are in relative space, relative to the bone parent
* The attachment name is no longer red when empty. Instead the text `(empty)` is drawn in a light gray color

##### Hitboxes

* Added a checkbox to toggle hitbox highlight drawing
* Made hitbox settings editable. Note: settings pertaining to size  are in relative space, relative to the bone parent