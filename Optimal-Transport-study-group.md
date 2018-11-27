# Optimal Transport (OT) study group
## G# eometry, optimisation and applications in Machine Learning

Organisers:
Adam & Emile ?

Abstract:

Optimal transport (OT) provides a powerful and flexible way to compare probability measures, of all shapes: absolutely continuous, degenerate, or discrete. This includes of course point clouds, histograms of features, and more generally datasets, parametric densities or generative models. Originally proposed by Monge in the eighteenth century, this theory later led to Nobel Prizes for Koopmans and Kantorovich as well as Villani’s Fields Medal in 2010.
After having attracted the interest of mathematicians for several years, OT has recently reached the machine learning community, because it can now tackle (both in theory and numerically) challenging learning scenarios, including for instance dimensionality reduction and structured prediction problems that involve histograms or point clouds, and estimation of parametric densities or generative models in highly degenerate / high-dimensional problems.


Sessions (To be updated):

1.  Refreshing on measure theory, algebra, analysis? (Adam ?)
     * sigma-algebra, measure, Borel/Lebesgue measure, probability measure, convergence of random variables / measures
     * compact / complete / separable space, Borel space, (metric / Banach / Hilbert space)
     * distributions space

2. Introduction to optimal transport & theoretical foundations (Emile ?)
     * Monge problem: static formulation through transport map
     * Kantorovich: linear programming formulation - Kantorovich Duality Theorem
     * Benamou-Brenier variational (dynamic) formulation
     * Equivalence between formulations, existence, uniqueness
     * Real line case

3. Computational Optimal Transport
     * Linear Programming
     * Semi-discrete
     * Entropy regularisation: Sinkhorn

4. Geometry of Optimal Transport
     * Refreshing on Riemannian geometry: Gauss/sectional/Ricci curvature (analytic & synthetic), tangent space, metric tensor
     * Fisher-Rao (information) geometry of parametric densities
     * Wasserstein metric tensor and the density space

5. Gradient flow in the Wasserstein metric
     * Gradient flows
     * Discretization
     * Wasserstein gradient flows

6. Density fitting
     * Weak vs strong convergence
     * Csiszar Divergences -  Metrization of topology
     * Loss Functions for Measures
     * Sample complexity
     * Deep Generative Models Fitting

References:
- [Introduction to OT (gold!)](https://optimaltransport.github.io/slides/)
- [NIPS 2017 OT workshop](http://otml17.marcocuturi.net/schedule/)
- [Computational Optimal Transport](https://arxiv.org/abs/1803.00567)
- [OT: Old and new](http://cedricvillani.org/wp-content/uploads/2012/08/preprint-1.pdf)
- [Lecture Notes on Optimal Transport Problems](http://cvgmt.sns.it/media/doc/paper/1008/trasporto.pdf)
- [Crash course OT](http://imagedatascience.com/transport/OTCrashCourse.pdf)