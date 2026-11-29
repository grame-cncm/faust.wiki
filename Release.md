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


### Synchronising faustwasm and related packages

The web projects are synchronised after the release, in this order: the other projects install `@grame/faustwasm` from npm, so they wait for its publication, and faustdoc waits for the publication of `faust-web-component`. Each project has an `AGENTS.md` file with its own update rules; agree on all the version numbers before starting.

- [faustwasm](https://github.com/grame-cncm/faustwasm):
  - build the WebAssembly version of libfaust with `make wasm` at the root of the faust project, on the release tag and with the libraries at their recorded commit. A separate worktree (`git worktree add --detach <dir> <tag>`, then `git submodule update --init libraries`) avoids reconfiguring the native build. `emcc` must be in the `PATH`; emscripten needs Python 3.10 or later, set `EMSDK_PYTHON` if the default `python3` is older.
  - copy `build/lib/libfaust-wasm.{js,wasm,data}` into the `libfaust-wasm` folder of faustwasm, and check the version: `node scripts/faust2wasm.js foo.dsp out` writes a JSON file whose `version` field is the new Faust version.
  - run `npm run build`, `npm run lint`, `npm run lint-tests` and `npm run test-all` (with `FAUST_SOURCE_DIR=<faust project path>`, so that the remote-native test is not skipped). Run `npm run bench` (same `FAUST_SOURCE_DIR`) and regenerate the `docs/bench` page with `node test/bench/report.mjs <json>`, in its own commit.
  - set the version with `npm version x.y.z --no-git-tag-version`: a patch for a Faust patch release, a minor for a Faust minor release. The version commit comes last, with the message `Updated with 2.95.5. Set version to 0.23.1.` Run `npm run build` again: `npm publish` ships `dist` as it is on disk. Push, then `npm publish`.
- in each of the following projects, `npm install @grame/faustwasm@^x.y.z` (faustwasm is in 0.x: the range in `package.json` has to move), check that `package-lock.json` changes nothing else, build and check the result in a browser. A push to `master` deploys the site of [fausteditor](https://github.com/grame-cncm/fausteditor), [faustide](https://github.com/grame-cncm/faustide) and [faustplayground](https://github.com/grame-cncm/faustplayground): check the GitHub Actions runs afterwards.
  - [fausteditor](https://github.com/grame-cncm/fausteditor): the version is in `package.json` and in the `FaustEditor: version` line of `src/faustlive.js`; its middle number follows the kind of faustwasm release (faustwasm patch, editor patch). Check the built editor (`npm run build`, `npm run preview`), not only the development server. Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`
  - [faustide](https://github.com/grame-cncm/faustide): its version does not change. When `libfaust-wasm.data` changed, copy the embedded libraries into `src/static/examples/LIBRARIES` (the `{filename:"/usr/share/faust/<name>",start:<a>,end:<b>}` entries of `libfaust-wasm.js` give their bytes in `libfaust-wasm.data`) and run `npm run prebuild`. Run `npm test`, `npm run test:unit`, `npm run build`, `npm run dist` and `npm run test:e2e`. Commit `chore(deps): update to faustwasm x.y.z and sync the library sources`.
  - [faustplayground](https://github.com/grame-cncm/faustplayground): the version is in `package.json` and in the `FaustPlayground: version A.B.C (YYYY-MM-DD)` line of `src/Main.ts`, with the date. Check that "Small example", "Big exemple" and "Big exemple precompile" load. Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`
  - [faust-web-component](https://github.com/grame-cncm/faust-web-component): the version is in `package.json` and in the two CDN links of `README.md`; a new faustwasm minor gives a new minor. Run `npm test` (type check, Vitest, Playwright). Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`, push, then `npm publish` right after a build.
- [faustdoc](https://github.com/grame-cncm/faustdoc), once the new `faust-web-component` is on npm: change its version in the `dependencies` target of the `Makefile`, remove `mkdocs/docs/js/faust-web-component.js` (it is only downloaded when absent), then run `make dependencies`, `cd mkdocs && python3 -m mkdocs build` and `git checkout docs/CNAME`. Commit the `Makefile` and `docs` as `Update faust-web-component to x.y.z.`, then push.

## Release changelog

- the release changelog has three _new/deprecated/fix_ sections filled using the GIT commit history
- the release changelog should have a special section describing the libraries
