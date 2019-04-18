### Downloads

* [jarhc-1.1-with-deps.jar](https://bitbucket.org/smarkwal/jarhc/downloads/jarhc-1.1-with-deps.jar) (339 KB, 2019-04-15, includes all dependencies)
* [jarhc-1.1.jar](https://bitbucket.org/smarkwal/jarhc/downloads/jarhc-1.1.jar) (166 KB, 2019-04-15)

### Release notes

#### Version 1.1

* Feature: Support for nested JAR files ("JARs in JARs").
* Change: Combine Class Hierarchy analyzer, Missing Classes analyzer, Method References analyzer, and Field References analyzer into a new Binary Compatibility analyzer.
* Change: Merge Shadowed Classes analyzer and Duplicate Resources analyzer into Duplicate Classes analyzer.
* Change: Merge Unstable APIs analyzer into Blacklist analyzer.
* Feature: Binary Compatibility: If a class is not found, check if the package of the class exists. If the package does exist, it is probably a compatibility issue. Otherwise, it is more likely a missing (potentially optional) dependency.
