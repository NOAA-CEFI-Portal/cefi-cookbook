(sec:dataset:regions)=
## Regions

The CEFI project includes regional MOM6 configurations for five different domains:

```{figure} ../../images/cefi_grids_cookbook.png
---
name: fig-cefigrids
---
CEFI regional MOM6 configurations and grid bathymetry
```

<!-- ![The CEFI regional grids](../../environment.ymlimages/cefi_grids_cookbook.png){#fig-cefigrids} -->


These five regions cover the entirety of the US's federally-managed oceans, plus the Great Lakes.  

- Northwest Atlantic (NWA): New England, Mid-Atlantic, South Atlantic, Caribbean, and Gulf
- Northeast Pacific (NEP): Alaska (Bering Sea, Aleutian Islands, and Gulf of Alaska), Washington, Oregon, and California
- Pan-Arctic: Alaska (Chukchi Sea, Beaufort Sea)
- Hawaiian Island Chain (HIC): Western Pacific
- Great Lakes

In publications, the CEFI Regional model configurations are typically named using the regional acronym and nominal spatial resolution, along with the model subcomponents used for a particular experiment.  For example, MOM6-COBALT-NEP10k v1.0 was used for the northeast Pacific hindcasts, indicates this model included the ocean (MOM6) and biogeochemical (COBALT) components[^nepnote] in the northeast Pacific (NEP) at 10-km spatial resolution.

[^nepnote]: This configuration also included the SIS2 sea ice module... but sea ice gets left out of the naming scheme more often than not.

For brevity, the CEFI dataset names forego the model component parts, but we try to maintain consistency in regional monikers with the primary literature where these simulations are published.

```{note}
The spatial resolution parts of the names use a mix of naming conventions, e.g., NEP10K and HIC6K have approximately 10-km and 6-km grid cell resolution, respectively, while NWA12 uses 1/12 degree grid cell resolution.  That just reflects different author preferences during the early devleopment of each domain.
```


