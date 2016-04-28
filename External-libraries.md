## External libraries

There are several external libraries used by the Tools codebase:

* GLEW: The OpenGL Extension Wrangler library: Version 1.13.0
* GLM: The OpenGL Mathematics library: Version 0.9.7.4
* FMOD Ex: FMOD SoundSystem by Firelight Studios: Version 4.44.61
* Angelscript: Scripting language by Andreas Jönsson: Version 2.31.0 WIP SVN Revision 2256
* wxWidgets: Cross platform GUI library: Version 3.1.0

No library sources or library files are included in the codebase. You will have to install them yourself.

All libraries go into the external/ directory.

Paths: 

* GLEW: external/GLEW
* GLM: external/GLM
* FMOD: external/FMOD
* Angelscript: external/Angelscript

wxWidgets is currently hardcoded to C:\wxWidgets-3.1.0. This will be changed to also use the external directory. You may use symlinks here if your operating system and the compiler supports it.