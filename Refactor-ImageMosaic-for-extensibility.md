* Contact: [NielsCharlier](https://github.com/NielsCharlier), [Devon Tucker](https://github.com/dvntucker)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5392>
* TLDR: Refactor ImageMosaic to make more extendible
* Branch: <https://github.com/geotools/geotools/tree/matrix>

# Description

The gt-mosaic plugin provides a lot of infrastructure to present the use of the JAI/JAI-EXT Moasic operation as an easy to use coverage format.

This proposal isolates and documents several gt-imagemosaic classes for reuse, allowing these classes to be used to make several coverage formats.

This refactoring introduces/documents new API Interfaces and Default implementations to configure additional ImageMosaicReader functionality:

* to allow customized index creation
* customize index attribute generation (used during index creation or when individual granules are added)
* different harvest strategy (example use for mask generation, navigating deep folder structures)
* to replace the default direct granule access with a renderable graph (for reprojection)

In addition to the above examples we hope these new interfaces can provide options for additional creativety.

The general goal is "separation of concerns" so we can easily choose which parts to reuse and which to reimplement when we want to make a new store.

We are unsure if this functionality should be:

* added to gt-coverage for reuse in a smaller gt-imagemosaic module, gt-imagepyramid and gt-dem
* added to gt-imagemosaic as formal public api for reuse by gt-imagepyramid and gt-dem

References:

* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/gt-coverage-refactorings-tt5259035.html)

# Status

Choose one of:

* [x] Under Discussion
* [ ] In Progress
* [ ] Completed
* [ ] Rejected,
* [ ] Deferred

Voting:

* Andrea Aime
* Ben Caradoc-Davies
* Christian Mueller
* Ian Turton
* Justin Deoliveira
* Jody Garnett
* Simone Giannecchini

# Tasks

_This section is used to make sure your proposal is complete (did you remember documentation?) and has enough paid or volunteer time lined up to be a success. Use initials to indicate volunteer, or :warning: where volunteer is neededs. Proposals that lack resources to be successful are unlikely to be approved._

1. Update implementation
2. Verify with test case
3. Remove deprecated code
4. Documentation changes
   * API change make a note [upgrading page](http://docs.geotools.org/latest/userguide/welcome/upgrade.html).
   * Update the user guide with code example

# API Change

The following interfaces and its default implementations will take take functionality that is currently inside ImageMosaicConfigHandler, CatalogManager, CatalogBuilderConfiguration, Indexer and even RasterLayerResponse (creation of SortBy) and ImageMosaicWalker (creation of the reader).  The idea is to completely encapsulate the current Indexer class (inside the default implementation of MosaicIndexConfiguration) so that an alternative way of creating the index schema and content can be provided through a different implementation of these interfaces.

```Java
/**
 * Configuration that tells us how to index a mosaic store.
 * Implementations are often responsible for a configuration file (for example xml or properties) on disk to which they record their settings.
 */
public interface MosaicIndexConfiguration {
      /**
       * Create a schema given a coverage name and CRS.
       */
      SimpleFeatureType createSchema(String name, CoordinateReferenceSystem crs);

      /**
       * Used to access custom attributes during index generation.
       */
      Collection<PropertiesCollector> getPropertiesCollectors();

      /** 
       * Create a reader from a granule.
       */
      GridCoverage2DReader getReader(SimpleFeature reader);

      /**
       * Return the order of the granules
       */
      SortBy[] getOrder(String name);

      /**
       * Access configuration parameter (see Prop).
       */
      String getParameter(Prop prop);
}

/**
 * Manages GranuleCatalogs. Create them and update them with new information.
 */
public interface GranuleCatalogManager {
      /**
       * Set the mosaic index configuration used for managing the index.
       */
      public void setMosaicIndexConfiguration(MosaicIndexConfiguration indexer);

      /**
       * Load or create a GranuleCatalog (use default datastore such as shapefile)
       *
       * @param coverageName the name of the coverage you want a granule catalog for
       * @param create if true create a new catalog, otherwise an existing one is loaded
       */
      GranuleCatalog loadGranuleCatalog(String coverageName, boolean create)

      /**
       * Load or create a GranuleCatalog from a datastore properties file
       * 
       * @param coverageName the name of the coverage you want a granule catalog for
       * @param properties the datastore properties file
       * @param create if true create a new catalog, otherwise an existing one is loaded
       * @param hints for datastore
       */
      GranuleCatalog loadGranuleCatalogFromDataStore(String coverageName, Properties properties, boolean create, Hints hints);

      /** 
       * Update the catalog with a new granule (and add to the index).
       *
       * @param store the granulestore this coverage is being added to
       * @param coverageName the name of the coverage the granule is added to
       * @param file the file of the new granule
       * @param reader the reader of the new granule
       * @param transaction a transaction (allows multiple updates to happen in a single transaction)
       */
      void updateCatalog(GranuleStore store, String coverageName, File file, GridCoverageReader reader, Transaction transaction);
}
```

The following interfaces and classes will take over functionality that is currently inside the ImageMosaicReader. We want to separate the harvesting process from the mosaic creation logic. Instead of passing on the ImageMosaicReader as 'parent' to several other classes (such as RasterManager), which is only done to retrieve data but thereby forcing the use of the ImageMosaicReader (and all its specifics about harvesting etc), we will instead pass on the ImageMosaic class, keeping the reader out of all other classes needed to produce the mosaic.

```Java
/**
 * Stores rastermanagers (includes GranuleStores)
 */
public class ImageMosaic {
    GranuleCatalogManager catalogManager;
    String defaultName = null;
    Map<String, RasterManager> rasterManagers = new ConcurrentHashMap<String, RasterManager>();

    /**
     *  Get the name of the default coverage
     */
    public String getDefaultCoverageName();

    /**
     * Get the rastermanager for a particular coverage
     *
     * @param name the name of the coverage
     */ 
    public RasterManager getRasterManager(String name);

    /**
     * Remove a particular coverage: remove the rastermanager and data on disk associated with this coverage
     *
     * @param name the name of the coverage to be removed
     * @param forcedelete delete any data (granules) left on disk for this coverage
     * @param checkForReferences check if any granule is referred by other coverages, and prevent their complete deletion
     */
    public void removeCoverage(String name, boolean forceDelete, boolean checkForReferences);

    /**
     * Add a new coverage and create a rasterManager for it
     * 
     * @param configuration configuration for this coverage
     * @param init if the Manager should be initialized.
     */
    public RasterManager addCoverage(final MosaicConfigurationBean configuration, final boolean init);


}

/**
 * Decides how to harvest a new file into the store
 */
public interface MosaicHarvester {
     /**
      * Harvest a source to a certain imagemosaic
      * 
      * @param mosaic the ImageMosaic
      * @param defaultCoverage name of the default coverage
      * @param source the source (a file, directory, ...)
      * @param hints
      */
     public void harvest(ImageMosaic mosaic, String defaultCoverage, Object source, Hints hints);
}

/**
 * Reader. Implements the proper interfaces and delegates different tasks to other classes
 */
public class ImageMosaicReader() extends AbstractGridCoverage2DReader implements StructuredGridCoverage2DReader {
     private MosaicHarvester harvester;
     private ImageMosaic mosaic;
     
     ...
}
```
