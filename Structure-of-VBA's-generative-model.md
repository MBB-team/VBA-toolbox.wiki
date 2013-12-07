This section exposes the structure of generative models that underpin VBA data analysis.


## Example: Q-learning model

Reinforcement learning models are typically used to interpret changes in behavioural responses that arise from subject's exposure to reward and/or punishment. Among these, Q-learning models simply assume that subjects update the value of possible actions. In its simplest form, the Q-learning algorithm expresses the change in value <img src="http://latex.codecogs.com/gif.latex?Q_{t+1}-Q_t%.png"/> from trial <img src="http://latex.codecogs.com/gif.latex?t%.png"/> to trial <img src="http://latex.codecogs.com/gif.latex?t+1%.png"/> as being linearly proportional to the reward prediction error. This yields the following update rule: 

<img src="http://latex.codecogs.com/gif.latex?Q_{t+1} = Q_t + \alpha (r_{t+1}-Q_t)%.png"/>

where <img src="http://latex.codecogs.com/gif.latex?r_t%.png"/> is the reward delivered to the subject at trial <img src="http://latex.codecogs.com/gif.latex?t%.png"/>, and <img src="http://latex.codecogs.com/gif.latex?\alpha%.png"/> is the (unknown) learning rate of the subject.

One usually complements Q-learning with a softmax decision rule, i.e. an equation that expresses the probability <img src="http://latex.codecogs.com/gif.latex?P_t(a_i)%.png"/> of the subject to choose action <img src="http://latex.codecogs.com/gif.latex?a_{i}%.png"/> at trial <img src="http://latex.codecogs.com/gif.latex?t%.png"/>:


<img src="http://latex.codecogs.com/gif.latex?P_t(a_i) = \frac{exp \beta Q_t(a_i)}{\sum_j exp \beta Q_t(a_j)}%.png"/>

where <img src="http://latex.codecogs.com/gif.latex?\beta%.png"/> is the (unknown) inverse temperature.


Given a series of experienced reward <img src="http://latex.codecogs.com/gif.latex?r_{t}%.png"/> at each trial, these equations can be used to predict the choices of the subject. Fitting the above Q-learning model to behavioural data means finding estimates of the learning rate <img src="http://latex.codecogs.com/gif.latex?\alpha%.png"/>, the inverse temperature <img src="http://latex.codecogs.com/gif.latex?\beta%.png"/>, and the initial values <img src="http://latex.codecogs.com/gif.latex?Q_{0}%.png"/> that best explains the observed choices (see [this page](https://code.google.com/p/mbb-vb-toolbox/wiki/demo) for a demonstration).

In fact, although they are not general enough to capture the range of models that the toolbox can deal with, these equations convey the basic structure of models of learning and decision making. This is because:
- any form of **learning** (including probabilistic - bayesian - belief update), can be written as an **evolution equation**, similar in form to the first equation above
- any form of **decision making** can be understood as an **action emission law**, and thus written as an **observation mapping** (from internal states to actions), similar in form to the second equation above.

More generally, most computational models for neurobiological and behavioural data share the above structure (evolution and/or observation mappings), which captures the response of relevant states (e.g. neural activity, beliefs and preferences, etc...) to experimentally controlled inputs. 
We will now describe the general structure of these models in finer details.




## Nonlinear state-space models

### Definitions & Notations

Let us first recall the notations that are used when experimentally observing the behaviour of a subject: 

- <img src="http://latex.codecogs.com/gif.latex?y%.png"/>: experimentally measured **data**. These can be categorial or continuous. In the example above, data are composed of the observed choice at each trial.
- <img src="http://latex.codecogs.com/gif.latex?x%.png"/>: **hidden states** at time or trial <img src="http://latex.codecogs.com/gif.latex?t%.png"/>. These are time-dependent, and their motion is controlled by the **evolution function** (see below). In the example above, hidden states are the value of each accessible action.
- <img src="http://latex.codecogs.com/gif.latex?\theta%.png"/>: **evolution parameters**. These determine the evolution function of hidden states. In the example above, the only evolution parameter is the learning rate.
- <img src="http://latex.codecogs.com/gif.latex?\phi%.png"/>: **observation parameters**.  These determine the **observation mapping**. In the example above, the only observation parameter is the inverse temperature.
- <img src="http://latex.codecogs.com/gif.latex?u%.png"/>: experimentally controlled **inputs**. In the example above, the inputs are the reward delivered to the subject.
- <img src="http://latex.codecogs.com/gif.latex?m%.png"/>: so-called **generative model**. This encompasses all statistical assumptions that subtend the analysis. In the example above, the generative model includes both learning and decision making equations, as well as priors on model parameters (see below).

The goal of the statistical analysis is to derive both the posterior density <img src="http://latex.codecogs.com/gif.latex?p(x,\theta,\phi|y,m)%.png"/> and the model evidence <img src="http://latex.codecogs.com/gif.latex?p(y|m)%.png"/>. The former quantifies the amount of information one possesses about unknown model parameters, and the latter is used for model comparison.

### Evolution and observation mappings

We consider so-called "state-space models", which essentially consist of two mappings:
- The evolution function <img src="http://latex.codecogs.com/gif.latex?f%.png"/> describes how hidden states change from one time sample to the next:

<img src="http://latex.codecogs.com/gif.latex?x_{t+1}=f(x_t,u_t,\theta)+\eta_t%.png"/>

where <img src="http://latex.codecogs.com/gif.latex?\eta_t%.png"/> is supposed to be iid Gaussian, with mean zero and precision (inverse variance) <img src="http://latex.codecogs.com/gif.latex?\alpha%.png"/>.  In the example above, the evolution function was given by the Q-learning equation, and the state noise precision was infinite (deterministic dynamics, i.e.: <img src="http://latex.codecogs.com/gif.latex?\eta \rightarrow 0%.png"/>).

- The observation mapping <img src="http://latex.codecogs.com/gif.latex?g%.png"/> describes how observed data is generated from hidden states. When dealing with continuous data, the observation equation is given by:

<img src="http://latex.codecogs.com/gif.latex?y_t=g(x_t,u_t,\phi)+\epsilon_t%.png"/>

where <img src="http://latex.codecogs.com/gif.latex?\epsilon_t%.png"/> is iid Gaussian, with mean zero and precision <img src="http://latex.codecogs.com/gif.latex?\sigma%.png"/>. In any case, the observation mapping <img src="http://latex.codecogs.com/gif.latex?g%.png"/> specifies the likelihood data <img src="http://latex.codecogs.com/gif.latex?p(y_t|x_t,u_t,\phi,m)%.png"/>. In the example above, the likelihood of observed choices was given by the softmax mapping (categorical data).


The following figure summarizes the model structure:

[The plate denotes repetitions over time or trials. Nodes represent variables. Gray nodes represent variables that are known by the experimenter (observed data and controlled inputs). White nodes represent unknown variables (hidden states and parameters of the model). Arrows represent causal dependencies between the variables. 

One may have to deal with deterministic systems (<img src="http://latex.codecogs.com/gif.latex?\eta=0%.png"/>). In this case, the trajectory of hidden states <img src="http://latex.codecogs.com/gif.latex?x%.png"/> through time is controlled by the inputs <img src="http://latex.codecogs.com/gif.latex?u%.png"/>, the evolution parameters <img src="http://latex.codecogs.com/gif.latex?\theta%.png"/> and the initial conditions <img src="http://latex.codecogs.com/gif.latex?x_0%.png"/>.

Note that the above class of generative models encompasses static models, i.e. models without hidden states (nor evolution parameters): 


[http://mbb-vb-toolbox.googlecode.com/svn/wiki/images/graph_static_models.png](http://mbb-vb-toolbox.googlecode.com/svn/wiki/images/graph_models.png])

This simpler structure is closer to decision making models, whereby subject do not engage in learning (e.g., inter-temporal choices).

In fact, (nonlinear) state-space models with unknown evolution, observation and precision parameters is very general. This is because the form of the evolution and observation mappings is arbitrary (e.g., nonlinear). Their inversion grand-fathers most causal models of the statistical literature, with the exception of "switch" models, i.e. models that include unknown categorical variables.


### Prior knowledge

Any data analysis relies upon prior knowledge. For example, the form of the evolution and/or observation mappings is a prior. Within a bayesian framework, the subjective aspect of the inference is made further explicit in the definition of a prior probability distribution <img src="http://latex.codecogs.com/gif.latex?p(x,\theta,\phi,\alpha,\sigma|m)%.png"/> over unknown model variables.

Priors can vary in how informative they are. This is important because the more informative they are, the stronger the influence on the posterior they have. Here, the informativeness is related to how tight prior distribution are. For Gaussian densities, this relates to the covariance matrix (informative = low variance, uninformative = high variance). Note: whatever the priors, their contribution to the posterior tends to be null as the size of data tends to infinity.

- <img src="http://latex.codecogs.com/gif.latex?p(x|\theta,\alpha,m)%.png"/>: priors on hidden states are provided through the form of the evolution function, which induces a (gaussian) transition probability density <img src="http://latex.codecogs.com/gif.latex?p(x_{t+1}|x_t,\theta,\alpha,m)%.png"/> with mean <img src="http://latex.codecogs.com/gif.latex?f(x_t,\theta,u_t)%.png"/> and precision <img src="http://latex.codecogs.com/gif.latex?\alpha%.png"/>

- <img src="http://latex.codecogs.com/gif.latex?p(\theta|m)%.png"/> and <img src="http://latex.codecogs.com/gif.latex?p(\phi|m)%.png"/>: priors on evolution and observation parameters are Gaussian distributions that are fully parameterized by their first two moments.

- <img src="http://latex.codecogs.com/gif.latex?p(\alpha|m)%.png"/> and <img src="http://latex.codecogs.com/gif.latex?p(\sigma|m)%.png"/>: priors on state and observation noise precisions are Gamma distributions that are fully parameterized by their scale (<img src="http://latex.codecogs.com/gif.latex?a%.png"/>) and shape (<img src="http://latex.codecogs.com/gif.latex?b%.png"/>) hyperparameters. For example, one can inform the VBA toolbox that the system is deterministic by assuming a priori that <img src="http://latex.codecogs.com/gif.latex?\alpha%.png"/> is 0 with infinite precision (<img src="http://latex.codecogs.com/gif.latex?a_{\alpha}=0%.png"/> and <img src="http://latex.codecogs.com/gif.latex?b_{\alpha}\rightarrow  \infty%.png"/>).

In brief, the generative model <img src="http://latex.codecogs.com/gif.latex?m%.png"/> includes the evolution and observation functions as well as the above priors on evolution, observation and precision parameters. All these are required to perform a bayesian analysis of experimental data.