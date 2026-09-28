1. Install [Protégé](https://protege.stanford.edu/). Evee was developed for and tested with Protégé version 5.6.0.

2. Install both the [protege-proof-explanation](https://github.com/liveontologies/protege-proof-explanation) plugin and the [proof utility library PULi](https://github.com/liveontologies/puli).

3. Copy the .jar files from latest release of evee to the directory `plugins` of your local Protégé installation as shown on [Figure: Install evee plugins on windows](evee-running-windows) for using as-is. _OR_, if you compiled evee yourself, copy each of the new jar files from target directories to the directory `plugins` of your local Protégé installation.

| ![evee-running-windows](https://github.com/user-attachments/assets/8b5a2ba4-df3f-43a4-93f3-3fe8582160d4) |
|---------------------|
| _Figure: Install evee plugins on windows_ |

4. Open (or create) an ontology in Protégé and you are ready use EVEE. To generate proofs of an axiom klick the `?` icon next to an axiom and choose a proof generator e.g. Elimination Proof (LETHE) as shown on [Figure: Proof Generation using evee](evee-proof). To generate counter examples open the Tab `Missing Entailment Explanation` (Window > Tabs).

| ![evee-proof](https://github.com/user-attachments/assets/badff0de-7c90-4dfd-b5a9-1ed417097ec4) |
|---------------------|
| _Figure: Proof Generation using evee_ |

_**Attention:**_
If an error as shown on [Figure: Error Running evee](evee-running-error) appears, then try upgrading Ubuntu or using an older version of Protégé.

| ![evee-running-error](https://github.com/user-attachments/assets/fb83a8f5-3bbb-4a03-8681-5d59cc283aca) |
|---------------------------------------------------------------------------------------------------------------------------------|
| _Figure: Error Running evee_|