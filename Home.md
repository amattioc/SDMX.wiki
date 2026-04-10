## SDMX Connectors for Statistical Software

The SDMX Connectors project has been developed with the aim of covering the 'last mile' in SDMX implementations. 

In particular, the focus of the project is to provide the **end user** a set of plugins that can be easily installed in the most popular data analysis tools (e.g. R, MATLAB, STATA, Excel, etc.) allowing a **direct access** to SDMX data from the tool.
***

As you can see from the architectural overview diagram below, all the plugins share a **common Java library**. The Java core contains most of the code, while the plugins are very simple façades that allow the seamless integration with the hosting tool.

<img width="832" height="578" alt="image" src="https://github.com/user-attachments/assets/a58c7128-adf5-4d64-9375-2f6ee1d555da" />


All the information for building, installing and using the SDMX Connectors can be found in the Wiki pages dedicated to the java core library or to the specific plugin.