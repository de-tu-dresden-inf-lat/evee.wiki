## General information on profiles

Evee specifies the following maven build profiles:

- `complete`: The default profile, which compiles all modules.

- `protege`: This profile compiles all modules relevant for the protege-plugins. Essentially, this profile compiles the same modules as the profile `complete` excluding the module `evee-libs`. **Note:** This profile is currently broken, because several of its module paths no longer exist (e.g., `evee-data/evee-data`). Use the default profile `complete` instead.

- `plugin`: This profile compiles only the module `evee-protege` (and its sub-modules) and the module `evee-protege-release`. All other modules of Evee need to be already installed in the local Maven repository.

- `elExplicator`: This profile compiles only the modules `evee-data`, `evee-elk-proof-extractor` and `evee-relevant-counterexample`.

- `sonartypeDeploy`: compiles all modules and publishes the modules that can be used as a library to maven central. This profile is executed by the github action `release`, which is triggered by a new github release. This profile can be run locally, but this is generally not needed. (For more information see our internal wiki)