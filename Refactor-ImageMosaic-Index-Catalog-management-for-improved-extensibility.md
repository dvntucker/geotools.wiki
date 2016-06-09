* Contact:[Devon Tucker](https://github.com/dvntucker)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5392>
* TLDR: Refactor ImageMosaic catalog management for improved extensibility
* Branch: <https://github.com/dvntucker/geotools/tree/im_api_refactor>
* See also

## Description ##

The proposal expands on gt-mosaic's current abilities for customizing index and catalog management. Some of the use cases for this proposal:

* Allow future implementations to subvert the ColorModel and heterogenous CRS limitations.
* Pre-process coverage footprints before being added to the mosaic index
* Read arbitrary attributes from the mosaic index for mosaic operation

## Extract CatalogManager into an interface ##

## Delegate coverage acceptance to CatalogManager ##

