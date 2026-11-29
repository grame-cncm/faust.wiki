Version number change guidelines
-----------------------

The version number have to be changed using the `./version` script at upper level, so doing something like `./version 2.18.0`.

The script asks for the confirmation `OK`, and updates the build definitions, the CI workflows, the exported version macros, the Windows resources and the documentation (`make man`). Review `git diff`, rebuild, and check both lines of `build/bin/faust --version`. When to change the version, and how to choose the number, is explained in [AGENTS.md](https://github.com/grame-cncm/faust/blob/master-dev/AGENTS.md#compiler-version--when-and-how-to-change-it); for a release, see the [release guidelines](Release).
