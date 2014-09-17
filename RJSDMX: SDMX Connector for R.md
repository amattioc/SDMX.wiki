**RJSDMX** is a standard [R](http://www.r-project.org/) package. 

All the instructions that follow refer to linux.

### How to build it
The package sources are in the [RJSDMX](https://github.com/amattioc/SDMX/tree/master/RJSDMX) subtree of the project

1. Copy the SDMX Java library in the **inst/java** directory of the RJSDMX source tree (for java build see [Java SDMX library](https://github.com/amattioc/SDMX/wiki/Java-SDMX-library))

2. Check the package: from the package sources parent directory type: <br>
**R CMD check RJSDMX**

3. Build the package: from the package sources parent directory type: <br>
**R CMD build RJSDMX**

In the current directory you'll find a standard R package named **RJSDMX_[version].tar.gz**. The package is ready to be installed.

### How to install it
Package installation in R is a simple and standard task and it can be done in several ways. For more information, from R type `help(INSTALL)` or `help("install.packages")`

### How to use it