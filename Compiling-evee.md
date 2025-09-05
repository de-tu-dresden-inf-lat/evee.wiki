## Compiling evee on Windows

1. Clone evee from https://github.com/de-tu-dresden-inf-lat/evee/tree/main as shown on [Figure: Clone evee on Windows](evee-download-windows)

   ```plaintext
   % git clone https://github.com/de-tu-dresden-inf-lat/evee --recurse-submodules
   ```

| ![evee-windows-download](https://github.com/user-attachments/assets/307559b3-e368-4001-9f8d-6ed488202d4c) |
|------------------------------------------------------------------------------------------------------------|
| _Figure: Clone evee on Windows_ |

2. Install and select Java version 8 if there are multiple java versions as shown on [Figure: Install Java and Maven on Windows](evee-java-version8-windows).

| ![evee-java-version8-windows](https://github.com/user-attachments/assets/8a898642-9252-4ffe-95c3-ba92b5178668) |
|----------------------------------------------------------------------------------------------------------------------|
| _Figure: Install Java and Maven on Windows_ |

3. Install Maven if not available, by downloading Maven binary zip archive from https://maven.apache.org/download.cgi. Unzip the file and add bin folder to PATH as shown on [Figure: Set Maven PATH on Windows](evee-mvn-windows).



| ![evee-mvn-windows](https://github.com/user-attachments/assets/a3a568fa-6a37-4ce9-8066-98c89128b982) |
|--------------------------------------------------------------------------------------------------|
| _Figure: Set Maven PATH on evee-testing-windows-vm_ |

4. Build evee with Maven on evee-testing-windows-vm using command prompt as shown on [Figure: Build evee Windows](evee-windows)

   ```plaintext
   % mvn clean install
   ```

| ![evee-windows](https://github.com/user-attachments/assets/c4cc6010-edb1-49a5-b3ed-a062d12bc07f) |
|------------------------------------------------------------------------------------------|
| _Figure: Build evee on Windows_ |

5. **_Attention:_** If there is an error in compiling evee as shown on [Figure: Build evee lethe library Error](build-evee-user-study-error), it may be caused by the already installed dependency is used instead of the provided one in "lib". To solve this, go to local maven directory "C:\\Users\\\[username\]\\.m2\\repository\\de\\tu-dresden\\inf\\lat" as shown on [Figure: Lethe maven library](evee-user-study-maven-lib) and manually delete all folders with "lethe" in their names and then re-build evee or use the following maven command. 

```plaintext
   % mvn dependency:purge-local-repository -DreResolve=false -DactTransitively=false
   ```

| ![evee-user-study-compile-error](https://github.com/user-attachments/assets/7cf4b7e9-969a-4bae-b6fe-38f99bb784a7) |
|--------------------------------------------------------------------------------------------------------------------------|
| _Figure: Build evee lethe library Error_ |

| ![evee-user-study-maven-lib](https://github.com/user-attachments/assets/781383de-9bbb-4ebd-b4da-62b2222fe3d9) |
|--------------------------------------------------------------------------------------------------------------------------|
| _Figure: Lethe maven library_ |

## Compiling evee on Ubuntu

1. Clone evee from https://github.com/de-tu-dresden-inf-lat/evee/tree/main as shown on [Figure: Clone evee on Ubuntu](evee-download)

   ```plaintext
   % git clone https://github.com/de-tu-dresden-inf-lat/evee --recurse-submodules
   % git submodule update
   ```

| ![evee-download](https://github.com/user-attachments/assets/c0f841fd-de1a-444a-8534-0ce85798edcd) |
|--------------------------------------------------------------------------------------------|
| _Figure: Clone evee on Ubuntu_ |

3. Install and select Java version 8 if there are multiple java versions.

```plaintext
% sudo apt-get install openjdk-8-jdk
% sudo update-alternatives --config java
```

4. Install Maven if not available

   ```plaintext
   % sudo apt install maven
   ```
5. Build evee with Maven

   ```plaintext
   % mvn clean install
   ```
6. **_Attention:_** If there is an error in compiling evee as shown on [Figure: Build evee Error on Ubuntu](evee-build-error), it may be caused by Java version is not 8. See step 3.

| ![evee-build-error](https://github.com/user-attachments/assets/eecc9eb4-f4f6-4d48-98f4-d3222e30acff) |
|--------------------------------------------------------------------------------------------------|
| _Figure: Build evee Error on Ubuntu_ |

7. **_Attention:_** If there is an error in compiling evee as shown on [Figure: Build evee pom file Error on Ubuntu](build-evee-error-pom), it may be caused by error in "main" branch pom file. The correct version is available on the "development" branch with the file "evee-protege/evee-protege-counterexample-small-model/pom.xml". To solve this, at the moment git pull from "development" branch.

   ```plaintext
   % git pull origin development
   ```

| ![evee-build-error-pom](https://github.com/user-attachments/assets/3c05d6fc-5554-4f72-a076-4f8cc4a7cb68) |
|----------------------------------------------------------------------------------------------------------|
| _Figure: Build evee pom file Error on Ubuntu_ |

8. _**Attention:**_ If there is an error in compiling evee as shown on [Figure: Build evee lethe library Error](evee-user-study-compile-error), it may be caused by the already installed dependency is used instead of the provided one in "lib". To solve this, go to local maven directory ".m2/repository/de/tu-dresden/inf/lat" and delete all folders with "lethe" in their names and then re-build evee.

| ![evee-user-study-compile-error](https://github.com/user-attachments/assets/7cf4b7e9-969a-4bae-b6fe-38f99bb784a7) |
|--------------------------------------------------------------------------------------------------------------------------|
| _Figure: Build evee lethe library Error_ |


9. Successfull build of evee with Maven is shown on [Figure: successful build](evee).

| ![evee](https://github.com/user-attachments/assets/0298349a-a8d5-4dfc-af61-3d6a37261199) |
|--------------------------------------------------------------------------|
| _Figure: successful build_ |

**Note**: _Old local installations of "capi" and "lethe-\*" might case a problem while compiling. In this case please delete them from you local Maven repository_