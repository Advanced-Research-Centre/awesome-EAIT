# Awesome EAIT (Experimental Algorithmic Information Theory) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of research articles and resources on Experimental Algorithmic Information Theory (EAIT).

Algorithmic information theory (AIT) measures the information in an individual object by the length of the shortest program that produces it. This quantity, Kolmogorov complexity, is uncomputable. *Experimental* AIT studies what can still be learned by computation: enumerating small machines, estimating algorithmic probability, bounding complexity by compression, and applying these estimates to real data.

This list covers EAIT together with the broader theory it rests on. Entries within each section are in chronological order. New to the field? Begin with [Surveys and Tutorials](#surveys-and-tutorials).

## Contents

- [Foundations](#foundations)
- [Surveys and Tutorials](#surveys-and-tutorials)
- [Books](#books)
- [Estimating Algorithmic Complexity](#estimating-algorithmic-complexity)
  - [Coding Theorem and Block Decomposition Methods](#coding-theorem-and-block-decomposition-methods)
  - [Compression-Based Methods](#compression-based-methods)
  - [Concrete Reference Machines](#concrete-reference-machines)
- [Small Machines and Uncomputability](#small-machines-and-uncomputability)
  - [Busy Beavers](#busy-beavers)
  - [Halting and Omega](#halting-and-omega)
  - [Small Universal Systems](#small-universal-systems)
- [Resource-Bounded Complexity](#resource-bounded-complexity)
- [Universal Induction and Intelligence](#universal-induction-and-intelligence)
- [Minimum Description Length and Algorithmic Statistics](#minimum-description-length-and-algorithmic-statistics)
- [Quantum Algorithmic Information](#quantum-algorithmic-information)
  - [Quantum Kolmogorov Complexity](#quantum-kolmogorov-complexity)
  - [Quantum Computing for EAIT](#quantum-computing-for-eait)
- [Applications](#applications)
  - [Simplicity Bias](#simplicity-bias)
  - [Machine Learning](#machine-learning)
  - [Causality and Dynamical Systems](#causality-and-dynamical-systems)
  - [Networks and Graphs](#networks-and-graphs)
  - [Biology](#biology)
  - [Cognition and Psychology](#cognition-and-psychology)
  - [Physics](#physics)
- [Software](#software)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
- [Courses and Lecture Notes](#courses-and-lecture-notes)
- [Talks and Articles](#talks-and-articles)
- [People and Groups](#people-and-groups)
- [Venues and Communities](#venues-and-communities)

## Foundations

- [On Computable Numbers, with an Application to the Entscheidungsproblem](https://doi.org/10.1112/plms/s2-42.1.230) - Turing (1937). Introduces the Turing machine and the universal machine on which AIT is built.
- [A Formal Theory of Inductive Inference, Part I](https://doi.org/10.1016/s0019-9958(64)90223-2) and [Part II](https://doi.org/10.1016/s0019-9958(64)90131-7) - Solomonoff (1964). Introduces algorithmic probability as a universal prior for prediction.
- [Three Approaches to the Quantitative Definition of Information](https://doi.org/10.1080/00207166808803030) - Kolmogorov (1968 reprint; first published 1965). Contrasts combinatorial, probabilistic and algorithmic definitions of information.
- [On the Length of Programs for Computing Finite Binary Sequences](https://doi.org/10.1145/321356.321363) - Chaitin (1966). Studies program size on Turing machines as a measure of the complexity of strings.
- [The Definition of Random Sequences](https://doi.org/10.1016/s0019-9958(66)80018-9) - Martin-Löf (1966). Defines randomness of individual sequences as passing all effective statistical tests.
- [The Complexity of Finite Objects and the Development of the Concepts of Information and Randomness by Means of the Theory of Algorithms](https://doi.org/10.1070/rm1970v025n06abeh001269) - Zvonkin, Levin (1970). Early systematic account of complexity, universal semimeasures and randomness.
- [A Theory of Program Size Formally Identical to Information Theory](https://doi.org/10.1145/321892.321894) - Chaitin (1975). Develops self-delimiting program size, which obeys analogues of Shannon's identities, and the halting probability.
- [Algorithmic Information Theory](https://doi.org/10.1147/rd.214.0350) - Chaitin (1977). Overview of the program-size approach by one of its founders.
- [Complexity-Based Induction Systems: Comparisons and Convergence Theorems](https://doi.org/10.1109/tit.1978.1055913) - Solomonoff (1978). Proves convergence of predictions made with the universal prior.
- [Randomness Conservation Inequalities; Information and Independence in Mathematical Theories](https://doi.org/10.1016/S0019-9958(84)80060-1) - Levin (1984). Shows that algorithmic information cannot be significantly increased by random or computable processing.
- [Logical Depth and Physical Complexity](https://doi.org/10.1093/oso/9780198537748.003.0008) - Bennett (1990 reprint; first published 1988). Measures organized complexity by the running time of near-shortest programs.
- [The Discovery of Algorithmic Probability](https://doi.org/10.1006/jcss.1997.1500) - Solomonoff (1997). First-hand history of how the idea emerged.
- [Information Distance](https://doi.org/10.1109/18.681318) - Bennett, Gács, Li, Vitányi, Zurek (1998). Defines a universal distance between objects, the basis of later compression distances.
- [Conditional Kolmogorov Complexity and Universal Probability](https://arxiv.org/abs/1206.0983) - Vitányi (2012). Examines the coding theorem in its conditional form.

## Surveys and Tutorials

- [Kolmogorov's Contributions to Information Theory and Algorithmic Complexity](https://doi.org/10.1214/aop/1176991250) - Cover, Gács, Gray (1989). Places algorithmic complexity within Kolmogorov's wider work.
- [Shannon Information and Kolmogorov Complexity](https://arxiv.org/abs/cs/0410002) - Grünwald, Vitányi (2004). Side-by-side comparison of the two theories of information.
- [Algorithmic Information Theory](https://arxiv.org/abs/0809.2754) - Grünwald, Vitányi (2008). Accessible introduction with an eye to philosophical questions.
- [Kolmogorov Complexity in Perspective, Part I: Information Theory and Randomness](https://doi.org/10.1007/978-94-017-9217-2_3) - Ferbus-Zanda, Grigorieff (2014). Survey of the definitions and their link to randomness.
- [Around Kolmogorov Complexity: Basic Notions and Results](https://arxiv.org/abs/1504.04955) - Shen (2015). Compact, technically careful tour of the core results.
- [A Review of Methods for Estimating Algorithmic Complexity: Options, Challenges, and New Directions](https://doi.org/10.3390/e22060612) - Zenil (2020). Compares practical estimation methods; the most direct entry point to EAIT.

## Books

- [A New Kind of Science](https://www.wolframscience.com/nks/) - Wolfram (2002). Systematic computer experiments on simple programs, free to read online.
- [Information and Randomness: An Algorithmic Perspective](https://doi.org/10.1007/978-3-662-04978-5) - Calude (2nd ed., 2002). Mathematical treatment of program-size complexity and random sequences.
- [Universal Artificial Intelligence](https://doi.org/10.1007/b138233) - Hutter (2005). Combines algorithmic probability with sequential decision theory in the AIXI model.
- [Statistical and Inductive Inference by Minimum Message Length](https://doi.org/10.1007/0-387-27656-4) - Wallace (2005). Reference text on the MML approach to inference.
- [Elements of Information Theory](https://doi.org/10.1002/047174882X) - Cover, Thomas (2nd ed., 2005). Standard information theory textbook with a chapter on Kolmogorov complexity.
- [Randomness and Complexity, from Leibniz to Chaitin](https://doi.org/10.1142/6577) - Calude, ed. (2007). Collected essays that include early experimental work on short strings.
- [The Minimum Description Length Principle](https://doi.org/10.7551/mitpress/4643.001.0001) - Grünwald (2007). Comprehensive treatment of MDL.
- [Algorithmic Randomness and Complexity](https://doi.org/10.1007/978-0-387-68441-3) - Downey, Hirschfeldt (2010). Advanced reference on randomness and computability.
- [Randomness Through Computation](https://doi.org/10.1142/7973) - Zenil, ed. (2011). Researchers answer shared questions about randomness.
- [A Computable Universe](https://doi.org/10.1142/8306) - Zenil, ed. (2011). Essays on nature as computation.
- [Kolmogorov Complexity and Algorithmic Randomness](https://doi.org/10.1090/surv/220) - Shen, Uspensky, Vereshchagin (2017). Graduate-level text covering theory and applications.
- [An Introduction to Kolmogorov Complexity and Its Applications](https://doi.org/10.1007/978-3-030-11298-1) - Li, Vitányi (4th ed., 2019). The standard textbook of the field.
- [Methods and Applications of Algorithmic Complexity](https://doi.org/10.1007/978-3-662-64985-5) - Zenil, Soler-Toscano, Gauvrit (2022). Book-length treatment of estimation beyond lossless compression.
- [Algorithmic Information Dynamics](https://doi.org/10.1017/9781108596619) - Zenil, Kiani, Tegnér (2023). Applies complexity estimates to causality in dynamical and living systems.
- [An Introduction to Universal Artificial Intelligence](https://doi.org/10.1201/9781003460299) - Hutter, Quarel, Catt (2024). Textbook introduction to universal prediction and AIXI.

## Estimating Algorithmic Complexity

### Coding Theorem and Block Decomposition Methods

The Coding Theorem Method (CTM) estimates the complexity of short strings from how often small machines output them. The Block Decomposition Method (BDM) extends these estimates to larger objects.

- [On the Kolmogorov-Chaitin Complexity for Short Sequences](https://doi.org/10.1142/9789812770837_0006) - Delahaye, Zenil (2007). Early proposal to assess short strings through the outputs of small abstract machines.
- [On the Algorithmic Nature of the World](https://doi.org/10.1142/9789814295482_0017) - Zenil, Delahaye (2011). Compares output distributions of simple machines with patterns in real-world data.
- [Numerical Evaluation of Algorithmic Complexity for Short Strings: A Glance into the Innermost Structure of Randomness](https://doi.org/10.1016/j.amc.2011.10.006) - Delahaye, Zenil (2012). Uses the coding theorem and Turing machine enumeration to produce numerical estimates. [arXiv](https://arxiv.org/abs/1101.4795).
- [Correspondence and Independence of Numerical Evaluations of Algorithmic Information Measures](https://doi.org/10.3233/com-13019) - Soler-Toscano, Zenil, Delahaye, Gauvrit (2013). Tests CTM estimates against program-size measures and logical depth. [arXiv](https://arxiv.org/abs/1211.4891).
- [Calculating Kolmogorov Complexity from the Output Frequency Distributions of Small Turing Machines](https://doi.org/10.1371/journal.pone.0096223) - Soler-Toscano, Zenil, Delahaye, Gauvrit (2014). Extends the calculation to a large set of 5-state, 2-symbol machines.
- [Two-Dimensional Kolmogorov Complexity and an Empirical Validation of the Coding Theorem Method by Compressibility](https://doi.org/10.7717/peerj-cs.23) - Zenil, Soler-Toscano, Delahaye, Gauvrit (2015). Generalizes CTM to arrays using two-dimensional Turing machines.
- [A Decomposition Method for Global Evaluation of Shannon Entropy and Local Estimations of Algorithmic Complexity](https://doi.org/10.3390/e20080605) - Zenil, Hernández-Orozco, Kiani, Soler-Toscano, Rueda-Toicen, Tegnér (2018). Main reference for BDM, including its properties and error behavior. [arXiv](https://arxiv.org/abs/1609.00110).
- [Coding-Theorem Like Behaviour and Emergence of the Universal Distribution from Resource-Bounded Algorithmic Probability](https://doi.org/10.1080/17445760.2018.1448932) - Zenil, Badillo, Hernández-Orozco, Hernández-Quiroz (2018). Examines output distributions of models below Turing universality. [arXiv](https://arxiv.org/abs/1711.01711).
- [An Additively Optimal Interpreter for Approximating Kolmogorov Prefix Complexity](https://arxiv.org/abs/2407.21162) - Leyva-Acosta, Acuña Yeomans, Hernández-Quiroz (2024). Studies a high-level language as the reference machine for CTM.
- [Tighter Bounds for Algorithmic Complexity Estimation Using a Reusable Code-Based Block Decomposition Method](https://arxiv.org/abs/2606.23471) - Sakabe, Abrahão, Hernández-Orozco, Gudwin, Zenil (2026). Improves BDM by exploiting dependencies between blocks.

### Compression-Based Methods

- [On the Complexity of Finite Sequences](https://doi.org/10.1109/tit.1976.1055501) - Lempel, Ziv (1976). Defines a computable complexity based on the number of distinct phrases in a sequence.
- [A Universal Algorithm for Sequential Data Compression](https://doi.org/10.1109/tit.1977.1055714) - Ziv, Lempel (1977). Introduces LZ77, the ancestor of many compressors used as complexity proxies.
- [Easily Calculable Measure for the Complexity of Spatiotemporal Patterns](https://doi.org/10.1103/physreva.36.842) - Kaspar, Schuster (1987). Widely used procedure for computing Lempel-Ziv complexity.
- [Language Trees and Zipping](https://doi.org/10.1103/physrevlett.88.048702) - Benedetto, Caglioti, Loreto (2002). Uses standard file compressors to identify languages and authorship.
- [The Similarity Metric](https://doi.org/10.1109/TIT.2004.838101) - Li, Chen, Li, Ma, Vitányi (2004). Introduces the normalized information distance. [arXiv](https://arxiv.org/abs/cs/0111054).
- [Towards Parameter-Free Data Mining](https://doi.org/10.1145/1014052.1014077) - Keogh, Lonardi, Ratanamahatana (2004). Applies compression to clustering, classification and anomaly detection.
- [Clustering by Compression](https://doi.org/10.1109/tit.2005.844059) - Cilibrasi, Vitányi (2005). Develops the normalized compression distance and tests it across domains. [arXiv](https://arxiv.org/abs/cs/0312044).
- [The Google Similarity Distance](https://doi.org/10.1109/tkde.2007.48) - Cilibrasi, Vitányi (2007). Derives semantic distance from search page counts. [arXiv](https://arxiv.org/abs/cs/0412098).

### Concrete Reference Machines

- [Binary Lambda Calculus and Combinatory Logic](https://doi.org/10.1142/9789812770837_0014) - Tromp (2007). Encodes lambda terms as bits, giving a small universal machine with concrete complexity bounds.

## Small Machines and Uncomputability

### Busy Beavers

- [On Non-Computable Functions](https://doi.org/10.1002/j.1538-7305.1962.tb00480.x) - Radó (1962). Defines the Busy Beaver game.
- [Computer Studies of Turing Machine Problems](https://doi.org/10.1145/321264.321270) - Lin, Radó (1965). Solves the 3-state case with computer assistance.
- [The Determination of the Value of Radó's Noncomputable Function Σ(k) for Four-State Turing Machines](https://doi.org/10.1090/s0025-5718-1983-0689479-6) - Brady (1983). Settles the 4-state case.
- [Busy Beaver Competition and Collatz-Like Problems](https://doi.org/10.1007/bf01409968) - Michel (1993). Connects the behavior of record-setting machines to Collatz-like functions.
- [The Busy Beaver Competition: A Historical Survey](https://arxiv.org/abs/0906.3749) - Michel (2009, updated since). Detailed record of results and techniques.
- [A Relatively Small Turing Machine Whose Behavior Is Independent of Set Theory](https://doi.org/10.25088/complexsystems.25.4.297) - Yedidia, Aaronson (2016). Constructs an explicit machine whose behavior cannot be settled in ZFC, assuming a consistent stronger theory.
- [The Busy Beaver Frontier](https://doi.org/10.1145/3427361.3427369) - Aaronson (2020). Survey of results, conjectures and open problems.
- [Skelet #17 and the Fifth Busy Beaver Number](https://arxiv.org/abs/2407.02426) - Xu (2024). Proves that one of the hardest 5-state machines never halts.
- [Determination of the Fifth Busy Beaver Value](https://doi.org/10.1145/3798129.3806376) - The bbchallenge Collaboration (2026). Proves S(5) = 47,176,870 with a formally verified proof. [arXiv](https://arxiv.org/abs/2509.12337).

### Halting and Omega

- [Computing a Glimpse of Randomness](https://doi.org/10.1080/10586458.2002.10504481) - Calude, Dinneen, Shu (2002). Computes exact initial bits of a halting probability.
- [Exact Approximations of Omega Numbers](https://doi.org/10.1142/s0218127407018130) - Calude, Dinneen (2007). Extends these computations to further Omega numbers.
- [Most Programs Stop Quickly or Never Halt](https://doi.org/10.1016/j.aam.2007.01.001) - Calude, Stay (2008). Gives a probabilistic basis for cutting off long-running programs in experiments.
- [A Statistical Anytime Algorithm for the Halting Problem](https://doi.org/10.3233/com-190250) - Calude, Dumitrescu (2020). Develops a statistical approach to deciding when to stop waiting.

### Small Universal Systems

- [Universality in Elementary Cellular Automata](https://doi.org/10.25088/complexsystems.15.1.1) - Cook (2004). Proves that Rule 110 is universal.
- [The Complexity of Small Universal Turing Machines: A Survey](https://doi.org/10.1016/j.tcs.2008.09.051) - Woods, Neary (2009). Reviews how small a universal machine can be.

## Resource-Bounded Complexity

- [Superoptimizer: A Look at the Smallest Program](https://doi.org/10.1145/36205.36194) - Massalin (1987). Finds the shortest machine code for a function by exhaustive search.
- [Resource-Bounded Kolmogorov Complexity Revisited](https://doi.org/10.1007/bfb0023452) - Buhrman, Fortnow (1997). Studies complexity under time limits and its links to complexity classes.
- [The Fastest and Shortest Algorithm for All Well-Defined Problems](https://doi.org/10.1142/s0129054102001199) - Hutter (2002). Constructs an asymptotically near-optimal algorithm by searching over proofs.
- [The Speed Prior: A New Simplicity Measure Yielding Near-Optimal Computable Predictions](https://doi.org/10.1007/3-540-45435-7_15) - Schmidhuber (2002). Replaces the universal prior with one that favors fast programs.
- [Optimal Ordered Problem Solver](https://doi.org/10.1023/b:mach.0000015880.99707.b2) - Schmidhuber (2004). Program search that reuses solutions to earlier tasks.
- [Power from Random Strings](https://doi.org/10.1137/050628994) - Allender, Buhrman, Koucký, van Melkebeek, Ronneburger (2006). Shows the computational power of access to sets of high-complexity strings.
- [On One-Way Functions and Kolmogorov Complexity](https://doi.org/10.1109/focs46700.2020.00118) - Liu, Pass (2020). Ties the existence of one-way functions to the average-case hardness of time-bounded complexity. [arXiv](https://arxiv.org/abs/2009.11514).

## Universal Induction and Intelligence

- [A Theory of Universal Artificial Intelligence Based on Algorithmic Complexity](https://arxiv.org/abs/cs/0004001) - Hutter (2000). Introduces the AIXI agent.
- [Universal Intelligence: A Definition of Machine Intelligence](https://doi.org/10.1007/s11023-007-9079-x) - Legg, Hutter (2007). Defines intelligence as complexity-weighted performance across environments.
- [A Philosophical Treatise of Universal Induction](https://doi.org/10.3390/e13061076) - Rathmanner, Hutter (2011). Examines Solomonoff induction as an answer to the problem of induction.
- [A Monte-Carlo AIXI Approximation](https://doi.org/10.1613/jair.3125) - Veness, Ng, Hutter, Uther, Silver (2011). Practical approximation of AIXI tested on small games.
- [An Approximation of the Universal Intelligence Measure](https://doi.org/10.1007/978-3-642-44958-1_18) - Legg, Veness (2013). Turns the universal intelligence definition into a runnable test.
- [On the Computability of Solomonoff Induction and Knowledge-Seeking](https://doi.org/10.1007/978-3-319-24486-0_24) - Leike, Hutter (2015). Locates these ideals in the arithmetical hierarchy.
- [Bad Universal Priors and Notions of Optimality](https://arxiv.org/abs/1510.04931) - Leike, Hutter (2015). Shows how strongly AIXI depends on the choice of universal machine.
- [On the Measure of Intelligence](https://arxiv.org/abs/1911.01547) - Chollet (2019). Frames intelligence as skill-acquisition efficiency, using AIT, and introduces ARC.
- [Learning Universal Predictors](https://arxiv.org/abs/2401.14953) - Grau-Moya et al. (2024). Trains neural networks on data from universal Turing machines to approximate Solomonoff induction.
- [Can Complexity and Uncomputability Explain Intelligence? SuperARC](https://arxiv.org/abs/2503.16743) - Hernández-Espinosa, Ozelim, Abrahão, Zenil (2025). Proposes an intelligence test based on recursive compression.
- [Large Language Models as Computable Approximations to Solomonoff Induction](https://arxiv.org/abs/2505.15784) - Wan, Mei (2025). Argues for a formal link between language models and universal prediction.
- [Large Language Models Are Shannon Lossy Compressors Not Solomonoff Induction Estimators](https://arxiv.org/abs/2601.05280) - Zenil, Uthamacumaran, Ozelim (2026). Argues the opposing view.

## Minimum Description Length and Algorithmic Statistics

- [An Information Measure for Classification](https://doi.org/10.1093/comjnl/11.2.185) - Wallace, Boulton (1968). Origin of the minimum message length principle.
- [Modeling by Shortest Data Description](https://doi.org/10.1016/0005-1098(78)90005-5) - Rissanen (1978). Origin of the minimum description length principle.
- [Algorithmic Statistics](https://doi.org/10.1109/18.945257) - Gács, Tromp, Vitányi (2001). Develops sufficient statistics for individual data. [arXiv](https://arxiv.org/abs/math/0006233).
- [Sophistication Revisited](https://doi.org/10.1007/3-540-45061-0_23) - Antunes, Fortnow (2003). Revisits a measure of the structured, non-random part of an object.
- [Kolmogorov's Structure Functions and Model Selection](https://doi.org/10.1109/tit.2004.838346) - Vereshchagin, Vitányi (2004). Gives an algorithmic foundation for model selection.
- [A Tutorial Introduction to the Minimum Description Length Principle](https://arxiv.org/abs/math/0406077) - Grünwald (2004). Gentle first read, followed by a technical part.
- [Minimum Description Length Revisited](https://doi.org/10.1142/s2661335219300018) - Grünwald, Roos (2019). Updates the MDL picture with later developments.

## Quantum Algorithmic Information

### Quantum Kolmogorov Complexity

- [Quantum Kolmogorov Complexity](https://doi.org/10.1109/ccc.2000.856755) - Berthiaume, van Dam, Laplante (2000). Defines complexity by the shortest quantum input to a universal quantum machine. [arXiv](https://arxiv.org/abs/quant-ph/0005018).
- [Quantum Kolmogorov Complexity Based on Classical Descriptions](https://doi.org/10.1109/18.945258) - Vitányi (2001). Measures pure states by classical program length plus an approximation penalty. [arXiv](https://arxiv.org/abs/quant-ph/0102108).
- [Quantum Algorithmic Entropy](https://doi.org/10.1088/0305-4470/34/35/312) - Gács (2001). Builds a quantum theory from a universal semicomputable density matrix. [arXiv](https://arxiv.org/abs/quant-ph/0011046).
- [Upper Bound by Kolmogorov Complexity for the Probability in Computable POVM Measurement](https://arxiv.org/abs/quant-ph/0212071) - Tadaki (2002). Applies universal probability to quantum measurement.
- [Algorithmic Complexity and Entanglement of Quantum States](https://doi.org/10.1103/PhysRevLett.95.200503) - Mora, Briegel (2005). Defines the complexity of a state through its preparation and relates it to entanglement.
- [The Second Quantized Quantum Turing Machine and Kolmogorov Complexity](https://arxiv.org/abs/quant-ph/0506266) - Rogers, Vedral (2005). Treats the complexity of a physical state as the resources needed to reproduce it.
- [Entropy and Quantum Kolmogorov Complexity: A Quantum Brudno's Theorem](https://doi.org/10.1007/s00220-006-0027-z) - Benatti, Krüger, Müller, Siegmund-Schultze, Szkoła (2006). Connects von Neumann entropy rate with quantum complexity. [arXiv](https://arxiv.org/abs/quant-ph/0506080).
- [Quantum Kolmogorov Complexity and Its Applications](https://doi.org/10.1142/s0219749907003171) - Mora, Briegel, Kraus (2007). Studies the information needed to describe a quantum state. [arXiv](https://arxiv.org/abs/quant-ph/0610109).
- [On the Quantum Kolmogorov Complexity of Classical Strings](https://arxiv.org/abs/0707.2924) - Müller (2007). Proves classical and quantum complexity of classical strings agree up to a constant.
- [Quantum Kolmogorov Complexity and the Quantum Turing Machine](https://arxiv.org/abs/0712.4377) - Müller (2007). Doctoral thesis with formal definitions and proofs of basic properties.
- [Strongly Universal Quantum Turing Machines and Invariance of Kolmogorov Complexity](https://doi.org/10.1109/tit.2007.913263) - Müller (2008). Establishes invariance for quantum complexity. [arXiv](https://arxiv.org/abs/quant-ph/0605030).
- [Quantum Entropy and Complexity](https://arxiv.org/abs/1705.09449) - Benatti, Khabbazi Oskouei, Shafiei Deh Abad (2017). Discusses the relation between entropy and algorithmic complexity in the quantum setting.
- [Martin-Löf Random Quantum States](https://doi.org/10.1063/1.5094660) - Nies, Scholz (2019). Extends Martin-Löf randomness to infinite sequences of qubits. [arXiv](https://arxiv.org/abs/1709.08422).
- [Two Simple Proofs of Müller's Theorem](https://arxiv.org/abs/2402.05328) - Epstein (2024). Shorter proofs that quantum mechanics gives no advantage in compressing classical information.

### Quantum Computing for EAIT

- [Quantum Circuit Design for Universal Distribution Using a Superposition of Classical Automata](https://arxiv.org/abs/2006.00987) - Sarkar, Al-Ars, Bertels (2020). Circuit that runs a superposition of automata to estimate the universal prior.
- [ACSS-q: Algorithmic Complexity for Short Strings via Quantum Accelerated Approach](https://arxiv.org/abs/2009.08866) - Sarkar, Bertels (2020). Quantum circuit for estimating complexity with the coding theorem method.
- [Estimating Algorithmic Information Using Quantum Computing for Genomics Applications](https://doi.org/10.3390/app11062696) - Sarkar, Al-Ars, Bertels (2021). Develops quantum estimation of algorithmic information with genomics use cases.
- [QKSA: Quantum Knowledge Seeking Agent](https://doi.org/10.1007/978-3-031-19907-3_37) - Sarkar, Al-Ars, Bertels (2023). Resource-aware universal agent that models quantum environments. [arXiv](https://arxiv.org/abs/2107.01429).
- [Visualizing Quantum Circuit Probability: Estimating Quantum State Complexity for Quantum Program Synthesis](https://doi.org/10.3390/e25050763) - Bach, Kundu, Acharya, Sarkar (2023). Applies algorithmic probability to Boolean and quantum circuits. [arXiv](https://arxiv.org/abs/2304.02358).
- [Quantum AIXI: Universal Intelligence via Quantum Information](https://arxiv.org/abs/2505.21170) - Perrier (2025). Extends the AIXI model to quantum information.

## Applications

### Simplicity Bias

- [Input–Output Maps Are Strongly Biased Towards Simple Outputs](https://doi.org/10.1038/s41467-018-03101-6) - Dingle, Camargo, Louis (2018). Derives a practical, coding-theorem-like bound and tests it on several systems.
- [Generic Predictions of Output Probability Based on Complexities of Inputs and Outputs](https://doi.org/10.1038/s41598-020-61135-7) - Dingle, Valle-Pérez, Louis (2020). Refines the bound by including the complexity of inputs.
- [A Note on A Priori Forecasting and Simplicity Bias in Time Series](https://arxiv.org/abs/2203.05391) - Dingle, Kamal, Hamzi (2022). Asks how far complexity alone can forecast a series.

### Machine Learning

- [Discovering Neural Nets with Low Kolmogorov Complexity and High Generalization Capability](https://doi.org/10.1016/s0893-6080(96)00127-x) - Schmidhuber (1997). Searches for short programs that generate network weights.
- [The Description Length of Deep Learning Models](https://arxiv.org/abs/1802.07044) - Blier, Ollivier (2018). Measures how well deep models compress their data.
- [Deep Learning Generalizes Because the Parameter-Function Map Is Biased Towards Simple Functions](https://arxiv.org/abs/1805.08522) - Valle-Pérez, Camargo, Louis (2018). Explains generalization through simplicity bias.
- [Algorithmic Probability-Guided Machine Learning on Non-Differentiable Spaces](https://doi.org/10.3389/frai.2020.567356) - Hernández-Orozco, Zenil, Riedel, Uccello, Kiani, Tegnér (2021). Uses complexity estimates as a loss without gradients.
- [The No Free Lunch Theorem, Kolmogorov Complexity, and the Role of Inductive Biases in Machine Learning](https://arxiv.org/abs/2304.05366) - Goldblum, Finzi, Rowan, Wilson (2023). Argues that real data and neural networks share a preference for low complexity.
- [Language Modeling Is Compression](https://arxiv.org/abs/2309.10668) - Delétang et al. (2023). Evaluates large language models as general-purpose compressors.
- [Deep Neural Networks Have an Inbuilt Occam's Razor](https://doi.org/10.1038/s41467-024-54813-x) - Mingard, Rees, Valle-Pérez, Louis (2025). Studies how a simplicity prior shapes what networks learn.
- [ARC-AGI Without Pretraining](https://arxiv.org/abs/2512.06104) - Liao, Gu (2025). Tackles ARC puzzles by minimizing description length at inference time.
- [Characterizing Learning in Deep Neural Networks Using Tractable Algorithmic Complexity Analysis](https://arxiv.org/abs/2605.15551) - Bakhtiarifard et al. (2026). Tests the "learning as compression" hypothesis with CTM-based estimates.

### Causality and Dynamical Systems

- [Causal Inference Using the Algorithmic Markov Condition](https://doi.org/10.1109/tit.2010.2060095) - Janzing, Schölkopf (2010). Infers causal structure between individual objects using algorithmic dependence.
- [Algorithmic Information Dynamics of Persistent Patterns and Colliding Particles in the Game of Life](https://arxiv.org/abs/1802.07181) - Zenil, Kiani, Tegnér (2018). Characterizes emergent patterns by their algorithmic information.
- [Causal Deconvolution by Algorithmic Generative Models](https://doi.org/10.1038/s42256-018-0005-0) - Zenil, Kiani, Zea, Tegnér (2019). Separates data by the likely mechanisms that produced it.
- [An Algorithmic Information Calculus for Causal Discovery and Reprogramming Systems](https://doi.org/10.1016/j.isci.2019.07.043) - Zenil et al. (2019). Uses perturbations and complexity changes to steer systems. [arXiv](https://arxiv.org/abs/1709.05429).
- [Algorithmic Information Dynamics of Cellular Automata](https://arxiv.org/abs/2112.13177) - Zenil, Adams (2021). Quantifies change in discrete dynamical systems.

### Networks and Graphs

- [Correlation of Automorphism Group Size and Topological Properties with Program-Size Complexity Evaluations of Graphs and Complex Networks](https://doi.org/10.1016/j.physa.2014.02.060) - Zenil, Soler-Toscano, Dingle, Louis (2014). Links graph symmetry to estimated complexity.
- [Low-Algorithmic-Complexity Entropy-Deceiving Graphs](https://doi.org/10.1103/physreve.96.012308) - Zenil, Kiani, Tegnér (2017). Builds graphs that look random to entropy but have short descriptions.
- [A Review of Graph and Network Complexity from an Algorithmic Information Perspective](https://doi.org/10.3390/e20080551) - Zenil, Kiani, Tegnér (2018). Survey of the area.
- [Algorithmic Complexity and Reprogrammability of Chemical Structure Networks](https://doi.org/10.1142/s0129626418500056) - Zenil, Kiani, Shang, Tegnér (2018). Applies the approach to chemical structures.
- [The Thermodynamics of Network Coding, and an Algorithmic Refinement of the Principle of Maximum Entropy](https://doi.org/10.3390/e21060560) - Zenil, Kiani, Tegnér (2019). Distinguishes algorithmic from statistical randomness in networks.

### Biology

- [Algorithmically Probable Mutations Reproduce Aspects of Evolution, Such as Convergence Rate, Genetic Memory and Modularity](https://doi.org/10.1098/rsos.180399) - Hernández-Orozco, Kiani, Zenil (2018). Simulates evolution with mutations drawn from an algorithmic distribution.
- [Training-Free Measures Based on Algorithmic Probability Identify High Nucleosome Occupancy in DNA Sequences](https://doi.org/10.1093/nar/gkz750) - Zenil, Minary (2019). Applies complexity indexes to genomic sequences.
- [Symmetry and Simplicity Spontaneously Emerge from the Algorithmic Nature of Evolution](https://doi.org/10.1073/pnas.2113883119) - Johnston et al. (2022). Explains the prevalence of simple, symmetric biological structures.
- [Assembly Theory Is an Approximation to Algorithmic Complexity Based on LZ Compression That Does Not Explain Selection or Evolution](https://doi.org/10.1371/journal.pcsy.0000014) - Abrahão, Hernández-Orozco, Kiani, Tegnér, Zenil (2024). Critique of assembly theory from the AIT side.

### Cognition and Psychology

- [Simplicity: A Unifying Principle in Cognitive Science?](https://doi.org/10.1016/s1364-6613(02)00005-0) - Chater, Vitányi (2003). Proposes that the mind favors simple explanations.
- [Algorithmic Complexity for Psychology: A User-Friendly Implementation of the Coding Theorem Method](https://doi.org/10.3758/s13428-015-0574-3) - Gauvrit, Singmann, Soler-Toscano, Zenil (2015). Presents the `acss` R package with worked examples. [arXiv](https://arxiv.org/abs/1409.4080).
- [Human Behavioral Complexity Peaks at Age 25](https://doi.org/10.1371/journal.pcbi.1005408) - Gauvrit, Zenil, Soler-Toscano, Delahaye, Brugger (2017). Tracks human random-item generation across the lifespan.
- [Estimations of Integrated Information Based on Algorithmic Complexity and Dynamic Querying](https://doi.org/10.1142/9789811235726_0005) - Hernández-Espinosa, Zenil, Kiani, Tegnér (2021). Relates integrated information to algorithmic complexity. [arXiv](https://arxiv.org/abs/1904.10393).

### Physics

- [Thermodynamic Cost of Computation, Algorithmic Complexity and the Information Metric](https://doi.org/10.1038/341119a0) - Zurek (1989). Relates the minimal cost of a computation to algorithmic complexity.
- [Algorithmic Randomness and Physical Entropy](https://doi.org/10.1103/physreva.40.4731) - Zurek (1989). Defines physical entropy as missing information plus algorithmic randomness.
- [Algorithmic Theories of Everything](https://arxiv.org/abs/quant-ph/0011122) - Schmidhuber (2000). Considers computable priors over possible universes.
- [Law Without Law: From Observer States to Physics via Algorithmic Information Theory](https://doi.org/10.22331/q-2020-07-20-301) - Müller (2020). Derives features of an external world from algorithmic probability over observer states.

## Software

- [acss](https://cran.r-project.org/package=acss) - R package for the algorithmic complexity of short strings, based on CTM.
- [AIT](https://github.com/tromp/AIT) - Tools and programs for AIT in binary lambda calculus.
- [AIXIjs](https://github.com/aslanides/aixijs) - General reinforcement learning agents running in the browser.
- [algodyn](https://github.com/allgebrist/algodyn) - Algorithmic information dynamics in R.
- [busy-beaver](https://github.com/sligocki/busy-beaver) - Tools for finding Busy Beaver machines and proving others non-halting.
- [CompLearn](https://complearn.org/) - Compression-based learning toolkit, with a [C library](https://github.com/rudi-cilibrasi/libcomplearn).
- [CompressARC](https://github.com/iliao2345/CompressARC) - Code for solving ARC puzzles by compression.
- [Coq-BB5](https://github.com/ccz181078/Coq-BB5) - Formal Coq proof of the fifth Busy Beaver value.
- [language_modeling_is_compression](https://github.com/google-deepmind/language_modeling_is_compression) - Code for the paper of the same name.
- [neural_networks_solomonoff_induction](https://github.com/google-deepmind/neural_networks_solomonoff_induction) - Code for Learning Universal Predictors.
- [OACC](https://github.com/algorithmicnaturelab/OACC) - Source of the Online Algorithmic Complexity Calculator, which covers CTM and BDM.
- [PyBDM](https://github.com/sztal/pybdm) - Python implementation of BDM, with [documentation](https://pybdm-docs.readthedocs.io/).
- [QKSA](https://github.com/Advanced-Research-Centre/QKSA) - Implementation of the Quantum Knowledge Seeking Agent.
- [QPULBA](https://github.com/Advanced-Research-Centre/QPULBA) - Qiskit implementation of quantum parallel universal linear bounded automata.
- [turingmachine.io](https://turingmachine.io/) - Turing machine visualizer in the browser.

## Datasets and Benchmarks

- [ARC-AGI](https://github.com/fchollet/ARC-AGI) - Abstraction and reasoning tasks motivated by On the Measure of Intelligence.
- [bbchallenge](https://bbchallenge.org/) - Collaborative platform on small Turing machines and their halting behavior.
- [Hutter Prize](http://prize.hutter1.net/) - Reward for compressing a 1 GB extract of Wikipedia.
- [Large Text Compression Benchmark](https://mattmahoney.net/dc/text.html) - Long-running comparison of lossless compressors.
- [OEIS A028444](https://oeis.org/A028444) - Busy Beaver sequence Σ(n).
- [OEIS A333479](https://oeis.org/A333479) - Busy Beaver sequence for binary lambda calculus.

## Courses and Lecture Notes

- [Algorithmic Information Dynamics](https://www.complexityexplorer.org/courses/63-algorithmic-information-dynamics-a-computational-approach-to-causality-and-living-systems-from-networks-to-cells) - Complexity Explorer course by Zenil and Kiani on causality and living systems.
- [Algorithmic Information Theory (CS687)](https://www.cse.iitk.ac.in/users/satyadev/sp26/) - Course page from IIT Kanpur.
- [Algorithmic Information Theory and Kolmogorov Complexity](https://www.lirmm.fr/~ashen/uppsala-notes.pdf) - Lecture notes by Shen (PDF).
- [Kolmogorov Complexity and Its Applications (CS 898)](https://cs.uwaterloo.ca/~mli/cs898-2023.html) - University of Waterloo course by Li, with lecture videos.
- [Lecture Notes on Algorithmic Information Theory](https://arxiv.org/abs/2504.18568) - Graduate course notes by Bédard (2025).
- [Lecture Notes on Descriptional Complexity and Randomness](https://arxiv.org/abs/2105.04704) - Technical notes by Gács (2021).
- [Algorithmic Information and AI](https://aiai.telecom-paris.fr/) - Online course from Télécom Paris.

## Talks and Articles

- [Amateur Mathematicians Find Fifth 'Busy Beaver' Turing Machine](https://www.quantamagazine.org/amateur-mathematicians-find-fifth-busy-beaver-turing-machine-20240702/) - Quanta Magazine on the bbchallenge result.
- [Binary Lambda Calculus](https://tromp.github.io/cl/cl.html) - Tromp's illustrated guide to a minimal universal language.
- [Busy Beavers](https://busy-beavers.tigyog.app/) - Interactive introduction to the problem.
- [Data Compression Explained](https://mattmahoney.net/dc/dce.html) - Mahoney's free online book on compression in theory and practice.
- [Marcus Hutter: Universal Artificial Intelligence and Solomonoff Induction](https://castbox.fm/episode/Marcus-Hutter-%7C-Universal-Artificial-Intelligence-and-Solomonoff-Induction-id5046610-id700549776) - Long-form interview on The Cartesian Cafe (2024).
- [Shtetl-Optimized: The Busy Beaver Frontier](https://scottaaronson.blog/?p=4916) - Aaronson's post introducing the survey, with discussion.

## People and Groups

- [Advanced Research Centre](https://github.com/Advanced-Research-Centre) - Quantum Intelligence Alliance; code on quantum approaches to AIT and universal agents. Maintainers of this list.
- [AIXI Labs](https://www.aixi.uk/) - AI safety non-profit researching AIXI variants and the algorithmic information theoretic foundations of AI agents.
- [Alexander Shen](https://www.lirmm.fr/~ashen/) - Kolmogorov complexity and algorithmic randomness.
- [Centre for Discrete Mathematics and Theoretical Computer Science](https://www.cs.auckland.ac.nz/research/groups/CDMTCS/) - University of Auckland; randomness and unconventional computation.
- [Jürgen Schmidhuber](https://people.idsia.ch/~juergen/kolmogorov.html) - Generalizations of Kolmogorov complexity and the speed prior.
- [Marcus Hutter](http://www.hutter1.net/) - Universal AI, with a page of [AIT resources](http://www.hutter1.net/ait.htm).
- [Paul Vitányi](https://homepages.cwi.nl/~paulv/) - Kolmogorov complexity and information distance.
- [Ray Solomonoff](https://raysolomonoff.com/) - Archive of the founder of algorithmic probability.
- [Shawn Ligocki](https://www.sligocki.com/) - Blog on Busy Beaver research.

## Venues and Communities

- [bbchallenge forum](https://discuss.bbchallenge.org/) and [wiki](https://wiki.bbchallenge.org/wiki/Main_Page) - Active Busy Beaver research community.
- [Complex Systems](https://www.complex-systems.com/) - Journal on simple programs and complex behavior.
- [Computability in Europe](https://www.computability.org/) - Association behind the CiE conference and the journal Computability.
- [Entropy](https://www.mdpi.com/journal/entropy) - Open-access journal that has published many EAIT papers.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.
