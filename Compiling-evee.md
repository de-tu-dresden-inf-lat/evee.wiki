## Compiling evee on Windows

1. Clone evee from https://github.com/de-tu-dresden-inf-lat/evee/tree/main as shown on [Figure: Clone evee on Windows](evee-download-windows)

   ```plaintext
   % git clone https://github.com/de-tu-dresden-inf-lat/evee
   ```

2. Install `Java 11` and `Maven`. If there are multiple java versions installed, select Java 11.


3. Build evee with Maven. The compiled jars are placed in the `evee/_modulename_/target`, e.g. `evee/evee-protege/evee-protege-core/target/`

   ```plaintext
   % mvn clean install
   ```

**Note**: _Old local installations of "capi" and "lethe-\*" might cause a problem while compiling. In this case please delete them from your local Maven repository_