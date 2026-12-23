(sec:dataset:experiments)=
#  Experiment types

Regional model configurations can be used to run a wide variety of different types of simulations.  This is accomplished by using different datasets as the input forcing for the models.  

A regional ocean model always requires external input to prescribe what is happening at the surface and lateral boundaries. That input usually comes from the output of a larger- and coarser-scale global model or a reanalysis that combines a model with observations.  These boundary conditions play a strong driving role in any simulation, and a regional model will inherit some of both the skill and biases of its parent model/reanalysis.  

A regional model is more than just a high-resolution filter for the parent model, though; it can resolve dynamics not possible at a coarser scale, and also can add new processes not present in the parent (for example, extra biological complexity).  This can alleviate biases from the parent model.  But at the same time, some biases can be amplified in the regional model output.  The resulting features in a regional model will always be a combination of the parent model’s dynamics and its own internal dynamics.

The CEFI model configurations have been (or will be) used to run simulations across different time scales, including hindcasts, forecasts, and long-term outlooks.  Here, we describe each of these.

### Hindcasts

Hindcast simulations are intended to represent historical periods with as much accuracy as possible, and with direct year-to-year correspondence to real-world events.  They are primarily forced by reanalyses or other observation-based datasets. 

Hindcasts can be used to measure the skill of the model compared to observations.  They also play many roles in research and ecosystem management: to fill in spatiotemporal gaps in observations, to provide a physical basis to drive fisheries and other ecosystem models, to initialize forecasts, and many more.  

Note that the CEFI hindcast simulations do not themselves assimilate observations; they are simply forced by a data-assimilative parent model.

More info:

- {cite:t}`ross_high-resolution_2023`: NWA12 domain configuration and hindcast simulation documentation paper 
- {cite:t}`drenkard_regional_2025`: NEP10k domain configuration and hindcast simulation documentation paper
%<!-- Negrete Gacia et al. (https://doi.org/10.5194/egusphere-2026-1877): HIC6k, in discussions -->

### Forecasts

Forecast simulations simulate future periods.  The CEFI project includes both seasonal and decadal forecasts, with a few associated simulation types each.

#### Seasonal forecasts

CEFI seasonal forecasts predict conditions 0-12 months into the future.  They are released 4 times per year (initialized on January 1, April 1, July 1, and October 1 of each year).  

The CEFI seasonal forecasts are driven by GFDL's SPEAR (**S**eamless System for **P**rediction and **EA**rth System **R**esearch) model, a global configuration of the MOM6 ocean model, LM4 land model, and SIS2 sea ice model designed with seasonal to decadal time scales in mind.  CEFI seasonal forecast forcings use the SPEAR_MED configuration, which has 0.5-deg atmospheric resolution and 1-deg ocean resolution. 

While initial conditions strive to match real-world conditions at the forecast starting time, the remainder of the simulation is free-running.

Due to the chaotic nature of the Earth system, very small differences in conditions at one time can lead to large differences in future values.  The SPEAR simulations account for this by running multiple forecast simulations with slight differences in their initial conditions, producing an ensemble of forecasts that can be used to quantify the uncertainty of predictions. The CEFI regional seasonal forecasts downscale 10 of these ensemble members for each seasonal forecast initialization date.

#### Seasonal retrospective forecasts (reforecasts)

Retropective forecasts are simply forecasts initialized at a past date.  They use the same model framework and SPEAR-based forcing as the seasonal forecasts.  

Retrospective forecasts are primarily used to skill test a forecast model.  By comparing the suite of reforecasts to observations (or to a hindcast), one can quantify the model's ability to forecast features of interest.

More info:

- {cite:t}`Ross2024-pf`: NWA12 seasonal forecast skill assessment
%<!-- Jacox et al. (https://doi.org/10.5194/egusphere-2026-5844): NEP10k, in discussions -->

#### Seasonal forecast initializations (partial year hindcast)

The CEFI seasonal forecasts are initialized from a hindcast simulation, rather than directly from observations.  This allows the starting conditions to be as close to real-world as possible while avoiding spinup artifacts that would arise from starting from a reanalysis product directly.

The CEFI hindcast simulations are updated once per year, while forecasts are produced four times per year.  The seasonal forecast initializations extend the hindcasts from the end of the last annual hindcast release to the starting date of the forecast.  While very similar in their configurations to the hindcasts themselves, these updates differ from the yearly hindcasts in that they 1) require the use of some interim data products (e.g., the GLOAF Analysis and Forecast product replaces the GLORYS Reanalysis product for later-season ocean boundary conditions) and 2) they apply gentle nudging towards the renanalysis-based ocean conditions used to initialize the SPEAR model itself.

In addition to their use as forecast initialization, data from these simulations may be used to get more recent estimates of ocean and biogeochemical conditions.  However, users should keep in mind the interim nature of the forcing used for these simulations, and it is recommended that they replace use of these partial-year hindcasts with their full-year hindcast counterparts as soon as those become available.

### Decadal forecasts

CEFI decadal forecasts predict conditions 0-10 years into the future.  They are released once per year.

Like the seasonal forecasts, the CEFI decadal forecast input forcing comes from the SPEAR model, but using the slightly lower-atmospheric-resolution SPEAR_LO configuration that is optimized for longer simulations.  

Like the seasonal forecasts, each decadal forecast includes a 10-member ensemble to account for uncertainty.

More info:

- {cite:t}`Koul2024-ko`: NWA decadal forecast paper

#### Decadal forecast initializations

The CEFI decadal forecasts are initialized from a downscaled version of the SPEAR_LO historical climate simulations.  These simulations run the SPEAR_LO configuration with light restoring to observations.  This initialization techniqe allows the model forecasts to gain "memory" of real-world phenomena (like the specific timing of El Nino events and heat waves) that contribute to skillful prediction while still maintaining it's own internally-derived dynamics.

In addition to serving as an initialization dataset for decadal forecast, these decadal forecast initialization simulations can supplement the hindcast simulations.  While the input forcing is not as tightly tied to observations as the reanalysis-forced hindcasts, the simulations cover a longer period (1965--2022) and can sometimes suffice as a hindcast extension when simulation data from earlier years are needed.

### Multi-decadal outlooks
%<!-- Can we go back to calling these projections? -->

Multi-decadal outlooks focus on predicting the change in the Earth system over multidecadal to century time scales.  On these time scales, the conditions at the start of the simulation are much less important than in short-term forecasts.  Instead, changes in long-term drivers, especially the concentrations of CO2 and other greenhouse gasses in the atmosphere, control the outcomes.  

The CEFI multi-decadal outlooks are driven by selected simulations from the 6th Coupled Model Intercomparison Project (CMIP6).

#### Historical

The CMIP6 historical simulations cover the period of 1850--2014, and are forced by historical emissions and radiative forcing.  Apart from these upper atmosphere forcings, the models are free running and not influenced by observations.  This means that the models in the suite should skillfully reproduce mean conditions and the frequency of events like climate oscillations (ENSO, PDO) and extremes (heat waves, storms, etc), but there is not a 1:1 correspondance with real world events.

The CEFI simulations downscale the latter portion (1950--2014) of the historical runs from five parent models: GFDL-ESM4, IPSL-CM6A, UKESM1, CMCC-ESM2, and CNRM-ESM2-1.  These models include the necessary physical and biogeochemical forcing/initial variables required by the CEFI regional model configurations and sample the span of climate sensitivities within the larger suite of models.

The historical simulations are used to initialize the various SSPs and to provide a baseline against which future change is measured.  They can also be used to assess bias relative to hindcasts or to observations.

#### SSPs

The Shared Socioeconomic Pathways (SSPs) in CMIP6 reflect potential storylines for how the earth might change under different assumptions of population growth, development, and mitgation strategies.  These simulations run from 2015--2100.

For each of parent model, the CEFI suite downscales four different SSPs: SSP1-2.6, SSP2-4.5, SSP3-7.0, and SSP5-8.5.

More info:


```{bibliography}
```
