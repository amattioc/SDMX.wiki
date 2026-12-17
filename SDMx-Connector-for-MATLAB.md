**MatSDMX** is the SDMx Connector for MATLAB. 

## Installation

The MatSDMX toolbox is available to MATLAB users through [MATLAB Central](https://www.mathworks.com/matlabcentral/fileexchange/156447-matsdmx), and it can be installed on both Desktop and Online MATLAB releases.

1. Open the Add-on manager in your MATLAB installation

1. Either search for MatSDMX, or scroll down to find the MatSDMX toolbox

1. Click the install button.

Alternatively, you can download the MatSDMX.mtlbx file from the [latest GitHub release](https://github.com/amattioc/SDMX/releases/latest).

NOTE: On MATLAB Online, the toolbox automatically downloads and installs a suitable JRE from the [Eclipse Adoptium project](https://adoptium.net/)
to your MATLAB Drive. Make sure that you have at least 50MB of free space available on it or the download may fail.

## Configuration

If you are on a desktop installation, make sure that you have a JRE 11 installed and configured. You may type `jenv().Version` at the 
MATLAB prompt to check that Java is installed and that its version is greater or equal to 11.

If you are on MATLAB Online, the toolbox will download and cache a suitable JRE from the [Eclipse Adoptium project](https://adoptium.net/)
into your MATLAB Drive, and then it will install and use it automatically. Make sure that the JRE was not loaded before using the 
connectors (i.e. in your startup file); you can use `jenv().Status == 'notloaded'` to make sure that toolbox is able to load the required JRE.

The default configuration can be overriden by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour).

This is particularly necessary if you want to run the connector in an environment that connects to the internet by means of a [HTTP proxy server](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).

## Usage

**Help pages** can be obtained in the usual way:

`doc MatSDMX`

Get the list of **available data providers**:

`getProviders`

Get the list of available data flows for data provider **ECB**:

`flows=getFlows('ECB')`

If we want to refine the search with a **search pattern**:

`exr=getFlows('ECB', '*Exchange*')`

Get the list of dimensions for data flow **EXR**:

`dims=getDimensions('ECB', 'EXR')`

As an alternative, we can explore all the metadata of interest with the graphical **SDMX helper**:

`sdmxHelp`

Finally, let's **get some data** (I guess this is what you really want...)

**single time series, freq=A, CURRENCY=USD**  <br>
`result = getTimeSeries('ECB', 'EXR/A.USD.EUR.SP00.A') `
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`result = getTimeSeries('ECB', 'EXR/A..EUR.SP00.A') ` 

**multiple time series, all currencies, freq = A or M (monthly)**  <br>
`result = getTimeSeries('ECB', 'EXR/M+A..EUR.SP00.A') ` 
<br>
> NOTE: data calls will return a **cell array** of **timeseries** classes.  The time series metadata is stored in the **UserData** slot

If you prefer to work with a MATLAB **table** you can use the **getTimeSeriesTable** function to get it. This is supported only in MATLAB 2013B and higher versions (when the tables were introduced).
<br><br>
`tstable = getTimeSeriesTable('ECB', 'EXR/M+A..EUR.SP00.A') ` 