While OpenWatcom-v2 has a native
linux port of the TIU watcom debugger
WD, it isn't currently working reliably.
This page will guide you through the
process of setting up the windows-based
GUI debugger WDW and connect it to the
DOS VM for a remote debugging of a DOS
app.

## Installing pre-requisites

To run windows programs, we first need
to install Wine, which, as we know,
is "not an emulator" of windows.
Under ubuntu we do that by running
`sudo apt-get install wine -y`.

Then we need to install the DOS VM.
First, we need to enable the relevant PPA:
`sudo add-apt-repository ppa:dosemu2/ppa`
Now we can do
`sudo apt-get install dosemu2 -y`
which will install the VM called
dosemu2. Check that VM is actually
working, by running `dosemu`. If
that booted into DOS, then type
`exit` to exit back.

## Setting up virtual COM port

Now we need wine and dosemu2 to
communicate via the virtual COM
port. For that, we first need to
choose a file name of our virtual
port. For example, it can be
`/tmp/com1`. You can use any
other writeable location and
the name.

### Configuring wine

Run `wine regedit` and navigate
to `HKEY_LOCAL_MACHINE\Software\Wine\Ports`.
There we create a "String Value"
with the name "COM1" and Value Data
set to the name of our COM port file,
which was `/tmp/com1`. And we close
regedit window.

### Configuring dosemu2

We need to create the configuration
file `~/.dosemu/dosemurc` and write
this line into it:
`$_com1 = "pts /tmp/com1"`
This line instructs dosemu2 to
**create** that file as a pts
device (pts is "Pseudo Tty Slave"
in unix terminology) and use it
as COM1. Now since we know that it
is dosemu2 who creates the virtual
port, we need to remember to always
run it before running wine. So
that once wine is started, the
serial port is already there.

### Configuring debugee app

First, we need to make sure the
app is compiled **and linked**
with `-d3` flag or similar to
get a debug info within. Using
`-d3` only during compilation is
not enough: you need it passed
to the linker as well, or the
debug info is going to be missing.
So we can have this setup in our
makefile:
```
CC = wcc386
LD = wcl
CFLAGS = -bt=dos4g -d3
LDFLAGS = -l=dos4g -d3
```

Now we need to put the
debugger-related files into
the same dir with our app.
The needed files are:
- `cw.trp`
- `cwstub.exe`
- `cwhelp.exe`