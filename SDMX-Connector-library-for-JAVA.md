The SDMX java library contains all the code for SDMX query building, data and metadata parsing and web services interaction;
it is the foundation of all the packages build for other languages.

### How to use it

The java library can also be used:

* as a Java component in hosting Java projects
* as a standalone java application, for command line interactions

Examples for the last use case:

` java -classpath SDMX.jar it.bancaditalia.oss.sdmx.util.GetTimeSeries ECB EXR/A.USD.EUR.SP00.A` <br>

` java -jar SDMX.jar`

The last line will open the SDMX Helper tool, a nice GUI that helps browsing the provider contents and builds sdmx queries. 
> On Windows the helper can be also started by double clicking the jar file. (Only if the jar file type is associated to java)

![SDMX Helper](https://github.com/amattioc/SDMX/blob/master/docs/resources/helper.png)

