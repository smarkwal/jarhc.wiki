### Development

#### Full build

The Gradle build requires at least Java 11.

Check if Java is installed and which version is used by default:

```shell
java -version
```

If needed, set `JAVA_HOME` to an installation of Java 11 or greater:

```shell
JAVA_HOME=/opt/java/jdk-11
```

Then, run a full build with Gradle Wrapper:

```shell
./gradlew :jarhc:build
```

To run a build without unit and integration tests:

```shell
./gradlew :jarhc:build -Pskip.tests
```

To run the release tests:

```shell
./gradlew :jarhc-release-tests:test
```

To run the benchmarks:

```shell
./gradlew :jarhc-benchmarks:runBenchmarks
```

#### Sonar analysis

Run a full build first (see above).

Next, set your [Sonar token for SonarCloud](https://sonarcloud.io/account/security/).

```shell
export SONAR_TOKEN=your-token-here
```

Finally, run the Sonar analysis.

```shell
./gradlew sonarqube
```

Scan results can be found in SonarCloud:
https://sonarcloud.io/project/overview?id=smarkwal_jarhc

#### OWASP Dependency-Check

To run an analysis with Dependency-Check:

```shell
./gradlew dependencyCheckAnalyze
```

The reports can be found under `./build/reports/dependency-check`.

Note: Dependency-Check caches information about known vulnerabilities in a local database under `./depenency-check`.
The first run can take a long time because Dependency-Check must download a lot of information from [NVD](https://nvd.nist.gov/).
Subsequent runs should be much faster.

Information about OWASP Dependency-Check:
https://owasp.org/www-project-dependency-check/