# Blacklist

Reports use of dangerous, unsafe, unstable, or deprecated classes and methods:

* `sun.misc.Unsafe`
* `System.exit(...)`, `Runtime.exit(...)`, or `Runtime.halt(...)`
* `System.load(...)`, `System.loadLibrary(...)`, `Runtime.load(...)`, or `Runtime.loadLibrary(...)`
* `Runtime.exec(...)`
* `@Deprecated`, `@VisibleForTesting`, `@Beta`, `@DoNotCall`,

Checks for executable files bundled as resources:

* `*.dll`
* `*.exe`
* `*.so`
* `*.bat`
* `*.sh`

![Blacklist](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-blacklist.png?raw=true)

Next: [JAR Manifests](https://github.com/smarkwal/jarhc/wiki/Reports/JARManifests)
