### Evee Protégé proof plugins general information

Evee contains several plugins for the ontology editor Protégé that add proof services. These services can be used to explain entailments.

The Evee proof services have a dependency to the following plugins of Protégé:

1. [`protege-proof-explanation`](https://github.com/liveontologies/protege-proof-explanation), which provides the extension points necessary for Protégé to access the Evee proof services.
2. [`puli`](https://github.com/liveontologies/puli), which provides interfaces that the Evee proof services need to implement in order for the proofs to be displayed by Protégé.

Evee provides 19 proof services in total, each as its own plugin. These plugins are bundled into the following 6 jars:

1. `evee-protege-elimination-proofs-fame`, providing the proof services:
   - "Elimination Proof (FAME)"
   - "Elimination Proof, optimized for size (FAME)"
   - "Elimination Proof, optimized for eliminated names (FAME)"
   - "Elimination Proof, optimized for weighted size (FAME)"
2. `evee-protege-elimination-proofs-lethe`, providing the proof services:
   - "Elimination Proof (LETHE)"
   - "Elimination Proof, optimized for size (LETHE)"
   - "Elimination Proof, optimized for eliminated names (LETHE)"
   - "Elimination Proof, optimized for weighted size (LETHE)"

   The elimination proofs use only the axioms of the ontology and its imports that are in ALC (FAME) or ALCH (LETHE). If these axioms don't entail the axiom to be explained, e.g. because it follows only from axioms with nominals or number restrictions, no elimination proof is offered for it; in the library, `getProof` then throws a `ProofNotSupportedException`.
3. `evee-protege-elk-proof-extractor`, providing the proof services:
   - "ELK Proof, optimized for depth"
   - "ELK Proof, optimized for size"
   - "ELK Proof, optimized for weighted size"
4. `evee-protege-lethe-proof-extractor`, providing the following service:
   - "Detailed Proof (LETHE)"

   The proof is translated from the inferences that LETHE 0.8.1 logs during forgetting. When LETHE replaces several definers in a clause by one definer for their conjunction, it logs wrong premises for this step, or nothing. `LetheProofGenerator` therefore ignores these log entries and adds the correct step itself, under the rule name "normalize". When `LetheProofGenerator` translates definers back into concepts, it flattens nested conjunctions and disjunctions. The axioms before and after this step are then usually identical, and the step does not appear in the proof.
5. `evee-protege-nemo-proof-extractor`, providing the proof services:
   - "ELK calculus proof (Nemo)"
   - "ENVELOPE calculus proof (Nemo)"
   - "TEXTBOOK calculus proof (Nemo)"
   - "HOFMANN calculus proof (Nemo)"

   Each service uses one calculus of `evee-nemo-proof-extractor` (see [Proof minimization](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Proof-minimization)) and needs Nemo (the `nmo` binary), whose path is set in the preferences "Nemo Proofs" or asked for at the first proof. In the same preferences, **Proof generation method** chooses for all four services: a proof optimized for size, depth or weighted size, minimal in the derivation structure of the goal (the default), or Nemo's trace, a single derivation, which is a little faster but may be larger. All services share one module extractor, which is created anew after every change of an ontology; on the full SNOMED CT this takes about 10 s.
6. `evee-protege-concrete-domain-reasoner`, providing the proof services:
   - "PACER Proof, optimized for depth"
   - "PACER Proof, optimized for size"
   - "PACER Proof, optimized for weighted size"

   This jar also adds the concrete domain reasoner PACER (p-admissible concrete domain EL reasoner) to Protégé, and the menu item **Tools → Set up concrete domain (PACER)...**; see [Concrete domains](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Concrete-domains). Its proof services are available only while PACER is the reasoner of the active ontology, and use the running reasoner.

Additionally, each of these jars contains another plugin providing a UI to adjust parameters of the proof services via the `Preferences` menu of Protégé. These preference plugins are:
1. "Elimination Proof (FAME)"
2. "Elimination Proof (LETHE)"
3. "Optimized ELK Proof"
4. "Detailed Proof (LETHE)"
5. "Nemo Proofs"
6. "PACER Proof"

They are contained in the respective jars 1.-6. mentioned above.

The preferences plugins provide functionality to enable/disable each proof service and service-specific preferences that can be changed by the user.

Additionally, Evee provides two plugins to display a `signature selection window`. These plugins are bundled into `evee-protege-core`. The first plugin simply provides the menu `Proofs` in the menu bar of Protégé. The second plugin adds a menu item `Manage signature` under the menu `Proofs`.


### Subpages

The page [Extension points](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Extension-points) contains information on the extension points that the proof services and preference UI's of Evee hook into.

The page [Proof services](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Proof-services) contains information on proof service classes used by Protégé to access the proofs of Evee.

The page [Dynamic proof adapter](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Dynamic-proof-adapter) contains information on the class connecting the underlying Evee proof generators to the proofs of Protégé.

The page [Dynamic Proof Loading UI](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Dynamic-proof-loading-UI) contains information on a loading screen displayed during proof generation.

The page [Preferences manager](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Preferences-manager) contains information on classes related to the preference plugins.

The page [Signature selection window](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Signature-selection-window) contains information on the UI used to select a signature for the proof services.

The most important classes for providing proof services are the ones described in the pages "Proof services" and "Dynamic proof adapter".