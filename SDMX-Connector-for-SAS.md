The SAS Connector for SDMX. 

All the instructions that follow refer to linux, but they can be easily adapted to Windows installations.

***

### How to build it
The only part of the connector that needs to be built is the Java library. Instructions can be found [in the java section](https://github.com/amattioc/SDMX/wiki/SDMX-Connector-library-for-JAVA#how-to-build-it)

> NOTE: building the java library is not strictly necessary. A jar file, ready to be used, can be found in the release **lib** subdirectory
***

### How to install it

1.Download the latest stable release from the **downloads section** of the [releases](https://github.com/amattioc/SDMX/releases) page and unpack it. Get the SAS files from the **SAS directory**.

2. The SDMX functions are standard SAS macros. They can be loaded manually every time you want to use them, or you can set up an autocall library.  Some more info can be found in the [SAS Documentation](http://support.sas.com/documentation/cdl/en/mcrolref/62978/HTML/default/viewer.htm#n1o5fkxq0gqdpcn1xs3ksdks69tf.htm) 

4. The SDMX Java library (SDMX.jar) needs to be added to the CLASSPATH that is configured in SAS. This can be either achieved by modifying the system CLASSPATH or by changing the SAS configuration. Some more info can be found in the [SAS Documentation](http://support.sas.com/documentation/cdl/en/lrcon/65287/HTML/default/viewer.htm#n0swy2q7eouj2fn11g1o28q57v4u.htm)

5. If necessary, override the default configuration by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). **This is particularly necessary if you want to run the connector in an environment that connects to the internet by means of a [proxy](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

***

### How to use it
Calling the graphical SDMX helper: **sdmxHelp** command. Just type:

`%sdmxhelp;`

Get data and metadata: **gettimeseries** command. This command can take the following parameters:
<br><br>
*provider*: the name of the data provider (mandatory)<br>
*tskey*: the time series query (mandatory)<br>
*start*: the start time of the data to be retrieved (optional)<br>
*end*: the end time of the data to be retrieved (optional)<br>
*metadata*: **0**: data only, **1**: data and metadata (optional)<br>
<br>
Examples:

**single time series, freq=A, CURRENCY=USD**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.USD.EUR.SP00.A"); `
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.*.EUR.SP00.A"); ` 

**get data and metadata**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.*.EUR.SP00.A", metadata=1); ` 

> NOTE: data results will be stored to a **sdmxdata** dataset. If enabled, metadata results will be stored to **sdmxmetadata** (for the time series level dimensions and attributes) and **sdmxobservationsmetadata** (for the observation level attributes). 