**Running all tests.**

   ```plaintext
   % mvn clean install test -DskipTests=false 
   ```

**For running all tests and skipping failure, use the following command.**

   ```plaintext
   % mvn clean install test -DskipTests=false -Dmaven.test.failure.ignore=true 
   ```

_**Note:**_

Running all tests and running single test e.g. "DiscoveredElkBugsTests" with `mvn test` both give an error as shown below.

   ```plaintext
   % mvn -e test
   % mvn test -Dtest="DiscoveredElkBugsTests"
   [ERROR] Failed to execute goal org.apache.maven.plugins:maven-dependency-plugin:2.8:unpack 
   (default) on project evee-elimination-proofs-core-owlapi5_2.12: Artifact has not been 
   packaged yet. When used on reactor artifact, unpack should be executed after packaging: 
   see MDEP-98. -> [Help 1]
   ```
![evee-testing-error](https://github.com/user-attachments/assets/ea238d6d-4e8d-4d01-a305-01f4d23a9788)
