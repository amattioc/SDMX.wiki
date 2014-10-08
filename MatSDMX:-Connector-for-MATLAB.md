**MatSDMX** is the MATLAB Connector for SDMX. 

All the instructions that follow refer to linux, but they can easily be adapted to Windows installations.

***

### How to build it
The only part of the connector that needs to be built is the Java library. Instructions can be found [here](https://github.com/amattioc/SDMX/wiki/Java-SDMX-Connector-library#how-to-build-it)

***

### How to install it

1. Add the m-files to the **MATLAB search  path**. This task can be accomplished in different ways. You can refer to the [MATLAB online help](http://www.mathworks.it/it/help/matlab/matlab_env/add-folders-to-search-path-upon-startup-on-unix-or-macintosh.html#btpajlw) for the most suitable way.

2. Add the Java library to the MATLAB **static classpath**. The steps are described in the [MATLAB online help](http://www.mathworks.it/it/help/matlab/matlab_external/bringing-java-classes-and-methods-into-matlab-workspace.html#f111065)

> NOTE: Adding the Java library to the **dynamic classpath** can cause unexpected classloading problems.
***

### How to use it

As a preliminary step, **the package has to be loaded**:

`library(RJSDMX)`

**Help pages** can be obtained in the usual way:

`help(RJSDMX)`

Get the list of **available data providers**:

`getProviders()`

Get the list of available data flows for data provider **ECB**:

`getFlows('ECB')`

If we want to refine the search with a **search pattern**:

`getFlows('ECB', '*Exchange*')`

Get the list of dimensions for data flow **EXR**:

`getDimensions('ECB', 'EXR')`

As an alternative, we can explore all the metadata of interest with the graphical **SDMX helper**:

`sdmxHelp()`

Finally, let's **get some data** (I guess this is what you really want...)

**single time series, freq=A, CURRENCY=USD**  <br>
`tsList = getTimeSeries('ECB', 'EXR.A.USD.EUR.SP00.A') `
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`tsList = getTimeSeries('ECB', 'EXR.A.*.EUR.SP00.A') ` 

**multiple time series, all currencies, freq = A or M (monthly)**  <br>
`tsList = getTimeSeries('ECB', 'EXR.M+A.*.EUR.SP00.A') ` 

> NOTE about the package configuration:
>
> By default the package uses the configuration file (**configuration.properties**) that is stored in the package **inst** directory. If you want to  change the configuration you can modify this file. If you want to point to a different configuration file, refer to the main configuration page of this wiki.