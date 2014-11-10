1. _[Creating data constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#creating-data-constraints)_ <br>
2. _[Adding time constraints](https://github.com/amattioc/SDMX/wiki/SDMX-Data-Queries:-HowTo#adding-time-constraints)_ <br>

## Creating data constraints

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
