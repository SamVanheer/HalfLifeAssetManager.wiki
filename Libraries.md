The Half-Life Tools toolchain is comprised out of a number of libraries. Some of these are static libraries, while others are dynamic link libraries. All libraries, their type and their purpose are listed below.

All libraries are subject to change.

Library name | Type | Description
------------ | ---- | -----------
LibHLCore | Load time linked dynamic library | Contains the core set of shared code. Currently it provides a shared logging system and a random number API.
LibHLStdLib | static library | Contains independent shared code. It provides settings, string utilities, mathematics functions and more.
LibKeyvalues | static library | Contains the Keyvalues parser and writer. It provides classes to enumerate over Keyvalues data.
LibFileSystem | runtime linked dynamic library | Contains the SteamPipe file system. A single shared interface enables all code to access the current active configuration.
LibSoundSystem | runtime linked dynamic library | Contains the FMOD sound system. In its current state, it is rather primitive, but functional.
LibCVar | runtime linked dynamic library | Contains the CVar manager.
LibRenderer| runtime linked dynamic library | Contains the OpenGL renderer.