The STATA Connector for SDMX. 

***

## How to build it
The only part of the connector that needs to be built is the Java library. Instructions can be found [in the java section](https://github.com/amattioc/SDMX/wiki/SDMX-Connector-library-for-JAVA#how-to-build-it)

> NOTE: building the java library is not strictly necessary. A jar file, ready to be used in STATA, can be retrieved from the STATA project **jar** subdirectory
***

## How to install it

1. Download the latest stable release from the **downloads section** of the [releases](https://github.com/amattioc/SDMX/releases) page and unpack it. Get the ado files from the **project STATA directory**.

2. The ado files are such that, if located in a standard **[adopath](http://www.stata.com/help.cgi?adopath)**, they are immediately available to the user. For checking the configured adopath you can use the STATA command `sysdir`.

3. Build the java library or get it from the STATA project **jar subdirectory**

4. The SDMX Java library needs to be added to the STATA CLASSPATH. This can be achieved by copying it in a **jar** subdirectory of the same **adopath** directory that is used for the **ado files**. (Note that the STATA project directory structure is such that it can be copied as is in a STATA adopath and everything should be fine).

5. If necessary, override the default configuration by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). **This is particularly necessary if you want to run the connector in an environment that connects to the internet by means of a [proxy](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

If you need more information about the STATA and JAVA integration, you can refer to the STATA documentation about the [JAVA plugins](http://www.stata.com/stata13/java-plugins/) and [javacall](http://www.stata.com/manuals13/pjava.pdf)

***

## How to use it

Calling the graphical SDMX helper: **sdmxHelp** command. Just type:

`sdmxHelp`

Get data and metadata: **getTimeSeries** command. This command can take the following parameters:
<br><br>
*provider*: the name of the data provider (mandatory)<br>
*query*: the time series query (mandatory)<br>
*startPeriod*: the start time of the data to be retrieved (optional)<br>
*endPeriod*: the end time of the data to be retrieved (optional)<br>
*metadata*: **0**: data only, **1**: data and metadata, **2** metadata only (optional)<br>
*clearData*: set this to true to force a clean-up of the current dataset (optional)<br>
<br>
Examples:

**single time series, freq=A, CURRENCY=USD**  <br>
`getTimeSeries ECB EXR.A.USD.EUR.SP00.A`
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`getTimeSeries ECB EXR.A..EUR.SP00.A`

**same as above, include metadata and force current dataset clearing**  <br>
`getTimeSeries ECB EXR.A..EUR.SP00.A "" "" 1 1`

**multiple time series, FREQUENCY=A (annual), all currencies, from year 2000 to 2010**  <br>
`getTimeSeries ECB EXR.A..EUR.SP00.A 2000 2010`

**get data and metadata, FREQUENCY=A (annual), GBP and USD currencies**  <br>
`getTimeSeries ECB EXR.A.USD+GBP.EUR.SP00.A "" "" 1`

**same as above, get metadata only and clear the current dataset**  <br>
`getTimeSeries ECB EXR.A.USD+GBP.EUR.SP00.A "" "" 2 1`