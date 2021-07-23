# Setting up a Windows MSVC Development Environment





This builds the library based on the Visual C++ compiler, but can be adjusted to work without if needed.
Background

JSSC uses the Microsoft Visual Studio C++ compiler (MSVC) to compile native bits when MSVC is detected in the environment. 


We'll set these automatically using VsDevCmd.bat

Prerequisites

Starting pont: A clean Windows 10 64-bit Installation with all patches

    
*         Install "Visual Studio Community 2019" or the "Build Tools for Visual Studio 2019" (https://visualstudio.microsoft.com/downloads/)
*         Windows 10 SDK
*         MSVC v142 - VS 2019 C++-x64/x86-Buildtools
*         MSVC v142 - VS 2019 C++-ARM64-Buildtools
*         Windows Universal CRT SDK
*         Manually install Maven from https://maven.apache.org/, adding mvn.bat directory to your %PATH%
*         Manually install CMake from https://cmake.org/download/, adding cmake.exe directory to your %PATH% 
        

Steps

Note: The paths below are samples and depend on the exact versions installed. For example for "Visual Studio Community 2019" vcvarsall.bat can be found here: C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat, while for "Build Tools for Visual Studio 2019" the file is found here: C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvarsall.bat.

    
Open command line for the following actions - _if Visual Studio IDE is installed you will also have versions of PowerShell command line      available that are pre-configured for this_
    
Setup the Visual Studio build environment using vcvarsall in <host>_<target> notation:
VsDevCmd x86_64

"C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64

VsDevCmd x86

"C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64_x86

VsDevCmd aarch64

"C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64_arm64

Run the build  - based on target -

               mvn -P x86      # cross-compile for 32-bit x86 
               mvn -P x86_64   # compile for 64-bit x86_64/amd64  
               mvn -P aarch64  # compile/cross-compile for arm64 