Below is history of WATCOM/Open Watcom support in CMake. All features are available with latest Open Watcom version only.
Most of these features is working with older WATCOM/Open Watcom versions, but some of them cannot be used with older versions (by example macOS host).

|CMake version|Description|
|---|---|
|2.3|only Windows host is supported and native support for Windows (WIN32) target|
|3.18|add Linux host support, native support for Linux, cross-compile support for DOS, OS/2, Linux and Windows (WIN32) targets|
|3.22|add macOS host support|
|3.26|add cross-compile support for 16-bit Windows 3.x (16-bit native and 32-bit Extender applications) targets|

For cross-compilation it is not necessary to create special CMake file, because CMake contains cross-compilation support for OW.
CMake with OW can be used on Windows, Linux and macOS hosts.
Below is command line setup for native and cross-compilation build with OW.

CMake suppose to use standard OW installation for host even if you will cross compile for different target.
You need installed all target support for which you will cross-compile.

|Target build|CMake command line OW specific options|
|---|---|
|native Windows|-G "Watcom WMake"|
|native Linux|-G "Watcom WMake"|
|DOS 16-bit|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=DOS -D CMAKE_SYSTEM_PROCESSOR=I86|
|DOS 32-bit|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=DOS -D CMAKE_SYSTEM_PROCESSOR=x86|
|OS/2 16-bit|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=OS2 -D CMAKE_SYSTEM_PROCESSOR=I86|
|OS/2 32-bit|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=OS2 -D CMAKE_SYSTEM_PROCESSOR=x86|
|Windows 3.x<br>(16-bit)|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Windows3x -D CMAKE_SYSTEM_PROCESSOR=I86|
|Windows 3.x<br>(32-bit)|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Windows3x -D CMAKE_SYSTEM_PROCESSOR=x86|
|Windows<br>(WIN32)|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Windows -D CMAKE_SYSTEM_PROCESSOR=x86|
|Linux 32-bit|-G "Watcom WMake" -D CMAKE_SYSTEM_NAME=Linux -D CMAKE_SYSTEM_PROCESSOR=x86|

# Useful CMake options:
- **-S** \<source path\> (where your project is located)
- **-B** \<build path\> (where your project create build)

### CMake fails with most Open Source Linux/POSIX projects:
* CMake detects Open Watcom, but uses the `wcl386` compile and link frontend (for i386 targets) and `wcl386` commandline arguments 
* Most Open Source projects which targets Linux (POSIX) expect to be build with `gcc` and use `gcc` supported flags:
```
Examples:
CFLAGS="-O2 -Wall"
or
CFLAGS="-O0 -g2 -Wall -Wextra"
``` 
* Since CMake selected the `wcl386` frontend, which do not understand the `gcc`-style commandline arguments, the build fails.

* Open Watcom has the `owcc` compile and link utility, which understands many common `gcc` commandline options,
 but `owcc` is not used by CMake.

