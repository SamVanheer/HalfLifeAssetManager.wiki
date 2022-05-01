There are several external libraries used by the Tools codebase:

* GLEW: The OpenGL Extension Wrangler library: Version 2.2.0 dev using GLEW-CMake
[Website](http://glew.sourceforge.net) | [Download](https://github.com/Perlmint/glew-cmake)
* GLM: The OpenGL Mathematics library: Version 0.9.9.8 
[Website](https://github.com/g-truc/glm) | [Download](https://github.com/g-truc/glm/releases/tag/0.9.9.8)
* OpenAL Soft: Cross-platform 3D audio: Version 1.22.0
[Website](https://openal-soft.org/) | [Download](https://openal-soft.org/#download)
* Ogg: Ogg media container: Version 1.3.5
[Website](https://www.xiph.org/ogg/) | [Download](https://github.com/xiph/ogg)
* Vorbis: Ogg media container: Version 1.3.7 dev
[Website](https://xiph.org/vorbis/) | [Download](https://github.com/xiph/vorbis)
* AudioFile: wave file decoder: Version 1.1.0
[Website](https://github.com/adamstark/AudioFile)
* spdlog: Very fast C++ logging library: Version 1.9.2
[Website](https://github.com/gabime/spdlog)
* Qt: Cross platform GUI library: Version 5.15.2 
[Website](https://www.qt.io/) | [Download](https://www.qt.io/download)

Third party dependencies are included via Git submodule. If you are using the Git command line you will need to use the [`git submodule`](https://git-scm.com/docs/git-submodule) command to download them.

All libraries go into the `external/` directory.