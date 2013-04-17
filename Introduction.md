The _stromx_ project currently consists of two subprojects: _stromx_ and _stromx-studio_.

# stromx

_Stromx_ is a framework for processing of data using a network of connected operators which can be executed in parallel using several threads. It is a shared library, i.e. a _.so_ file on Linux and a _.dll_ file on Windows. It has a C++ API which depends on no other library than the C++ standard libraries. Python bindings exist for a part of its API. _Stromx_ is released under the Apache 2.0 license which basically allows everybody to change it and use it in closed or open source software.

The framework is referred to as the _runtime_ package. It also contains a couple of operators for general data processing, with no dependeny on image specific data types and operations. The _example_ package which is also part of the _stromx_ project contains a couple of simple image processing operators. Technically, the _exmaple_ package and any other operator package which might appear in the future are shared libraries, i.e.  _.so_ or _.dll_ files.

The development of _stromx_ takes place at [github](http://github.com/uboot/stromx).

# stromx-studio

_Stromx-studio_ is an application to create networks of operators which can be executed by _stromx_ using a graphical user interface. It is an executable which links against _stromx_. It is released under the GPL 3 license which is much stricter than the license of _stromx_.

The development of _stromx-studio_ takes pace at [github](http://github.com/uboot/stromx-studio).