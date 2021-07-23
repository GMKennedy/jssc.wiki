**Setting up a Windows Development Environment**


* **Windows:**


      * Manually install Maven from https://maven.apache.org/, adding `mvn.bat` directory to your `%PATH%`
      * Manually install CMake from https://cmake.org/download/, adding `cmake.exe` directory to your `%PATH%`
      * Please note that if using Visual Studio 2019 (Full IDE) or Build Tools for Visual Studio 2019 (Command Line Only) you will need to add the            'MSVC v142 - VS 2019 C++ ARM64 build tool under 'Individual Components' from the Installer Master menu for ARM64 binary compilation in Windows - preferably the latest version (currently compiled with v14.28-16.8 as of wiki update) 
      * Please also note that you will need the Visual Studio to be initialized using vcvarsall in <host>_<target> notation:

   **VsDevCmd x86_64** 

    "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64

   **VsDevCmd x86** 

    "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64_x86

   **VsDevCmd aarch64** 

     "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" x64_arm64
test
