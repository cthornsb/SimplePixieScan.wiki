# Installation

[Cory R. Thornsberry](cthornsb@vols.utk.edu)

Last updated: September 11, 2019

- Required Prerequisites:
	- [CMake](https://cmake.org) version 2.8 or later is known to work
	- [ROOT](https://root.cern.ch/downloading-root) version 6 or later is recommended
	
- Recommended Prerequisites:
	- [ncurses](https://www.gnu.org/software/ncurses) version 5 or greater (required for online-mode)
		- `sudo apt-get install libncurses5-dev` on Ubuntu

```bash
git clone https://github.com/cthornsb/SimplePixieScan ./SimpleScan
cd SimpleScan
mkdir build
cd build
```

Common SimpleScan install options are shown in the table below

| OPTION                      | DEFAULT            | DESCRIPTION |
|-----------------------------|--------------------|-------------|
| CMAKE\_INSTALL\_PREFIX      | SimpleScan/install | Specifies the install directory for binaries, libraries, and headers
| USE\_NCURSES                | ON                 | Build SimpleScan with interactive terminal support (required for online-mode)
| BUILD\_SHARED               | OFF                | Install shared libraries and headers so they may be used by other programs
| BUILD\_TOOLS                | OFF                | Install optional tool programs (below)
| BUILD\_TOOLS\_CALIBRATE     | OFF                | Build and install detector calibration tool
| BUILD\_TOOLS\_CMBINNER      | ON                 | Center-of-mass angular binning tool
| BUILD\_TOOLS\_BARIFIER      | ON                 | High level dual sided detector analyzer
| BUILD\_TOOLS\_MAPREADER     | OFF                | Tool to generate a map file from a SimpleScan output root file
| BUILD\_TOOLS\_PHASEPHASE    | OFF                | Program to plot a start phase vs. a stop time
| BUILD\_TOOLS\_RAWEVENT      | OFF                | 
| BUILD\_TOOLS\_SPECFITTER    | ON                 | Generic spectrum fitter program
| BUILD\_TOOLS\_TIMEALIGN     | ON                 | Time spectrum calibrator
| BUILD\_TOOLS\_TRACER        | OFF                | Plots traces for a specific channel
| BUILD\_TOOLS\_INSTANTTIME   | OFF                | Analyzer for logic and pulser signals
| BUILD\_TOOLS\_ANGLEANALYZER | OFF                | 
| BUILD\_TOOLS\_CHISQUARE     | OFF                | Chi-square minimizer tool
| BUILD\_TOOLS\_PSPMT         | OFF                | Position sensitive PSPMT detector analyzer

Install options may be set using ccmake e.g.

```bash
cmake ..
ccmake ..
```

or by passing options to CMake using the command line e.g.

```bash
cmake -DCMAKE_INSTALL_PREFIX=/path/to/install -DBUILD_TOOLS=ON ..
```

and so forth. Once CMake has successfully generated the makefile, simply type

```bash
make install
```

to compile and install. Experimental/unstable beta versions of 
the simulation code may be found on the development branch

```bash
git checkout dev
cd build
make install
```

To switch back to the master release,

```bash
git checkout master
cd build
make install
```

## Installing the Module File

By default, cmake will install binaries to

SimpleScan/install/bin

This may be changed by modifying the CMake install prefix as
described above. If you prefer to use the module file, you
must copy the module file to one of your module paths.

```bash
cp install/share/modulefiles/simpleScan ${PATH_TO_MODULE_FILES}
```

Where PATH\_TO\_MODULE\_FILES is dependent upon the configuration
of your machine. You can check for the path by typing

```bash
module avail
```

For example, on my machine, the syntax would be

```bash
cp install/share/modulefiles/simpleScan /usr/share/modules/modulefiles/
```

Whenever you want to use SimpleScan, load the module by typing

```bash
module load simpleScan
```

## Updating the Source Code

In the ./SimpleScan/ directory type

```bash
git pull
cd build/
make install
```

Barring a substantial change in the structure of the source code,
this should be sufficient for keeping your install up-to-date with
the repository.
