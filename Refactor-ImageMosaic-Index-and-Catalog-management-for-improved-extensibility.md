* Contact: [Devon Tucker](https://github.com/dvntucker)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5392>
* TLDR: Refactor ImageMosaic catalog management for improved extensibility
* Branch: <https://github.com/dvntucker/geotools/tree/im_api_refactor>
* See also the [original proposal](https://github.com/geotools/geotools/wiki/Refactor-ImageMosaic-for-extensibility), which had a much larger scope

## Description ##

The proposal expands on gt-mosaic's current abilities for customizing index and catalog management. Some of the use cases for this proposal:

* Allow future implementations to subvert the ColorModel and heterogenous CRS limitations.
* Pre-process coverage footprints before being added to the mosaic index

## Extract CatalogManager into an interface ##

`CatalogManager` is currently responsible for managing a number of aspects of the GranuleCatalog, including creating the index schema, creating the index, updating the catalog with new coverages, etc. In order to allow some extensibility in these operations an interface will be extracted from CatalogManager (and the current implementation will become the default.

## Delegate coverage acceptance to CatalogManager ##

Currently coverages that don't meet certain requirements aren't added to the ImageMosaic catalog (incompatible band models, incompatible CRS). This proposal moves these checks from `ImageMosaicConfigHandler` to `CatalogManager` where they can be overridden by future implementations.

* Before: ImageMosaicConfigHandler can reject rasters from the mosaic for a number of reasons (eg. incompatible color model, different CRSs).

  ```Java
    ImageMosaicConfigHandler {
      void updateConfiguration() {
        ...
        ///just an example of current code
        if (Utils.checkColorModels(colorModel, palette, actualCM)) {
          eventHandler.fireFileEvent(Level.INFO, fileBeingProcessed, false, "Skipping image "
                  + fileBeingProcessed + " because color models do not match.",
                  (((fileIndex + 1) * 99.0) / numFiles));
          return;
        }
      }
    }
  ```

* After: Whether a raster should be included or excluded from a mosaic is delegated to the CatalogManager

  ```Java
    public interface CatalogManager {
      public boolean accepts(GridCoverage2DReader coverage, File fileBeingProcessed, MosaicConfigurationBean config, RasterManager rasterManager);
    }
    
    ImageMosaicConfigHandler {
      private CatalogManager catalogManager;
      void updateConfiguration() {
        ...
        //delegate acceptance/rejection
        if (catalogManager.accepts(coverage, fileBeingProcessed, config)) {
          return null;
        }
      }
    }
  ```

## Pre-Process Granule Footprints in a Separate Method ##

CatalogManager will be updated to have a method to pre-process the footprints of granules when they're being added to the catalog.

* Before: Granule footprint is added to the index as is:

    ```Java
    CatalogManager {
        updateCatalog(...) {
            ...lots of code elided
            //we set the geom attribute for the incoming granule
            feature.setAttribute(indexSchema.getGeometryDescriptor().getLocalName(), coverageReader.getOriginalEnvelope());
        }
    }
   ```

* After: Granule footprint is pre-processed by a method:

    ```Java
    CatalogManager {
        updateCatalog(...) {
            ...lots of code elided
            //we set the geom attribute for the incoming granule
            feature.setAttribute(indexSchema.getGeometryDescriptor().getLocalName(),
                this.processGranuleEnvelope(
                      coverageReader.getOriginalEnvelope(),
                      geometryDescriptor,
                      mosaicConfiguration,
                      inputReader);
        }

        protected Geometry processGranuleEnvelope(Envelope coverageEnvelope, GeometryDescriptor propName,
            MosaicConfigurationBean mosaicConfig, GridCoverage2DReader inputReader);
    }
   ```