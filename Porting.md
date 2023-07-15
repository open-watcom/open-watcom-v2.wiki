# Porting OpenWatcom

OpenWatcom has a long History and the commandline options differ from other compiler toolchains.<br>
In addition, the supported language standards are old.

## That we have
* Building OpenWatcom is only supported on:
  * x86: DOS (32 bit DOS Extender)
  * x86 and x86_64: Windows
  * x86 and x86_64: Linux

* OpenWatcom runs on various Architecture / OS combinations and can<br>
  compile / cross compile for all supported Architecture / OS combinations:
  * DOS (with a DOS Extender)
  * Windows (32 bit x86 and 64 bit x86_64)
  * Linux (32 bit x86 and 64 bit x86_64)
  * OS/2 (32 bit x86)
  * RDOS (32 bit x86)

* OpenWatcom can compile various Languages:
  * Assembler 
  * C (C99 incomplete)
  * C++ (C++98 incomplete)
  * Fortran (F77 status unknown)

* OpenWatcom can compile / cross compile for various Architecture / OS combinations:
  * 16 bit DOS
  * 16 bit Windows (x86)
  * 16 bit OS/2 (x86)
  * 32 bit DOS
  * 32 bit Windows (x86)
  * 32 bit Linux (x86)
  * 32 bit OS/2 (x86)
  * 32 bit RDOS (x86)
  * 32 bit Netware (x86) (Needs Netware SDK)

* OpenWatcom should be able to cross compile for more Architecture / OS combinations,<br>
  but the needed libraries are not build by default, Support might be incomplete
  * 32 bit Windows (Alpha)
  * 32 bit Windows (Mips)
  * 32 bit Windows (PowerPC)

* OpenWatcom has code to cross compile for more Architecture / OS combinations,<br>
  but support is incomplete. Needed includes/libraries are incomplete or missing.
  * Read the source

---

## Port existing Projects to use OpenWatcom instead of gcc/clang/tcc/...

The POSIX style command line driver `owcc` works for simple tasks.<br>
In addition to set the compiler, it is most times useful to use the flag `-v` for `owcc` 
(print commandline parameter for the subtasks).<br>
Many OpenWatcom programs support an environment variable for additional parameter (Read the docs).

Example for a C Autotools Project.
```
CC=owcc CFLAGS="-v" configure
                    make
```
You probably want also use `-std=c99` to activate the incomplete [`C99 support`](https://github.com/open-watcom/open-watcom-v2/wiki/C99-Compliance)


Example for a C++ Autotools Project.
```
CCXX=owcc CXXFLAGS="-v" configure
                        make
```

### Things, which needs attention
* OpenWatcom uses different commandline parameter <br>
  - Projects activate Multithreading support with `-pthread` (or -Wpthread)<br>
    `owcc` need `-mthreads` here
  - Projects activate extensive Warnings with `-pedantic`<br>
    Not supported by `owcc`: Remove this option
  - Projects activate a specific memory model for DOS targets (ia16-gcc) with `-mcmodel`<br>
   `owcc` supports `-mcmodel`, but with different arguments

* OpenWatcom has different Predefined Macros (but you can use the `-D` commandline option)
  -  Projects expect `__unix__` or `__linux__` (or the variants with fewer underscore).<br>
     OpenWatcom defines `__UNIX__` and `__LINUX__`
  -  Projects expect `__i386__` or `__i686__`  (or the variants with fewer underscore).<br>
     OpenWatcom defines `__386__`, `_M_IX86` (and others)
  -  Projects expect `_REENTRANT`, when multithreading is activated with `-pthread`.<br>
     OpenWatcom defines `_MT`, when multithreading is activated with `-mthreads`

---

## Porting OpenWatcom to a different Architecture/OS combination
* There where recent updated to let OpenWatcom cross compile for NT/Mips.


---

## Porting OpenWatcom to support a different Architecture
* This is the hardest port, affecting all projects in `bld/`

