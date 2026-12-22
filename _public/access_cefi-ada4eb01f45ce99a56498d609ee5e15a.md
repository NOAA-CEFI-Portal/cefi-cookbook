Where is the CEFI Data?
===

## The NOAA-CEFI `earthmover.io` catalog for data access

<!-- TODO-KK: test link to NOAA-CEFI landing page specifically one datasets are public -->

The primary access point for the CEFI data catalog is the [earthmover.io marketplace](https://app.earthmover.io/marketplace/providers/noaa-cefi).  This platform provides a fast, streamlined interface to the many different datasets in the CEFI collection.

The majority of Earthmover-hosted CEFI datasets are public, and you will not need an Earthmover account to access them.  However, you may want to set up an account in order to take advantage of certain features, such as subscribing to often-used datasets.  A small subset of pre-release CEFI data will be stored in private datasets; users *will* need an Earthmover account to be granted access to these.  NOAA users can use their NOAA credentials to create an Earthmover account.

<!-- TODO-KK: What will be the process to request access to private datasets?  
Will they be listed anywhere?  Or do you just have to know about them and request access through networking? -->

See {ref}`the finding data section <sec:dataaccess:findingdata>`
to explore the data available through CEFI, and the {ref}`OPeNDAP <sec:dataaacess:web-opendap>` and {ref}`ArrayLake <sec:dataaacess:arraylake>` sections for 
guides on accessing 
the data directly from your code. There are example notebooks for accessing the [regridded](access_cefi/python_get_cefi.ipynb) and 
[native grid](access_cefi/python_get_cefi_continued.ipynb) data.


## Legacy data access

In November 2026, the NOAA/NEAP CEFI project transitioned to `earthmover.io` as the primary data access method for all users.  We strongly encourage you to use the 
`earthmover.io` catalog, but we maintain some legacy options as well.

### Cloud access via AWS and GCS

The CEFI dataset is mirrored across two cloud platforms as part of the National Ocean Data Dissemination (NODD) program.  You can explore this data through the [AWS S3 Explorer](https://noaa-oar-cefi-regional-mom6-nwa-pds.s3.amazonaws.com/index.html) interface or Google Cloud Storage [cloud console](https://console.cloud.google.com/storage/browser/noaa-oar-cefi-regional-mom6-nwa) interface.

We note that these cloud-hosted datasets are the same ones accessed via the Earthmover interface, and this dataset will continue to be updated and added to as the CEFI program expands.  The earthmover.io-based access services (ArrayLake and OPeNDAP) are generally faster, more streamlined, and more intuitive to use than direct S3 access and manipulation.  However, any workflows based on direct S3 access should continue to work in the future.  The cloud datasets follow the legacy folder and file name structure as decribed in {ref}`sec:dataset:filefolder`.

<!-- TODO-KK: link to Chia-Wei's old S3 example? -->

### The CEFI Data Portal THREDDS catalog

The previous version of the CEFI Data Portal included web-based [Data Access tools](https://psl.noaa.gov/cefi_portal/#data_access) alongside [THREDDS Data Server (TDS) catalog access](https://psl.noaa.gov/thredds/catalog/Projects/CEFI/regional_mom6/catalog.html) to the CEFI dataset, hosted under the NOAA Physical Sciences Laboratory's website. The TDS catalog offered data access through a variety of protocols, including https download and OPeNDAP, while the website offered tools to filter through the dataset and generate code snippets to download code.

The PSL-hosted website is currently in a minimum maintenance phase and will be sunsetted in the near future.  We encourage users to migrate their existing workflows from this platform to the new earthmover.io option.
