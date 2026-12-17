The SDMx java library contains all the code for SDMx query building, data and metadata parsing and web services interaction;
it is the foundation of all the packages build for other languages.

## Usage as a library

The library is published on [Maven Central](https://central.sonatype.com/artifact/it.bancaditalia.oss/SDMX) a few days after its GitHub release.

Alternatively, you can download the self-contained jar file from the GitHub release to integrate it into non-java application build systems.

## Direct usage

The java library can also be used as a standalone java application, for command line interactions.

Examples for the use case:

` java -classpath SDMX.jar it.bancaditalia.oss.sdmx.util.GetTimeSeries ECB EXR/A.USD.EUR.SP00.A` <br>

` java -jar SDMX.jar`

The last line will open the SDMX Helper tool, a nice GUI that helps browsing the provider contents and builds sdmx queries. 
> On Windows the helper can be also started by double clicking the jar file. (Only if the jar file type is associated to java)

![SDMX Helper](images/helper.png)

