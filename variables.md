
Variables reference
======================================================================

This section describes all the variables that control the build process.
All these variables are defined for cmake but not all of them are exposed by the Makefile.

## Variables that control the project generation

### Variables defined at Makefile level only

Name      | default                    | comment
----------|----------------------------|-----------------------------------------------------------------------------------
FAUSTDIR  | faustdir                   | _the project folder name_
IOSDIR    | iosdir                     | _the project folder name used by the ioslib target only_
CMAKEOPT  | -DCMAKE_BUILD_TYPE=Release | _the project build types_
|         |                            | <i>see [CMAKE_BUILD_TYPE](https://cmake.org/cmake/help/v3.0/variable/CMAKE_BUILD_TYPE.html) in cmake documentation</i>
GENERATOR | "Unix Makefiles"           | _on Unix like systems_
|         | "MSYS Makefiles"           | _on Windows_
BACKENDS  | backends.cmake             | _defines the embedded [backends](backends)_

### Variables defined at cmake level only
Name                   | default     | comment
-----------------------|-------------|--------------------------------------------------------
UNIVERSAL              | off         | MacOSX only: _control universal binaries generation_
CMAKE_VERBOSE_MAKEFILE | off         | Makefiles only: _control make verbosity_
INCLUDE_STATIC         | off         | _Include libfaust static library_
INCLUDE_DYNAMIC        | off         | _Include libfaust dynamic library_
INCLUDE_OSC            | on          | _Include Faust OSC static library_
INCLUDE_HTTP           | on          | _Include Faust HTTPD library_
OSCDYNAMIC             | off         | _Include Faust OSC dynamic library_
HTTPDYNAMIC            | off         | _Include Faust HTTPD dynamic library_
USE_LLVM_CONFIG        | on          | _makes use of llvm-config to scan LLVM settings_
|                      |             | _when off, cmake try to use llvm-config.cmake (if any)_
LLVM_CONFIG            | llvm-config | _to use an alternate llvm-config name or path_
LINK_LLVM_STATIC       | on          | _to link statically/dynamically with LLVM_
LIBMICROHTTPD_CFLAGS   | off         | _to be used for manuel libmicrohttpd C flags settings_
LIBMICROHTTPD_LDFLAGS  | off         | _to be used for manuel libmicrohttpd link flags settings_
|                      |             | _note that both variables must be in use to take effect_

These variables are to be passed to cmake using a `-DVARNAME=val` option


## Variables that control the project compilation
Name     | default          | comment
---------|------------------|--------------------------------------------------------
BUILDOPT | --config Release | _compiles in release mode_
|        |                  | <i>depends on CMAKE_BUILD_TYPE (see CMAKEOPT above)</i>
JOBS     | -j 4             | _when using make_
|        | -jobs 4          | _with Xcode projects_
|        | /maxcpucount:4   | _with MSVC projects_

## Variables that control the project installation
Name    | default          | comment
--------|------------------|-----------------------------------------------------------
DESTDIR |                  | _the install destination directory_
PREFIX  | /usr/local       | _the install destination prefix on Unix_
|       | C:\Program Files | _the install destination prefix on Windows_
|       |                  | <i>note that the PREFIX variable is translated to [CMAKE_INSTALL_PREFIX](https://cmake.org/cmake/help/v3.0/variable/CMAKE_INSTALL_PREFIX.html) at cmake level</i>
