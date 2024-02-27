**MatSDMX** is the SDMX Connector for MATLAB. 

All the instructions that follow refer to linux, but they can be easily adapted to Windows installations.

***

## How to build it
The only part of the connector that needs to be built is the Java library. Instructions can be found [in the java section](https://github.com/amattioc/SDMX/wiki/SDMX-Connector-library-for-JAVA#how-to-build-it)

> NOTE: building the java library is not strictly necessary. A jar file, ready to be used, can be found in the release **lib** subdirectory

***

## How to install it

If you use MATLAB 2015A or higher, you can install it as a **custom toolbox**. For earlier versions you'll have to follow the manual installation steps.

### Custom Toolbox Installation (only for MATLAB)

1. Download the latest stable release of the toolbox (file name: **MatSDMX.mltbx**) from the **downloads section** of the [releases](https://github.com/amattioc/SDMX/releases). Alternatively you can download it from [MatlabCentral](https://it.mathworks.com/matlabcentral/fileexchange/156447-sdmx)

2. From the MATLAB file explorer, double click the toolbox file

3. Click install in the installation dialog.

More information about custom toolboxes can be found in the [MATLAB help pages](http://it.mathworks.com/help/matlab/matlab_prog/create-and-share-custom-matlab-toolboxes.html)

### Manual Installation (MATLAB)

1. Download the latest stable release of the tar.gz package (file name: **matlabsdmx.tar.gz**) from the **downloads section** of the [releases](https://github.com/amattioc/SDMX/releases). 

2. Unzip/untar the bundle.

3. Add the folder that you just unzipped to the **MATLAB search path**. This task can be accomplished in different ways. You can refer to the [MATLAB online help](http://it.mathworks.com/help/matlab/matlab_env/add-folders-to-search-path-upon-startup-on-unix-or-macintosh.html) for the most suitable one.

___

If necessary, override the default configuration by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). **This is particularly necessary if you want to run the connector in an environment that connects to the internet by means of a [proxy](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

***

## How to use it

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