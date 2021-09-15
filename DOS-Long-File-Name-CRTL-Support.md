DOS Long Filenames CLIB Extension
=================================

Although for the most part, the support of LFNs should be transparent when compiling, some changes in headers are necessary.

WCC/WCC386 should allow a new option, perhaps -lfn (to be decided), that predefines a `__WATCOM_LFN__` macro to cause header files to allow larger values needed for long filenames. When a program is linked, there should be a WCL/WCL386/WLINK option to specify that LFN modules will be linked in to override the non-LFN clib functions. Perhaps a `dos_lfn` system will do the trick.

In addition to modifying older functions, some new functions could make themselves useful, such as a function to convert long filenames to short filenames. This way, the long filenames could be used in functions that only accept short filenames, without much difficulty for the programmer. It should be easy to add LFN support to any program so long as it can be compiled with OpenWatcom, as is the situation with DJGPP. Another useful feature would be to have a global int, such as `_lfn_supported` to be set to 1 if there is an LFN TSR installed or 0 if there are no LFN TSRs installed.

For now, compatibility with Windows XP, NT (with NTLFN), and 2k is not an issue, but testing should be done exclusively in DOS environments; this includes pure DOS, DOSEMU, DOSBOX (does DOSLFN work in DOSBOX?, apparently not at this time), and possibly Windows 95 / 98, as long as an LFN driver functions correctly on the testing system. The functions should work both with and without an LFN driver installed in memory. After the above systems are found to be stable, work may begin to support other environments, like Windows XP and 2k.

At this point in time the todo list is as followed:

*   Submit a patch - Done
*   Test really well for bugs with a complete clib - In Progress
*   Submit bugfixes if necessary - Done
*   Make it more complete if I missed some functions - In Progress (hopefully done)
*   Add LFN2SFN function and other helper functions - Done
*   Complete documentation - In progress
*   Testing in complex programs (such as wcc itself)

Functions that still need LFN support include:

*   unknown

The following values should be changed:

```
NAME\_MAX   = 12  should be NAME\_MAX   = 260
\_MAX\_PATH  = 144 should be \_MAX\_PATH  = 260
\_MAX\_DIR   = 130 should be \_MAX\_DIR   = 260
\_MAX\_FNAME = 9   should be \_MAX\_FNAME = 260
\_MAX\_EXT   = 5   should be \_MAX\_EXT   = 260
\_MAX\_NAME  = 13  should be \_MAX\_NAME  = 260
```

and the following structs would need modification:

```
struct find\_t {
    char reserved\[21\];
    char attrib;
    unsigned short wr\_time;
    unsigned short wr\_date;
    unsigned long  size;
    char name\[13\];
};
```

should be

```
struct find\_t {
    unsigned short cr\_time; /\* time of file creation      \*/
    unsigned short cr\_date; /\* date of file creation      \*/
    unsigned short ac\_time; /\* time of last file access   \*/
    unsigned short ac\_date; /\* date of last file access   \*/
    unsigned short lfnax;   /\* DOS LFN search handle      \*/
    unsigned char  lfnsup;  /\* DOS LFN support status     \*/
    char reserved\[10\];      /\* reserved for use by DOS    \*/
    char attrib;            /\* attribute byte for file    \*/
    unsigned short wr\_time; /\* time of last write to file \*/
    unsigned short wr\_date; /\* date of last write to file \*/
    unsigned long  size;    /\* length of file in bytes    \*/
    char name\[256\];         /\* null-terminated filename   \*/
};
```

and...

```
struct dirent {
    char               d\_dta\[21\];
    char               d\_attr;
    unsigned short int d\_time;
    unsigned short int d\_date;
    long               d\_size;
    char               d\_name\[NAME\_MAX+1\];
    unsigned short     d\_ino;
    char               d\_first;
    char \*             d\_openpath;
};
```

should be

```
struct dirent {
    char               d\_dta\[10\];       /\* disk transfer area \*/
    unsigned short int d\_ctime;         /\* file's creation time \*/
    unsigned short int d\_cdate;         /\* file's creation date \*/
    unsigned short int d\_atime;         /\* file's last access time \*/
    unsigned short int d\_adate;         /\* file's last access date \*/
    unsigned short     d\_lfnax;         /\* DOS LFN search handle \*/
    unsigned char      d\_lfnsup;        /\* DOS LFN support status \*/
    char               d\_attr;          /\* file's attribute \*/
    unsigned short int d\_time;          /\* file's time \*/
    unsigned short int d\_date;          /\* file's date \*/
    long               d\_size;          /\* file's size \*/
    char               d\_name\[NAME\_MAX+1\];/\* file's name \*/
    unsigned short     d\_ino;           /\* serial number (not used) \*/
    char               d\_first;         /\* flag for 1st time \*/
    char \*             d\_openpath;      /\* path specified to opendir \*/
};
```

where the 21-byte reserved block would be replaced with actual values that could be filled with relevant LFN data, namely whether LFN is supported, the LFN find handle, the creation time, the creation date, the last access time, and the last access date. Structure members overlaying the previously defined 21-byte DTA would naturally only be available when not using SFN system/drive.

The name\[\] value would be extended to support a full long filename and the same struct would be at the same time compatible with the non-LFN equivalent - to the extent that on DOS without LFN and non-DOS systems the layout of existing fields and size of the structure would be completely unchanged, while on new LFN-enabled DOS builds the structure would have different size and layout but still be source compatible and only require a recompilation to use.

\[[edit](/web/20130524144735/http://openwatcom.org/index.php?title=Long_Filenames_CLIB_Extension&action=edit&section=1 "Edit section: Working status for functions")\]

Working status for functions
----------------------------

Function

Header

Implementation Status

mkdir

direct.h

working

chdir

direct.h

working

rmdir

direct.h

working

getcwd/\_getdcwd

direct.h

working

opendir

direct.h

working

readdir

direct.h

working

closedir

direct.h

working

\_dos\_creat

dos.h

working

\_dos\_creatnew

dos.h

working

\_dos\_open

dos.h

working

\_dos\_findfirst

dos.h

working

\_dos\_findnext

dos.h

working

\_dos\_getfileattr

dos.h

working

\_dos\_setfileattr

dos.h

working

\_dos\_findclose

dos.h

working

access

io.h

working (but not in Win2k, patches welcome)

chmod

io.h

working

open

io.h

working

unlink/remove

io.h

working

\_findfirst

io.h

working but needs further testing

\_findclose

io.h

needs further testing

\_findnext

io.h

not working

execve

process.h

working (patch still to be committed)

spawnve

process.h

working (patch still to be committed)

stat/lstat

sys/stat.h

working

fopen

stdio.h

working

rename

stdio.h

working

