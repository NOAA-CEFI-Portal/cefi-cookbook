# Accessing datasets

The Earthmover interface offers a few different options to read and manipulate the CEFI data.  Here, we review the options that will likely apply to most CEFI end users.

(sec:dataaacess:web-opendap)=
### Option 1: Web catalog and OPeNDAP

**Advantages**: 
- Compatible with a wide variety of common analysis languages and tools (e.g., R, python, Matlab, ferret, nco, ncview, etc.)
- Low entry barrier: no extra software or utlity install needed, no Earthmover account needed

**Disadvantages**:
- May be less efficient than {ref}`sec:dataaacess:arraylake`
- More cumbersome when developing code that spans multiple datasets, releases, etc. (due to non-systematically-named links)

The first option for access uses the Earthmover web catalog to navigate a dataset, and the OPeNDAP protocol to read the data.

Catalog pages can be accessed from by browsing the [Earthmover Marketplace](https://app.earthmover.io/marketplace), the [CEFI Earthmover Marketplace home page](https://app.earthmover.io/marketplace/providers/noaa-cefi), or through the [interactive availability matrix](https://viz.pmel.noaa.gov/cefi).

From the Marketplace, you can choose the simulation of interest, then the spatial and temporal level of interest to arrive at a specific dataset page.  The interactive availability matrix will take you directly to this level.  Some datasets include only a few variables while others include hundreds!  This aggregation of variables is one of the primary advantages of the Earthmover platform, allowing users to access a large swath of data with only a few lines of code.

In the upper right hand corner of the page is an "Access Data" button.  

![Data access Menu](../../../images/access_data.png)

Clicking on the OPeNDAP will provide the specific OPeNDAP address associated with the dataset along with examples of how to use this with a variety of tools.  

![OPeNDAP code snippets](../../../images/opendap_snippets.png)

OPeNDAP addresses can be used by almost any tool designed to read netCDF files, using the same syntax one would use with a local file address.  Once you've copied the address for a dataset, you can begin using it alongside your coding language/analysis tool of choice.

%<!-- When follow one of the links you will land in the catalog for the regional model, experiment type, and grid that contains your selected variable, but you many not immediately see it because the catalog groups all the variables onto one page. That's actually good news, because when you follow the instructions for accessing the data you will have access to all the variables on that catalog page with only a few lines of code.  Use the menu in the upper right to choose how you want to access the data. For now, if you are an R user, pick the OPeNDAP option. -->

```{note}
The OPeNDAP service is set to scale to 0 when not in use. In other words, if no requests are made for a period of time, the service will shut down. The service will automatically restart when a request is made, but there may be a small delay while it starts up. Once it has restarted all subsequent requests will begin returning data almost immediately.
```

(sec:dataaacess:arraylake)=
### Option 2: arraylake and icechunk

**Advantages**
- Most performant option for reading large datasets quickly
- When paired with `xarray`, provides numerous tools to quickly and efficiently manipulate multidimensional model data

**Disadvantages**
- python-specific
- requires installation of the `arraylake` module

The second option for accessing the dataset is to use the python-based arraylake library.  This can be paired with either the `zarr` or `xarray` python libraries.  For most people, we recommend using [xarray](https://docs.xarray.dev/en/stable/user-guide/index.html) due to its  many [high level features for Earth science data analysis](https://docs.xarray.dev/en/stable/user-guide/computation.html).

Following the web catalog instructions from the previous section and choosing Python from the "Access Data" button will show you code snippets that will allow you to access the data using either zarr or xarray from a python script.

![Python code snippets](../../../images/python_snippet.png)

Note that the dataset name associated with the simulation region and experiment type indicates the specific data repository to access, while the spatial and temporal grid determine which group in that repository to access.  See {ref}`sec:dataset:filefolder` for more information on this naming scheme.  The systematic naming should aid in developing scripts that query data across different regions, experiments, and spatiotemporal configurations.

Each of the data sets that make up the CEFI model output collection is represented in the Earthmover catalog as an [Icechunk repository](https://icechunk.io/en/stable/). As such, advanced users can use the [Icechunk Python API](https://icechunk.io/en/stable/reference/) to scan the catalog with your own Python code. Once you discover a data set of interest with you code, you can read the data itself using xarray (or zarr). For example, this chunk of code runs through the entire data collection and finds all the data variables with 'temp' in their name or long_name attribute. It only takes a few seconds to run.


<!-- ## Python

Choosing the Python will show you code snippets that will allow you to access the data using either zarr or xarray. For most people, [xarray](https://docs.xarray.dev/en/stable/user-guide/index.html) is the best option. It has many [high level features for Earth science data analysis](https://docs.xarray.dev/en/stable/user-guide/computation.html).

![Python code snippets](../../../images/python_snippet.png) -->

<!-- 
%## OPeNDAP

Right now the best option for R access is OPeNDAP. Earthmover and the community are developing solutions for R access using the ArrayLake interface as is the standard for Python. Until those solutions are available, OPeNDAP is the best option. On the OPeNDAP data access page pay particular attention to the section showing how to read the data set in R.

![OPeNDAP code snippets](../../../images/opendap_snippets.png)

N.B. the OPeNDAP service is set to scale to 0 when not in use. In other words, if no requests are made for a period of time, the service will shut down. The service will automatically restart when a request is made, but there may be a small delay while it starts up. Once it has restarted all subsequent requests will begin returning data almost immediately. -->

<!-- ## Read the Earthmover Catalog with Python

Each of the data sets which make up the CEFI model output collection is represented in the Earthmover catalog as an [Icechunk repository](https://icechunk.io/en/stable/). As such, you can use the [Icechunk Python API](https://icechunk.io/en/stable/reference/) to scan the catalog with your own Python code. Once you discover a data set of interest with you code, you can read the data itself using xarray (or zarr). This chunk of code runs through the entire data collection and finds all the data variables with 'temp' in their name or long_name attribute. It only takes a few seconds to run. -->

```python
from arraylake import Client
import os
from dotenv import load_dotenv
import zarr
import xarray as xr

# Set the organization to search

org = "NOAA-CEFI"

# N.B. I am logging into the catalog while it is still private. When it is public, the login code 
# will look a bit different.
#
# Load environment variables from the .env file
load_dotenv()
ARRAYLAKE_TOKEN = os.getenv("ARRAYLAKE_TOKEN")
client = Client(token=ARRAYLAKE_TOKEN)


# Find all the repos that belong to NOAA-CEFI
repos = client.list_repos(org)

for repo in repos:

    print(f"\n📦 Processing Repository: {repo.name}")
    try:
        repo_obj = client.get_repo(f"{org}/{repo.name}")
        session = repo_obj.readonly_session(branch="main")
        root_group = zarr.open_group(session.store, mode="r")
        root_attrs = dict(root_group.attrs)

        # Discover all unique groups containing arrays
        groups_with_arrays = set()
        for path, member in root_group.members(max_depth=None):
            if isinstance(member, zarr.Array):
                parent_group = os.path.dirname(path)
                groups_with_arrays.add(parent_group)

        for group_path in sorted(groups_with_arrays):
            print(f"   📂 Processing group: {group_path}")
            group_arg = group_path if group_path else None
            try:
                ds = xr.open_zarr(session.store, group=group_arg)
                for var in ds.data_vars:
                    long_name = None
                    if 'long_name' in ds[var].attrs:
                        long_name = ds[var].attrs['long_name']
                    if 'temp' in var.lower():
                        print(f"        🎉 Found a variable called {var}{f' with long_name = {long_name}' if long_name else ''}.")
                    else:
                        if long_name and 'temp' in ds[var].attrs['long_name'].lower():
                            print(f"        🎉 Found a variable called {var} with long_name = {long_name}")
            except Exception as e:
                print(f'        ❌ Failed to open {group_arg} because of {e}')
    except Exception as e:
        print(f'❌ Failed to read {repo.name} because of {e}')

```

