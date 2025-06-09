Replicator Dynamics for Puzzle Solving

### Replicator Dynamics and Relaxation Labelling

Let $\Omega$ be a set of objects with finite cardinality $N = |\Omega|$ and $\Lambda$ be a finite set of labels with cardinality $M = |\Lambda|$.

Let

$\mathrm{p} = ( p_{i \lambda} ) \in \mathcal{T}_{N,M}$

be a matrix such that the column $p_i$ is a probability distribution over $\Lambda$. 
Let $R_{ij\lambda\mu}$ be the compatibility score of hypothesis $(i,\lambda)$ and $(j,\mu)$, $\mathrm{R} \in \mathcal{T}_{N,N,M,M}$.
We often write $R_{ij}(\lambda,\mu)$ to emphasize the different nature of the indices.
The support that the context gives to the pair $(i,\lambda)$ is

$$q_{i}(\lambda) := \sum_{j\mu} R_{ij}(\lambda,\mu)p_{j}(\mu)$$

This defines a matrix $\mathrm{q} \in \mathcal{T}(N,M)$.

The local consistency of object is a vector

$$\mathrm{a}(\mathrm{p}) =\sum_{j\mu\lambda} R_{ij}(\lambda,\mu)p_{i}(\lambda)p_{j}(\mu) = \sum_\lambda p_{i}(\lambda)q_{i}(\lambda) = \sum_\lambda \mathrm{p} \odot \mathrm{q}$$

The average local consistency is

$$A(\mathrm{p}) = \sum_{ij\lambda\mu} R_{ij}(\lambda,\mu)p_i(\lambda)p_j(\mu) = \sum_{i\lambda }p_i(\lambda)q_i(\lambda) = \sum \mathrm{p} \odot \mathrm{q} = \sum_i \mathrm{a}(\mathrm{p})$$

We are interested in finding an assignment $\mathrm{p}$ such that the global consistency is maximized, that is 

$$\arg \max_\mathrm{p} A(\mathrm{p})$$

Replication dynamics are a dynamical system described by the equations

$$\mathrm{p}^{(t+1)} = \mathrm{p}^{(t)} \odot \mathrm{q}^{(t)} / \mathrm{a}^{(t)}$$

where the division is broadcasted in the natural way. More explicitly 

```math
p^{(t+1)}_i(\lambda) = \frac{p_i^{(t)}(\lambda)q_i^{(t)}(\lambda)}{\sum_\nu p^{(t)}_{i}(\nu)q^{(t)}_{i}(\nu)}
```

Notice that for every $t$, $\mathrm{p}^{(t+1)}$ stays in the multi-simplex $(\Delta_M)^N$, in fact

$$\sum_\lambda \mathrm{p}^{(t+1)} = \sum_\lambda \mathrm{p}^{(t)} \odot \mathrm{q}^{(t)} / \mathrm{a}^{(t)} = \frac{\mathrm{a}^{(t)}}{\mathrm{a}^{(t)}} = \mathrm{1}$$

It can be proved that if $R$ is non-negative and symmetric in the sense that

$$R_{ij}(\lambda,\mu) \ge 0, \quad R_{ij}(\lambda,\mu) = R_{ji}(\mu,\lambda)$$

then the iteration converges to a maximizer of $A$.

##### Negative Compatibility
Suppose $R_{ij}(\lambda,\mu) \in [-m,\infty)$, with $m \in \mathbb{R}_{\ge 0}$, or, in other words

$$m := \max\{-\min(R),0\}$$

We can shift $\bar{R} := R + m$ to get a non-negative tensor and use RD as normal.

This is equivalent to use the original $R$ and to shift the support by $m \cdot N$, in fact

$$\bar{q}_{i}(\lambda) := \sum_{j\mu} \bar{R}_{ij}(\lambda,\mu)p_{j}(\mu) = \sum_{j\mu} R_{ij}(\lambda,\mu)p_{j}(\mu) + m \cdot \sum_{j\mu} p_{j}(\mu)$$

leading to

$$\bar{q}_{i}(\lambda) := q_{i}(\lambda) + m\cdot\sum_{j} \sum_\mu p_{j}(\mu) = q_{i}(\lambda) + m\cdot\sum_{j} 1 = q_{i}(\lambda) + m\cdot N$$

### Replicator Dynamics for Puzzle Solving

Let now $\mathbb{P}$ be a puzzle. We can identify the objects as the pieces of a puzzle and labels as (absolute) configurations, that is $\Lambda = Q = \mathbb{R}^2 \times S^1$. The element $R_{ij}(\lambda,\mu)$ will be the compatibility of piece $i$ in configuration $\lambda = (\mathrm{x},\alpha)$ and piece $j$ in configuration $\mu = (\mathrm{x}', \beta)$.

The support will take the following form

$$q_{i}(\mathbf{x},\alpha) = \sum_{j} \sum_{(\mathrm{x}',\beta) \in Q} R_{ij}((\mathrm{x},\alpha),(\mathrm{x}',\beta)) \cdot p_{j}(\mathrm{x}',\beta)$$

As discussed, in puzzle solving only relative configurations are relevant. Let $\Psi_{ij}(q)$ be the compatibility of piece $i$ and piece $j$ in relative configuration $q \in Q$.  By setting

$$R_{ij}((\mathrm{x},\alpha),(\mathrm{x}',\beta)) = \Psi_{ij}(R_{-\alpha}(\mathrm{x}'-\mathrm{x}),\beta - \alpha)$$

the support becomes

$$q_{i}(\mathrm{x},\alpha) = \sum_{j}\sum_{(\mathrm{x}',\beta) \in Q} \Psi_{ij}(R_{-\alpha}(\mathrm{x}'-\mathrm{x}),\beta - \alpha)\cdot p_{j}(\mathrm{x}',\beta)$$

or

$$q_{i}(\mathrm{x},\alpha) = \sum_{j}\sum_{(\delta_\mathrm{x},\delta_\alpha) \in Q} \Psi_{ij}(R_{-\alpha}(\delta_\mathrm{x}),\delta_\alpha)\cdot p_{j}(\mathrm{x} +\delta_\mathrm{x},\alpha + \delta_\alpha)$$

That can be written by using a convolution in the translation variable

$$\sum_{j} \sum_{\beta} \left[\Psi_{ij}(R_{-\alpha}(\cdot),\beta - \alpha)\ast p_{j}(\cdot,\beta)\right](\mathrm{x})$$

or in both variables

$$\sum_{j} \left[R^*_{-\alpha}\Psi_{ij}\ast p_{j}\right](\mathrm{x},\alpha)$$

where $\ast$ denotes convolution and $R^*_{-\alpha}\Psi_{ij}$ denotes the function

$$(\mathrm{x}',\beta) \mapsto \Psi_{ij}(R_{-\alpha}(\mathrm{x}'),\beta)$$

#### Discretization

When it comes to implementation we need to introduce a discretization of the reconstruction space. This discretization must play nice with the discretization of the compatibility $\Psi$ tensor.

This means that we introduce a discretization $(M_x,M_y,M_\theta)$ of $Q$ such that $M_\theta \le N_\theta$, usually $M_\theta = N_\theta$. Labels will become indices associated with this discretization.

In this setting the set of labels $\Lambda =[M_x] \times [M_y] \times [M_\theta]$ and the formula for support becomes

$$q_{i}[n_x,n_y,n_\alpha] = \sum_{j} \sum_{(n_x',n_y',n_\beta) \in \Lambda} R_{ij}[(n_x,n_y,n_\theta),(n_x',n_y',n_\beta)] \cdot p_{j}(n_x',n_y',n_\beta)$$

Let us denote by $\iota: \mathbb{R}^2 \to \mathbb{N}^2$ the function such that

$$\iota(x_i,y_i) = (i,j)$$

We will denote by $\check{\alpha}$ and $\check{\beta}$ the indices associated to the angles.

$$\hat{R}_{ij}[(\iota(\mathrm{x}),\check{\alpha}),(\iota(\mathrm{x}'),\check{\beta})] = \hat{\Psi}_{ij}[\iota(R_{-\alpha}(\mathrm{x}'-\mathrm{x})),\check\beta - \check\alpha]
$$


```python

Q = np.zeros((N,N_x,N_y,N_theta))

for i in range(N):
	for alpha_idx in range(num_rot):
		
		# rotate the tensor R in the (x,y) dimensions
		R_i_rot = rotate(R[i],rot_values[alpha_idx])
		# subtract alpha_idx with periodicity (shift by alpha_idx and wrap around)
		R_i_hat = np.roll(R_i_rot, alpha_idx, axis=2)
		
		Q_i_alpha = Q[i,:,:,alpha_idx]
		for j in range(N):
			for beta_idx in range(num_rot):
				Q_i_alpha = Conv2D(P_j_beta, R_ij_beta_rotated)
		

```
