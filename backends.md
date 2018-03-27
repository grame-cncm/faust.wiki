
Faust backends
======================================================================

The faust compiler can produce various languages on output. Support for these languages is provided using `backends` that may or may not be embedded into the compiler or into the faust libraries. This is intended to simplify the compilation process: some backends (like LLVM) proved to be a bit complex to compile, some others are not supported by all compilers (like the interpreter backend). In addition, selecting only the set of backends to be used, can reduce significantly the size of the resulting binary.

The backends selection is described using `backends files` which are actually cmake files that simply populate the cmake cache. These files are located in the `backends` folder. They consist in a matrix where each line corresponds to a language support and where the columns select (or discard) the corresponding backend for each binary output i.e.:
- the faust compiler,
- the libfaust static library,
- the libfaust dynamic library,
- the faust asmjs library,
- the faust wasm library

For example, the following selects the ASMJS backend for the asmjs library, the cpp backend for the compiler and the faust static and dynamic libraries and discards the interpreter backend.
~~~
set ( ASMJS_BACKEND  ASMJS                    CACHE STRING  "Include ASMJS backend" FORCE )
set ( CPP_BACKEND    COMPILER STATIC DYNAMIC  CACHE STRING  "Include CPP backend"       FORCE )
set ( INTERP_BACKEND OFF                      CACHE STRING  "Include INTERPRETER backend" FORCE )
~~~

A `BACKENDS` option is provided to select a backend file using `make` e.g.:
~~~
$ make BACKENDS=backends.cmake
~~~
By default the selected backends are taken from `backends.cmake`
Note that make always looks for the backend files in the `backends` folder.

You can get similar results using direct cmake invocation:
~~~
$ cd faustdir
$ cmake -C ../backends/backends.cmake ..
~~~
The `-C file` option instructs cmake to populate the cache using the file given as argument.

Note that once the backends have been selected, they won't change unless you specify another backend file.
