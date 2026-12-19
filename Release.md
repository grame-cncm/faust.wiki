Release guidelines
-------------------

A release of Faust goes through the steps below, in this order. The rules for agents and humans in a hurry are in [AGENTS.md](https://github.com/grame-cncm/faust/blob/master-dev/AGENTS.md), the tests and their expected results in [tests/TESTING.md](https://github.com/grame-cncm/faust/blob/master-dev/tests/TESTING.md); FaustLive and the web projects have their own `AGENTS.md`. Agree on all the version numbers (Faust, faustgen~, FaustLive, faustwasm and the web projects) before starting.

### Libraries 
 
- tests Faust libraries following [this section](https://faustlibraries.grame.fr/contributing/#testing-the-library).
- be sure to [merge the latest version of the Faust libraries](https://github.com/grame-cncm/faust#libraries-and-additional-dependencies). Check [this page](https://faustlibraries.grame.fr/contributing/#library-deployment) to possibly update libraries in several additional projects
- the `libraries` submodule commit is recorded in its own commit (`Faust updated to the latest version of libraries.`). The root `make` resets the submodule to the recorded commit: never test changes made inside `libraries/` without committing them first.

### Fixes and version commit

- the version commit, `Set version to x.y.z.`, is the last commit of the release. Corrections found while preparing the release (tests, documentation, tools) go before it: while it is not pushed, move it back to the top (`git rebase`), and check the result with `git range-diff`. Never rewrite a pushed `master-dev`.
- the version is changed with `./version x.y.z` at the root of the project (see [Version](Version)); it asks for the confirmation `OK` and updates the build definitions, `FAUST_VERSION` in [libfaust.yml](https://github.com/grame-cncm/faust/blob/master-dev/.github/workflows/libfaust.yml), the exported macros, the Windows resources, the documentation (`make man`) and `version.txt`. Review `git diff`, rebuild, and check both lines of `build/bin/faust --version`: the version, and `Source commit:` (with `-modified` if the tree had uncommitted changes).
- faustgen~ has its own version: when it changed since the last release, raise it in `FAUSTGEN_VERSION` of [libfaust.yml](https://github.com/grame-cncm/faust/blob/master-dev/.github/workflows/libfaust.yml), `embedded/faustgen/CMakeLists.txt`, `embedded/faustgen/Info.plist`, `embedded/faustgen/changelog.txt` and `embedded/faustgen/package/help/faustgen~.maxhelp`, in a commit `Set faustgen~ version to x.yy.`
- integrate pull requests by rebase and fast-forward (no merge commit on `master-dev`), then close them with the commit that integrates them.

### Documentation 

- in the [faustdoc](https://github.com/grame-cncm/faustdoc) project, update and regenerate the `faust-quick-reference.pdf` file, then copy it Faust `documentation` folder and in FaustLive 
- regenerate the [Faust Compiler Options](https://faustdoc.grame.fr/manual/options/) page using the `make options` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project (remove the `mkdocs/docs/manual/options.md` file to force regeneration)
 - regenerate the [faust2[...] Tools](https://faustdoc.grame.fr/manual/tools/) page using the `make tools` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project (remove the `mkdocs/docs/manual/tools.md` file to force regeneration)
 - regenerate the [examples](https://faustdoc.grame.fr/examples/ambisonics/) pages using the `make examples` target in [this makefile](https://github.com/grame-cncm/faustdoc/blob/master/Makefile) of the [faustdoc](https://github.com/grame-cncm/faustdoc) project
 - rebuild the site with `make build FAUSTDIR=<faust project path>` in the [faustdoc](https://github.com/grame-cncm/faustdoc) project, then commit and push the `docs` folder: the site is served from `docs` (master branch), so the previous steps only change the sources and the published pages stay unchanged until this is done. The targets call the `faust` found in the `PATH`: put the release compiler first so that the diagrams and the options page come from it, and check that `docs` contains no path of your machine (`grep -rl "$HOME" docs`); the tools page prints the default install paths of the `faust` it finds, so regenerate `tools.md` with an installed `faust` (and `QMAKE=qmake`) if needed

### Testing 

- test the compiler of the version commit, rebuilt from scratch (`make clean && make`, or a fresh worktree): an incremental build right after a version change has produced a `faust` that crashed on every program. Smoke-test it first (`process = _;` compiled to C++, `-lang interp`, `-svg`) and quote its `Source commit:` line in every report.
- run the gates of [tests/TESTING.md](https://github.com/grame-cncm/faust/blob/master-dev/tests/TESTING.md) that the changes since the last release call for (table of AGENTS.md), naming the binary under test with `FAUST=<path>` and reading the whole result table:
  - Gate 1, impulse tests: `make -C tests/impulse-tests clean clean-ir` (`clean` also rebuilds `filesCompare`), then `make -C tests/impulse-tests cpp-core ocpp ocpp-float -k -j8 FAUST=$(pwd)/build/bin/faust CXX='c++ -ffp-contract=off'`;
  - Gate 2, library specifications, for changes in passes shared by several backends;
  - Gate 3, determinism (`make -C tests/determinism lint`, then `check`; the lint needs the Python bindings of libclang);
  - Gate 4, memory safety, and Gate 5, shared libfaust Signal/Box API (`make -C tests/signal-tests clean-api`, then `check-shared-api -k` with explicit `FAUST`, `LIB` and `INC`).
- be sure to have compiled and installed the tools with `make benchmark && sudo make devinstall` (after `sudo make install` of the release compiler: the tools compile against the installed headers)
- be sure to run [Box/Signal API](https://github.com/grame-cncm/faust/tree/master-dev/tools/benchmark) tests: `signal-tester`, `box-tester` (and their `-c` versions) in `tools/benchmark`, and `llvm-algebra-test` in `tests/llvm-tests`; they open audio windows, so JACK must run. The error messages of the cases that test errors are expected.
- be sure to test [tests/llvm-tests](https://github.com/grame-cncm/faust/tree/master-dev/tests/llvm-tests) and [tests/interp-tests](https://github.com/grame-cncm/faust/tree/master-dev/tests/interp-tests) 
- test all DSP samples in tests/compile-tests with `make all` and `make release`, with `FAUST=<path>`: these targets run their steps one after the other and stop at the first failing one, so run the remaining steps one by one (with `-k`) after a failure.
 
### Faust and FaustLive

- we try to release Faust and [FaustLive](https://github.com/grame-cncm/faustlive) together at the same time, to keep version coherency in the compilation chain
- all _install_ and _changelog_ file (for FaustLive and faustgen~) have to be checked for version number coherency before creating the binary packages
- in FaustLive (see its [AGENTS.md](https://github.com/grame-cncm/faustlive/blob/master/AGENTS.md)): `./version x.y.z` (version.txt, plist, rc), `changelog.txt`, and in `.github/workflows/all.yml` `FAUSTLIVE_VERSION` (checked against `version.txt`) and `FAUST_REF`, the full hash of the Faust version commit. Raise `FAUSTLIVE_APP_VERSION` when the release ships new libraries, so that a new session folder is used. Set the `Resources/Libs` submodule to the libraries commit of the Faust release and stage it before building: `make -C Build` runs `git submodule update`, which otherwise brings the old commit back. Rebuild `Documentation/UserManual.pdf` (`make -C Documentation`), copy the quick reference PDF, run `make -C Build test`, then commit (`Preparation for x.y.z release.`) and push.

### Building and testing packages

- the FAUSTGEN_VERSION variable has to be checked in [libfaust.yml](https://github.com/grame-cncm/faust/blob/master-dev/.github/workflows/libfaust.yml) file.

- the release is built using the [libfaust](https://github.com/grame-cncm/faust/actions) GitHub action. It uses precompiled LLVM and libsndfile binaries, compiles everything, creates the packages, and creates a draft release. Push `master-dev` first, then run it on `master-dev` from the Actions tab or with `gh workflow run libfaust.yml -R grame-cncm/faust --ref master-dev -f create_release=true`. The draft (named `untagged-...`) holds `faust-x.y.z.tar.gz`, the Faust and faustgen~ packages of every platform.

- the FaustLive draft release is created only by running its workflow by hand, `gh workflow run all.yml -R grame-cncm/faustlive --ref master -f create_release=true` (a tag push builds the packages but creates no release). Add the source tarball made by `make -C Build dist` to the draft (`gh release upload <draft tag> Build/FaustLive-x.y.z.tar.gz`).

- download the packages of the drafts and check them on each platform before publishing.

### Signing the macOS packages

- the macOS dmgs made by the CI (Faust, faustgen~ and FaustLive, arm64 and x86_64) are only ad-hoc signed, and Gatekeeper refuses a downloaded copy. Before publishing, re-sign and notarize each of them on a Mac with the GRAME Developer ID and a notarytool keychain profile (created once with `xcrun notarytool store-credentials <profile> --apple-id <id> --team-id XN9RP996NW`): `build/macos-sign-dmg.sh <ci.dmg> <signed.dmg> "Developer ID Application: GRAME (XN9RP996NW)" <profile>` for Faust and faustgen~ (`Build/macos-sign-dmg.sh` in FaustLive), check with `spctl -a -t open --context context:primary-signature -vv <signed.dmg>` (expect `Notarized Developer ID`), and replace the file of the draft with `gh release upload <draft tag> <signed.dmg> --clobber`.
- a notarytool error 403 "A required agreement is missing or has expired" means an agreement to accept in the Apple developer account; the acceptance takes a few minutes to propagate.

## Release changelog

- the release changelog has three _new/deprecated/fix_ sections filled using the GIT commit history
- the release changelog should have a special section describing the libraries
- start from the body of the previous release (its _WARNING: to get the source version_ section, updated: tarball name, notarized dmgs, minimal macOS version), and set it on the draft with `gh api -X PATCH repos/grame-cncm/faust/releases/<id> -f name="Faust version x.y.z" -F body=@<notes.md> -F draft=true`. FaustLive gets its own body, from its `changelog.txt`.

## Publishing

- associating a tag with the draft release activates it (as a prerelease). Be sure to do this association at the right time! Do it once the packages are checked and signed: `gh api -X PATCH repos/grame-cncm/faust/releases/<id> -f tag_name=x.y.z -f target_commitish=<full hash of the version commit> -F draft=true` keeps it a draft while creating the tag on the right commit; check with `git ls-remote --tags origin x.y.z`. Same for FaustLive.
- publish both releases (`-F draft=false -F make_latest=true`), and check that `gh release list` shows them as _Latest_.
- fast-forward `master` to the version commit (`git push origin <hash>:refs/heads/master`, after checking with `git merge-base --is-ancestor origin/master <hash>` that it is a fast-forward).
- then synchronise faustwasm and the web projects (next section).

## Synchronising faustwasm and related packages

The web projects are synchronised after the release, in this order: the other projects install `@grame/faustwasm` from npm, so they wait for its publication; faustprobe-web and faust-agent-kit also wait for the publication of `faustprobe`, and faustdoc for that of `faust-web-component`. Each project has an `AGENTS.md` file with its own update rules; agree on all the version numbers before starting.

- [faustwasm](https://github.com/grame-cncm/faustwasm):
  - build the WebAssembly version of libfaust with `make wasm` at the root of the faust project, on the release tag and with the libraries at their recorded commit. A separate worktree (`git worktree add --detach <dir> <tag>`, then `git submodule update --init libraries`) avoids reconfiguring the native build. `emcc` must be in the `PATH`; emscripten needs Python 3.10 or later, set `EMSDK_PYTHON` if the default `python3` is older.
  - copy `build/lib/libfaust-wasm.{js,wasm,data}` into the `libfaust-wasm` folder of faustwasm, and check the version: `node scripts/faust2wasm.js foo.dsp out` writes a JSON file whose `version` field is the new Faust version.
  - run `npm run build`, `npm run lint`, `npm run lint-tests` and `npm run test-all` (with `FAUST_SOURCE_DIR=<faust project path>`, so that the remote-native test is not skipped). Run `npm run bench` (same `FAUST_SOURCE_DIR`) and regenerate the `docs/bench` page with `node test/bench/report.mjs <json>`, in its own commit.
  - set the version with `npm version x.y.z --no-git-tag-version`: a patch for a Faust patch release, a minor for a Faust minor release. The version commit comes last, with the message `Updated with 2.95.5. Set version to 0.23.1.` Run `npm run build` again: `npm publish` ships `dist` as it is on disk. Push, then `npm publish`.
- in each of the following projects, `npm install @grame/faustwasm@^x.y.z` (faustwasm is in 0.x: the range in `package.json` has to move), check that `package-lock.json` changes nothing else, build and check the result in a browser. A push to `master` deploys the site of [fausteditor](https://github.com/grame-cncm/fausteditor), [faustide](https://github.com/grame-cncm/faustide) and [faustplayground](https://github.com/grame-cncm/faustplayground): check the GitHub Actions runs afterwards.
  - [fausteditor](https://github.com/grame-cncm/fausteditor): the version is in `package.json` and in the `FaustEditor: version` line of `src/faustlive.js`; its middle number follows the kind of faustwasm release (faustwasm patch, editor patch). Check the built editor (`npm run build`, `npm run preview`), not only the development server. Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`
  - [faustide](https://github.com/grame-cncm/faustide): its version does not change. When `libfaust-wasm.data` changed, copy the embedded libraries into `src/static/examples/LIBRARIES` (the `{filename:"/usr/share/faust/<name>",start:<a>,end:<b>}` entries of `libfaust-wasm.js` give their bytes in `libfaust-wasm.data`) and run `npm run prebuild`. Run `npm test`, `npm run test:unit`, `npm run build`, `npm run dist` and `npm run test:e2e`. Commit `chore(deps): update to faustwasm x.y.z and sync the library sources`.
  - [faustplayground](https://github.com/grame-cncm/faustplayground): the version is in `package.json` and in the `FaustPlayground: version A.B.C (YYYY-MM-DD)` line of `src/Main.ts`, with the date. Check that "Small example", "Big exemple" and "Big exemple precompile" load. Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`
  - [faust-web-component](https://github.com/grame-cncm/faust-web-component): the version is in `package.json` and in the two CDN links of `README.md`; a new faustwasm minor gives a new minor. Run `npm test` (type check, Vitest, Playwright). Commit `Updated with faustwasm x.y.z. Set version to a.b.c.`, push, then `npm publish` right after a build. Then update the examples [here](https://codepen.io/St-phane-Letz/pen/YzdZZoK) and [here](https://codepen.io/St-phane-Letz/pen/LYMWybP).
  - [faustprobe](https://github.com/grame-cncm/faustprobe) (`@grame/faustprobe` on npm): faustwasm is pinned exactly in `package.json`, so install it with `npm install --save-exact @grame/faustwasm@x.y.z` and update the README's mentions of the faustwasm version. Run `npm test` (build and tests). Commit `Require faustwasm x.y.z`. To publish, the version is in `package.json`, `package-lock.json`, `src/version.ts` and the README's "Status" line, changed together; commit `Set version to a.b.c.`, push, then `npm publish` (it runs the tests first).
- [faustprobe-web](https://github.com/sletz/faustprobe-web), faustprobe in a browser, once the new `faustprobe` is on npm: both packages are pinned exactly, `npm install --save-exact @grame/faustwasm@x.y.z @grame/faustprobe@a.b.c`. Update the "Tested with" line of `README.md`. Check with `npm start` (http://127.0.0.1:8090) that a program compiles, plays and is measured. Commit `Updated with faustwasm x.y.z and faustprobe a.b.c.` A push to `main` deploys [the site](https://sletz.github.io/faustprobe-web/) with the Pages workflow: check its run.
- [faust-agent-kit](https://github.com/grame-cncm/faust-agent-kit) (`@grame/faust-mcp` on npm, `io.github.grame-cncm/faust` in the MCP registry), once the new `faustprobe` is on npm: in `packages/faust-mcp`, both packages are pinned exactly, `npm install --save-exact @grame/faustwasm@x.y.z @grame/faustprobe@a.b.c`. When the Faust libraries changed, regenerate the library index from the libraries embedded in faustwasm with `FAUSTLIBRARIES=<faustlibraries checkout> npm run update-lib-index` (python3 needed; with a native `faust` in the `PATH` the numbers of inputs and outputs are measured). Update the versions in the README and in `docs/faustprobe-and-faustwasm.md`, run `npm test`, commit. To release, the version is changed together in `packages/faust-mcp/package.json`, `server.json` (twice), `.claude-plugin/plugin.json` (twice), the `metadata.version` of each skill, `plugin/.claude-plugin/plugin.json` and the README pins (README, "Releasing"); then `npm test && npm publish` in `packages/faust-mcp`, and push the tag `vX.Y.Z`, which starts the MCP registry workflow: a required reviewer approves the run in the Actions tab.
- [faustdoc](https://github.com/grame-cncm/faustdoc), once the new `faust-web-component` is on npm: change its version in the `dependencies` target of the `Makefile`, remove `mkdocs/docs/js/faust-web-component.js` (it is only downloaded when absent), then run `make dependencies`, `cd mkdocs && python3 -m mkdocs build` and `git checkout docs/CNAME`. Commit the `Makefile` and `docs` as `Update faust-web-component to x.y.z.`, then push.
