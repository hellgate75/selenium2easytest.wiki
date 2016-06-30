# **Welcome to the Selenium2 Easy Test Framwework wiki!**

## **Introduction**

This framework has been designed to get the selenium integration tests easy. It allows to Create Java Test Case's classes within the implementation of the test or to create one or more test groups within many test cases in XML file format according to the allowed grammar. It makes easy the definition of UI/Service Integration, Acceptance, Regression and Features tests. It's allowed to store a UI login multi phases procedure and takes screenshots after the group, action or assertion executions to take the picture of the UI.

## **Features**

Many different features are available at the moment and many other will come soon.

### Provided features
* Execution Server Side Framework: Server side API to execute the test case (TestAutomatedServer)
* Configurable Test Suite`: Properties file configurable test Suite (TestEngine)
* Extendable Test Cases: API to define custom classes to run different test case scenarios or to provide further information (BaseTestCase)
* XML Test Case Definition: XML file driven test cases definition (XMLGroupTestCase)
* Extendable XML Test Cases: API to define custom XML test cases classes and run different features, security actions and so on ... Classes configurable in the XML file (XMLGroupTestCase)
* Command line interface: Executable class running a the test suite and accepting a custom path for the Test Suite configuration property file (com.selenium2.easy.test.server.Main)
* Maven Plugin: Maven plugin to run the execution as a maven process in the goals `test:execute` (to run the Test Suite)

### Planned features
* UniRest Service Connection: UniRest Test Cases providing java and xml features to connect service without the Selenium2 WebDriver and collecting the service the answer in specific result areas.

* Sunfire Maven Plugin Integration: Sunfire Maven Plugin integration to execute post unit tests the Selenium 2 test cases and report the UI tests and performance statistics integrating the success status of the Sunfire plugin (`Sunfire-Selenium2-Plugin`)

### Coming soon features
* Java 8 implementation
* Framework Plug-in management
* Clusters access
* AWS integration