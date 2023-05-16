
This document contains a collection of unorganized notes. The information here should be
organized better at some point but in the meantime it is better here than lost.

### Core Dump in Linux Installer

In some cases the Linux installer produces an immediate core dump. This is due to a problem with
the terminal handling; the installer can't find the terminal information database. The error
occurs even before the splash screen appears. You can likely work around the problem by setting
the TERMINFO environment variable to point at the proper location of the terminal information
database. For example:

    export TERMINFO=/lib/terminfo

[Other solution](https://github.com/open-watcom/open-watcom-v2/discussions/830) by setup 
terminal type before run installer.

    export TERM=vt100

### DOS4GW Versions Compatibility

Previous versions of OW up to OW1.9 was using DOS4GW 1.97.
Latest versions of DOS4GW 2.0x are not compatible with older versions configuration.
To ensure OW 2.0 works with both versions, OW 2.0 doesn't use any setup for DOS4GW.
Therefore DOS4GW banner is displayed by default.
If you want to suppress DOS4GW banner then you must configure following environment variable.

For DOS4GW version 1.97 or lower

`set DOS4G=QUIET`

For DOS4GW 2.0x

`set DOS4G=STARTUPBANNER:1`


## Add support for a new Processor Architecture

OpenWatcom has still no support for current very wide used Processors:
 * amd64/x86_64 (internal Name: x64)
 * aarch64 (Internal Name: a64)
 * arm

Things to consider, when adding a new architecture.
(This list is long, not sorted and incomplete)
 * 64 bit CPUs: Alignment of functions / stack / args ... must increase to 16 Byte
 * 32+64bit: Most Currently unsupported CPU commands need higher alignments
 * orl & owl: (Object Reader Library & Object Writer Library)
   (ELF and COFF Output for RISC architecture: arm and aarch64/a64)
 * Object reading/writing for the x86 family
 * wdis (ndisasm) Disassembler for all file formats and architectures
 * wdump (exedump): Executable/DLL/Library/Object dumping tool  
 * wlink (wl): linker for all file format and architecture
 * wlib (nwlib): Object file archive for all file format and architectures
 * dwarf: Debug info support for ELF file format
 * dig / dig: Debug format support
 * wasarm / wasa64: RISC Assembler for arm and aarch64/a64
 * wasm: Assembler for the x86 family
 * wcpp: preprocessor for all C/C++ Compiler
 * cg: The code generator (backend for C/C++/FORTRAN compiler)
 * wccarm / wcca64 / wccx64: C compiler for arm, aarch64, x86_64
 * wpparm / wppa64 / wppx64: C++ compiler for arm, aarch64, x86_64
 * wfc (f77): FORTRAN compiler
 * clib: C Runtime library
 * mathlib: Math support library
 * fpuemu: FPU emulation
 * owcc: Compile and Link utility (posix style command line args)
 * wclarm / wcla64 / wclx64: Compile and Link utility (OW style command line args) 
 * There are a lot more modules in the bld directory

### Probably resuable work (for backports / tests / comparsion):
 * Forks of wasm & wlink, extended for x86_64 and new CPU instructions 'Sybase Open Watcom Public License':
   * [jwasm Homepage](https://www.japheth.de/JWasm.html)
   * [jwasm on github](https://github.com/JWasm/JWasm) There might be other / more actual source trees 
   * [jwlink Homepage](https://www.japheth.de/JWlink.html)
   * [jwlink on github](https://github.com/JWasm/JWlink) There might be other / more actual source trees
 * FASM / FASMARM: A free Assembler
   * [fasm Homepage](http://flatassembler.net/)
   * [fasm Source on github](https://github.com/tgrysztar/fasm)


## Links to online infos:
 * [Anger Fog: Optimize Manuals and Instruction tables](https://www.agner.org/optimize/)
 * [Anger Fog: calling conventions](https://www.agner.org/optimize/calling_conventions.pdf)
 * [Wikibooks: calling conventions](https://en.wikibooks.org/wiki/X86_Disassembly/Calling_Conventions)
 * [Wikipedia: calling conventions](https://en.wikipedia.org/wiki/Calling_convention)
 * [ARM ABI](https://developer.arm.com/Architectures/Application%20Binary%20Interface)
 * [ARM: arm/aarch64 ELF/DWARF/ABI-Infos](https://github.com/ARM-software/abi-aa)
 * [Linux ABI](https://en.wikipedia.org/wiki/Linux_kernel_interfaces#Linux_ABI)
 * [Linus kernel Interface](https://en.wikipedia.org/wiki/Linux_kernel_interfaces)
 * [Microsoft: Windows arm 32bit ABI](https://learn.microsoft.com/en-us/cpp/build/overview-of-arm-abi-conventions?view=msvc-170)
 * [Microsoft: Windows aarch64 ABI](https://learn.microsoft.com/en-us/cpp/build/arm64-windows-abi-conventions?view=msvc-170)
