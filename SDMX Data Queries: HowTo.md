1. _[Creating data constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#creating-data-constraints)_ <br>
2. _[Adding time constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#adding-time-constraints)_ <br>

## Creating data constraints
A data query is a sequence of tokens that uniquely identify the resource in the SDMX provider. We'll refer to this sequence as the **SDMX identifier** of the resource. The identifier depends on the structure (DSD) of the dataflow that contains the resource.

Let's use the **EXR** dataflow from ECB as an example. The [DSD](http://sdw-wsrest.ecb.europa.eu/service/datastructure/ECB/ECB_EXR1) for this dataflow declares 5 dimensions:

1. FREQ
2. CURRENCY
3. CURRENCY_DENOM
4. EXR_TYPE
5. EXR_SUFFIX

This means that, in order to uniquely identify a resource in this dataflow, the identifier will have to contain 5 tokens (you can think of this dataflow as a DB table whos primary key is made of 5 columns).

The tokens that have to be used are the ones that are declared in the codelist associated to every single dimension. Take the **FREQ** dimension as an example: the codelist for it is the [CL_FREQ](http://sdw-wsrest.ecb.europa.eu/service/codelist/ECB/CL_FREQ/1.0).


## Adding time constraints
The time constraints can be added in various formats. Following you can check some of them.

`# select years`<br>
`getSDMX('ECB', 'EXR..USD.EUR.SP00.A', '2000', '2001')`<br>
`# select months`<br>
`getSDMX('ECB', 'EXR..USD.EUR.SP00.A', '2000-01', '2000-12')`<br>
`# select quarters`<br>
`getSDMX('ECB', 'EXR..USD.EUR.SP00.A', '2000-Q1', '2000-Q2')`<br>
`# select days`<br>
`getSDMX('ECB', 'EXR..USD.EUR.SP00.A', '2000-01-01', '2000-01-31')`
