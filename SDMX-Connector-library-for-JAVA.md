The SDMX java library contains all the code for SDMX query building, data and metadata parsing and web services interaction. It has initially been developed for handling **SOAP SDMX 2.0** web services and lately modified to support **SDMX 2.1 REST** web services. 

Custom providers (e.g. sdmx v2.0) are supported implementing specific classes. The class diagram below clarifies the role of the most important classes.

![SDMX Class Diagram](https://github.com/amattioc/SDMX/blob/master/docs/resources/sdmx21.png)

### How to build it
The java sources are in the [JAVA](https://github.com/amattioc/SDMX/tree/master/JAVA) subtree of the project. We describe the steps for building by means of the **ant** tool. You can nevertheless use your favourite ide or tools for accomplishing this task.

1. To clean the subtree, type:<br>
`ant clean`

2. To compile the code, type:<br>
`ant compile`

3. To build and install the java library, type:<br>
`ant dist`

> This will also copy the generated jar file in the **dist** subdir and in the correct library directories of each connector (not STATA).

* To build and install the java library for STATA (this will include the STATA specific classes and copy the file in the STATA project **jar** subdirectory):<br>
`ant STATA`

> The **STATA** task needs an extra java library (**stata-sfi.jar**) that is provided in the STATA installation. It is usually located in *[your_stata_dir]/ado/base/jar*. This jar has to be put in the **CLASSPATH** for the task to run successfully.<br>

Note that it is also possible to build the project just using the JDK **javac** and **jar** standard commands. Refer to the JDK documentation for how to use them.

### How to use it
The java library can be used:

* inside the specific connector (see wiki pages for each of them) 
* as a Java component in hosting Java projects
* as a standalone java application, for command line interactions

Examples for the last use case:

` java -classpath SDMX.jar it.bancaditalia.oss.sdmx.util.GetTimeSeries ECB EXR/A.USD.EUR.SP00.A` <br>

` java -jar SDMX.jar`

The last line will open the SDMX Helper tool, a nice GUI that helps browsing the provider contents and builds sdmx queries. 
> On Windows the helper can be also started by double clicking the jar file. (Only if the jar file type is associated to java)

![SDMX Helper](https://github.com/amattioc/SDMX/blob/master/docs/resources/helper.png)

