* Contact: [Devon Tucker](https://github.com/dvntucker)
* Discussion: <http://osgeo-org.1560.x6.nabble.com/Proposal-Refactor-ImageMosaic-index-management-td5271633.html>
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5392>
* TLDR: Refactor ImageMosaic catalog management for improved extensibility
* Branch: <https://github.com/dvntucker/geotools/tree/im_api_refactor>
* See also the [original proposal](https://github.com/geotools/geotools/wiki/Refactor-ImageMosaic-for-extensibility), which had a much larger scope

## Description ##

The proposal expands on gt-mosaic's current abilities for customizing index and catalog management. Some of the use cases for this proposal:

* Allow future implementations to subvert the ColorModel and heterogenous CRS limitations.
* Pre-process coverage footprints before being added to the mosaic index

## Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected
* [ ] Deferred

Voting:

* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Justin Deoliveira
* Jody Garnett
* Simone Giannecchini

## Tasks

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is needed. Proposals that lack resources to be successful are unlikely to be approved._

1. DT: Introduce refactoring on feature branch
   
   * JG: Initial review
   * :warning: Final review and merge (subject to this proposal being accepted)

2. DT: Update documentation as necessary

   * ⚠️ Review and merge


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