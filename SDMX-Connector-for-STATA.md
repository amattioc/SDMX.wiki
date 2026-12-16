## How to install it

1. Download the latest stable release from the **downloads section** of the [releases](https://github.com/amattioc/SDMX/releases)
   page. You may use any tools such as `tar` (Linux/Mac) or `7zip` (Windows) to unpack the archive into a folder of your choice.

1. The Stata folder is structured in such a way that, if it's included in the Stata **[adopath](http://www.stata.com/help.cgi?adopath)**,
   all commands in it are immediately available to the user. Use the STATA command `adopath` to check if your folder is included.

1. If necessary, override the default configuration by means of a custom
   [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). **This is particularly
   necessary if you want to run the connector in an environment that connects to the internet by means of a
   [proxy](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

If you need more information about the STATA and JAVA integration, you can refer to the STATA documentation about the **JAVA plugins** and **javacall**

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
`getTimeSeries ECB EXR/A.USD.EUR.SP00.A`
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`getTimeSeries ECB EXR/A..EUR.SP00.A`

**same as above, include metadata and force current dataset clearing**  <br>
`getTimeSeries ECB EXR/A..EUR.SP00.A "" "" 1 1`

**multiple time series, FREQUENCY=A (annual), all currencies, from year 2000 to 2010**  <br>
`getTimeSeries ECB EXR/A..EUR.SP00.A 2000 2010`

**get data and metadata, FREQUENCY=A (annual), GBP and USD currencies**  <br>
`getTimeSeries ECB EXR/A.USD+GBP.EUR.SP00.A "" "" 1`

**same as above, get metadata only and clear the current dataset**  <br>
`getTimeSeries ECB EXR/A.USD+GBP.EUR.SP00.A "" "" 2 1`