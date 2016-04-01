* Contact: [Daniele](https://github.com/dromagnoli)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-5385>
* Pull Request: https://github.com/geotools/geotools/pull/1131
* TLDR: Refactor gt-moasic footprint generation to gt-coverage for reuse by other plugins

# Description

From email:

> Summarizing the pull request and the related code, is it mainly a "move" of several Footprint related helper classes
> and related logic from ImageMosaic plugin to gt-coverage library. That allows to have footprint management classes
> available as main dependency for other plugins such as the GDAL one as per GEOT-5385.
> 
> Long story short, it's mainly a package renames work plus a set of refinements to adopt these capabilities in GDAL
> based readers.
> 
> No gt-coverage interfaces have been changed. It shouldn't cause any regression or introduce new API-methods so the
> risk of integrating it in 15.x should be relative low.

References:

* OGC documents
* design docs
* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Replacing-Vecmath-td5185578.html)
* [GeoTools change proposal](http://docs.geotools.org/latest/developer/procedures/proposal.html)

# Status

Choose one of:

* [x] Under Discussion
* [x] In Progress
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

1. Refactor classes to gt-coverage, and document
2. Add footprint generation to gdal plugin, and add a code example to the documentation  :white_check_mark:

# API Change

The following new classes have been added to gt-moasic:

````
TBD
````

### Usage Examples 

```java

    //sample.ecw is a full world RGB dataset 
    //a sample.wkt sidecar footprint contains a geometry which covers Africa
    final File file = new File("/data/sample.ecw");
    final URL url = file.toURI().toURL();
    final BaseGDALGridCoverage2DReader reader = new ECWReader(url, null);

    // Setting the footprint behavior
    ParameterValue<String> footprint = AbstractGridFormat.FOOTPRINT_BEHAVIOR.createValue();
    footprint.setValue(FootprintBehavior.Transparent.toString());

    // Adding the footprint behavior parameter to apply transparency on footprint
    GridCoverage2D gc = (GridCoverage2D) reader.read(new GeneralParameterValue[] { jai, footprint });
    forceDataLoading(gc);

    // Set a coordinate in Greenland
    DirectPosition pointInGreenland = new DirectPosition2D(-43.3, 75.9);
    byte[] pixel = new byte[4];
    
    // Assert point in Greenland is masked out (Transparent)
    gc.evaluate(pointInGreenland, pixel);
    assertTrue((pixel[3] & 0xFF) == 0); // Alpha channel is zero = transparent

    // Set a coordinate in Africa
    DirectPosition pointInAfrica = new DirectPosition2D(20, 0);

    // Assert point in Africa isn't masked out
    gc.evaluate(pointInAfrica, pixel);
    assertTrue((pixel[3] & 0xFF) == 255); // Alpha channel is 255 = fully opaque
}
```