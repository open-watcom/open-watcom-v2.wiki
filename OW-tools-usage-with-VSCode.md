# Instructions for adding OW DOS targets to VSCode

## Prerequisites:
Install Open Watcom V2 with DOS target operating system and environment variables. Install Visual Studio Code with C/C++, CMake, and CMake Tools extensions.

## Configuration:
`Ctrl+Shift+P> CMake: Edit User-Local CMake Kits` Add Open Watcom kits to *cmake-tools-kits.json* as follows:
```json
{ 
    "name": "OpenWatcom v2 Beta (32-bit DOS)",
    "compilers": {
        "C": "C:\\WATCOM\\binnt64\\wcl386.exe",
        "CXX": "C:\\WATCOM\\binnt64\\wcl386.exe"
    },
    "preferredGenerator": {
        "name": "Watcom WMake"
    },
    "cmakeSettings": {
        "CMAKE_SYSTEM_NAME":"DOS"
    },
    {
        "name": "OpenWatcom v2 Beta (16-bit DOS)",
        "compilers": {
            "C": "C:\\WATCOM\\binnt64\\wcl.exe",
            "CXX": "C:\\WATCOM\\binnt64\\wcl.exe"
        },
        "preferredGenerator": {
            "name": "Watcom WMake"
        },
        "cmakeSettings": {
            "CMAKE_SYSTEM_NAME":"DOS",
            "CMAKE_SYSTEM_PROCESSOR": "I86"
        }
    }
} 
```

`Ctrl+Shift+P> Preferences: Open Workspace Settings (JSON)` Add open watcom setting overrides to workspace *.vscode/settings.json*
```json
{ 
     "cmake.configureArgs": [
         "-DCMAKE_CXX_COMPILER_WORKS=1",
         "-DCMAKE_C_COMPILER_WORKS=1"
    ],
    "cmake.generator": "Watcom WMake", //Comment this if you aren't using OpenWatcom compiler.
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
} 
```
`Ctrl+Shift+P> C/C++ Edit Configurations (JSON)` Add open watcom configuration overrides to workspace *.vscode/c_cpp_properties.json* as follows:
```json
{
    "configurations": [
        {
            "name": "DOS32",
            "includePath": [
                "${workspaceFolder}/**",
                "C:/watcom/h/**"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "__WATCOMC__"
            ],
            "cStandard": "c89",
            "cppStandard": "c++98",
            "intelliSenseMode": "msvc-x86",
            "configurationProvider": "ms-vscode.cmake-tools",
            "compilerPath": "C:\\WATCOM\\binnt64\\wcl386.exe"
        }
```
  
***Restart VSCode to load the configuration changes.***
  
## Useful VSCode (Ctrl+Shift+P) commands:
<pre>
CMake: Edit User-Local CMake Kits
Preferences: Open Workspace Settings (JSON)
C/C++: Edit Configurations (JSON)
CMake: Reset CMake Tools Extension State
CMake: Delete Cache and Reconfigure 
CMake: Quick Start
</pre>
