### The CEFI Dataset components

The CEFI dataset is organized around a few different components.  

**Region/domain: Where?**

The model grid determines where the simulation is located in the world and the spatial resolution at which that region is resolved.  See {ref}`sec:dataset:regions` for more information about the primary CEFI regions.

**Experiment type: When and why?**

The experiment type encompasses the type of forcing datasets used to drive the model, generally determining whether the simulation is retrospective (hindcasts) or forward-looking (forecast and projections).  Different experiment types cover different time periods and are designed to explore different types of research and management questions.  See {ref}`sec:dataset:experiments` for more details on the experiment types available within the CEFI collections.

**Grid options: How was it saved?**

CEFI data is available on two different spatial grids (native and regridded) and a variety of temporal archiving grids. See {ref}`sec:dataset:grids` for more information about these grids.

**Variables: What?**

The MOM6-SIS2-COBALT model includes hundreds of different output diagnostic variables, ranging from common ocean and ecosystem properties like temperature, salinity, and phytoplankton biomass to obscure intermediate properties likely only examined by a handful of topic area experts.  But the diagnostic archiving scheme is very flexible, meaning that lead modelers can choose which of these to archive, and at what temporal resolution, for any given simulation.  

Some efforts have been made to standardize the output diagnostics across CEFI simulation types, but you may still find considerable variability in what is available across each.  We recommend using the [interactive availability matrix](https://viz.pmel.noaa.gov/cefi) to peruse which variables are available across simulations; see {ref}`sec:dataaccess:findingdata` for more details.

**Release: When was it updated?**

<!-- TODO-KK: come back to this once I've sorted out the releases -->

