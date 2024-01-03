OW Architecture Macros
======================

To guard OW architecture specific source code use following preferred architecture macros.

|Target architecture|OW preferred architecture macro|deprecated OW architecture macros|
|---|---|---|
| 8086 | `_M_I86` | `__I86__`, `__86__`, `__X86__`, `_X86_` |
| 80x86 | `_M_X86` | `_M_I386`, `__386__`, `__X86__`, `_X86_` |
| x64 | `_M_X64` ||
| Alpha | `__AXP__` | `_M_ALPHA`, `__ALPHA__`, `_ALPHA_` |
| Mips | `__MIPS__` | `_M_MRX000` |
| PPC | `__PPC__` | `_M_PPC`, `__POWERPC__`, `_PPC_` |
| ARM-32 | `_M_ARM` ||
| ARM-64 | `_M_ARM64` ||

OW Target OS Macros
======================

To guard OW Target specific source code use following preferred architecture macros.

|Target OS|OW Target OS neutral macro|OW Target OS specific macros|
|---|---|---|
| DOS | `__DOS__` ||
| OS/2 | `__OS2__` ||
| Windows | `__WINDOWS__` | `__WINDOWS_386__` |
| NT (WIN32) | `__NT__` ||
| NT (WIN64) | `__NT__` ||
| Linux | `__LINUX__`, `__UNIX__` ||
| Netware | `__NETWARE__` | `__NETWARE_386__` `__NETWARE5__` |
| QNX | `__QNX__`, `__UNIX__` ||
| RDOS | `__RDOS__` ||
| RDOS drivers | `__RDOSDEV__` ||
