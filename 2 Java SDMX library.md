The SDMX java library contains all the code for SDMX query building, data and metadata parsing and web services interaction. It has initially been developed for handling **SOAP SDMX 2.0** web services and lately enhanced to support **SDMX 2.1 REST** web services. 

Today, **only the 2.1 REST support is published**, because the development of the SDMX 2.0 SOAP component will soon be discontinued. 

The class diagram below clarifies the role of the most important classes.

![SDMX Class Diagram](https://github.com/amattioc/SDMX/blob/master/docs/resources/sdmx_cd.jpg)

### How to build it
The java sources are in the [JAVA](https://github.com/amattioc/SDMX/tree/master/JAVA) subtree of the project

1. To clean the subtree, type:<br>
`ant clean`

2. To compile the code, type:<br>
`ant SDMX`

2. To build and install the java library, type:<br>
`ant dist`

This will also copy the generated jar file in the **dist** subdir and in the correct library directories of each connector.

### How to use it
The java library can be used:

* inside the specific connector (see wiki pages for each of them) 
* as a Java component in hosting Java projects
* as a standalone java application, for command line interactions

Examples for the last use case:

` java -classpath SDMX.jar it.bankitalia.reri.sia.util.GetTimeSeries ECB EXR.A.USD.EUR.SP00.A` <br>

` java -classpath SDMX.jar it.bankitalia.reri.sia.sdmx.helper.SDMXHelper`

