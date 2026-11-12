Tests are skipped by default (the property `skipTests` is set to `true` in the root `pom.xml`). To run them, add `-DskipTests=false`.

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
