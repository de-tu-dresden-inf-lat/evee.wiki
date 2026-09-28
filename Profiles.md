## General information on profiles

Evee specifies the following maven build profiles:

- `complete`: The default profile, which compiles all modules.

- `protege`: This profile compiles all modules relevant for the protege-plugins. Essentially, this profile compiles the same modules as the profile `complete` excluding the module `evee-libs` and including the modules `evee-protege` and `evee-protege-release`.

- `plugin`: This profile compiles only the module evee-protege and its sub-modules.

- `sonartypeDeploy`: compiles all modules and publishes the modules that can be used as a library to maven central. This profile is executed by the github action `release`, which is triggered by a new github release. This profile can be run locally, but this is generally not needed. (For more information see our internal wiki)