## Building Evee general information

Evee uses maven as its primary build tool. The project consists of multiple modules, each of which is compiled into their own `.jar` file. The modules are declared in root `pom.xml` file and the build process for a module is specified in the respective `pom.xml` file of the module.

To compile Evee, use `mvn clean install` from the command line. Executing this command in the root directory of evee builds all modules, running it in a submodule builds only the respective module (and dependencies).

To specify a build profile, use `mvn clean install -P <profileName>` from the command line (see the page [Profiles](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Profiles) for further information).

To compile Evee and run all available tests, use `mvn clean install -DskipTests=false` from the command line. The variable `skipTests` is defined in the `pom.xml` of the module 'evee' and inherited by all its sub-modules. The default value of this variable is `true`, i.e., tests are only run if `-DskipTests=false` is given explicitly. The `maven-surefire-plugin` uses the value of this variable to determine whether tests should be run (note that tests are still compiled, even when `skipTests` is set to `true`). See also the page [Testing](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Testing).

### maven-compiler-plugin
As usual the `maven-compiler-plugin` is default plugin for compiling java code. Most the our modules are compiled with it (see below).

### maven-source-plugin and maven-jar-plugin

The `maven-source-plugin` creates (up to) 2 jar files that contain all main source files and test source files. This is done via the goals `jar-no-fork` and `test-jar-no-fork`. These jar files are located in the directory `target` of the sub-module and have the classifiers `sources` and `test-sources` added to their names.

The `maven-jar-plugin` creates (up to) 2 jar files that contain all main resource files and test resource files. This is done via the goal `jar` and specifying the directory where the corresponding resources can be found. The generated jar files are located in the directory `target` of the sub-module and have the classifiers `main-resources` and `test-resources` added to their names.

This is mainly used for publishing to maven (see [Release](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Release)).

### maven-dependency-plugin

The `maven-dependency-plugin` is used in `evee-protege-nemo-proof-extractor` to include necessary resources of dependencies into the final jar. It unpacks the `.rls` files from the jar of `evee-nemo-proof-extractor` during the `process-resources` phase. Because of this, `mvn test` (which stops before the `package` phase) fails in the root directory (see [Testing](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Testing)).

### sbt-compiler-maven-plugin

Some sub-modules of Evee contain code written in Scala. To compile these files, the `sbt-compiler-maven-plugin` is used. This plugin is defined in the `pom.xml` of the respective modules and utilizes the goals `compile` (to enable compilation of main sources) and `testCompile` (to enable compilation of test sources). In `evee-elimination-proofs`, the default compilation plugin `maven-compiler-plugin` is deactivated by setting the `skipMain` and `skip` config properties to true: 

```
     <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-compiler-plugin</artifactId>
          <version>3.13.0</version>
          <configuration>
              <skipMain>true</skipMain>
              <skip>true</skip>
          </configuration>
    </plugin>
```

Currently, the sub-modules `evee-data` and `evee-elimination-proofs` are built using this plugin (see [Project structure and dependencies](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Project-structure-and-dependencies) ). On the branch `concreteDomains`, this also applies to `evee-concrete-domains`, which deactivates the `maven-compiler-plugin` in the same way. In `evee-data`, the `maven-compiler-plugin` is not deactivated.

## OWL API Version

All modules, except the protege plugins (`evee/evve-protege/*`), depend on the `OWL API 5`. The protege plugins are compiled with `OWL API 4`, because Protege uses `OWL API 4`. So effectively most of the code is build with `OWL API 5` but is executed with `OWL API 4` and so the code uses only parts of the OWL API that are the same in both versions (i.e. same method signature). This is a workaround until Protege supports `OWL API 5`.

## Subpages

The page [Evee parent pom.xml properties](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Evee-parent-pom.xml-properties) contains information on global properties.

The page [Project structure and dependencies](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Project-structure-and-dependencies) contains information on the project structure of Evee and dependencies not found on maven central.

The page [Profiles](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Profiles) contains information on the different maven build profiles for Evee.

The page [Protégé release and Evee libs](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Prot%C3%A9g%C3%A9-release-and-Evee-libs) contains information on the sub-modules `evee-libs` and `evee-protege-release`.

The page [Protégé plugins](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Prot%C3%A9g%C3%A9-plugins) contains information on how the Protégé plugins of Evee are built, as well as some general information on how plugins work in Protégé.
