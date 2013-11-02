# Necessary

* **DONE** [specify documentation format]
* **DONE** [document ownership in operator and stream interface]
* **DONE** [Step property in **NumericParameter**]
* **DONE** [implement Camera operator based on _OpenCV_]
* **DONE** [time out versions of **Operator::setParameter()** and **Operator::getParameter()**]
* **DONE** [time out versions of **ReadAccess::get()** and **WriteAccess::get()**]
* **DONE** [adding and removing observers is not thread-safe]
* **DONE** [implement input ordering in threads]
* **DONE** [implement **XmlReader::readParameters()** and **XmlWriter::writeParameters()**]
* **DONE** [fix de-/serialization of empty images in **stromx::base::Image**]
* **DONE** [handle exceptions in **ThreadImpl::loop()**]
* **DONE** [in **Stream::removeOperator()** remove all related inputs from each thread]
* **DONE** [rename objects in UML project to **stromx**]
* **DONE** [Clean up code (base) according to CodingRules]
* **DONE** [Clean up code (core) according to CodingRules]
* **DONE** [remove dependency on Boost++ in **Primitive.h**]
* **DONE** [validate input XML-file]
* **DONE** [introduce top-level element **\<Stromx\>** with version in XML-file]
* **DONE** [add patch level to **Version**]
* **DONE** [**Operator::getInputNode()** and **Operator::getOutputNode()** should be **const**]
* **DONE** [check const's in Stream and XmlWriter/XmlReader]
* **DONE** [find an alternative to the name **stream** ;)]
* **DONE** [remove dependencies on external libraries in header files]
* **DONE** [remove duplicate of **computePath()**]
* **DONE** [move remaining classes to **stream/impl**]
* **DONE** [better names for all exceptions]
* **DONE** [find a solution for the access problem in the classes **Network** and **Stream**]
* **DONE** [throw an exception if one attempts to construct an access object from an empty **DataContainer**, return a reference instead of a pointer in **Accessor::operator()**. Update: this does not work for **RecycleAccess** because the returned object must eventually be destroyed]
* **DONE** [**OperatorInfo::parameters()** allows clients to modify the current parameter descriptions. This should be replaced by constant references or pointers.]
* **DONE** [clean up **type()** versus **name()** confusion]
* **DONE** [do not attempt to set read-only parameters]
* **DONE** [remove connections in **Network::removeOperator()**]

# Nice to have
* GUI for Windows installer
* **DONE** [framework for operator tests]
* **DONE** [build on Windows]
* **DONE** [**Stream::halt()** to temporarily halt an active stream]
* **DONE** [possibility to receive messages when data arrives at an operator input or output]
* **DONE** [image processing example]
* **DONE** [Windows installer using [WiX](http://wix.sourceforge.net/)]
* **DONE** [Description of operators]

# Ideas
* check for corresponding data types in **InputNode::connect()**. Update: this would make generic operators such as **Queue** hard to implement
* check for correct data type in **OperatorWrapper::setInput()** and **OperatorWrapper::sendOutputData()**. Update: this would make generic operators such as **Queue** hard to implement