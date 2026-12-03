Many proof generators of Evee first compute a **derivation structure**: all inferences that the reasoner found for the goal and the axioms it depends on. A derivation structure usually contains many proofs of the goal. **Proof minimization** selects one proof that is best according to a **measure**, e.g. the smallest or the shallowest one. Most proof services in Protégé ("optimized for size", "optimized for depth", ...) do this with the measures below.

### Recursive measures (efficient)

`MinimalTreeProofGenerator` (in `evee-data`, package `de.tu_dresden.inf.lat.evee.proofs.proofGenerators`) wraps a proof generator, and returns the proof of the goal that is minimal for a given measure (by default the tree size), e.g.:

```java
IProofGenerator<OWLAxiom, OWLOntology> generator = ...; // e.g. ELKProofGenerator or NemoDerivationStructureGenerator
MinimalTreeProofGenerator<OWLAxiom, OWLOntology> minimal = new MinimalTreeProofGenerator<>(generator, new DepthMeasure<>());
minimal.setOntology(ontology);
IProof<OWLAxiom> proof = minimal.getProof(axiom);
```

In `evee-nemo-proof-extractor`, `NemoDerivationStructureGenerator` computes the derivation structure in one of the calculi of the Nemo rule files (`setCalculus`: ELK, envelope, textbook or Hofmann). For each goal it runs Nemo once, on the STAR module of the ontology for the goal's signature plus declarations of the goal's classes (so that the rules know these classes even if the module doesn't mention them), with tracing rules that record every instance of the rules of the calculus, and translates all of them to OWL. The rule files normalise equal nested class expressions to the same null, however often they occur, so that repeated expressions don't multiply the rule instances (on the full SNOMED CT, it roughly halves them for large modules). `NemoProofGenerator` instead takes the single derivation from Nemo's own trace, which is faster but can only be minimized within that one derivation. The trace sometimes derives an auxiliary fact, e.g. that `A` is a class, from an axiom that the proof doesn't need, without the triples of that axiom's class expressions; inferences that therefore can't be translated to OWL are skipped. Each generator keeps its module extractor until `setOntology`. Creating the extractor takes about 10 s on the full SNOMED CT, so generators can share one with `setModuleExtractorCache(cache)`; then `setOntology` keeps it, and the owner of the `ModuleExtractorCache` has to call `clear()` whenever the ontology changes (the Protégé plugin does so on every change of an ontology). Both generators need the path of the `nmo` binary (`setNemoExecPath`), and `cancel()` stops the running Nemo process. Nemo runs in a temporary directory, which is deleted afterwards; its output goes to the debug log, and its end into the exception if Nemo fails.

The calculus `HOFMANN` is the Gentzen-style proof system of M. Hofmann, *Proof-theoretic approach to description-logic* (LICS 2005, Sections 3 and 5), for EL with GCIs. Its sequents `φ ⊑ ψ` relate any two subformulas of the input (the goal's module), so its proofs show complex classes on the left too, e.g. `P ⊓ ∃r.X ⊑ ∃r.P` by rule AndL2. The rules of the paper are Ax (`φ ⊑ φ`), AndL1 and AndL2 (`φ ⊑ ρ ⊢ φ ⊓ ψ ⊑ ρ` and `ψ ⊑ ρ ⊢ φ ⊓ ψ ⊑ ρ`), AndR (`φ ⊑ ψ, φ ⊑ ρ ⊢ φ ⊑ ψ ⊓ ρ`), Ex (`φ ⊑ ψ ⊢ ∃r.φ ⊑ ∃r.ψ`) and Concept (`ρ ⊑ φ, φ ⊑ ψ, ψ ⊑ θ ⊢ ρ ⊑ θ` for a GCI `φ ⊑ ψ`). `hofmann.rls` differs from the paper as follows:
- There are no definitions and no rules DefL/DefR: equivalences are pairs of GCIs, used only through Concept. Concept applies to every GCI of the input, also to a stated `A ⊑ A`.
- In the paper, the GCI of Concept is a side condition; here it is a premise, so that proofs show which axiom they use.
- In the OWL proofs, a stated GCI and the sequent with the same classes are one axiom. So stated GCIs can also be the outer premises of Concept, where the paper would derive the sequent `φ ⊑ ψ` by Concept from `φ ⊑ φ` and `ψ ⊑ ψ`, and minimal proofs can be smaller and look different than in the paper. For example, with `A ⊑ B1 ⊑ B2 ⊑ B3 ⊑ C` and `A ⊑ ∃r.D`, `D ⊑ E`, `∃r.E ⊑ C`, the proof of `A ⊑ C` minimal in size uses the chain (7 axioms: `Concept[A ⊑ B1, B1 ⊑ B2, B2 ⊑ C]` with `B2 ⊑ C` from `Concept[B2 ⊑ B2, B2 ⊑ B3, B3 ⊑ C]`), not the existential (8 axioms, including Ax and Ex), whereas with ELK's calculus it is the other way round.
- Role inclusions `r ⊑ s` are used by rule Ex_⊑ (`φ ⊑ ψ, r ⊑ s ⊢ ∃r.φ ⊑ ∃s.ψ`, where `r ⊑ s` may follow from several role inclusions), not by axioms `∃r.φ ⊑ ∃s.φ` for all subformulas `φ` as in the paper.
- Added rules for `⊤` and `⊥`: Top (`φ ⊑ ⊤`), Bot (`φ ⊑ ⊥ ⊢ φ ⊑ ψ`) and Ex_⊥ (`φ ⊑ ⊥ ⊢ ∃r.φ ⊑ ⊥`).
- Disjointness and domains are rewritten to the GCIs `A ⊓ B ⊑ ⊥` and `∃r.⊤ ⊑ C`, as in the other rule files.
- Role chains and transitivity are not supported. Class expressions other than `⊓`, `∃`, `⊤` and `⊥` are treated as atomic formulas.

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

### Evaluating proofs and inferences

The evaluators in `evee-data` (package `de.tu_dresden.inf.lat.evee.proofs.tools.evaluators`) compute values of a given proof, e.g. its size, depth, redundancy or correctness (`CorrectnessEvaluator`), and the subpackage `inferences` values of single inferences, e.g. `JustificationComplexityEvaluator`, which combines the criteria `C1`–`C12`. `C11LaconicGCICountEvaluator` counts the GCIs (axioms with a complex left-hand side) in a laconic justification of the inference, following Horridge, Parsia and Sattler, *Laconic and precise justifications in OWL* (ISWC 2008): the premises are split into small axioms by the structural transformation (axioms that `OWLAxiomSplitter` doesn't split, such as role inclusions, are kept as they are), a justification of the conclusion is computed from them, and the fresh names are unfolded again. If the justification needs both `C ⊑ D` and `D ⊑ C`, the laconic justification may contain the equivalence `C ≡ D` instead, which is no GCI, so such pairs are not counted.
