# Executable Neural Graph

This project explores a novel artificial neural architecture/application, which we will refer to as an Executable Neural Graph (XNG). Here, a simplified spiking neural network represents Turing-complete computation as a many-to-many cyclic causal graph with effector nodes that can alter graph structure and perform interop such as I/O. Logical operations are encoded in edges with coefficients that specify how presynaptic spikes contribute to postsynaptic integrators.

This architecture combines neural computation and syntax extension towards strong (general) natural language understanding. My hypothesis is that by implementing a fully runtime-extensible interactive interpreter within a simplified spiking neural network, we can leverage explicit programming, syntax extension, and reinforcement learning to extend the interpreted language towards natural language in a tractable way. Tractability here refers to the difficulties in language extension raised by [Standish 1975](https://scholar.google.com/scholar?cluster=11904809654112950233), which we might summarize as compounding complexity and coupling as language extension deepens.


## An example of language extension

The language extension path from a base language towards natural language is speculative and depends on details that are out of scope for this project proposal, but few examples may help communicate our goals. A possible starting point is a language that can construct, bind, and activate sequences of nodes. For example, an expression such as


```
foo: bar, (baz, boz)
```


could construct a sequence that, upon recognizing “foo”, fires bar and then baz and boz in parallel. This is a toy example that glosses over many important details (e.g. interpreter mechanics, effectors, node clusters, plasticity, and timing), but from these elements we can start extending the language by associating sequences with syntax recognition and interpreter reflection. We can add operators such as member access, assignment, and function calls to get familiar C-like syntax such as


```
California.capital = Sacramento
```


again glossing over many important details (e.g. concept instantiation and property binding). Once the high-level programming language is fairly full featured, we can explore more complex extension mechanisms, like


```
"The capital of California is Sacramento." means "California.capital = Sacramento"
```


In particular with this example we would likely implement an argument extraction mechanism similar to the command generalization described in [Azaria 2016](https://scholar.google.com/scholar?cluster=11801189189705671036). At this stage, we would also probably explore episodic memory, text generation, and interactive instruction. Next, we might add reasoning capability (deduction, analogy, induction).

Input: `Cait Sith is a cat. Cats meow. Does Cait Sith meow?` \
Output: `Yes.`

Input: `A meow is a sound that cats make. "Cat" is to "meow" as "dog" is to?` \
Output: `I don't know. What sound do dogs make?`

At this point we should also be able to demonstrate the kind of task instruction explored by LIA ([Azaria 2016](https://scholar.google.com/scholar?cluster=11801189189705671036), [Labutov 2018](https://scholar.google.com/scholar?cluster=16509093562466202247)).

Input: `Let me know when it gets warmer than 73 degrees outside.` \
Output: `How will I know when that happens?` \
Input: `You can look up the weather every 15 minutes or so.` \
Output: `Okay, sounds good. I'll tell you when the temperature gets to 73 degrees.`

In particular combined with inductive capability, we might expect that the level of instruction required in examples like the above drops off as the system investigates ways to solve problems on its own and confirms details with the user. It is also worth calling out the prominent role induction is expected to play in conjunction with reinforcement learning for building language understanding without relying on a purely statistical language model. We expect the system to make inferences where needed based on what it has seen before, with feedback (both external and internal) tuning those inferences.


## Evaluation

The language extension process described above includes evaluating whether this kind of bootstrapping through interaction is tractable. Once bootstrapped beyond the natural language task instruction milestone, we should set XNG upon knowledge crawling similar to NELL, though we could additionally instruct XNG to direct its crawling, mentioned as possible future work in [Mitchell 2015](https://scholar.google.com/scholar?cluster=329810162037044102). At this stage, we should also exercise XNG against question/answer benchmarks.


## Motivations

A core principle behind XNG’s approach to language extension is the use of a unified plastic “model” to maximize the applicability of instruction and reinforcement. We might best characterize this by contrasting it with the conversational learning prototyped in LIA. LIA has separate subsystems for its semantic parser (formerly [Zettlemoyer 2005](https://scholar.google.com/scholar?cluster=12511188869985993063), more recently [Berant 2013](https://scholar.google.com/scholar?cluster=3323020252626645701)), dialog manager, and knowledge base. It uses the knowledge base for declarative knowledge and encodes procedural knowledge into the semantic parser. [Labutov 2018](https://scholar.google.com/scholar?cluster=16509093562466202247) adds another module for learning classifiers for limited domains.

In contrast, XNG unifies parse, procedural, and knowledge representations in its spiking neural network. The type of metacognitive and syntactic instruction we intend this to enable includes dialogue scripting and command generalization (argument/parameter extraction), which are coded into LIA’s dialogue manager; procedures and syntax, which are learned by LIA’s semantic parser; and other cognitive processes such as deductive reasoning and program induction, which LIA does not currently explore.

Abstractly, rules in XNG are implemented as state space matches and their associated consequences, such as productions (augmentations of the state space) and semantic frame manipulation. More concretely, the state space is roughly a recency-weighted set of active nodes, including input state and parse state. For convenience, string input and other data interop are translated into input node activations using particular built-in effector nodes.

This formulation facilitates the introduction of new rules at runtime, and allows reinforcement and association to help fine-tune modifications such as conflict resolution and contextual specialization. From here, we can investigate ways to wire these into instruction and feedback to demonstrate tractable extension.

Interactive natural language programming is an approach described by [Arabshahi 2020](https://forougha.github.io/paperPDF/Conversational_Learning.pdf) as conversational learning. One motivation for language extensibility is a concern in natural language programming that limitations on the syntactic and semantic forms that a system can understand put an unscalable burden on the user ([Biermann 1980](https://scholar.google.com/scholar?cluster=15056342966338687162)). Much of the work here has focused on semantic rather than syntactic extension ([Haas 1980](https://scholar.google.com/scholar?cluster=1802015754973289219) etc.). Although for the most part we may only need to learn new syntax when learning new languages, the facilities involved in learning syntax may also contribute to open-ended cognition ([Pinker 1994](https://scholar.google.com/scholar?cluster=7206815204755689684), [Piantadosi 2021](https://scholar.google.com/scholar?cluster=16767270947953681191)).

“The Child as Hacker” ([Rule 2020](https://scholar.google.com/scholar?cluster=13128656954836679743)) suggests that program learning may be a feasible path towards general intelligence, connecting the representational power of program knowledge with cognitive processes via a “hacking” metaphor. In particular DreamCoder ([Ellis 2020](https://scholar.google.com/scholar?cluster=3288385399148303844)), surveyed therein, demonstrates concretely how simplification-driven refactoring naturally produces abstraction and generalization. [Solomonoff’s theory of inductive inference (1964)](https://en.wikipedia.org/wiki/Solomonoff%27s_theory_of_inductive_inference) states a similar conclusion.

From a neurosymbolic perspective ([Besolde 2017](https://scholar.google.com/scholar?cluster=14193144700476611517)), as an architecture that represents symbolic knowledge in a connectionist space, XNG allows for explainable manipulation of information while also allowing incremental aggregation of a distributed representation. Edge activations allow the system to surgically target modification; the computation model leverages this for write operations such as variable binding, and preliminary results have shown that this also enables reinforcement-based error correction in simple cases. More investigation is needed to verify whether this scales to more complex usages, and to explore alternate binding mechanisms, e.g. memory assemblies ([van der Welde 2006](https://scholar.google.com/scholar?cluster=18133363483492720713)), disinhibition ([Legenstein 2016](https://scholar.google.com/scholar?cluster=14527084031799393885)), and adaptation ([Fitz 2020](https://scholar.google.com/scholar?cluster=1868957364674526589)). [Wahab 2021](https://scholar.google.com/scholar?cluster=18361225977495284511), a position paper for spiking neurosymbolic networks, also presents these motivations in detail, though in the context of neuromorphic computing rather than in the interest of runtime programmability.

The possibility of a need for pervasive plasticity in a never-ending learning system was recognized in [Mitchell 2015](https://scholar.google.com/scholar?cluster=329810162037044102) as a limitation of NELL.


## Further literature review

The guiding principles of XNG seem similar to those of Soar ([Laird](https://soar.eecs.umich.edu/downloads/Documentation/SoarManual.pdf)), which include open-ended generality, knowledge representation, action grounding, reaction to changes, and minimization of disparate architectural mechanisms. However XNG places a greater emphasis on unified representation and runtime programmability.

Neural Turing machines (NTM, [Graves 2014](https://scholar.google.com/scholar?cluster=8413767524552071308)) demonstrate smooth read/write effects that enable gradient-based training of simple algorithms. Despite similar principles, NTM behaves very differently from XNG due to the opaqueness of learned algorithms within the neural network and the separation of working memory. Consequently NTM is less suited as an architecture for adaptive programs. Memory augmented neural networks (MANN, [Santoro 2016](https://scholar.google.com/scholar?cluster=13138620707673691473)) address adaptivity in the generalization sense by training over multiple algorithms but capitalize on rather than address the memory separation and so do not improve adaptivity in the plasticity sense. The idea of a matrix neural network learning to manipulate its own weights was introduced as early as [Schmidhuber 1993](https://scholar.google.com/scholar?cluster=2899135779008698696), but I am not aware of work in the augmented neural network space that has explored this (several related works do cite Schmidhuber, e.g. [Weston 2014](https://scholar.google.com/scholar?cluster=10019614527293420732), [Neelakantan 2015](https://scholar.google.com/scholar?cluster=10960563963124584900) ([Schmidhuber 1992](https://scholar.google.com/scholar?cluster=9330698506076337139))).

Many of the leading NLU technologies currently being explored are based on the Transformer attentional neural network architecture ([Vaswani 2017](https://scholar.google.com/scholar?cluster=2960712678066186980) etc.). However, as a memoryless architecture, Transformer is limited in what it is capable of understanding at inference time (e.g. [Hahn 2020](https://scholar.google.com/scholar?cluster=17624348855598034612)). [Burtsev 2020](https://scholar.google.com/scholar?cluster=11009524051861777744) explores augmenting Transformer with memory similar to MANN. However, this is similarly not well suited to adaptive programs. The common use of Transformer has been in large pretrained language models, and I have not seen it adapted for online learning. Instead the hope in [Brown 2020](https://scholar.google.com/scholar?cluster=15953747982133883426) is that transient state can account for task-specific learning. Even COMET ([Bosselut 2019](https://scholar.google.com/scholar?cluster=8611795880973524108)), which adds an auxiliary common-sense ontology, does so through fine-tuning a pre-trained large language model.


## Additional considerations on the spiking neural network

The choice of a spiking neural network over a more conventional ANN is a little atypical and warrants further discussion. The two primary features driving this choice are topological flexibility and discrete activation. In addition, we also need to address the inapplicability of gradient-based optimization.

We want topological flexibility because it is a natural way to achieve flexible model capacity, which we need in the interest of modeling general intelligence. Model capacity here refers to function-fitting power as described in [Goodfellow 2016](https://www.deeplearningbook.org/) and elsewhere. A full discussion of responses to this problem in the ML domain is beyond the scope of this project proposal (e.g. RNNs, NTMs, ensemble methods, AutoML). Instead we elect to explore a first-class graph representation for its intrinsic topological flexibility.

Another benefit of flexible topology is a direct mapping to compositional, symbolic representation, as discussed earlier under “Motivations”. This also allows us to bootstrap a program into the network via explicit layout rather than relying solely on training, while still allowing us to tune and further modify such a program through feedback.

A graph representation alone doesn’t itself necessarily implicate a spiking neural network, but we do suspect that step activation functions are better suited for our purpose than continuous activation functions. This is primarily motivated by interop side effects that do not have well defined smooth behavior. We also observe that as we are modeling potentially complex program logic, even a partially truncated activation function such as a ReLU subjects us to far more activation fanout than a fully binary step function.

Another property of spiking neural networks that the prototype does not yet take full advantage of but some domains of intelligence may require is sensitivity to time. At present, the network mainly uses time to delineate a progression similar to layers in deep neural networks. However, combined with topological flexibility this also allows us to use coincident timing to manipulate particular edges or “symbols” in ways that would be unnatural in conventional ANN formulations. Other applications of temporal sensitivity include temporal summation as a probing mechanism, and spike trains for cases where behavior should resemble continuous activation functions.

With the spiking formulation, the targeted local tuning replaces broad optimization via gradient descent. [Wahab 2021](https://scholar.google.com/scholar?cluster=18361225977495284511) goes so far as to characterize this as an advantage of spiking methods. [Neelakantan 2015](https://scholar.google.com/scholar?cluster=10960563963124584900) observes that the complexity of the search space corresponding to realistic programs in practice requires augmentation of gradient descent with more advanced search or supervision anyway. [Rule 2020](https://scholar.google.com/scholar?cluster=13128656954836679743) makes a similar observation about the multi-faceted exploration in the hacking process. This may also manifest in the fragile difficulty of training Neural Turing Machines ([Shank 2016](https://blog.talla.com/neural-turing-machines-perils-and-promise)).


## Development

The early 2020 version of this prototype used a hybrid architecture that encoded knowledge in entity-attribute-value (EAV) node triples while causal cascades were used primarily for program execution. This version also had first-class execution contexts reminiscent of a call stack. The activation of nodes with particular forms of EAV data populated execution contexts and invoked functions, and some built-in functions enabled manipulation of EAV data.

That version of the prototype demonstrated the ability to encode programs and use reinforcement to correct simple logical errors and race conditions. However, the separate encoding of data triples and graph structure introduced representational ambiguity at a very low level and precluded more sophisticated synapse dynamics (e.g. short-term facilitation) from applying to EAV data. Furthermore during the attempt to support nondeterministic parse in preparation for natural language extension, designs converged towards requiring distributed memory indexing more akin to the memory model in NTM, limiting the utility of the EAV triple representation.

Since then, I have consolidated data representation exclusively in the causal graph/SNN. In late 2020, I explored and shelved the idea of using activation residuals (node activations that did not result in postsynaptic activation) to guide the formation of new nodes. Early 2021 was spent rebuilding the interpreter in the new architecture. Most recently, association and disassociation have been consolidated into a unified capture operation.

## References

Arabshahi, F., Mazaitis, K., Li, T. J. J., Myers, B. A., & Mitchell, T. Conversational learning. _Preprint on webpage at https://forougha.github.io/paperPDF/Conversational_Learning.pdf_

Azaria, A., Krishnamurthy, J., & Mitchell, T. M. (2016, March). Instructable intelligent personal agent. In _Thirtieth AAAI conference on artificial intelligence_.

Berant, J., Chou, A., Frostig, R., & Liang, P. (2013, October). Semantic parsing on freebase from question-answer pairs. In _Proceedings of the 2013 conference on empirical methods in natural language processing_ (pp. 1533-1544).

Besold, T. R., Garcez, A. D. A., Bader, S., Bowman, H., Domingos, P., Hitzler, P., ... & Zaverucha, G. (2017). Neural-symbolic learning and reasoning: a survey and interpretation. _arXiv preprint arXiv:1711.03902_.

Biermann, A. W., & Ballard, B. W. (1980). Toward natural language computation I. _American Journal of Computational Linguistics_, _6_(2), 71-86.

Bosselut, A., Rashkin, H., Sap, M., Malaviya, C., Celikyilmaz, A., & Choi, Y. (2019). Comet: Commonsense transformers for automatic knowledge graph construction. _arXiv preprint arXiv:1906.05317_.

Brown, T. B., Mann, B., Ryder, N., Subbiah, M., Kaplan, J., Dhariwal, P., ... & Amodei, D. (2020). Language models are few-shot learners. _arXiv preprint arXiv:2005.14165_.

Burtsev, M. S., Kuratov, Y., Peganov, A., & Sapunov, G. V. (2020). Memory transformer. _arXiv preprint arXiv:2006.11527_.

Ellis, K., Wong, C., Nye, M., Sable-Meyer, M., Cary, L., Morales, L., ... & Tenenbaum, J. B. (2020). DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning. _arXiv e-prints_, arXiv-2006.

Fitz, H., Uhlmann, M., van den Broek, D., Duarte, R., Hagoort, P., & Petersson, K. M. (2020). Neuronal spike-rate adaptation supports working memory in language processing. _Proceedings of the National Academy of Sciences_, _117_(34), 20881-20889.

Goodfellow, I., Bengio, Y., & Courville, A. (2016). _Deep learning_. MIT press.

Graves, A., Wayne, G., & Danihelka, I. (2014). Neural Turing machines. _arXiv preprint arXiv:1410.5401_.

Haas, N., & Hendrix, G. G. (1980). _An approach to acquiring and applying knowledge_ (pp. 235-239). SRI International.

Hahn, M. (2020). Theoretical limitations of self-attention in neural sequence models. _Transactions of the Association for Computational Linguistics_, _8_, 156-171.

Labutov, I., Srivastava, S., & Mitchell, T. (2018, November). LIA: A natural language programmable personal assistant. In _Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing: System Demonstrations_ (pp. 145-150).

Laird, J. E., Congdon, C. B., Assanie, M., Derbinsky, N., & Xu, J. (1998). The Soar User’s Manual Version 9.6.0.

Legenstein, R., Papadimitriou, C. H., Vempala, S., & Maass, W. (2016). Assembly pointers for variable binding in networks of spiking neurons. _arXiv preprint arXiv:1611.03698_, _11_.

Mitchell, T., Cohen, W., Hruschka, E., Talukdar, P., Yang, B., Betteridge, J., ... & Welling, J. (2018). Never-ending learning. _Communications of the ACM_, _61_(5), 103-115.

Neelakantan, A., Le, Q. V., & Sutskever, I. (2015). Neural programmer: Inducing latent programs with gradient descent. _arXiv preprint arXiv:1511.04834_.

Piantadosi, S. T. (2021). The computational origin of representation. _Minds and Machines_, _31_(1), 1-58.

Pinker, S. (2003). _The language instinct: How the mind creates language_. Penguin UK.

Rule, J. S., Tenenbaum, J. B., & Piantadosi, S. T. (2020). The child as hacker. _Trends in Cognitive Sciences_, _24_(11).

Santoro, A., Bartunov, S., Botvinick, M., Wierstra, D., & Lillicrap, T. (2016, June). Meta-learning with memory-augmented neural networks. In _International conference on machine learning_ (pp. 1842-1850). PMLR.

Schmidhuber, J. (1992). Learning to control fast-weight memories: An alternative to dynamic recurrent networks. _Neural Computation_, _4_(1), 131-139.

Schmidhuber, J. (1993, September). A ‘self-referential’ weight matrix. In _International Conference on Artificial Neural Networks_ (pp. 446-450). Springer, London.

Shank, D. (2016, December). _Neural Turing machines: Perils and promise._ MLconf, San Francisco, CA, United States. https://blog.talla.com/neural-turing-machines-perils-and-promise

Solomonoff, R. J. (1964). A formal theory of inductive inference. Part I. _Information and control_, _7_(1), 1-22.

Standish, T. A. (1975, May). Extensibility in programming language design. In _Proceedings of the May 19-22, 1975, national computer conference and exposition_ (pp. 287-290).

Van der Velde, F., & De Kamps, M. (2006). Neural blackboard architectures of combinatorial structures in cognition. _Behavioral and Brain Sciences_, _29_(1), 37-108.

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., ... & Polosukhin, I. (2017). Attention is all you need. In _Advances in neural information processing systems_ (pp. 5998-6008).

Wahab, A., Mahbub, K., & Tawil, A. R. H. (2021, February). Neurosymbolic spike concept learner towards neuromorphic general intelligence. In _Proceedings of the 13th International Conference on Agents and Artificial Intelligence_. SCITEPRESS-Science and Technology Publications.

Weston, J., Chopra, S., & Bordes, A. (2014). Memory networks. _arXiv preprint arXiv:1410.3916_.

Zettlemoyer, L. S., & Collins, M. (2012). Learning to map sentences to logical form: Structured classification with probabilistic categorial grammars. _arXiv preprint arXiv:1207.1420_.


## Additional related works

Cardelli, L., Matthes, F., & Abadi, M. (1994). Extensible syntax with lexical scoping.

Dinkelaker, T., Eichberg, M., & Mezini, M. (2013). Incremental concrete syntax for embedded languages with support for separate compilation. _Science of Computer Programming_, _78_(6), 615-632.

Good, J., & Howland, K. (2017). Programming language, natural language? Supporting the diverse computational activities of novice programmers. _Journal of Visual Languages & Computing_, _39_, 78-92.

Kumar, A., Irsoy, O., Ondruska, P., Iyyer, M., Bradbury, J., Gulrajani, I., ... & Socher, R. (2016, June). Ask me anything: Dynamic memory networks for natural language processing. In _International conference on machine learning_ (pp. 1378-1387). PMLR.

Reed, S., & De Freitas, N. (2015). Neural programmer-interpreters. _arXiv preprint arXiv:1511.06279_.

Solntseff, N., & Yezerski, A. (1974). A survey of extensible programming languages. _Annual Review in Automatic Programming_, _7_, 267-307.

Zingaro, D. (2007). Modern extensible languages. _SQRL Report_, _47_, 16.
