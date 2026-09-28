## General information on profiles

Evee specifies the following maven build profiles:

- `complete`: The default profile, which compiles all modules.

- `protege`: This profile compiles all modules relevant for the protege-plugins. Essentially, this profile compiles the same modules as the profile `complete` excluding the module `evee-libs` and including the modules `evee-protege` and `evee-protege-release`.

- `plugin`: This profile compiles only the module evee-protege and its sub-modules.

- `sonartypeDeploy`: compiles all modules and publishes the modules that can be used as a library to maven central. This profile is executed by the github action `release`, which is triggered by a new github release. This profile can be run locally, but this is generally not intended. (For more information see our internal wiki)

### maven-source-plugin and maven-jar-plugin

The `maven-source-plugin` and the `maven-jar-plugin` are used in the 

The `maven-source-plugin` creates (up to) 2 jar files that contain all main source files and test source files. This is done via the goals `jar` and `test-jar`. These jar files are located in the directory `target` of the sub-module and have the classifiers `sources` and `test-sources` added to their names.

The `maven-jar-plugin creates` (up to) 2 jar files that contain all main resource files and test resource files. This is done via the goal `jar` and specifying the directory where the corresponding resources can be found. The generated jar files are located in the directory `target` of the sub-module and have the classifiers `main-resources` and `test-resources` added to their names.

### maven-dependency-plugin and build-helper-maven-plugin

The `maven-dependency-plugin` and the `build-helper-maven-plugin` are used in the `owlapi5 sub-modules` to avoid duplication of code from the corresponding `owlapi4 sub-modules`.

The `maven-dependency-plugin` is used to unpack the main sources, test sources, main resources and test resources into the `target` directory of the project. From there, the code is compiled and packaged into a jar with the dependency to `owlapi5`.

Note that the unpacking into the target directory requires specifying to maven where the new source files can be found. This is done via the tags `sourceDirectory` and `testSourceDirectory`, which are added to the `build` block in the corresponding `pom.xml`.

The `build-helper-maven-plugin` is used to specify the new `resource` directories (which are located inside the `target` directory) after unpacking the jar files. This is done via the goals `add-resource` and `add-test-resource` (note that it might also be possible to specify these new locations without the need for an additional plugin by just using the tags `resources` and `testResources` in the `build` block of the corresponding `pom.xml`).