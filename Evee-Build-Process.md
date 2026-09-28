### Building Evee general information

Evee uses maven as its primary build tool. The project consists of multiple modules, each of which is compiled into their own `.jar` file. The modules are declared in root `pom.xml` file and the build process for a module is specified in the respective `pom.xml` file of the module.

To compile Evee, use `mvn clean install` from the command line. Executing this command in the root directory of evee builds all modules, running it in a submodule builds only the respective module (and dependencies).

To specify a build profile, use `mvn clean install -P <profileName>` from the command line (see the page [Profiles](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Profiles) for further information).

To compile Evee and run all available tests, use `mvn clean install -D skipTests=false` from the command line. The variable `skipTests` is defined in the `pom.xml` of the module 'evee' and inherited by all its sub-modules. The default value of this variable is `false`. The `maven-surefire-plugin` uses the value of this variable to determine whether tests should be run (note that tests are still compiled, even when `skipTests` is set to `true`).

Some sub-modules of Evee contain code written in Scala. To compile these files, the `sbt-compiler-maven-plugin` is used. This plugin is defined in the `pom.xml` of the respective modules and utilizes the goals `compile` (to enable compilation of main sources) and `testCompile` (to enable compilation of test sources). Currently, the sub-modules `evee-data` and `evee-elimination-proofs` are built using this plugin (see [Project structure and dependencies](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Project-structure-and-dependencies) ).

All modules, except the protege plugins (`evee/evve-protege/*`), depend on the `OWL API 5`. The protege plugins are compiled with `OWL API 4`, because Protege uses `OWL API 4`. So effectively most of the code is build with `OWL API 5` but is executed with `OWL API 4` and so the code uses only parts of the OWL API that are the same in both versions (i.e. same method signature). This is a workaround until Protege supports `OWL API 5`.

### Subpages

The page [Evee parent pom.xml properties](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Evee-parent-pom.xml-properties) contains information on global properties.

The page [Project structure and dependencies](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Project-structure-and-dependencies) contains information on the project structure of Evee and dependencies not found on maven central.

The page [Profiles](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Profiles) contains information on the different maven build profiles for Evee.

The page [Protégé release and Evee libs](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Prot%C3%A9g%C3%A9-release-and-Evee-libs) contains information on the sub-modules `evee-libs` and `evee-protege-release`.

The page [Protégé plugins](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Prot%C3%A9g%C3%A9-plugins) contains information on how the Protégé plugins of Evee are built, as well as some general information on how plugins work in Protégé.
