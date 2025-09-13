## Dependencies

* [CMake](https://cmake.org/)

### Mac

* [Xcode Command Line Tools](https://developer.apple.com/xcode/) (_xcode-select --install_ from a terminal)

### Windows

* [MSYS2](https://www.msys2.org/)
* [Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/)

## Build

For building akvirtualcamera, open a terminal and run the following commands:

**Note:** Replace _/path/to_ with the actual path of the sources directory.

### Mac

```
cmake -S /path/to/akvirtualcamera -B /path/to/akvirtualcamera-build-directory
make -C /path/to/akvirtualcamera-build-directory
```

### MSYS2

```
cmake -G "MSYS Makefiles" -S /path/to/akvirtualcamera -B /path/to/akvirtualcamera-build-directory
make -C /path/to/akvirtualcamera-build-directory
```

### Visual Studio

```
cmake -G "Visual Studio 16 2019" -S /path/to/akvirtualcamera -B /path/to/akvirtualcamera-build-directory
cmake --build /path/to/akvirtualcamera-build-directory
```

For other generators check [CMake documentation](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html).  
You can also compile akvirtualcamera using [cmake-gui](https://cmake.org/cmake/help/latest/guide/user-interaction/index.html#cmake-gui-tool).  
The generated plugin files are located at _/path/to/akvirtualcamera-build-directory/build_.

**Note:** For Windows, you must build both 32 and 64 bits versions, and put _x86_ and _x64_ folders together in the same folder.

## Install

**Note:** Replace _/path/to_ with the actual path of the plugin.

### Mac

Is highly recommendable linking the plugin instead of copying it to the DAL folder, for doing so run the following command as root:

```
ln -s /path/to/AkVirtualCamera.plugin /Library/CoreMediaIO/Plug-Ins/DAL/AkVirtualCamera.plugin
```

### Windows

No extra steps are required.
