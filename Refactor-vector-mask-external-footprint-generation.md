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

The following new classes have been added to gt-moasic:

````
TBD
````