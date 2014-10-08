**MatSDMX** is the MATLAB Connector for SDMX. 

All the instructions that follow refer to linux, but they can easily be adapted to windows installations.

***

### How to build it
The only part of the connector that needs to be built is the JAVA library. Instructions can be found [here](https://github.com/amattioc/SDMX/wiki/Java-SDMX-Connector-library)

***

### How to install it

1. Add the m-files to the **MATLAB search  path**. This task can be accomplished in different ways. You can refer to the MATLAB documentation for the most suitable way: http://www.mathworks.it/it/help/matlab/matlab_env/add-folders-to-search-path-upon-startup-on-unix-or-macintosh.html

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