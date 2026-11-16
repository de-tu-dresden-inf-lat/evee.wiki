### Evee libs

The module `evee-libs` and its sub-modules can be used as a shortcut to add all tools of Evee as a single dependency to another project. It is available on maven central.

The module `evee-libs` contains the following:
- evee-data
- evee-elimination-proofs-core_2.12
- evee-elimination-proofs-fame_2.12
- evee-elimination-proofs-lethe_2.12
- evee-elk-proof-extractor
- evee-lethe-proof-extractor
- evee-small-model-generator
- counterExampleProvider
- evee-nemo-proof-extractor
- evee-concrete-domains

The dependencies are listed explicitly in the `pom.xml` of `evee-libs`, so new library modules need to be added there.


### Evee Protégé release

The sub-module `evee-protege-release` creates a zip-file as an artifact containing all jars of the sub-modules of `evee-protege`. The `pom.xml` of this module includes all sub-modules of `evee-protege` as a dependency; new plugins need to be added there explicitly in order to be included in the zip-file. The zip-file is located at `evee-protege-release/target/evee-protege-release-<revision>.zip`. The `maven-assembly-plugin` is used to build the artifact (with `appendAssemblyId` and `attach` set to `false`, so that the zip is named like the module and is not installed as its artifact) and references the file `assembly.xml`, which contains the following important information:
- The `dependencySet` adds the dependencies of `evee-protege-release`, i.e. the plugin jars. Its `includes` tag is left empty, so it does not restrict them.
- `useTransitiveDependencies` is `false`, so only the direct dependencies listed in the `pom.xml` of `evee-protege-release` are added, not the dependencies of the plugins: the plugins embed the libraries they need, or import them from Protégé, other plugins or `evee-protege-core`.
- `useProjectArtifact` is `false`, so the (empty) jar of `evee-protege-release` itself is not added.
- A `fileSet` adds `LICENSE.txt` and `README.md`. All files are in the top-level folder `evee-protege-release-<revision>` of the zip (`baseDirectory`).
