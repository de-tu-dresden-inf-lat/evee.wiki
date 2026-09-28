### Evee libs

The module `evee-libs` and its sub-modules can be used as a shortcut to add all tools of Evee as a single dependency to another project. I is available on maven central.

The module `evee-libs` gives access to the following (all dependent on the `OWL API 5`):
- evee-data
- evee-elimination-proofs-core_2.12
- evee-elimination-proofs-fame_2.12
- evee-elimination-proofs-lethe_2.12
- evee-elk-proof-extractor
- evee-lethe-proof-extractor
- evee-small-model-generator
- counterExampleProvider
- evee-nemo-proof-extractor


### Evee Protégé release

The sub-module `evee-protege-release` creates a zip-file as an artifact containing all jars of the sub-modules of `evee-protege`. The `pom.xml` of this module includes all sub-modules of `evee-protege` as a dependency. The `maven-assembly-plugin` is used to build the artifact and references the file `assembly.xml`, which contains the following important information:
- The `includes` tag is used to specify which files to include in the resulting artifact. Since this tag is left empty, the `maven-assembly-plugin` will add all (transitive) dependencies of `evee-protege-release` to the artifact.
- The `useTransitiveDependencies` tag is used to exclude all transitive dependencies when creating the artifact. Therefore, only the direct dependencies mentioned in the `pom.xml` of `evee-protege-release` will be added.
