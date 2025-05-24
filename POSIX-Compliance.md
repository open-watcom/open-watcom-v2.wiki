Many needed header files and parts of the runtime implementation for the POSIX System Interface compatibility are missing or incomplete.


POSIX requires `_POSIX_VERSION` to be defined in `unistd.h` and Open Watcom uses:
```
#define _POSIX_VERSION   199809L
```

Expect features of newer POSIX System Interface versions to be missing.


There is no exact overview, which features of the advertised POSIX version are implemented and which features are still missing.


For the newest POSIX version (POSIX.1-2024), the Open Group has an overview about the changes
in the `Open Group Base Specification Issue 8` available online: 
https://pubs.opengroup.org/onlinepubs/9799919799/xrat/V4_xsh_chap01.html


***
## Open Watcom POSIX Compliance

| POSIX Version | Feature | Status | Notes |
| ------- | ----------------------------------------------- | ----- | ------------------------------------ |
| ??? | IP V6 | - | AF_INET6 is defined, but not implemented |


`-` means not yet implemented

`???` means unclear


***

## POSIX Reference Documentation
POSIX (Portable Operating System Interface) specifies many parts of an Operating System.

 * [Unix standards overview](https://www.opengroup.org/certifications/unix/standards)

The most interesting part is the API as defined by the Base Specification.

### Released versions
The Open Group Base Specification is also released as
the Single UNIX Specification and also released as
the ISO/IEC 9945-1 (POSIX) standard.

  |\_POSIX_VERSION|\_XOPEN_VERSION|The Open Group Base Specification|View|Downloads|
  |:-:|:-:|:-:|:-:|:-:|
  |202405|800|POSIX.1-2024, Issue 8, 2024 Edition|[View online](https://pubs.opengroup.org/onlinepubs/9799919799.2024edition/)|[susv5](https://pubs.opengroup.org/onlinepubs/9799919799.2024edition/download/)|
  |200809|700|POSIX.1-2017, Issue 7, 2018 Edition|[View online](https://pubs.opengroup.org/onlinepubs/9699919799.2018edition/)|[susv4-2018](https://pubs.opengroup.org/onlinepubs/9699919799.2018edition/download/)|
  |200809|700|POSIX.1-2008, Issue 7, 2016 Edition|[View online](https://pubs.opengroup.org/onlinepubs/9699919799.2016edition/)|[susv4tc2](https://pubs.opengroup.org/onlinepubs/9699919799.2016edition/download/)|
  |200809|700|POSIX.1-2008, Issue 7, 2013 Edition|[View online](https://pubs.opengroup.org/onlinepubs/9699919799.2013edition/)|[susv4tc1](https://pubs.opengroup.org/onlinepubs/9699919799.2013edition/download/)|
  |200809|700|POSIX.1-2008, Issue 7, 2008 Edition|[View online](https://pubs.opengroup.org/onlinepubs/9699919799.2008edition/)|[susv4](https://pubs.opengroup.org/onlinepubs/9699919799.2008edition/download/)|
  |200112|600|POSIX.1-2001, Issue 6, 2004 Edition|[View online](https://pubs.opengroup.org/onlinepubs/009695399/)|[susv3](https://pubs.opengroup.org/onlinepubs/009695399/download/)|
  |199506||POSIX.1-1996| | |
  |199009||POSIX.1-1990| |[FIPS 151-2](nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub151-2.pdf) |
  |198808||POSIX.1-1988| |[FIPS 151-1](nvlpubs.nist.gov/nistpubs/Legacy/FIPS/fipspub151-1.pdf) |


* Single UNIX Specification [(SUSv*)](https://publications.opengroup.org/standards/unix/single-unix-specification)
  * [UNIX V8, Version 5](https://publications.opengroup.org/c243)
  * [UNIX V7, Version 4](https://publications.opengroup.org/t101)
  * [UNIX 03, Version 3](https://publications.opengroup.org/t041)
  * [UNIX 98, Version 2](https://publications.opengroup.org/c60x)
  * [UNIX 95, Version 1](https://publications.opengroup.org/c43x)


* POSIX Specification
  * [ISO/IEC/IEEE 9945:2024](https://www.iso.org/standard/86539.html)
  * [ISO/IEC/IEEE 9945:2009](https://www.iso.org/standard/50516.html)
  * [ISO/IEC/IEEE 9945-1:2003](https://www.iso.org/standard/38789.html)
  * [ISO/IEC/IEEE 9945-1:2002](https://www.iso.org/standard/37312.html)
  * [ISO/IEC/IEEE 9945-1:1996](https://www.iso.org/standard/24426.html)
  * [ISO/IEC/IEEE 9945-1:1990](https://www.iso.org/standard/17840.html)
