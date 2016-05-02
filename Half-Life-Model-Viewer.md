Half-Life Model Viewer is a brand new tool based on HLMV 1.25 and Jed's Model Viewer 1.36 that provides an entirely rebuilt model viewer. Unlike previous model viewers, this tool uses a cross-platform GUI library, minimizes direct use of platform specific code, and is designed to allow for maximum code reuse.

## Options

Model viewer provides a number of options that allow for customization and enables it to provide a more complete representation of the models it has.

### Game configurations

Game configurations allow model viewer to access game content located in both the main game directory, as well as SteamPipe directories. It also supports mod directories. See [[Game configurations|Game-configurations]] for more information.

## Changelog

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