(sec:dataset:filefolder)=
## Dataset folder and file structure

All CEFI datasets are organized around the components described in the previous sections.  Depending on whether you're accessing it through Earthmover or the legacy sites, the exact details vary a bit.

### Earthmover structure

The Earthmover datasets are first subdivided at the Marketplace dataset level based on region and experiment type.  These follow the naming scheme:

`<region>-<experiment_type>`

Within each dataset, data variables are grouped into two levels based on the spatial and temporal grids:

`<spatial_grid/output_frequency>`

<!-- TODO-KK: How will we handle releases?  Tags?  Branches? -->

### Legacy structure

The original CEFI directory structure was organized hierarchically as follows:

`<region>/<subdomain>/<experiment_type>/<output_frequency>/<grid_type>/<release>/`

All folder name components use the "Legacy Long" options from the tables below.

Within each folder, files were named using similar components, but using the "Legacy Short" options, as follows:

Hindcasts:

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.YYYY0M-YYYY0M.nc`

Forecasts: 

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.<ens>.iYYYY0M`

Multi-decadal outlooks:

`<variable_name>.<region>.<subdomain>.<experiment_type>.<output_frequency>.<grid_type>.<release>.<scenario>.YYYY-YYYY`

<!-- TODO-KK: this projection naming scheme doesn't include parent model... update? -->

### Component options

#### Region

```{list-table} Regions: region
:header-rows: 1
:name: tab-regions

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `nwa12`
  - `northwest_atlantic`
  - `nwa`
* - `nep10k`
  - `northeast_pacific`
  - `nep`
* - `arc11k`
  - `arctic`
  - `arc`
* - `hic6k`
  - `pacific_islands`
  - `pci`
* -
  - `great_lakes`
  - `glk`
```

#### Experiment type (experiment_type)

```{list-table} Experiment types: experiment_type
:header-rows: 1
:name: tab-experiments

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `hindcast`
  - `hindcast`
  - `hcast`
* - `seasonal-forecast`
  - `seasonal_forecast`
  - `ss_fcast`
* -
  - `seasonal_forecast_initialization`  
  - `ss_fcast_init`  
* - `seasonal-reforecast`                              
  - `seasonal_reforecast`               
  - `ss_refcast`     
* -                                   
  - `decadal_forecast_initialization`   
  - `dc_fcast_init`  
* -                                   
  - `decadal_forecast`                  
  - `dc_fcast`       
* - `multi-decadal-outlook`                           
  - `multi_decadal_outlook`             
  - `multi_decade`   
```

#### Spatial grid type (grid_type)

```{list-table} Spatial grid: grid_type
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `native`
  - `raw`
  - `raw`
* - `regrid`
  - `regrid`
  - `regrid`
```

#### Temporal archiving grid (output_frequency)

```{list-table} Temporal archiving grid: output_frequency
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - `daily`
  - `daily`
  - `daily`
* - `monthly`
  - `monthly`
  - `monthly`
* - `yearly`
  - `yearly`
  - `yearly`
* - `static`
  - 
  - 
```

#### Subdomain

```{list-table} Subdomain: subdomain
:header-rows: 1
:name: tab-gridspace

* - Earthmover
  - Legacy Long
  - Legacy Short
* - 
  - `full_domain`
  - `full`
```

#### Release

Releases follow a calendar versioning scheme, with the format `rYYYYMMDD`, where the date corresponds to the date a a simulation was *uploaded* to the public portal.

```{note}
The release naming scheme is currently being revisited.
```

<!-- TODO-KK: describe release naming -->

#### Forecast ensemble indicator

<!-- TODO-KK: what does the enss portion of the file name indicate?-->

#### Run span or initialization date

In the legacy naming scheme, files include an indication of the time period they cover.

For hindcasts, the files include a simulation span following the format `YYYYMM-YYYYMM` indicating the starting and ending year/month of the simulation.

Multidecadal outlooks also indicate the starting and ending time, but only indicating the years: `YYYY-YYYY`.

Seasonal forecast simulations are labeled with their initialization year/month, `iYYYY`.  All seasonal forecasts extend 12 months so the end time is implied.

#### Parent model and climate forcing scenario

Multidecadal outlook simulations can be forced by a variety of CMIP6-derived parent models and shared socioeconomic pathways (SSPs).  In the legacy naming scheme, parent model is currently not noted, but the SSP is included in the name.