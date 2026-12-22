# Copilot Repository Instructions

## Scope

This is the shared configuration module for the tomcat-slf4j-logback project
family. It is Maven-based and resource-oriented: the primary inputs are XML
configuration, shell and batch scripts, license and notice files, and an
assembly descriptor. It has no application Java sources or runtime dependency
list in this repository.

Edit existing resources under `src/main/resources/assembly`. Do not move
behavior into Java code or introduce another build system.

## Maven and project layout

- Use `./mvnw` on macOS/Linux and `mvnw.cmd` on Windows.
- Keep inheritance from `tomcat-slf4j-logback-parent` in `pom.xml`.
- Preserve the parent-managed plugin conventions and Maven wrapper settings.
- The module builds as `tomcat-slf4j-logback-config-<version>.jar`;
  `package` also attaches a sources JAR and inherited metadata.
- Do not change dependency or plugin versions unless the request explicitly
  requires dependency metadata work.
- CI validates JDK 27 on macOS, Ubuntu, and Windows with
  `mvnw test -Dlicense.skip=true`.

## Compatibility

- `src/main/resources/assembly/assembly.xml` is consumed by downstream Tomcat
  7, 8.5, 9, 10.1, and 11 repositories.
- Keep the ZIP descriptor ID, `lib`, `conf`, `bin`, license/notice, and
  `tomcat-juli.jar` layout compatible unless downstream changes are included.
- Support both legacy `logback-access` and modern
  `logback-access-tomcat`/`logback-access-common` dependencies.
- The POM's Tomcat, SLF4J, Logback, and Jackson values are `n/a` because the
  downstream project supplies concrete versions. Do not replace them with
  assumed values.

## Testing and packaging

For a normal change, run:

```shell
./mvnw test --batch-mode --no-transfer-progress --show-version -D"license.skip=true"
```

For XML, script, descriptor, or license-resource changes, also run:

```shell
./mvnw package --batch-mode --no-transfer-progress --show-version -D"license.skip=true"
```

Check that `target/tomcat-slf4j-logback-config-*.jar` is produced and that
resources remain under `assembly/`. There are no Java unit tests in this
repository, so successful Maven processing and intentional resource inspection
are the relevant local checks.

## Editing rules

- Preserve EPL-2.0/SPDX headers and existing third-party license files.
- Avoid unrelated modernization of runtime XML or scripts.
- Keep Unix line conventions in shell resources and Windows conventions in
  `.bat` resources.
- Preserve optional Logstash examples as commented alternatives.
- Do not change assembly behavior, application dependencies, plugin versions,
  or runtime configuration as incidental cleanup.
