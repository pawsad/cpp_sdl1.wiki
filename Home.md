Welcome to the cpp_sdl1 wiki!

This is a sample code base for learning the basics of C++.
All the examples should be compiled and run in CLion without problems based on the following instruction.

- CLion: [CLion Installation Guide](https://www.jetbrains.com/help/clion/installation-guide.html)
- CMake: [CMake](https://cmake.org/)

# Windows environment configuration

There is a lot of posibilities to configure C++ develop environment for Windows including Visual Studio as the famoust IDE especialy for native Windows development.
Therefore this instruction is prepared to be simple and multi-platform as much as possible. So, I will based on CLion + CMake + MSYS2 configuration for Windows as much more compatible with Unix build system than mentioned Visual Studio. 

IDE: CLion - good and multi-platform programming tool for C++. It is not as good as IntelliJ for Java but it is still very good IDE.
Pros: 
- Native CMake support, 
- good embeded support for Git,
- multi-platform

Build system: MSYS2 - useful software building platform for Windows. It provides environment with a command-line interface for build C++ code almost that simple like on Linux systems.

## MSYS2 
`pacman -S --needed base-devel mingw-w64-x86_64-toolchain`

Search example SDL2 library:
`pacman -Ss SDL2`

Search packages for `mingw-w64-x86_64`:
`pacman -Ss  mingw-w64-x86_64-` 

Install SDL2 for ``:
`pacman -S mingw-w64-x86_64-SDL2`

- [Tutorial: Configure CLion on Windows](https://www.jetbrains.com/help/clion/quick-tutorial-on-configuring-clion-on-windows.html#0)

# Ubuntu environment configuration
- https://www.jetbrains.com/help/clion/installation-guide.html 

# iOS
- Tutorial: [Configure CLion on macOS](https://www.jetbrains.com/help/clion/quick-tutorial-on-configuring-clion-on-macos.html#0)





