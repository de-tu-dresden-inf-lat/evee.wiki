PACER (p-admissible concrete domain EL reasoner) is a reasoner for OWL EL ontologies with **concrete domains**: classes can be defined by constraints on numerical values, e.g. "age > 17". PACER classifies such ontologies like ELK, and also finds the subsumptions that follow from the constraints, e.g. that every element of `age > 64` is in `age > 17`. Evee explains these subsumptions by proofs that contain the steps of the constraint reasoning.

PACER is part of the library `evee-concrete-domains` and the Protégé plugin `evee-protege-concrete-domain-reasoner`. It implements the approach of the paper

C. Alrabbaa, F. Baader, S. Borgwardt, P. Koopmann, A. Kovtunova: **Combining proofs for description logic and concrete domain reasoning**, in: A. Fensel, A. Ozaki, D. Roman, A. Soylu (Eds.), Proceedings of the 7th International Joint Conference on Rules and Reasoning (RuleML+RR), volume 14244 of Lecture Notes in Computer Science, pages 54–69, Oslo, Norway, 2023. Springer.
[doi:10.1007/978-3-031-45072-3_4](https://doi.org/10.1007/978-3-031-45072-3_4)

Extended version: [arXiv:abs/2308.03705](https://arxiv.org/abs/2308.03705)

The paper calls the concrete domains `QDiff` and `QLinear` D<sub>ℚ,diff</sub> and D<sub>ℚ,lin</sub>. `QMult` was added later.

**The prefix `cd:` and the schema ontology.** PACER's annotation properties and the names of its concrete domains are in the namespace `http://tu-dresden.de/inf/lat/evee/cd#`, written `cd:` on this page: `cd:concreteDomain`, `cd:constraint`, `cd:QDiff`, `cd:QMult` and `cd:QLinear`. The schema ontology [https://de-tu-dresden-inf-lat.github.io/evee/cd.owl](https://de-tu-dresden-inf-lat.github.io/evee/cd.owl) declares these names and describes them with labels and comments. Importing it is optional: PACER works without it, and since the schema ontology names no concrete domain and has no constraints, importing it changes no result. It only makes the descriptions available, e.g. in Protégé.

### Writing an ontology with constraints

**Constraints.** A constraint is attached to a class with the annotation property `cd:constraint`, whose value is the constraint as a string. The class then stands for the elements whose values satisfy the constraint. Each data property in a constraint has at most one value per element.

- A class has at most one constraint. Combine constraints by intersections of their classes (`ObjectIntersectionOf`).
- Data properties are written as prefixed names with the prefixes of the ontology (`:age`), as full IRIs in angle brackets (`<http://example.org/ages#age>`), or as plain names in the default namespace (`age`).
- Numbers are decimals (`0.5`, `1e-3`) or fractions (`1/3`), and PACER computes with them exactly.
- `def(x)` says that `x` has a value.

**Concrete domain.** The ontology names the concrete domain of its constraints with the ontology annotation `cd:concreteDomain`. Its value is one of the IRIs `cd:QDiff`, `cd:QMult` and `cd:QLinear`, or one of the strings `"QDiff"`, `"QMult"` and `"QLinear"`. An ontology without this annotation uses the concrete domain that its imports name, if they agree. If no ontology names one, PACER reasons like ELK.

All three concrete domains are over the rational numbers. They differ in the constraints that can be written (`x`, `y` are data properties, `c` is a number):

| Concrete domain | Constraints | Examples |
|---|---|---|
| `QDiff` | `x = c`, `x > c`, `x + c = y`, `x - c = y`, `def(x)` | `:age > 17`, `:end - 2 = :start` |
| `QMult` | `x = c`, `x < c`, `c * x = y` (also `x * c = y`) with a factor `c > 0`, `def(x)` | `:weight < 80`, `2 * :radius = :diameter` |
| `QLinear` | `a1 * x1 + ... + an * xn = c` with different data properties `x1`, ..., `xn`, `def(x)` | `:water + :milk - :total = 0`, `0.5 * :x - :y = 1` |

- In `QMult`, the values can also be 0 or negative; only the factors must be positive. For example, `4 * :x = :x` holds exactly if `x` is 0.
- In `QLinear`, a coefficient 1 can be omitted, and `-` subtracts. A coefficient must not be 0; use `def(x)` instead.

**Example** (OWL functional syntax). PACER derives that `Senior` is a subclass of `Adult`, that `Adult` is a subclass of `HasAge`, and that `Patient1` is a subclass of `Senior`, `Adult` and `HasAge`:

```
Prefix(:=<http://example.org/ages#>)
Prefix(cd:=<http://tu-dresden.de/inf/lat/evee/cd#>)

Ontology(<http://example.org/ages>
    Import(<https://de-tu-dresden-inf-lat.github.io/evee/cd.owl>)
    Annotation(cd:concreteDomain cd:QDiff)

    Declaration(Class(:Adult))
    Declaration(Class(:Senior))
    Declaration(Class(:Age70))
    Declaration(Class(:HasAge))
    Declaration(Class(:Person))
    Declaration(Class(:Patient1))
    Declaration(DataProperty(:age))

    AnnotationAssertion(cd:constraint :Adult ":age > 17")
    AnnotationAssertion(cd:constraint :Senior ":age > 64")
    AnnotationAssertion(cd:constraint :Age70 ":age = 70")
    AnnotationAssertion(cd:constraint :HasAge "def(:age)")

    SubClassOf(:Patient1 ObjectIntersectionOf(:Person :Age70))
)
```

### Using PACER in Protégé

The plugin `evee-protege-concrete-domain-reasoner` is part of the Evee release for Protégé; see [Using Protege with evee](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Using-Protege-with-evee). For the proofs, it needs the plugins protege-proof-explanation and PULi, like the other proof services of Evee.

1. **Set up the ontology:** choose **Tools → Set up concrete domain (PACER)...** and select the concrete domain. This declares the annotation properties, sets `cd:concreteDomain` and adds the prefix `cd:`. Optionally, it also imports the schema ontology. These changes can be undone, except for the prefix.
2. **Write constraints:** create a class for each constraint and annotate it with `cd:constraint`, e.g.:

   ![A class with a constraint in Protégé](https://github.com/user-attachments/assets/60e95908-3b3b-4bdd-afd8-b8f0eb35b694)

3. **Reason:** choose **Reasoner → PACER** and start the reasoner. After changes, synchronise it as usual. If a constraint cannot be read, a dialog names the constraint and its class.
4. **Explain:** click the `?` next to an inferred axiom and choose one of the proof services "PACER Proof, optimized for depth", "PACER Proof, optimized for size" and "PACER Proof, optimized for weighted size". They are available while PACER is the reasoner of the ontology, and explain its results at the last synchronisation.

**Auxiliary classes.** Proofs can contain constraints that no class of the ontology has, e.g. a value `:y = 6` that PACER derived from other constraints. For these, the proofs contain *auxiliary classes*, which exist only in the proof, never in the ontology. They are named after their constraint, so Protégé shows them as `':y = 6'`.

To show the classes of the ontology by their constraints too, choose **View → Render by annotation property → cd:constraint** (or configure it under **View → Custom rendering**). Protégé 5.6.9 then shows the auxiliary classes with extra quotes, e.g. `'\':y = 6\''`, which is a bug of Protégé.

**Preferences.** Each proof service minimises over alternative derivations of the constraints. In **Preferences → Explanations → Proofs → PACER Proof**, two limits trade the quality of the proofs for time:
- **All elimination orders (QLinear) up to** *n* **variables** (default 4): up to this many variables, the Gaussian elimination is tried in every order of the variables (*n*! orders), and the proof uses the best; above, only one order.
- **All derivation paths (QDiff, QMult) up to** *n* **variables** (default 6): up to this many variables, all derivations along paths between the variables are considered, whose number can grow exponentially; above, fewer.

### Using PACER as a library

Add the dependency `io.github.de-tu-dresden-inf-lat:evee-concrete-domains`. PACER is an `OWLReasoner` (OWL API 5); the proofs are `IProof<OWLAxiom>` as for the other proof generators of Evee:

```java
OWLReasoner reasoner = new OWLCDReasonerFactory().createReasoner(ontology);
reasoner.precomputeInferences(InferenceType.CLASS_HIERARCHY);

OWLCDProofGenerator generator = new OWLCDProofGenerator((ELKCDReasoner<CDConstraint>) reasoner);
MinimalTreeProofGenerator<OWLAxiom, OWLOntology> minimal = new MinimalTreeProofGenerator<>(generator,
        new ConstraintSizeWeightedTreeSizeMeasure(generator.constraints()));
minimal.setOntology(ontology);
IProof<OWLAxiom> derivations = generator.getProof(axiom); // all derivations
IProof<OWLAxiom> proof = minimal.getProof(axiom); // minimal proof
```

`setOntology` (here called through `minimal`) tells the generator which ontology to prove axioms of. If this is the ontology of the given reasoner, the generator uses that reasoner in its current state: after changes to the ontology, call `reasoner.flush()` first (in buffering mode). The reasoner stays running when the generator is disposed. With `null` instead of a reasoner, or if `setOntology` is called with another ontology, the generator creates its own reasoner for that ontology, which `generator.dispose()` disposes of.

`ConstraintSizeWeightedTreeSizeMeasure` makes `MinimalTreeProofGenerator` return the proof with the smallest tree size weighted by the sizes of the axioms (as `OWLAxiomSizeWeightedTreeSizeMeasure`), except that a class with a constraint counts with the size of its constraint instead of 1. The size of a constraint is its number of symbols, without the factors 1 and -1: e.g. `x + 5 = y` has size 5, `3 * x + 4 * y = 22` has size 7, and `def(x)` has size 2. The measure needs the constraints of the classes in the proofs, which `generator.constraints()` gives: those of the ontology and of the auxiliary classes. Other measures are described on the page [Proof minimization](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Proof-minimization).

To import the schema ontology without network, add `CDSchema.IRI_MAPPER` to the IRI mappers of the `OWLOntologyManager`, or load the copy in the library with `CDSchema.loadInto(manager)`.

### Limitations

- PACER reasons in OWL EL, as ELK does. Other questions to the reasoner, e.g. about data property values, get ELK's answers.
- The constraints are only read from the `cd:constraint` annotations. OWL data property axioms and data property restrictions are not used for the concrete domain ([#64](https://github.com/de-tu-dresden-inf-lat/evee/issues/64)).
- New concrete domains cannot be added by plugins yet ([#65](https://github.com/de-tu-dresden-inf-lat/evee/issues/65)).
- Counterexamples and abduction do not take the constraints into account ([#66](https://github.com/de-tu-dresden-inf-lat/evee/issues/66) for counterexamples).
