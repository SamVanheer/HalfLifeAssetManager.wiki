Half-Life Model Viewer is a brand new tool based on HLMV 1.25 and Jed's Model Viewer 1.36 that provides an entirely rebuilt model viewer. Unlike previous model viewers, this tool uses a cross-platform GUI library, minimizes direct use of platform specific code, and is designed to allow for maximum code reuse.

## Download

See the releases for a download link: https://github.com/Solokiller/HL_Tools/releases

## Options

Model viewer provides a number of options that allow for customization and enables it to provide a more complete representation of the models it has.

### Game configurations

Game configurations allow model viewer to access game content located in both the main game directory, as well as SteamPipe directories. It also supports mod directories. See [[Game configurations|Game-configurations]] for more information.

## Changelog

### V3.0 Alpha

#### Project wide changes

* Replaced wxWidgets GUI library with Qt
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

#### Studiomodel

* Fixed the coordinate system so that all positions and angles work on the correct axes. The coordinate system as used by model viewer from its first incarnation up until now rotated the world instead of applying a view matrix, which resulted in incorrect calculations elsewhere.
    * Fixed the studio model renderer inverting the view right vector when calculating chrome. This still worked because the coordinate system was broken.
* Added the option to autodetect viewmodels. When enabled, any model whose filename starts with `v_` will default to the first person camera.
* Added ground texture scrolling. The texture scrolls at the ground speed set by the animation, which is the length of the linear movement vector.
* Moved lighting controls from CTRL + left mouse button drag to its own panel. 2 dials allow changing the X and Y axis angles to adjust the lighting vector.
* Reworked the compiler and decompiler frontends to use a single dialog design and to add the command line options for vanilla studiomdl as convenience settings. The executable paths can be configured from this dialog as well, eliminating the need to go to the Options dialog first.

##### Cameras

* The Arc Ball camera (previously called "Free View") now orbits around the target position instead of the world origin. This position is calculated based on the size of the model and centers the camera on it. As before, holding Shift while dragging with the left mouse button moves the camera in the YZ plane. This means dragging left and right moves the model left and right, dragging up and down moves the model up and down.
* A new camera has been added: Free Look. This camera starts at the same position as the Arc Ball camera but moves freely in the world. Dragging with the left mouse button turns the camera, allowing you to move around and view the model from angles that the Arc Ball camera cannot reach. Holding Shift while dragging with the left mouse button moves the camera left, right, up and down.
* The First Person camera works as before. The field of view setting can now be found in the Cameras panel.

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

* Added ground texture size setting. This setting determines the tile size of the ground texture, in units. This allows the texture to repeat instead of stretching to cover the ground.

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

### V2.9 Beta 005

* It is no longer an error to have no audio device (speakers, headphones, etc) available

### V2.9 Beta 004

* Made sure the window position & size is restored before setting the maximized property to ensure the window is restored to the correct display when using multiple displays
* Removed Refresh() call in C3DView::MouseEvents to fix animation framerate issue while interacting with the mouse
* Made sequence event info panel panel grow to fit options string
* Fixed incorrect grid column index for event info panel
* Reworked save model feature to use separate dialog
* Reworked SaveStudioModel function to use exceptions for error reporting
* Added option to correct sequence group filenames embedded in main model on save (setting will be remembered)
* Disabled GL_BLEND when drawing background texture to avoid leaking additive rendering state from additive textures
* Ensured correct wxImage constructor overload is selected
* Made image copying code easier to read
* Ensured background images load correctly if image width is not a multiple of 4

### V2.9 Beta 003

* Improved UTF8 filename support to allow loading and saving files that have Unicode characters in their paths, as well as UTF8 character handling in the settings file parser

### V2.9 Beta 002

* Added buttons to the File menu to load the previous and next models in the directory that the current model is located in. These buttons are hotkeyed to the arrow LEFT and RIGHT keys respectively. These actions will wrap around if they reach the beginning or end of the list of files in a directory
* The save model dialog is now initialized to the directory and name of the model that is being saved
* Improved texture file detection (*T.mdl); attempting to load a texture file will now show an error with appropriate information instead of loading the file as an empty model
    * Texture files are identified by their lack of a model name in the studiohdr_t::name field

### V2.9 Beta

#### Project level changes
* HL_Tools project now uses C++17
* Refactored the codebase: all libraries have been merged into HLMV, the SpriteViewer project has been removed
* Updated CMake to use version 3.16, CMakeLists files now use more modern ways to define targets
* Removed CString class (internal change, no change in program behavior)
* Removed app system (previously used to load libraries)
* Removed obsolete types and constants
* Set floating point behavior to strict to ensure floating point operations such as texture color hue alteration works properly

#### General
* The fullscreen window now uses the same 3D view as the normal window enabling it to share state such as individual hitbox or attachment drawing, as well as background textures
* Replaced FMOD with OpenAL Soft, AudioFile for wav file loading & Xiph libogg, libvorbis and libvorbisfile for Ogg Vorbis file loading to comply with FMOD non-commercial license clause 2 "FMOD Studio Engine is not distributed as part of a game engine or tool set;"
* Reworked studio model loading code to use exceptions for error handling. More information is now provided when an error occurs, which should help identify the cause of the problem (which file, which type of error, etc)
* Reworked studio model data storage to use smart pointers, which helps eliminate the possibility of memory leaks if an error occurs during loading
* Fixed off by one bug in sequence file saving code (did not affect saved data, internal issue)
* Fixed texture ids being deleted during texture replacement when they were still being used
* Pressing F5 will reload the model, and reset all viewer state (saving viewer state is too complicated to change in 2.x)
* The window position, size and whether the window is maximized are now saved and restored
* The current camera and control panel are now saved and restored
* Added support for Counter-Strike 9 way blends
* The Shift + Mouse drag translation operation directions now work like they did in Jed's Model Viewer and earlier by default

#### Options dialog
* Implemented option to use a timer for frame logic. The timer based version has a much lower framerate but does not keep the CPU busy
* Added options to invert the horizontal and vertical dragging directions in the 3D view

#### Control panels
* Improved control panel layout to reduce overall size
* Added readonly textboxes containing QC strings for attachments and hitboxes
* Moved the origin and scale controls to a new "Model Data" control panel
    * The Origin preview settings are no longer preview settings; they now modify all root bones allowing you to directly edit the model origin. The input values now map directly to the underlying values, previously X mapped to Z and Z mapped to -X
* Moved the crosshair and guidelines display options to the "Model Display" control panel
* Removed the Fullscreen panel and moved the button to the main control bar next to "Reset Light Vector"

##### Model Display
* Fixed the "Show Normals" option not showing the vertex normals stored in the model
* Added "Show Player Hitbox" option to draw a transparent green box showing the player hitbox (32x32x72)
* Added buttons to center model on origin and to align on ground using the bounding box minimum from either the `idle` sequence if it exists, or the first sequence if there is no `idle` sequence
* Added checkboxes to enable shadow rendering and to fix Z fighting in shadows (shadow quality is poor, just like the engine's shadows)

##### Global flags
* Fixed typo in model flag "Rotate"

##### Textures
* The default name for textures in the "Export Texture" file selection dialog is now the name used by the model for that texture
* Added "Import All Textures" button that will import all textures in a selected directory that match the name of the textures in the model
* Added "Export All Textures" button that will export all textures to a selected directory
* Chrome textures can have an arbitrary size now (still needs engine support, only Sven Co-op supports it at the moment)
* Fixed the mesh list not listing meshes for textures used as alternates only (e.g. scientist hands)
* Added sliders and spinners to set the topcolor and bottomcolor values for textures that use `Dm_Base.bmp` or `Remap` hue alteration. This also includes a read-only textbox containing the integer value used for `pev->colormap`

##### Sequences
* Added "Reset Speed" button to the Sequences panel to reset animation speed to the default setting
* Added "Looping Mode" sequence option
* Added "Restart Sequence" button
* Added Duration sequence info
* Added "Is Looping" sequence info
* Added Activity & Activity Weight sequence info (Activity name is based on SDK values; mods may use custom compilers to produce different activity names, which HLMV cannot access)
* Reworked the animation speed controls to use a spin control which acts as a framerate control, with a maximum of x10 (previous limit was x5). Pressing the up or down buttons, or using the up or down arrow keys will adjust the framerate by 0.1 second, pressing page up or page down adjusts by 1 second
* Added sliders and spinners to control the blending values

##### Attachments
* Attachment origins can now be edited in the Attachments panel. The "vectors" variables have been removed from this panel because the data is obsolete and never used

##### Hitboxes
* Added the Hitboxes control panel; this panel allows you to view individual hitboxes and edit all of their data (which bone it's tied to, the hitgroup, and the bounding box)

### V2.8 Beta

* Properly open the save file dialog for screenshots, provide different extensions and a default filename
* Infer screenshot extension from selected filename. Supported extensions are listed here: https://docs.wxwidgets.org/3.0/classwx_image.html#a9416097f955a828243cba8431e7044d4
* Default file format for screenshots is now PNG
* Use OpenGL viewport size to read & save screenshots
* Set pack alignment to 1 to prevent padding from skewing screenshot result
* Enable scrollbars in control panels when part of the control panel cannot be seen
* Changed checkbox layout for the Model Display panel to avoid creating a vertical scrollbar when there would otherwise be enough space
* Set correct OpenGL options when drawing axes
* Add check to prevent crash if framebuffer creation is not supported
* Rework UV render to texture code to eliminate need to use framebuffer

### V2.7 Beta

* Fixed Test Origins values not applying to correct axes (thanks Marphy Black)
* Fixed viewmodel origin being off by 1 unit in the Z axis (thanks Marphy Black)

### V2.6 Beta

* Added readonly field to display pev->body value

### V2.5 Beta

* Added support for .dol files (PS2 Half-Life model format)

### V2.4 Beta

* Increased far Z value from 4096 to 16777216 (2^24)
* Changed how the view is centered after loading a model to avoid putting the camera very far away from the origin, making the model invisible
* Added a new option to disable rescaling textures to power of 2

### V2.3 Beta

* Increased maximum texture dimensions to 4096

### V2.2 Beta

* Upgraded wxWidgets to 3.1.2
* (For developers only) Reworked wxWidgets library dependency lookup to find the installation automatically. This makes potential cross platform development easier
* Fixed a bug that made it impossible to change skin families if the model has an external textures file (*T.mdl) (Thanks Marphy Black). See https://github.com/Solokiller/HL_Tools/issues/57
* Compiled with Visual Studio 2017 targeting Windows XP with the v141_xp toolset

### V2.1 Beta

* Upgraded FMod sound system from FMod Ex to FMod Studio (Thanks Joël Troch)
* Fixed program icon not being used
* Activated Windows XP support to prevent compatibility issues
* Added global model flags control panel

### V2.0 Beta

Changes compared to Jed's Model Viewer and HLMV 1.25:
* Fixed UI bone controller sliders resetting to default despite the actual controllers being different
* Mirror on ground correctly limits itself to the floor quad by using the stencil buffer
* Fullscreen mode is actually fullscreen now
* Sound playback handles SteamPipe directory structure properly
* Settings are managed through an options dialog, rather than individual menu items
* Merged the Weapon Origin panel with the Sequences panel; Switching between free view and weapon origin is done using a separate radio button group
* Fixed a typo in the model info output: Attatchments -> Attachments
* Moved the "Drawn Polys" text to the main bar
* Added FPS counter
* Added logging to file support
* Converted mathlib to C++, changed to use GLM
* Added checkboxes for mirroring on each axis (helps simulate Counter-Strike weapon model looks)
* Fixed model viewer not shutting down when closed
* CPU usage is more reasonable
* New control panels have been added to provide more data analysis:
    * Attachments panel: Lists all attachments and highlights the currently selected attachment
    * Bones panel: Lists all bones and highlights the currently selected bone
* Coordinate system matches Half-Life's version
* Drag and drop support for models
* Corrected view right vector calculation
* Chrome now uses floating point coordinates for better accuracy (Thanks DoomMusic)
* Chrome calculations are now much closer to those of the engine
* New options have been added:
    * Cull backfaces
    * Adjust First and Third person Field Of View
    * Display surface normals
    * Show world axes, just like Hammer does
    * Multiply pitch with framerate to simulate pitch changes
* Text boxes that represent numbers use widgets that restrict input to numeric characters
* The texture in the Textures panel can be dragged around
* Maximum zoom level in the Textures panel is now x 10
* Increased maximum range for light vector manipulation
* Added button combination to control light vector Z axis: holding down CTRL and SHIFT enables it
* Added front-end for StudioMdl and MdlDec command line tools; this uses a generalized template approach for command line configurations to allow you to easily run the tools with slight differences in input
* The editor for QC files is now the system default for the file type
* Added option to edit sequence events
* Implemented high FPS render loop with frame limiter to prevent stuttering.
* Added fullbright rendering support (Svengine specific).

## Screenshots

### Modern UI

<a href="http://i.imgur.com/DSCiKfz.png">
<img src="http://i.imgur.com/DSCiKfz.png" width="1000">
</a>

Half-Life Model Viewer uses wxWidgets, which provides it with a modern, cross-platform UI.

### Bone information

<a href="http://i.imgur.com/3PkxvTi.png">
<img src="http://i.imgur.com/3PkxvTi.png" width="1000">
</a>

The new Bones control panel displays information about each bone and highlights the currently selected bone.

### Attachment information

<a href="http://i.imgur.com/7EGhUrV.png">
<img src="http://i.imgur.com/7EGhUrV.png" width="1000">
</a>

The new Attachments control panel displays information about each attachment and highlights the currently selected attachment.

### Updated Weapon Origin view

<a href="http://i.imgur.com/CDC4bHA.png">
<img src="http://i.imgur.com/CDC4bHA.png" width="1000">
</a>

The Weapon Origin view has been updated. It can now be used at any time, rather than when using a specific control panel. The Field Of View for both Free view and Weapon Origin view can be adjusted separately.

### Mirroring

<a href="http://i.imgur.com/atLiTs6.png">
<img src="http://i.imgur.com/atLiTs6.png" width="1000">
</a>

Several improvements have been made to the mirroring of models. The Mirror On Ground option now restricts itself to the ground, rather than being rendered underneath regardless of whether it's visibly inside the ground area.

It is now possible to mirror the model itself on all 3 axes. This allows you to view Counter-Strike weapon models as they appear in-game by mirroring them on the Y axis.