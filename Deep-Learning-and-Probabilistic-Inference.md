This reading groups a merged of the [Probabilistic Inference](https://github.com/oxmlcs/ML_bazaar/wiki/Probabilistic-Inference) and [Deep Learning](https://github.com/oxmlcs/ML_bazaar/wiki/Deep-Learning) reading groups.


The meetings are held in the Department of Statistics. We'll meet on a weekly basis on ***Wednesdays 1100-1230***.  Meetings will be in LG.05.

Organisers: Yee Whye

## Trinity 2019
| Date| Deep dive topic | Interesting paper(s) | Notes| 
|---|---|---|---|
|26/6/2019| paused | paused | [Bayesian Nonparametrics](https://www.stats.ox.ac.uk/bnp12/) |
|3/7/2019| Jef, Rob, Kaspar, Tom, Edwin: ICML retrospective | paused | |
|10/7/2019| paused | paused | |
|17/7/2019| AdamG, AdamF: [Monte Carlo Gradient Estimation in Machine Learning](https://arxiv.org/pdf/1906.10652.pdf) | paused | |
|24/7/2019| AdamK: [Monte Carlo Gradient Estimation in Machine Learning](https://arxiv.org/pdf/1906.10652.pdf) | Kaspar | |
|31/7/2019| Jef, Jin: [Conditional Neural Adaptive Process](https://arxiv.org/abs/1906.07697) | Rob | |
|7/8/2019| Yuan: [Gen: A General-Purpose Probabilistic Programming System with Programmable Inference](https://github.com/probcomp/Gen) | - | |
|14/8/2019| Very large models/Aidan | | |
|21/8/2019|  | | |
|28/8/2019|  | | |
|4/9/2019|  | | |
|11/9/2019|  | | |
|18/9/2019|  | | |
|25/9/2019|  |  | |
|2/10/2019|  |  | |
|9/10/2019|  |  | |
|16/10/2019|  |  | |
|23/10/2019|  |  | |
|30/10/2019|  |  | |

## Interesting papers roster:

* The person at the top of the list is next in line to present.
* If they cannot present, e.g. if they are presenting deep dive topic or if they are away, it is their responsibility to let people know who is presenting.
* The presenter will be moved to the bottom of the list
* Pick a paper or set of papers on a topic that you found interesting and that you think the ground should know about as well.  You can pick papers from the list below.
* Prepare a 15-20 min presentation, leaving 10 min for questions and discussions. 

| Roster| Notes| 
|-----|---|
| Tom||
| Edwin||
| Tim||
| Joost||
| AdamG||
| AdamK||
| Bradley||
| Emile||
| Jin||
| Yuan||
| AdamF||
| Xenia||
| Bobby||
| Anthony||
| Bryn||
| Aidan||
| Jef||
| Kaspar||
| Rob||


## Deep dive topics

Deep generative models and related:
* Relationships between VAE / AE and [Probabilistic, Robust] PCA / Factor Analysis / ICA: [nice slides](https://www.cs.ubc.ca/~schmidtm/Courses/540-W16/L12.pdf), [Hidden Talents of the Variational Autoencoder](https://arxiv.org/pdf/1706.05148.pdf)
* implicit generative models. tom
* nonlinear ICA, self-supervised learning and contrastive predictive coding. 
* Unbiased Implicit Variational Inference https://arxiv.org/abs/1808.02078

geometries, symmetries and relations:
* Gauge convolutions from Taco Cohen
* Geometric deep learning (graph convolution)
* https://deepai.org/publication/an-explicitly-relational-neural-network-architecture

GPs:
* review of GPs, scalable GPs. Kaspar / Tim

neural architectures:

* Causal inference
* meta-learning, neural processes (Jef, Jin)
* https://arxiv.org/pdf/1905.11697.pdf
* invertible models.
* Aidan: very big neural networks overview
* recent submissions (Bradley)

others:
* ABC, Likelihood-free inference e.g. [this](https://arxiv.org/abs/1805.07226) (AdamF, Bradley)
* (f/Wasserstein/Sinkhorn/MMD/Cramer)-GAN (Charline, Emile, Xenia, Antony, AdamK) and their properties: [Demystifying MMD GANs](https://arxiv.org/abs/1801.01401), [f-GAN](https://www.semanticscholar.org/paper/f-GAN%3A-Training-Generative-Neural-Samplers-using-Nowozin-Cseke/6a4291dd236edde57558206981ecf0cbf5123804), [Wasserstein GAN](https://arxiv.org/pdf/1701.07875.pdf), [Learning Generative Models with Sinkhorn Divergences](https://arxiv.org/abs/1706.00292), [Parametric Adversarial Divergences are Good Task Losses for Generative Modeling](https://arxiv.org/abs/1708.02511), [Approximation and Convergence Properties of Generative Adversarial Learning](arxiv.org/abs/1705.08991v1)
* learning [CDFs](https://arxiv.org/abs/1811.00974) and [inverse CDFs](https://arxiv.org/abs/1806.05575) (adamk)
* State-space models and TDVAE (AdamK)
* Theo Weber's big paper on credit assignment (Theo?)
* mutual information estimation: AdamF? http://bayesiandeeplearning.org/2018/papers/136.pdf
* [Lagging inference network](https://openreview.net/forum?id=rylDfnCqF7), [BIVA](https://arxiv.org/abs/1902.02102)
* Privacy preserving methods (Judith)
* Fairness & Interpretability

Guest speakers:
* Sam Smith
* Michalis Titsias

Ideas:
* Multitask learning as Multi-objective optimization


## Introductory material:
### Deep learning

* Supervised Learning
 * Feed-Forward Neural Networks
    * Hugo Larochelle's lecture @ Deep Learning Summer School(DLSS) 2016 [[slides](https://dl.dropboxusercontent.com/u/19557502/cifar_dlss_2016.pdf)] [[video](http://videolectures.net/deeplearning2016_larochelle_neural_networks/)]
    * Chapter 6 of Deep Learning Book by Goodfellow, Bengio & Courville [[pdf](http://www.deeplearningbook.org/contents/mlp.html)]
    * Module 1: Neural Networks of Stanford CS231n course [[course website](http://cs231n.github.io/)]
 * Convolutional Neural Networks (CNNs)
    * Module 2: CNNs of Stanford CS231n course [[course website](http://cs231n.github.io/)]
    * Chapter 9 of Deep Learning Book [[pdf](http://www.deeplearningbook.org/contents/convnets.html)]
    * A guide to convolution arithmetic for deep learning [[pdf](https://arxiv.org/pdf/1603.07285v1.pdf)]
 * Recurrent Neural Networks (RNNs)
    * Yoshua Bengio's lecture @ DLSS 2016 [[slides](https://drive.google.com/file/d/0B_wzP_JlVFcKdlhTUG9KMTVjLVNhMlJKYnJybC1BcDJEVngw/view)] [[video](http://videolectures.net/deeplearning2016_bengio_neural_networks/)]
    * Chapter 10 of Deep Learning Book [[pdf](http://www.deeplearningbook.org/contents/rnn.html)]
* Unsupervised Learning
 * Chapter 20 of Deep Learning Book [[pdf](http://www.deeplearningbook.org/contents/generative_models.html)]
 * Ruslan Salakhutdinov's lecture @ DLSS 2016 [[slides](https://drive.google.com/file/d/0B_wzP_JlVFcKYXZKTkJWUWE2NjA/view)] [[video](http://videolectures.net/deeplearning2016_salakhutdinov_generative_models/)]

### Probabilistic Leraning
* Gatsby Probabilistic learning course [[website](http://www.gatsby.ucl.ac.uk/teaching/courses/ml1/)]

# Past Meetings

## Trinity 2019
| Date           | Presenter   | Topic                  | Material |
|----------------|-------------|------------------------|-----------|
|8/5/2019| AdamF, Emile | T.S. Cohen, M. Welling, Group Equivariant Convolutional Networks. ICML 2016, T.S. Cohen, M. Geiger, J. Koehler, M. Welling, Spherical CNNs. ICLR 2018 | |
|15/5/2019| Edwin, Hyunjik | Marginal likelihood approximations, [transformers](https://arxiv.org/abs/1706.03762) | | 
|22/5/2019| | no meeting (NeurIPS) | |
|29/5/2019|Hyunjik, Kaspar | transformers continued, [covariate GPLVMs](http://proceedings.mlr.press/v97/martens19a.html) | |
|5/6/2019| Emilien, Jef, AdamG, Joost, Aidan?, Leon? | NeurIPS submissions| Rob later|
|12/6/2019| paused | due to ICML ||
|19/6/2019| Xenia | [VQ-VAE](https://arxiv.org/abs/1711.00937) | |

## Hilary 2019
| Date           | Presenter   | Topic                  | Material |
|----------------|-------------|------------------------|-----------|
|30/1/2019|AdamGolinski, Emile, Edwin, Tom| ICML Submissions | |
|6/2/2019|Rob Cornish, Antony, AdamG, AdamK| ICML Submission (Rob), Flows | |
|13/2/2019|Espen Bernton | [Langevin Monte Carlo and JKO splitting](http://proceedings.mlr.press/v75/bernton18a/bernton18a.pdf) | |
|13/2/2019| Emilien | [Neural ODEs](https://arxiv.org/abs/1806.07366), [FFJORD](https://arxiv.org/abs/1810.01367) | |
|20/2/2019| Soufiane | [On Selection of Initialisation and Activation Function of Deep NNs](https://arxiv.org/abs/1805.08266) | |
|20/3/2019| Jef, Jin, AdamF | [Graph NNs](https://arxiv.org/abs/1806.01261) | |
|27/3/2019 | Anthony, Ralph Abboud | [Neural Tangent Kernel](https://arxiv.org/abs/1806.07572), Reasoning and deep learning | |
|3/4/2019 | Anthony, Bobby, Joost | [Neural Tangent Kernel](https://arxiv.org/abs/1806.07572) cont, [invariance and adversarial robustness in iRevNet](https://openreview.net/forum?id=BkfbpsAcF7) | |
|24/4/2019| Emile, AdamF, Bradley/Yuan | UAI submissions and [Low-level First-order PPL](https://arxiv.org/abs/1903.02482) | |



## MT 2018
| Date           | Presenter   | Topic                  | Materials |
|----------------|-------------|------------------------|-----------|
|12/10/2018|Emile| Riemannian Geometry of deep generative models | [Paper](https://arxiv.org/abs/1710.11379) |
|19/10/2018|Adam F| Mutual Information Estimation |[Paper](https://arxiv.org/pdf/1801.04062.pdf) |
|26/10/2018|| ICLR reviews|  |
|2/11/2018|Hyunjik| Attentive Neural Processes| [Paper](https://openreview.net/forum?id=SkE6PjC9KX) |
|9/11/2018|Jin, Charline & Emilien| Reparameterised gradients| Papers: [rebar](https://arxiv.org/abs/1703.07370), [implicit](https://arxiv.org/abs/1805.08498), [doubly-reparameterised](https://arxiv.org/abs/1810.04152)
|16/11/2018|Hyeonwoo Noh| Transfer Learning | [Paper1](http://proceedings.mlr.press/v80/sun18a.html)&[Paper2](https://arxiv.org/abs/1810.02358)
|23/11/2018| Several | NeurIPS 2018 OxCSML accepted papers |
|30/11/2018| Several | NeurIPS 2018 accepted papers ||