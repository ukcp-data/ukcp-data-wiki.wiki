- [Processes](#Processes)
  * [Map Plots](#Map-Plots)
    + [RCP2.6](#RCP26)
    + [RCP8.5](#RCP85)
  * [Plume Plots](#Plume-Plots)
  * [Subset: Monthly, Seasonal and Annual](#Subset:-Monthly,-Seasonal-and-Annual)
    + [RCP2.6](#RCP26-1)
    + [RCP8.5](#RCP85-1)
  * [Subset: Daily](#Subset:-Daily)
    + [RCP2.6](#RCP26-2)
    + [RCP8.5](#RCP85-2)
- [The availability of the datasets for the GCM](#The-availability-of-the-datasets-for-the-GCM)
  * [RCP2.6](#RCP26-3)
    + [Daily Data for RCP2.6](#Daily-Data-for-RCP26)
    + [Monthly Data for RCP2.6](#Monthly-Data-for-RCP26)
  * [RCP8.5](#RCP85-3)

# Processes

## Map Plots

### RCP2.6

Selection is available for `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)` for all variables.

An additional option of `Subset: PPE-15, Hadley Centre Model (15 members) and selected CMIP 5 members` includes all of the `CMIP5` maps where the data is available for the entire time range.

Maps are not available for daily data.

### RCP8.5

Selection is available for `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)` for all variables. Additionally for the variables `tas` and `pr` the option `Full global set (28 members)` is also available.

This should be updated to mimic the RCP2.6 behaviour to allow plotting of more of the `CMIP5` data.

Maps are not available for daily data.

## Plume Plots

Currently plume plots are only available for `pr` and `tas`. 

This should be extended to all variables. However we could only guarantee that the `Hadley-15` members were displayed on the plot. The `CMIP5` members would only be included where they have a complete time range coverage.

Plots are not available for daily data.

## Subset: Monthly, Seasonal and Annual

### RCP2.6

Data download is available for all variables for the `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)`. The `CMIP5` members are available for download individually. Only `CMIP5` members with the full time range are available for download.

### RCP8.5

Data download is available for all variables for the `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)`. Additionally for the variables `tas` and `pr` the option `Full global set (28 members)` is also available.

This should be updated to mimic the RCP2.6 behaviour to allow for retrieval of more of the `CMPI5` data.

## Subset: Daily
### RCP2.6

Data download is available for all variables for the `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)`. The `CMIP5` members are available for download individually. Only `CMIP5` members with the full time range are available for download. The difference from the monthly subset is that only one grid cell can be selected instead of a bounding box.

### RCP8.5

Data download is available for all variables for the `Subset: regional 12km set only (12 members)` and `Subset: PPE-15, Hadley Centre Model only (15 members)`. Additionally for the variables `tas` and `pr` the option `Full global set (28 members)` is also available. The difference from the monthly subset is that only one grid cell can be selected instead of a bounding box.

This should be updated to mimic the RCP2.6 behaviour to allow for retrieval of more of the `CMPI5` data.

# The availability of the datasets for the GCM
## RCP2.6

### Daily Data for RCP2.6
			
| Model ID | Variables | Start year | End year |
|----------|-----------|------------|----------|
|1 – 15|clt, hurs, huss, pr, psl, rls, rss, sfcWind, tas, tasmax, tasmin, uas, vas|1899|2099|
|16|pr, tas|1899|2099|
|17|pr, tas|1899|2099|
|18|pr, psl, tas, tasmax, tasmin|1899|**2005**|
|19|clt, pr, tas, tasmax, tasmin|**clt, tasmax, tasmin 1979**, otherwise 1899|2099|
|20|pr, psl, tas, tasmax, tasmin|1899|**2005**|
|21|pr tas, tasmax, tasmin|1899|2099|
|22|pr, psl,  tas,  tasmax,  tasmin|1899|**2009**|
|23|huss, pr, sfcWind, tas, tasmax,  tasmin|1899|**2005**|
|24|pr, tas, tasmax, tasmin|1899|**tasmax, tasmin 2005**, otherwise 2099|
|25|clt, huss, pr, psl, tas, uas, vas|**clt, uas, vas 1950**, otherwise 1899|2099|
|26|pr, tas|1899|2099|
|27|pr, tasmax, tasmin|1899|2099|
|28|pr, tasmax, tasmin|1899|2099|

### Monthly Data for RCP2.6
	
| Model ID | Variables | Start year | End year |
|----------|-----------|------------|----------|
|1 – 15|clt, hurs, huss, pr, psl, rls, rss, sfcWind, tas, tasmax, tasmin, uas, vas|1899|2099|
|16|clt,  hurs,  huss, pr,  psl,  tas,  tasmax,  tasmin,  uas, vas|1899|2099|
|17|clt, hurs, huss, pr, psl, tas|1899|2099|
|18|pr, psl, tas, tasmax, tasmin|1899|**2005**|
|19|clt, hurs, huss, pr, psl, sfcWind, tas, tasmax, tasmin, uas, vas|**tasmax, tasmin 1979**, otherwise 1899|2099|
|20|pr, psl, tas, tasmax, tasmin|1899|**2005**|
|21|clt, hurs, huss, pr, psl, tas, tasmax, tasmin|1899|2099|
|22|pr, psl, tas,  tasmax,  tasmin|1899|**2009**|
|23|huss, pr, tas, tasmax, tasmin|1899|**2005**|
|24|clt, hurs, huss, pr, psl, sfcWind, tas, tasmax, tasmin, uas, vas|1899|**tasmax, tasmin 2005**, otherwise 2099|
|25|clt, hurs, huss, pr, psl, sfcWind, tas, uas, vas|1899|2099|
|26|clt, pr, psl, sfcWind, tas, uas, vas|1899|2099|
|27|clt, hurs, huss, pr, psl, sfcWind, tas, tasmax, tasmin|1899|2099|
|28|clt, hurs, huss, pr, psl, sfcWind, tas, tasmax, tasmin, uas, vas|1899|2099|

## RCP8.5

in progress