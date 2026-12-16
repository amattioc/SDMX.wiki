**RJSDMX** is a standard [R](http://www.r-project.org/) package. 

## Installation

* **From [CRAN](http://cran.r-project.org/web/packages/RJSDMX/index.html)**: 

Package installation in R is a simple and standard task and it can be done in several ways. For more information, from R type `help(INSTALL)` or `help("install.packages")`

> NOTE:
>
>if the Multiarch (**i386**, **x64**) installation does not work on Windows 64bit, <br>
unset the **JAVA_HOME** environment variable before loading **rJava** or attempting to install
>
>`if (Sys.getenv("JAVA_HOME")!="") Sys.setenv(JAVA_HOME="")`
>

## Configuration

The default configuration can be overriden by means of a custom [configuration file](https://github.com/amattioc/SDMX/wiki/System-Configuration#configuration-file-behaviour). 

This is particularly necessary if you want to run the connector in an environment that connects to the internet by a [HTTP proxy server](https://github.com/amattioc/SDMX/wiki/System-Configuration#network-settings).**

## Usage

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

> On OsX, due to a limitation of the R and JAVA integration, the helper has to be created with an external JVM. The command is:
`sdmxHelp(internalJVM=F)`

Finally, let's **get some data** (I guess this is what you really want...)

**single time series, freq=A, CURRENCY=USD**  <br>
`tsList = getTimeSeries('ECB', 'EXR/A.USD.EUR.SP00.A') `
  
**multiple time series, FREQUENCY=A (annual), all currencies**  <br>
`tsList = getTimeSeries('ECB', 'EXR/A..EUR.SP00.A') ` 

**multiple time series, all currencies, freq = A or M (monthly)**  <br>
`tsList = getTimeSeries('ECB', 'EXR/M+A..EUR.SP00.A') ` 
<br><br>
If you prefer to work with data.frames, you can use the **getTimeSeriesTable** function:
<br><br>
`ddf = getTimeSeriesTable('ECB', 'EXR/M+A..EUR.SP00.A') ` 


The **Reference Manual** for the latest CRAN version can be found [HERE](http://cran.r-project.org/web/packages/RJSDMX/RJSDMX.pdf).