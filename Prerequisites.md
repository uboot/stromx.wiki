This page outlines the necessary and recommended prerequisites for the development of _stromx_ and _stromx-studio_ on Linux and Windows.

 _Stromx_ relies on several third-party libraries for its full functionality. However, the build the _core_ library only _boost++_ is necessary. To get serialization support in the _core_ library _xercesc_ and _libzip_ are additionally required. The _base_ library provides some image processing operators and relies on _opencv_. The Python bindings of _stromx_ require a Python distribution. Finally, _cppunit_ is needed to build the unit tests of _core_ and _base_.

_Stromx-studio_ depends only on the _core_ library of _stromx_ and _Qt4_.  The _base_ library and hence _opencv_ are not required but it is much more fun if they are available. However, the version of _stromx_ _core_ used together with _stromx-studio_ must support serialization, i.e. it must have been compiled and linked against _xercesc_ and _libzip_.

The recommend tools are mainly for development and design (the UML tool) and are _not_ required to build either _stromx_ or _stromx-studio_.

# Linux

## Necessary prerequisites
* _boost++_: Download using the package manager of your distribution.
* _CMake_: Download using the package manager of your distribution.
* _git_: Download using the package manager of your distribution.

## Recommended prerequisites
* _opencv_: Check the latest version from [here](http://sourceforge.net/projects/opencvlibrary/) or download using the package manager of your distribution.
* _doxygen_: Download using the package manager of your distribution.
* _cppunit_: Download using the package manager of your distribution.
* _libzip_: Download using the package manager of your distribution.
* _xercesc_: Download using the package manager of your distribution.
* _python_: Download using the package manager of your distribution.

## Prerequisites for _stromx-studio_
* _Qt4_: Download using the package manager of your distribution.

## Recommended tools
* _Visual Paradigm for UML_: Download the free community edition for Linux [here](http://www.visual-paradigm.com/download/vpuml.jsp?edition=ce).
* _KDevelop4_: Download using the package manager of your distribution.
* _Eclipse_ is an alternative to using KDevelop4: Download using the package manager of your distribution and consider [this manual](http://www.cmake.org/Wiki/Eclipse_CDT4_Generator) to import the project.


# Windows

## Necessary prerequisites
* _Visual C++_: Download [Visual Studio 2010 C++ Express](http://www.microsoft.com/germany/express/download/default.aspx) and install. _Stromx_ can also be build with Visual Studio 2008 SP1 (SP1 is required for `std::tr1`).
* _Stromx_ requires the header file stdint.h which seems to be part of Visual Studio 2010 only. For Visual Studio 2008 download it from [msinttypes](http://code.google.com/p/msinttypes/) and copy it to a location which is part searched for includes by Visual Studio. The msinttypes package also provides inttypes.h which must be copied to the same location for both versions of Visual Studio.
* _boost++_: Download the installer from [boostpro](http://www.boostpro.com/download/) and install the multithreaded release and/or debug DLLs (depending on whether you plan to build the release and/or debug version of _stromx_).
* _CMake_: Download [here](http://cmake.org/cmake/resources/software.html) and install.
* _git_: Download [here](http://git-scm.com/download) and install.

## Recommended prerequisites
* _opencv_: Download the Windows superpack [here](http://sourceforge.net/projects/opencvlibrary/) and install it to **C:\\\\openv**. Compile it using CMake. It seems to be okay to use the source directory as build directory. It is also okay to delete all unused binaries (like version for x64 if you are working on an x86 machine, android version etc.) which saves a lot of space.
* _doxygen_: Download [here](http://www.stack.nl/~dimitri/doxygen/download.html#latestsrc) and install.
* _cppunit_: Download the source [here](http://sourceforge.net/projects/cppunit/) and compile a static library using this [[CppUnitCMake]] file in src/cppunit.
* _xercesc_: Download the version for your version of Visual Studio [here](http://xerces.apache.org/xerces-c/download.cgi) and unpack.
* _libzip_: The sources of this library can be obtained [here](http://www.nih.at/libzip/). _Libzip_ requires _zlib_ to compile which can be obtained [here](http://zlib.net/). The source packages of both libraries contain CMake files. It is advisable to choose the source directory as build directory in the CMake configuration. Note that even if the complete solutions can not successfully be compiled chances are that the libraries could be build.
* _python_: Download (version 2.7 has been tested) (here)[http://www.python.org/getit/].

## Prerequisites for _stromx-studio_
* _Qt4_: Download [here](http://qt.nokia.com/downloads) for your version of Visual Studio.

## Recommended tools
* _Visual Paradigm for UML_: Download the free community edition for Windows [here](http://www.visual-paradigm.com/download/vpuml.jsp?edition=ce).

## Configuration
* Set the environment variable **BOOST_ROOT**.
* Set the environment variable **XERCESC_ROOT**.
* Add the paths to the _zlib_, _libzip_, _xercesc_, _boost++_ and _opencv_ DLLs to **Path**.
