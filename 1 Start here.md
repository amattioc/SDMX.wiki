## SDMX Connectors for Scientific Software

The SDMX Connectors project has been developed with the aim of covering the 'last mile' in SDMX implementations. 

In particular, the focus of the this project is to provide the **end user** a set of plugins that can be easily installed in the most popular data analysis tools (e.g. R, MATLAB, SAS, Excel, etc.) allowing a **direct access** to SDMX data directly from the tool.

As you can see from the architectural overview diagram below, all the plugins share a **common Java library**. The Java core contains most of the code, while the plugins are very simple façades that allow the seamless integration with the hosting tool.

As of today, only the Connector for R has been published. The remaining connectors will follow.

***


![My image](https://github.com/amattioc/SDMX/blob/master/docs/resources/sdmx.png)

All the information for building, installing and using the SDMX Connectors can be found in the Wiki pages dedicated to the java core library or to the specific plugin.