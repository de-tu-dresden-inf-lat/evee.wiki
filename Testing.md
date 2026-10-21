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

_**Note:**_

Running `mvn clean test` in the root directory (with or without `-Dtest`) gives the error shown below. The reason is that the module `evee-protege-nemo-proof-extractor` unpacks resources from the jar of `evee-nemo-proof-extractor`, which does not exist yet if the build stops before the `package` phase. (Without `clean`, `mvn test` may succeed by reusing a jar left over in `target` from an earlier build.) Use `mvn install` (as above) or select a module with `-pl` instead.

   ```plaintext
   % mvn clean test
   [ERROR] Failed to execute goal org.apache.maven.plugins:maven-dependency-plugin:3.6.0:unpack
   (unpack-resources) on project evee-protege-nemo-proof-extractor: Artifact has not been
   packaged yet. When used on reactor artifact, unpack should be executed after packaging:
   see MDEP-98. -> [Help 1]
   ```
