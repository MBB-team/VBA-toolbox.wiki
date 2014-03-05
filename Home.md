***

#### Brief overview
The core toolbox contains code that can be used for:
- model-based data analysis
- model simulation
- experimental design optimization

In general, this toolbox requires you to design your own models.
This usually consists of writing the so-called observation function.
Many examples of such models and ensuing model inversion are provided.

In addition, wrappers for behavioural data analysis, in the context of experimental psychology studies, include:
- classical learning and decision-making models (e.g., Q-learning)
- intra-subject multiple session analysis
- inter-subject group analysis
- eyeballing results graphical tools

#### Getting Started
This section provides some practical guidance to adapt the VB toolbox to the specifics of users' intended data analysis.
- [[A fast demo of the toolbox|Fast-demo:-Q-learning-model]]
- [[VBA-model-inversion-in-4-steps]]
- [[VBA-graphical-output]]

#### More on VBA model Inversion
First, this section recapitulates the theory behind Bayes' rule, i.e. the probabilistic law of information transfer, which roots statistical learning. Second, it introduces the "variational" approach to approximate Bayesian inference. Third, it describes the class of models that the VBA toolbox can handle.
- [[Bayes' basics|Bayesian-modelling:-introduction]]
- [[Variational Bayes|The-variational-Bayesian-approach]]
- [[VBA: model structure|Structure-of-VBA's-generative-model]]
- [[VBA: controlling the inversion with options|Controlling-the-inversion-using-VBA-options]]
- [[VBA: results and diagnostics|VBA-output-structure]]

#### Some examples of models
This section describes a few formal models that the toolbox provide:
- [[Behavioural/cognitive models|Behavioural-cognitive-models]]
- [[Neurobiological models]]
- [[Miscellaneous models]]

#### Advanced issues
This section describes a few advanced functionalities of the VBA toolbox.
- [[Comparing large spaces of nested models]]
- [[Performing group-level bayesian model selection|BMS-for-group-studies]]
- [[Optimizing and experimental design|Optimizing-the-experimental-design]]

#### Bibliography
>
1. [Jean’s website](https://sites.google.com/site/jeandaunizeauswebsite/code/vb-for-sdcm)
1. J. Daunizeau, V. Adam, L. Rigoux, VBA: A probabilistic treatment of nonlinear models for neurobiological and behavioural data, PLoS Comp. Biol. (2014), 10(1): e1003441
1. L. Rigoux, K.E. Stephan, K.J. Friston, J. Daunizeau, Bayesian model selection for group studies - Revisited, Neuroimage (2014), 84: 971-985
1. J. Daunizeau, K.J. Friston, S.J. Kiebel, Variational Bayesian identification and prediction of stochastic nonlinear dynamic causal models, Physica D: nonlinear phenomena (2009), 238: 2089-2118.
1. K.J. Friston, J. Mattout, N. Trujillo-Barreto, J. Ashburner, W. Penny, Variational free-energy and the Laplace approximation, Neuroimage (2007), 34: 220-234.
1. Optimizing experimental design for comparing models of brain function, J. Daunizeau, K. Preuschoff, K. J. Friston, K. E. Stephan, PLoS Comp. Biol. (2011), 7(11): e1002280
1. Bayesian model selection for group studies, K. E. Stephan, W. D. Penny, J. Daunizeau, R. J. Moran, K. J. Friston, Neuroimage (2009), 46: 1004-1017.
