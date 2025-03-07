# Duplicate Classes

* Java classes found in more than one JAR file of the classpath.
* Java classes found in classpath shadowing provided or runtime Java classes (JRE/JDK).
* Resources (files other than Java class files) found in more than one JAR file under the exact same path and name.

Also checks how "similar" duplicate and shadowed Java classes are (exact copy, same API, or different API).

![Duplicate Classes](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-duplicate-classes.png?raw=true)

Next: [Binary Compatibility](https://github.com/smarkwal/jarhc/wiki/Reports/BinaryCompatibility)
