(sec:dataset:intro)=
## Introduction

The CEFI dataset is a collection of regional MOM6 ocean simulation output that spans a variety of regional domains, experiment types, focus areas, and spatiotemporal scales.  In this Dataset Overview section, we provide some high-level context for the dataset to help users better explore, sift through, and understand the data available.  We hope this will serve as a quick introduction for users new to working with this type of ocean model output, and also as a place to highlight and aggregate key information about each dataset.

### A very brief intro to MOM6

[The Modular Ocean Model, version 6 (MOM6)](https://www.gfdl.noaa.gov/mom-ocean-model/) is the ocean component of the NOAA Geophysical Fluid Dynamics Laboratory (GFDL)’s earth system model (ESM4). This model has been developed over several decades and is one of the world’s premier ESMs. The MOM6 ocean model simulates physical ocean dynamics like ocean currents, temperature, and salinity, and can be coupled to a sea ice model (SIS2) that simulates formation and melting of sea ice and an ocean biogeochemical model (COBALT) that simulates nutrient cycling and lower trophic level dynamics.

MOM6 is widely used today in both global and regional configurations by major earth system modeling centers around the world.  For more information about the model and its many current uses, and to access its public development tools, please visit the [MOM6 Documentation](https://mom-ocean.github.io).

### The CEFI MOM6 simulations

For the CEFI program, MOM6 is used in a regional configuration, usually coupled to the SIS2 sea ice model and COBALT biogeochemical model.  While the global version of MOM6 has existed for many decades, the regional version has been developed much more recently. Simulating open lateral boundaries is a complex task, and it took time to add these capabilities in a manner compatible with the global MOM6 configuration.  A description of how these boundary conditions are implemented can be found in the [documentation paper](https://gmd.copernicus.org/articles/16/6943/2023/) for the northwest Atlantic implementation. Both the global and regional implementations use the same underlying code base.

The CEFI model configurations cover US coastal regions, with simulations designed to estimate conditions from the late 20th century through the present, produce regularly-updated seasonal and decadal forecasts, and project potential long-term change over the coming century.  The following sections will provide more information about these simulations.