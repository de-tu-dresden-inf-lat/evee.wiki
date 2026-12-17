Tests are skipped by default (the property `skipTests` is set to `true` in the root `pom.xml`). To run them, add `-DskipTests=false`.

All tests use JUnit 5 (`junit-jupiter`), which every module inherits from the root `pom.xml`. Maven does not run JUnit 4 tests (`org.junit.Test`) and does not report them as skipped, so new tests have to use `org.junit.jupiter.api.Test`.

**Running all tests.**

   ```plaintext
   % mvn clean install -DskipTests=false
   ```

**For running all tests and skipping failure, use the following command.**

   ```plaintext
   % mvn clean install -DskipTests=false -Dmaven.test.failure.ignore=true
   ```

**Running the tests of a single module, or a single test class.** Use `-pl` to select the module and `-Dtest` to select the test class. The other modules of Evee are then taken from the local Maven repository, so run `mvn clean install` once beforehand.

   ```plaintext
   % mvn -pl evee-data test -DskipTests=false
   % mvn -pl evee-elk-proof-extractor test -DskipTests=false -Dtest="DiscoveredElkBugsTests"
   ```

**Tests that need Nemo.** The tests of `evee-nemo-proof-extractor` that run Nemo (`ProofTest`; `TracedProgramTest`, which also reads Nemo's exported facts into inferences; `ModuleTest`, whose proofs use only axioms of the goal's module; `EqualExpressionsTest`, which checks that equal class expressions get one null; `HofmannCalculusTest`, which proves the example of Hofmann's paper and each feature added to his calculus; `DerivationStructureTest`, which compares the minimal proofs from the derivation structures with the traced proofs, also for cardinality restrictions, whose numbers Nemo exports as literals; `NemoPathTest`, which starts Nemo from a relative path; and `TempFilesTest`, which checks that no temporary files are left, also with a relative `java.io.tmpdir`) need the path of the `nmo` binary, absolute or relative to the working directory; without it they are skipped. They were tested with Nemo 0.10.1.

   ```plaintext
   % mvn -pl evee-nemo-proof-extractor test -DskipTests=false -Dnemo.path=/path/to/nmo
   ```
