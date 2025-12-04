
Compiling the FAUST project: the simple way
======================================================================

## Compilation and Installation

Since release 2.5.18, Faust compilation and installation is based on cmake. For details about compilation, you should look at the [build/README.md](https://github.com/grame-cncm/faust/tree/master-dev/build) file.

### Getting the source code

In order to compile Faust on your machine you can either download the latest release of the source code <https://github.com/grame-cncm/faust/releases> or clone the git repository. In order to clone the git repository you will have to do the following steps:

	git clone https://github.com/grame-cncm/faust.git
	cd faust
	
The Faust libraries have been moved to an [independent github repository](https://github.com/grame-cncm/faustlibraries.git). This repository is a submodule of the Faust repository (as well as some other Faust related projects). The [Oboe project](https://github.com/google/oboe) used for the Android architecture, is also used as a submodule (at two different locations in the source tree). These 3 submodules will be downloaded the first time the `make` command is used.

### Linux and macOS

On macOS, you may have to installed additional packages using either [MacPorts](https://www.macports.org) or [Homebrew](https://brew.sh), like `cmake`, `pkg-config`, [libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/)...

To build Faust on macOS or Linux, just run the following commands from the root of the distribution:

	make
	sudo make install

This will compile the Faust compiler only, with a set of backends that do not have additional dependencies (so the LLVM backend will **not be compiled**). Use `make help` to see what other targets can be used from the toplevel Makefile.

To refine compilation for more specific cases, go to the `build` folder and see the [build/README.md](https://github.com/grame-cncm/faust/tree/master-dev/build) file.

### Windows

Using the [MSYS2](http://www.msys2.org/) environment, building steps on Windows are similar to Linux and macOS:

	make
	sudo make install

For other environments or options, go to the `build` folder and see the [build/README.md](https://github.com/grame-cncm/faust/tree/master-dev/build)

Using Visual Studio, in build folder:

	./MakeRelease.bat win64

Uninstall old Faust version, install the new one.

----
