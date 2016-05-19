* Contact: [jdeolive](https://github.com/jdeolive)
* Tracker: <https://osgeo-org.atlassian.net/browse/GEOT-XXXX>
* TLDR: Updates to Copyright Header Policy
* Branch: n/a

# Description

Currently committers and contributors must update copyright headers for any changed file so that the second year in the date range is always the current year. This has a few drawbacks.

* It's tedious. Both for the developer making the change and the for the reviewer to constantly be reminding whomever is making the change.
* It's unnecessary. There has been no solid argument that this policy adds any sort of legal benefit. In fact in the email discussion referenced below there is a strong argument made that the date in the copyright header is meaningless from a legal standpoint.

The goal of this proposal is to strike a better balance between convenience and legal assurance. 

# Options

There have been a number of suggestions put forward. The following is a list of choices for moving forward.

* A. Do nothing
  
  Keep our current policy in tact.

* B. Update only when an "significant" event occurs

  This involves updating the copyright only when an event that impacts copyright occurs. This would mean some sort of copyright transfer, or if a class is significantly rewritten. 

* C. Drop the copyright date all together

  This would involve dropping the date all together. 

* D. Automate the copyright date update
  
  This would involve adding a post commit hook to do the update automatically.

References:

* [geotools-devel email discussion](http://osgeo-org.1560.x6.nabble.com/Copyright-header-policy-td5262448.html)
* [geowebcache pull request discussion](https://github.com/GeoWebCache/geowebcache/pull/355) (informative)

## Voting

Since there are many options on the table the voting for this proposal will involve voting for the options each PSC member prefers. Each PSC member should rank options A through D in order of preference.

| Member      | Preferences|
|-------------|---|
| Andrea Aime | B, D, A, C  |
| Ben Caradoc-Davies | C, B, D, A |
| Christian Mueller | D,C,B,A  |
| Ian Turton | D, C, B, A  |
| Justin Deoliveira | C, B, D, A |
| Jody Garnett | B, D, A, C  |
| Simone Giannecchini | D, C, B, A   |

## Header with Creation Date

This is a compromise proposal base on voting showing both a PSC split on having copyright headers, and support for any option that does not require change to the header on every commit.

* Apply OSGeo copyright on contribution
** Easy for new files - use standard header with file creation date
** Okay for transfer - respect initial header and update with line for OSGeo and contribution date

See [What about the header](http://docs.geotools.org/latest/developer/conventions/code/style.html#but-what-about-the-header) in the developers guide for examples.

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