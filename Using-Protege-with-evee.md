## Setting up Protege with Evee

1. Install [Protégé](https://protege.stanford.edu/). Evee was developed for and tested with Protégé version 5.6.0.

2. Install both the [protege-proof-explanation](https://github.com/liveontologies/protege-proof-explanation) plugin and the [proof utility library PULi](https://github.com/liveontologies/puli).

3. Copy the .jar files from latest release of evee to the directory `plugins` of your local Protégé installation as shown on [Figure: Install evee plugins on windows](evee-running-windows) for using as-is. _OR_, if you compiled evee yourself, copy each of the new jar files from target directories to the directory `plugins` of your local Protégé installation.

| ![evee-running-windows](https://github.com/user-attachments/assets/8b5a2ba4-df3f-43a4-93f3-3fe8582160d4) |
|---------------------|
| _Figure: Install evee plugins on windows_ |

4. Open (or create) an ontology in Protégé and you are ready use EVEE. 

_**Attention:**_
If an error as shown on [Figure: Error Running evee](evee-running-error) appears, then try upgrading Ubuntu or using an older version of Protégé.

| ![evee-running-error](https://github.com/user-attachments/assets/fb83a8f5-3bbb-4a03-8681-5d59cc283aca) |
|---------------------------------------------------------------------------------------------------------------------------------|
| _Figure: Error Running evee_|


## Generate Explanations
To generate proofs of an infered axiom klick the `?` icon next to an axiom and choose a proof generator e.g. Elimination Proof (LETHE) as shown on [Figure: Proof Generation using evee](evee-proof).

| ![evee-proof](https://github.com/user-attachments/assets/badff0de-7c90-4dfd-b5a9-1ed417097ec4) |
|---------------------|
| _Figure: Proof Generation using evee_ |



## Generate counter examples
 To generate counter examples, first open the Tab Missing Entailment Explanation (Window > Tabs). Enter the subclass axiom you want to generate a counter example for into the `Missing Entailment` input box and klick `add`:

<img width="997" height="718" alt="Screenshot_2026-09-29_17-39-39" src="https://github.com/user-attachments/assets/9dab88e4-bcaa-4e9d-ab5d-3e1c34aab6d4" />

Then klick choose a counter example variant and klick `generate explanation`.

<img width="1433" height="836" alt="Screenshot_2026-09-29_17-40-14" src="https://github.com/user-attachments/assets/6c85e491-8fd0-4aba-b54a-15909e1dc6fd" />


## Using the concrete domain reasoner (WIP)

the concrete domain reasoner is currently under development. You can check out an development version on the branch `concreteDomains`

Annotate the ontology with annotation property `http://tu-dresden.de/inf/lat/evee/cd#concreteDomain` and one of the values `QDiff`, `QMult` or `QLinear`, depending on the concrete domain used.

To add a constraint, add a new class and annotate it with annotation property `http://tu-dresden.de/inf/lat/evee/cd#constraint` and the string constraint as value.

e.g.:

<img width="1105" height="660" alt="Screenshot_2026-09-29_18-05-06" src="https://github.com/user-attachments/assets/60e95908-3b3b-4bdd-afd8-b8f0eb35b694" />




