The `pom.xml` in the module `evee` defines the following properties to centralize the versions of different subprojects of Evee:

- `revision` is the current version of Evee.
- `LatScalaDlTools.Version` is the version of LatScalaDLTools currently used in Evee.
- `LETHE.Version` is the version of LETHE currently used in Evee.
- `scala.version` is the version of Scala currently used in some sub-modules of Evee.
- `owl4version` and `owl5version` are the versions of the OWL API 4 (used by the Protégé plugins) and OWL API 5 (used by all other modules), see [Evee Build Process](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Evee-Build-Process).

The following properties control the build:

- `skipTests` (default `true`) determines whether tests are skipped, see [Testing](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Testing).
- `skipCompilation` (default `false`) can be used to skip compilation of the main and test sources.

The `flatten-maven-plugin` is used to create a pom where these version variables (as well as any other variables) are resolved. By using this plugin, the created pom includes `<version>0.3</version>` instead of: `<version>${revision}</version>`. The pom with the resolved variables is then packaged into the jar-files that are created by maven.