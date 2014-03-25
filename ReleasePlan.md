## Status

Version 0.3 has been released. Currently version 0.4 is under development.

## Version 0.1

* read/write streams from/to XML
* working camera simulator
* some examples
* documentation of public interface
* in short: provide everything which is required for the implementation of a GUI
* GUI [stromx-studio](http://github.com/uboot/stromx-studio)

## Version 0.2

* operator wrapper for as many OpenCV functions as possible (using a Python scripts which automatically generates the operator sources from an intermediate description)
* support for visualization of data types arising from the OpenCV wrappers in stromx-studio
* define an XML format for the documentation of operators and data types

## Version 0.3

* client/server operators
* store some stromx-studio data in stream XML (uninitialzed operators, operator positions, thread colors)

## Further versions

* display the HTML documentation in stromx-studio
* web interface to control a remote stream ("smart camera")
* camera operator for RaspberryPi camera
* check parameter values (minimum, maximum, legal enum value) before passing them to the OperatorKernel: this could be implemented in a class derived from OperatorKernel together with more utility functions which facilitate the creation of custom operators