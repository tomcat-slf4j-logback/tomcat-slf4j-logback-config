# Tomcat SLF4J Logback Configuration

[![Java CI](https://github.com/tomcat-slf4j-logback/tomcat-slf4j-logback-config/workflows/Java%20CI/badge.svg)](https://github.com/tomcat-slf4j-logback/tomcat-slf4j-logback-config/actions?query=workflow%3A%22Java+CI%22)
[![Eclipse](https://img.shields.io/badge/license-Eclipse-blue.svg)](https://www.eclipse.org/legal/epl-v20.html)

This module provides the shared configuration and packaging resources for the
[tomcat-slf4j-logback](https://github.com/tomcat-slf4j-logback) projects. It
does not contain Java application sources or replace a Tomcat distribution.
Instead, downstream Tomcat integrations consume this module to assemble an
integrated Tomcat distribution for a specific Tomcat major version.

## What it provides

- `conf/logback.xml` for Tomcat/JUL logging and optional Logstash encoders.
- `conf/logback-access.xml` for legacy and modern Logback Access layouts.
- `bin/setenv.sh` and `bin/setenv.bat` to set the JUL-to-Logback configuration
  property.
- An assembly descriptor that places licenses and notices, configuration,
  scripts, supported Logback Access and core libraries, and `tomcat-juli.jar`
  into the expected distribution layout.
- License and notice files for the components included by downstream builds.

The resources are stored under `src/main/resources/assembly`. The POM is
packaged as a resource-bearing JAR for downstream Maven builds to unpack or
copy. Component versions such as Tomcat, SLF4J, and Logback are intentionally
reported as `n/a` here and supplied by each downstream project.

## Relationship to downstream projects

The version-specific repositories in this project family include:

- [Tomcat 11](https://github.com/tomcat-slf4j-logback/tomcat11-slf4j-logback)
- [Tomcat 10.1](https://github.com/tomcat-slf4j-logback/tomcat10-slf4j-logback)
- [Tomcat 9](https://github.com/tomcat-slf4j-logback/tomcat9-slf4j-logback)
- [Tomcat 8.5](https://github.com/tomcat-slf4j-logback/tomcat85-slf4j-logback)
- [Tomcat 7](https://github.com/tomcat-slf4j-logback/tomcat7-slf4j-logback)

They unpack this module's resources and apply their own Tomcat and logging
versions to `assembly.xml`. This module supports both Logback Access 1.x and
the 2.x Tomcat integration artifact.

## Build

Use the Maven Wrapper and inherited parent build:

```shell
./mvnw test
./mvnw package
```

On Windows, use `mvnw.cmd`. A package run creates the resource JAR and a source
JAR under `target/`; assembly ZIPs are normally produced by downstream projects.

For the CI test command:

```shell
./mvnw test --batch-mode --no-transfer-progress --show-version -D"license.skip=true"
```

## Using the configuration

The configuration is intended to be consumed through a downstream assembly
build, not copied independently into an arbitrary Tomcat installation. Its
`setenv` scripts set:

```text
-Djuli-logback.configurationFile=$CATALINA_HOME/conf/logback.xml
```

After installing a distribution produced by a downstream project, place local
changes in that project and validate the final Tomcat version, access
implementation, and archive contents together.
