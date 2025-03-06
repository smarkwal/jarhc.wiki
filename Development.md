### Development

#### Full build

The Gradle build requires at least Java 17.

Check if Java is installed and which version is used by default:

```shell
java -version
```

If needed, set `JAVA_HOME` to an installation of Java 17 or greater:

```shell
JAVA_HOME=/opt/java/jdk-17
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
./gradlew sonar
```

Scan results can be found in SonarCloud:
https://sonarcloud.io/project/overview?id=smarkwal_jarhc
