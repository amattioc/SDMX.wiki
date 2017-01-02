1. _[Creating data constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#creating-data-constraints)_ <br>
2. _[Special keys](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#special-keys)_ <br>
3. _[Adding time constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#adding-time-constraints)_ <br>
3. _[Useful Links](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#useful-links)_ <br>


## Creating data constraints
A data query is a sequence of tokens that uniquely identifies the resource in the SDMX provider. We'll refer to this sequence as the **SDMX identifier** of the resource. The identifier depends on the structure (DSD) of the dataflow that contains the resource.

Let's use the **EXR** dataflow from ECB as an example. The [DSD](http://sdw-wsrest.ecb.europa.eu/service/datastructure/ECB/ECB_EXR1) for this dataflow declares 5 dimensions:

1. FREQ
2. CURRENCY
3. CURRENCY_DENOM
4. EXR_TYPE
5. EXR_SUFFIX

This means that, in order to uniquely identify a resource in this dataflow, the identifier will have to contain the **name of the dataflow plus 5 tokens representing the dimensions** (you can think of the dataflow as a DB table whos primary key is made of 5 columns).

The tokens that have to be used to identify dimension values are the codes declared in the codelist associated to every single dimension. Take the **FREQ** dimension as an example: the codelist for it is the [CL_FREQ](http://sdw-wsrest.ecb.europa.eu/service/codelist/ECB/CL_FREQ/1.0).

So, if we want to retrieve a time series from the EXR dataflow, we'll have to build a resource identifier that is made of **6 tokens**: one representing the flow (always the first) and the others representing legal values for each dimension, **in the very same order as they are declared in the DSD of the flow**

An example is **EXR.A.USD.EUR.SP00.A**, that means:

* **EXR**: the flow
* **A**: code for _FREQ_ dimension
* **USD**: code for _CURRENCY_ dimension
* **EUR**: code for _CURRENCY_DENOM_ dimension
* **SP00**: code for _EXR_TYPE_ dimension
* **A**: code for _EXR_SUFFIX_ dimension

> NOTE: not every combination of legal dimension codes is actually associated to a resource. Some combinations, though valid, produce no results (or, in 2.1 providers, they return an HTTP 404 error code).

## Special keys
Two special keys are supported in data queries:

1. The wildcard '\*' (or empty character) means **all the available codes**
2. The '+' (or '|' character) means a logic **OR** and can be used to query multiple codes.

Examples of usage for this characters:

`EXR..USD.EUR.SP00.A` or `EXR.*.USD.EUR.SP00.A`
queries all available frequencies

`EXR.A+M.USD.EUR.SP00.A` or `EXR.A|M.USD.EUR.SP00.A`
queries Annual and Monthly frequencies

## Multiple requests
You can query multiple time series (also from different data flows) in a single request by means of the ';' separator. As an example the query

`EXR.A.USD.EUR.SP00.A;EXR.A.GBP.EUR.SP00.A;EXR.M.USD.EUR.SP00.A`

will return 3 time series.

This method is less efficient, as it performs multiple separate requests, but it has the advantage to respect the request order in the output.

## Adding time constraints
The time constraints can be added in various formats. Following you can check some of them.

`# select years`<br>
`getSDMX('ECB', 'EXR.D.USD.EUR.SP00.A', '2000', '2001')`<br>
`# select months`<br>
`getSDMX('ECB', 'EXR.D.USD.EUR.SP00.A', '2000-01', '2000-12')`<br>
`# select quarters`<br>
`getSDMX('ECB', 'EXR.D.USD.EUR.SP00.A', '2000-Q1', '2000-Q2')`<br>
`# select days`<br>
`getSDMX('ECB', 'EXR.D.USD.EUR.SP00.A', '2000-01-01', '2000-01-31')`

## Useful Links
* **sdmx-twg on github**<br>
https://github.com/sdmx-twg/sdmx-rest/wiki<br>
https://github.com/sdmx-twg/sdmx-rest/wiki/Data-queries<br>
https://github.com/sdmx-twg/sdmx-rest/wiki/Where-is-it-used<br>
* **EUROSTAT**<br>
http://ec.europa.eu/eurostat/web/sdmx-web-services/about-eurostat-data
* **ECB**<br>
http://sdw-wsrest.ecb.europa.eu/documentation/index.jsp
* **ISTAT**<br>
http://sdmx.istat.it/SDMXWS/rest/help<br>
Note that this endpoint needs registration for being accessed: <br>
http://sdmx.istat.it/registr_ut_sep/
* **INEGI**<br>
http://www.inegi.org.mx/inegi/contenidos/servicios/sdmx/
* **OECD**<br>
http://stats.oecd.org/Sdmxws/sdmx.asmx
* **IMF**<br>
http://sdmxws.imf.org/Gateway/Help.aspx
* **ABS**<br>
http://stat.abs.gov.au/sdmxws/sdmx.asmx
* **ILO**<br>
http://www.ilo.org/ilostat/content/conn/ILOSTATContentServer/path/Contribution%20Folders/statistics/web_pages/static_pages/technical_page/ilostat_appl/SDMX_User_Guide.pdf
* **INSEE**<br>
http://www.bdm.insee.fr/bdm2/statique?page=sdmx
* **UIS**<br>
https://apiportal.uis.unesco.org
* **WITS**<br>
http://wits.worldbank.org/witsapiintro.aspx?lang=en
