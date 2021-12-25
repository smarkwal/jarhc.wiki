### Development

#### Full build

Make sure to use Java 8 to build the project.

```shell
# run full build of project with Java 8
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_211.jdk/Contents/Home
mvn clean install site
```

#### Sonar analysis

Run a full build first (see above).

Next, set your [Sonar token for SonarCloud](https://sonarcloud.io/account/security/).

```shell
export SONAR_TOKEN=your-token-here
```

Finally, run the Sonar analysis **on Java 11** (required by `sonar-maven-plugin`).

```shell
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-11.0.6.jdk/Contents/Home
mvn sonar:sonar
```
