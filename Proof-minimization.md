Many proof generators of Evee first compute a **derivation structure**: all inferences that the reasoner found for the goal and the axioms it depends on. A derivation structure usually contains many proofs of the goal. **Proof minimization** selects one proof that is best according to a **measure**, e.g. the smallest or the shallowest one. Most proof services in Protégé ("optimized for size", "optimized for depth", ...) do this with the measures below.

### Recursive measures (efficient)

`MinimalTreeProofGenerator` (in `evee-data`, package `de.tu_dresden.inf.lat.evee.proofs.proofGenerators`) wraps a proof generator, and returns the proof of the goal that is minimal for a given measure (by default the tree size), e.g.:

```java
IProofGenerator<OWLAxiom, OWLOntology> generator = ...; // e.g. ELKProofGenerator or NemoDerivationStructureGenerator
MinimalTreeProofGenerator<OWLAxiom, OWLOntology> minimal = new MinimalTreeProofGenerator<>(generator, new DepthMeasure<>());
minimal.setOntology(ontology);
IProof<OWLAxiom> proof = minimal.getProof(axiom);
```

In `evee-nemo-proof-extractor`, `NemoDerivationStructureGenerator` computes the derivation structure in one of the calculi of the Nemo rule files (`setCalculus`: ELK, envelope or textbook). For each goal it runs Nemo once, on the STAR module of the ontology for the goal's signature plus declarations of the goal's classes (so that the rules know these classes even if the module doesn't mention them), with tracing rules that record every instance of the rules of the calculus, and translates all of them to OWL. The rule files normalise equal nested class expressions to the same null, however often they occur, so that repeated expressions don't multiply the rule instances (on the full SNOMED CT, it roughly halves them for large modules). `NemoProofGenerator` instead takes the single derivation from Nemo's own trace, which is faster but can only be minimized within that one derivation. Both generators need the path of the `nmo` binary (`setNemoExecPath`), and `cancel()` stops the running Nemo process. Nemo runs in a temporary directory, which is deleted afterwards; its output goes to the debug log, and its end into the exception if Nemo fails.

The measures are *recursive* (`IRecursiveMeasure`): the value of a proof is computed from the values of the proofs of the premises of its last inference (`edgeValue`), starting with the axioms that have no inference (`leafValue`). They measure the proof as a tree, so an axiom that is used several times in the proof counts several times. For such measures, `MinimalProofExtractor` finds a minimal proof with a variant of Dijkstra's algorithm, in polynomial time in the size of the derivation structure.

| Measure | Module | Value of a proof |
|---|---|---|
| `TreeSizeMeasure` | `evee-data` | the number of nodes of the proof as a tree (the default) |
| `DepthMeasure` | `evee-data` | the number of axioms on the longest path from the goal to a leaf |
| `OWLAxiomSizeWeightedTreeSizeMeasure` | `evee-data` | the tree size, where each axiom counts with its size: the number of names and operators in it (`OWLAxiomSizeMeasurer`) |
| `ConstraintSizeWeightedTreeSizeMeasure` | `evee-concrete-domains` | as the previous one, but a class with a constraint counts with the size of its constraint; see [Concrete domains](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Concrete-domains) |

Other ways to use them:
- `TreeProofGenerator` has static methods that minimize a given derivation structure: `getMinimalTreeSizeProof`, `getMinimalDepthProof` and `getMinimalWeightedTreeSizeProof`.
- `OWLSignatureBasedMinimalTreeProofGenerator`, and the "condensed" methods of `TreeProofGenerator`, treat the axioms whose names are all in a given signature as known, i.e. as leaves that need no proof. The proof services in Protégé use `OWLSignatureBasedMinimalTreeProofGenerator`, with the tree size, when the user has chosen known names in the signature selection window (**Proofs → Manage signature**).
- `RecursiveProofEvaluator` computes the value of a given proof for a recursive measure.

New measures implement `IRecursiveMeasure`: `leafValue` for an axiom without inference, `edgeValue` for an inference from the values of its premises, and a description.

### Size of the proof as a hypergraph (inefficient)

The size of a proof as a hypergraph counts each axiom once, even if the proof uses it several times. This is not a recursive measure. `MinimalHypergraphProofExtractor.makeUnique` computes a proof with the fewest inferences, but it does so by enumerating all combinations of inferences in the derivation structure, which takes exponential time and memory. Already for derivation structures with a few hundred inferences it may not finish. It is used by `ELKProofGenerator.getMinimalHyperProof` and by `TreeProofGenerator.getTreeUnravelOfMinHypProof`. The proof services "optimized for size" in Protégé minimize the tree size instead.

The elimination proofs (`evee-elimination-proofs`) search for proofs in a different way, with their own measures (package `de.tu_dresden.inf.lat.evee.eliminationProofs.minimal`), which this page does not cover.
