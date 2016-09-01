This page contains notes on implementing Java 8's [Streaming](https://docs.oracle.com/javase/8/docs/api/java/util/stream/package-summary.html) interfaces for FeatureSources in GeoTools.

== Motivation
The Streaming interfaces are both simple to use and -- when implemented correctly -- allow for better parallel collection processing and SQL-esque queries into them.

== Implementation Strategy
Parts FeatureSource/FeatureCollection interfaces already map in a straightforward manner to concepts in Streaming, take for example feature Filters and Streaming predicates:

http://docs.geotools.org/stable/javadocs/org/opengis/filter/Filter.html
https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html

As you can see, these are already very similar and Filter can very easily implement the Predicate interface. In this way `Stream.filter` can already be implemented in terms of  `FeatureSource.query`

=== Principle
In general I think there are two principles we'd like to keep in m
 