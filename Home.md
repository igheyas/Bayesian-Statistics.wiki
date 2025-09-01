📚 Curriculum for Bayesian Statistics & Bayesian Networks
1. Foundations

Before tackling Bayesian networks, you need a strong grounding in probability and Bayesian inference.

Probability & Statistics Refresher

Probability axioms, conditional probability, independence

Bayes’ theorem

Distributions (discrete & continuous)

Expectation, variance, covariance

Likelihood vs probability

Bayesian Thinking

Prior, likelihood, posterior, evidence (marginal likelihood)

Conjugate priors (Beta-Binomial, Gamma-Poisson, Normal-Normal, Dirichlet-Multinomial)

Bayesian decision theory (loss functions, risk)

Recommended Resources

Statistical Rethinking (McElreath) – intuitive introduction

Bayesian Data Analysis (Gelman et al.) – the bible of Bayesian inference

MIT OpenCourseWare: Probability & Statistics

2. Intermediate Bayesian Inference

Here you learn to compute/posterior distributions and perform approximate inference.

Analytical & Approximate Inference

Exact inference in conjugate models

Posterior predictive distributions

Monte Carlo methods: importance sampling, rejection sampling

Markov Chain Monte Carlo (MCMC): [Metropolis–Hastings] (https://github.com/igheyas/Bayesian-Statistics/wiki/Metrolpolis-Hestings), [Gibbs sampling](https://github.com/igheyas/Bayesian-Statistics/wiki/Gibbs-Sampling)

Hierarchical Bayesian Models

Multilevel models

Shrinkage priors

Exchangeability

Model Checking

Posterior predictive checks

Bayes factors, model comparison

Recommended Resources

Doing Bayesian Data Analysis (Kruschke) – hands-on MCMC

Probabilistic Programming and Bayesian Methods for Hackers (Davidson-Pilon) – Python focus

STAN User’s Guide (practical Bayesian modelling)

3. Bayesian Networks & Graphical Models

Now you move into Bayesian networks (BNs), probabilistic graphical models, and structured inference.

Graphical Models Basics

Directed vs undirected graphical models

Conditional independence, d-separation

Factorisation of joint distributions

Bayesian Networks (BNs)

Structure of BNs

Parameter learning in BNs

Structure learning (score-based vs constraint-based methods)

Causality & BNs

Inference in BNs

Exact inference: variable elimination, message passing (belief propagation, junction tree)

Approximate inference: sampling methods, variational inference

Dynamic Bayesian Networks

Hidden Markov Models (HMMs)

Kalman filters

Recommended Resources

Probabilistic Graphical Models: Principles and Techniques (Koller & Friedman) – comprehensive reference

Daphne Koller’s Stanford lectures (freely available online)

Kevin Murphy’s Machine Learning: A Probabilistic Perspective

4. Advanced Topics

Once comfortable, you can dive deeper into cutting-edge methods.

Approximate Bayesian Inference

Variational Bayes

Expectation Propagation

Variational Autoencoders (Bayesian deep learning)

Bayesian Nonparametrics

Dirichlet Processes

Gaussian Processes

Causal Inference

Do-calculus

Bayesian causal networks

Bayesian Deep Learning

Dropout as Bayesian approximation

Bayesian neural networks

Recommended Resources

Pattern Recognition and Machine Learning (Bishop) – graphical models + variational inference

Bayesian Reasoning and Machine Learning (Barber, free online)

Neal’s Bayesian Learning for Neural Networks

5. Applications & Projects

Applied Bayesian Statistics

A/B testing with Bayesian inference

Bayesian regression & classification

Hierarchical models for grouped data

Bayesian optimisation

Bayesian Networks Applications

Medical diagnosis

Fault detection & reliability analysis

Natural language processing (topic models, HMMs)

Computer vision

Practical Tools

PyMC / PyMC3 / PyMC4 (Python)

Stan / CmdStan / RStan

Edward2 / TensorFlow Probability

pgmpy (for Bayesian networks in Python)

✅ Suggested Path to Study

Work through McElreath’s Statistical Rethinking → build intuition.

Learn MCMC & practical Bayesian analysis with PyMC or Stan.

Move into Koller & Friedman for probabilistic graphical models.

Reinforce with projects: model a medical BN, hierarchical regression in Stan, or causal inference in a real dataset.
