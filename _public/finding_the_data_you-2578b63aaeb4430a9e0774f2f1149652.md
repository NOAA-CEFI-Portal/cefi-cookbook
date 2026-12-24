(sec:dataaccess:findingdata)=
Interactive data availability matrix
===
The CEFI data collection is complex and contains multiple regions, grids, experiments, time frequencies, and variables, as described in the Dataset Overview.  The [interactive availability matrix](https://viz.pmel.noaa.gov/cefi) allows users to quickly sort through this collection.

%This tutorial will help you find which data parameters are available at which time frequencies and for which experiment types. If you need some background, you can read up on the details of the project at the [CEFI Portal](https://psl.noaa.gov/cefi_portal/#faq) or in the model [documentation section](../../model_doc/regional_mom6_faq.md).

%TODO-KK: Clicking the link for the PMEL-hosted data viewer doesn't work 
%for me, just leads to the https://data.pmel.noaa.gov/viz/ landing page... 
%but if I copy and paste the link into a new tab, it's fine.  Is this just
%a me problem?  A non-PMEL-user problem?  Something else? -->
%
% The redirect is before the app was published. You may need to force the page to load with the cache off to keep the browser from holding onto the cached redirect.

Beginning at the top of the colored columns in the [interactive availability matrix](https://viz.pmel.noaa.gov/cefi) you can see all of the regional models available in the catalog (nep10k = Northeast Pacific, nwa12 = Northwest Atlantic, hic6k = Hawaiian Islands). Below that are the experiments available for each region, and below that are the time frequencies available for each experiment, and finally whether they are available in the original native and/or as a rectilinear regrid.

```{image} ../../../images/data_availability_opening_page.png
:alt: Searching for Data Availability in the NWA region
:target: https://viz.pmel.noaa.gov/cefi
:width: 80%
```

[![Searching for Data Availability in the NWA region](../../../images/data_availability_opening_page.png)](https://viz.pmel.noaa.gov/cefi)

Reading across the columns for a particular variable you can immediately see if it is available by the green colored cell and the "Y". The "Y" is a link to the data available for that variable, time frequency, and experiment type on earthmover.io.

You can filter and sort the information in the matrix using the UI elements shown in this image

[ ![Sorting and filtering](../../../images/data_availability_filter_sort.png)](https://viz.pmel.noaa.gov/cefi)
