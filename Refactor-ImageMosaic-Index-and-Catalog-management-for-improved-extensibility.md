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


## Remove CatalogManager ##

`CatalogManager` is not a useful class with a singular purpose. Much of its functionality is in static utility methods. 

## Delegate coverage acceptance to a new GranuleAcceptor API ##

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

* After: Whether a raster should be included or excluded from a mosaic is delegated to a new interface named GranuleAcceptor. ImageMosaicWalker uses this class to determine whether the granule it's handling should be added to the mosaic.

![Granule acceptor class diagram](http://i.imgur.com/mnIvNoi.png)

## Use PropertiesCollectors to set granule bounding box  ##

Use the existing PropertiesCollector interface to set the index feature geometry for each granule (eg. the bounding box of incoming granules) 
rather than handling it separately. This will allow future implementations to pre-process the granule envelope without the need for an additional
interface.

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

* After: PropertiesCollector is used to process granule envelope.

## Refactor PropertiesCollector for improved type safety ##

With the additional responsibility of PropertiesCollectors, the interface should be re-arranged slightly for improved type safety.
Currently there are a number of `collect` methods, with no guarantees that they are called in any order. This should be consolidated to 
one method.

* Before: PropertiesCollector has a number of methods with no guarantees about how they're called 

  ```Java
  public abstract class PropertiesCollector  {

  	public PropertiesCollector collect(final File  file){
  		return this;
  	}
  	
  	public PropertiesCollector collect(final ImageReader  imageReader){
  		return this;
  	}
  	
  	public PropertiesCollector collect(final GridCoverage2DReader  gridCoverageReader){
  		return this;
  	}		
  	
  	abstract public void setProperties(final SimpleFeature feature);
  	
  	abstract public void setProperties(final Map<String,Object> map);

  }
  ```
  
Clients are calling these methods however they like:

    ```Java
    pc.collect(fileBeingProcessed).collect(inputReader)
            .setProperties(feature);
    pc.reset();
    ```
    
* After: Consolidated to one collect method:

    ```Java
    public abstract class PropertiesCollector  {
    
      public PropertiesCollector collect(
        File  file, 
        ImageReader reader, 
        GridCoverage2DReader coverageReader
        SimpleFeature feature,
        Map<String, Object> propertyMap);
      }
    }
    ```


