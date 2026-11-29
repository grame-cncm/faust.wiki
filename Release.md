Release guidelines
-------------------

### Libraries 
 
- tests Faust libraries following [this section](https://faustlibraries.grame.fr/contributing/#testing-the-library).
- be sure to [merge the latest version of the Faust libraries](https://github.com/grame-cncm/faust#libraries-and-additional-dependencies). Check [this page](https://faustlibraries.grame.fr/contributing/#library-deployment) to possibly update libraries in several additional projects

### Documentation 

- in the [faustdoc](https://github.com/grame-cncm/faustdoc) project, update and regenerate the `faust-quick-reference.pdf` file, then copy it Faust `documentation` folder and in FaustLive 
- regenerate the [Faust Compiler Options](https://faustdoc.grame.fr/manual/options/) page using the `make options` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project (remove the `mkdocs/docs/manual/options.md` file to force regeneration)
 - regenerate the [faust2[...] Tools](https://faustdoc.grame.fr/manual/tools/) page using the `make tools` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project (remove the `mkdocs/docs/manual/tools.md` file to force regeneration)
 - regenerate the [examples](https://faustdoc.grame.fr/examples/ambisonics/) pages using the `make examples` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project
 - rebuild the site with `make build FAUSTDIR=<faust project path>` in the [faustdoc](https://github.com/grame-cncm/faustdoc) project, then commit and push the `docs` folder: the site is served from `docs` (master branch), so the previous steps only change the sources and the published pages stay unchanged until this is done. The targets call the `faust` found in the `PATH`: put the release compiler first so that the diagrams and the options page come from it, and check that `docs` contains no path of your machine (`grep -rl "$HOME" docs`); the tools page prints the default install paths of the `faust` it finds, so regenerate `tools.md` with an installed `faust` (and `QMAKE=qmake`) if needed

### Testing 

- be sure to have compiled and installed the tools with `make benchmark && sudo make devinstall`
- be sure to run [Box/Signal API](https://github.com/grame-cncm/faust/tree/master-dev/tools/benchmark) tests
- be sure to test [tests/llvm-tests](https://github.com/grame-cncm/faust/tree/master-dev/tests/llvm-tests) and [tests/interp-tests](https://github.com/grame-cncm/faust/tree/master-dev/tests/interp-tests) 
- test all DSP samples in tests/compile-tests with `make all` and `make release`
 
### Faust and FaustLive

- we try to release Faust and [FaustLive](https://github.com/grame-cncm/faustlive) together at the same time, to keep version coherency in the compilation chain
- all _install_ and _changelog_ file (for FaustLive and faustgen~) have to be checked for version number coherency before creating the binary packages

### Building and testing packages

- the FAUSTGEN_VERSION variable has to be checked in [libfaust.yml](https://github.com/grame-cncm/faust/blob/master-dev/.github/workflows/libfaust.yml) file.

- the release is built using the [libfaust](https://github.com/grame-cncm/faust/actions) GitHub action. It uses precompiled LLVM and libsndfile binaries, compiles everything, creates the packages, and creates a draft release.

- associating a tag with the draft release activates it (as a prerelease). Be sure to do this association at the right time! 


### Synchronising faustwasm and related packages.

- the [faustwasm] (https://github.com/grame-cncm/faustwasm) hae to be synchronised.. Use "make wasm" in the faust project to built the WebAssembly bastion of libfaust then update faustwasm project.

- synchronise [fausteditor](https://github.com/grame-cncm/fausteditor)

- synchronise [faustside](https://github.com/grame-cncm/faustide)

- synchronise [faustplayground](https://github.com/grame-cncm/faustplayground)

- synchronise [faust-web-component](https://github.com/grame-cncm/faust-web-component)

- then synchronise [faustdoc](https://github.com/grame-cncm/faustdoc) with the new `faust-web-component`version

## Release changelog

- the release changelog has three _new/deprecated/fix_ sections filled using the GIT commit history
- the release changelog should have a special section describing the libraries
