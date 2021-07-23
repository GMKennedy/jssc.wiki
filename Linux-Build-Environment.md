# Configuring a Linux build environment (Debian based) 

This builds the library based on the G++ compiler and its supplemental packages.  
This will allow you to build native binaries for -
       * Windows x86/x86_64 (mingw-w64-i686 and mingw-w64 respectively)
       * Linux x86, Amd64, Arm, Arm64 and PPC64 native 
Prerequisites

Starting point: A clean Ubuntu install with latest patches applied
We will walk through this process with three different releases 

        * Ubunutu 14.04 - Trusty Tahr
        * Ubunutu 16.04 - Xenial Xerus
        * Ubunutu 20.04 - Focal Fossa

sudo apt-get install mingw-w64 binutils-mingw-w64-i686 gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf (14.04-16.04 g++-5-arm-linux-gnueabihf) g++-powerpc64le-linux-gnu