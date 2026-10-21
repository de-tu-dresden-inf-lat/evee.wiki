**Project structure**

Evee has the following project structure

- evee
   - evee-concrete-domains (currently only on the branch `concreteDomains`)
   - evee-data
   - evee-elimination-proofs
      - evee-elimination-proofs-core_2.12
      - evee-elimination-proofs-fame_2.12
      - evee-elimination-proofs-lethe_2.12
   - evee-elk-proof-extractor
   - evee-lethe-proof-extractor
   - evee-libs
   - evee-nemo-proof-extractor
   - evee-protege
      - evee-protege-abduction-capi
      - evee-protege-abduction-lethe
      - evee-protege-concrete-domain-reasoner (currently only on the branch `concreteDomains`)
      - evee-protege-core
      - evee-protege-counterexample-EL (artifactId: `evee-protege-counterexample-small-model`)
      - evee-protege-counterexample-ELKRelevant
      - evee-protege-elimination-proofs-fame
      - evee-protege-elimination-proofs-lethe
      - evee-protege-elk-proof-extractor
      - evee-protege-lethe-proof-extractor
      - evee-protege-nemo-proof-extractor
   - evee-protege-release
   - evee-relevant-counterexample
      - counterExampleProvider
      - model-datastructures
   - evee-small-model-generator



**Project dependencies**

All dependencies are published on maven central, as well as all modules of Evee that can e used as a library.


Below is a diagram depicting the project structure of Evee (**_OUTDATED_**):
![EveeSubprojectDependencies drawio](https://github.com/user-attachments/assets/2489902b-4dc9-4c95-808c-ec9849d4ee81)