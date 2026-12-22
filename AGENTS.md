# Agent Guide

## Purpose and architecture

This repository is a resource-only Maven module for the Tomcat-SLF4J-Logback
family. It has no application Java sources or executable Tomcat distribution.
It provides shared configuration, scripts, notices, licenses, and an assembly
descriptor consumed by the Tomcat major-version repositories.

The main paths are:

- `pom.xml`: module metadata and inherited parent build configuration.
- `src/main/resources/assembly/`: files intended for downstream assembly input.
- `src/main/resources/assembly/assembly.xml`: the ZIP layout and dependency
  selection used by downstream builds.
- `src/main/resources/assembly/conf/`: Tomcat and access Logback XML.
- `src/main/resources/assembly/bin/`: Unix and Windows `setenv` scripts.
- `src/site/site.xml`: Maven site navigation.
- `.github/workflows/`: CI, publishing, and workflow cleanup automation.
- `.mvn/`: Maven wrapper options, settings, and the Maven profiler extension.

## Maven conventions

- Use `./mvnw` on Unix-like systems or `mvnw.cmd` on Windows.
- Keep the parent POM inheritance and inherited plugin conventions.
- Preserve `2.0.2-SNAPSHOT` and parent `2.0.3` unless the task explicitly
  addresses release or dependency metadata.
- Do not add application dependencies, plugin dependencies, plugin versions,
  or dependency classifications without a separate requirement.
- The repository intentionally has no Java source or test source directories.
  XML, shell, batch, license, notice, and packaging resources are the primary
  implementation.
- Maven configuration in `.mvn/maven.config` is repository-wide and should not
  be changed casually.

## Resource management

- Keep runtime configuration under `src/main/resources/assembly/`.
- Preserve UTF-8 line handling and existing Unix/BAT script conventions.
- Logback configuration may include both 1.x and 2.x class names. Do not remove
  compatibility alternatives unless an integration is also changing supported
  versions.
- Keep `${catalina.base}` paths and `${catalina.home}`/`CATALINA_HOME` usage
  consistent with the downstream Tomcat layout.
- Log retention and file size settings in the XML are runtime defaults, not
  build parameters. Change them only when explicitly requested.
- Preserve commented Logstash examples; they document optional integration
  variants and should not be activated implicitly.

## Assembly and downstream compatibility

- Treat `assembly.xml` as shared API for downstream builds. Its descriptor ID,
  directory mappings, dependency includes, and base-directory setting are
  consumed by the Tomcat 7, 8.5, 9, 10.1, and 11 modules.
- Do not change assembly formats, output directories, included libraries,
  license placement, or `setenv`/`conf` paths without coordinated downstream
  changes.
- The descriptor supports legacy `ch.qos.logback:logback-access` and modern
  `ch.qos.logback.access:logback-access-*` artifacts. Preserve both unless the
  project is intentionally dropping the legacy Tomcat line.
- Keep the component version properties in `pom.xml` as `n/a`. Downstream POMs
  supply actual Tomcat, SLF4J, Logback, Jackson, and Logstash values and use
  this module's descriptor and resources.
- When testing packaging changes, inspect the generated JAR and downstream
  package where available.

## Licensing

- The project source header is EPL-2.0. Follow `LICENSE_HEADER` and preserve
  SPDX and copyright headers in project-owned text files.
- Vendored license and notice files are named for Tomcat, SLF4J, Logback,
  Jackson, and Commons Logging. Do not rewrite or remove them as cleanup.
- Keep license exclusions in `pom.xml` intact because third-party license and
  notice text is not project-source text.
- Any new project-owned text file should use the repository's existing license
  header convention unless its format cannot support comments.

## Validation expectations

Before a change, confirm that no Java dependency or runtime Tomcat setting is
being changed accidentally.

For normal edits, run:

```shell
./mvnw test --batch-mode --no-transfer-progress --show-version -D"license.skip=true"
```

For resource or packaging edits, also run:

```shell
./mvnw package --batch-mode --no-transfer-progress --show-version -D"license.skip=true"
```

There is currently no Java test suite. Tests means resource processing, Maven
enforcer checks, JAR/source packaging, and successful build completion.
Packaging behavior in downstream repositories is the final compatibility check
for assembly changes.
