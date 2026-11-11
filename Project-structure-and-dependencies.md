**Project structure**

Evee has the following project structure

- evee
   - evee-concrete-domains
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
      - evee-protege-concrete-domain-reasoner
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

All dependencies are published on maven central, as well as all modules of Evee that can be used as a library.


The diagram shows the dependencies of the modules of Evee: an arrow from A to B means that A depends on B. Rounded nodes are external Maven artifacts. Hexagons are external tools that have to be installed separately; a dashed arrow means that a module calls such a tool.

- The libraries use OWL API 5. The Protégé plugins are OSGi bundles built against OWL API 4.5, which Protégé provides; each of them depends on `evee-protege-core` and on the library or external artifact it wraps, whose packages it embeds.
- `evee-libs` gathers all libraries into one dependency, and `evee-protege-release` puts all plugins into the release zip (see [Protégé release and Evee libs](https://github.com/de-tu-dresden-inf-lat/evee/wiki/Prot%C3%A9g%C3%A9-release-and-Evee-libs)).
- All libraries depend on `evee-data`, some of them only indirectly, which the diagram shows as a single arrow.
- `lat-scala-dl-tools` is developed in its own repository, but belongs to Evee in spirit.
- Not shown: the OWL API, which all modules use; the reasoner HermiT, which `evee-data`, `evee-elimination-proofs-core_2.12`, `evee-elimination-proofs-lethe_2.12`, `evee-lethe-proof-extractor`, `evee-small-model-generator` and `evee-protege-core` use; and general libraries such as SLF4J/Logback, Guava, Jackson, Apache Commons and JUnit.

```mermaid
flowchart LR
    libs_all["evee-libs"]
    release["evee-protege-release"]

    subgraph plugins["Protégé plugins (OWL API 4.5)"]
        p_fame["evee-protege-elimination-proofs-fame"]
        p_elimlethe["evee-protege-elimination-proofs-lethe"]
        p_elk["evee-protege-elk-proof-extractor"]
        p_lethe["evee-protege-lethe-proof-extractor"]
        p_nemo["evee-protege-nemo-proof-extractor"]
        p_cd["evee-protege-concrete-domain-reasoner"]
        p_small["evee-protege-counterexample-small-model"]
        p_relevant["evee-protege-counterexample-ELKRelevant"]
        p_capi["evee-protege-abduction-capi"]
        p_abdlethe["evee-protege-abduction-lethe"]
    end

    core["evee-protege-core"]

    subgraph libraries["Libraries (OWL API 5)"]
        fame["evee-elimination-proofs-fame_2.12"]
        elimlethe["evee-elimination-proofs-lethe_2.12"]
        elimcore["evee-elimination-proofs-core_2.12"]
        lethe["evee-lethe-proof-extractor"]
        nemo["evee-nemo-proof-extractor"]
        cd["evee-concrete-domains"]
        elk["evee-elk-proof-extractor"]
        small["evee-small-model-generator"]
        cep["counterExampleProvider"]
        md["model-datastructures"]
    end

    data["evee-data"]
    dltools["lat-scala-dl-tools"]

    subgraph maven["External Maven artifacts"]
        x_protege(["Protégé"])
        x_ppe(["protege-proof-explanation"])
        x_gs(["GraphStream"])
        x_capi(["CAPI"])
        x_lethe_abd(["LETHE-abduction"])
        x_fame(["FAME"])
        x_lethe(["LETHE"])
        x_graphviz(["Graphviz"])
        x_elk(["ELK"])
    end

    subgraph tools["External tools"]
        t_spass{{"SPASS"}}
        t_nemo{{"Nemo"}}
    end

    %% invisible links that place the external dependencies to the right of lat-scala-dl-tools
    dltools ~~~ maven
    dltools ~~~ tools

    release --> plugins
    release --> core
    libs_all --> libraries
    libraries --> data

    plugins --> core
    core --> elimcore
    core --> x_protege
    core --> x_ppe
    core --> x_gs

    p_fame --> fame
    p_elimlethe --> elimlethe
    p_elk --> elk
    p_lethe --> lethe
    p_nemo --> nemo
    p_cd --> cd
    p_small --> small
    p_relevant --> cep
    p_capi --> x_capi
    p_capi -.-> t_spass
    p_abdlethe --> x_lethe_abd

    fame --> elimcore
    fame --> x_fame
    elimlethe --> elimcore
    elimlethe --> x_lethe
    elimcore --> x_graphviz
    lethe --> x_lethe
    nemo -.-> t_nemo
    cd --> elk
    elk --> x_elk
    cep --> md
    cep --> x_elk
    md --> dltools
    data --> dltools
```
