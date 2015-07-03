The SAS Connector for SDMX. 

All the instructions that follow refer to linux, but they can be easily adapted to Windows installations.

***

### How to build it
The only part of the connector that needs to be built is the Java library. Instructions can be found [in the java section](https://github.com/amattioc/SDMX/wiki/SDMX-Connector-library-for-JAVA#how-to-build-it)

> NOTE: building the java library is not strictly necessary. A jar file, ready to be used, can be retrieved from the [R package](https://github.com/amattioc/SDMX/tree/master/RJSDMX/inst/java)
***

### How to install it

1. Clone the repository or download a the full project in [zip format](https://github.com/amattioc/SDMX/archive/master.zip) and unpack it. Get the SAS files from the **project SAS directory**.

2. The SDMX functions are standard SAS macros. They can be loaded manually every time you want to use them, or you can set up an autocall library.  Some more info can be found in the [SAS Documentation](http://support.sas.com/documentation/cdl/en/mcrolref/62978/HTML/default/viewer.htm#n1o5fkxq0gqdpcn1xs3ksdks69tf.htm) 

3. Build the java library or download it from the [R package](https://github.com/amattioc/SDMX/tree/master/RJSDMX/inst/java)

4. The SDMX Java library needs to be added to the CLASSPATH that is configured in SAS. This can be either achieved by modifying the system CLASSPATH or by changing the SAS configuration. Some more info can be found in the [SAS Documentation](http://support.sas.com/documentation/cdl/en/lrcon/65287/HTML/default/viewer.htm#n0swy2q7eouj2fn11g1o28q57v4u.htm)

5. If necessary, override the default configuration by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). **This is particularly necessary if you want to run the connector in an environment that connects to the internet by means of a [proxy](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

***

### How to use it
Calling the graphical **SDMX helper**:

`%sdmxhelp;`

Get data (and, optionally, metadata):

**single time series, freq=A, CURRENCY=USD**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.USD.EUR.SP00.A"); `
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.*.EUR.SP00.A"); ` 

**get data and metadata**  <br>
`%gettimeseries(provider="ECB", tsKey="EXR.A.*.EUR.SP00.A", metadata=1); ` 

> NOTE: data results will be stored to a **sdmxdata** dataset. If enabled, metadata results will be stored to **sdmxmetadata**