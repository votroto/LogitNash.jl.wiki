The input is a multiplayer strategic game defined by utility tensors $(u_p)_{p \in N}$. Player $p$ has actions $1,\dots,D_p$. Let $\pi_p^i$ denote the probability that player $p$ plays action $i$. The unilateral deviation utility of player $p$ to action $i$ is

$$U_p^i(\pi_{-p})=\sum_{a_{-p}} u_p(i,a_{-p}) \prod_{q\neq p}\pi_q^{a_q}$$


The partial derivative with respect to the probability that player $q$ plays action $j$ is

$$\frac{\partial U_p^i}{\partial \pi_q^j}=\mathbf 1_{{p\neq q}} \sum_{a_{-(p,q)}} u_p(i,j,a_{-(p,q)}) \prod_{r\neq p,q}\pi_r^{a_r}$$

## Continuation

A *logit* equilibrium parametrized by precision $\lambda$ satisfies

$$ \pi_p^i = \frac{\exp(\lambda U_p^i(\pi_{-p}))}{\sum_j \exp(\lambda U_p^j(\pi_{-p}))} $$

The algorithm starts with a uniform profile at $\lambda=0$ and tracks the solution path towards infinity.


## Parametrization

For the sake of numerics, we track the principal branch in logspace variables.

For every player, choose action $R_p$ as reference, and let $\mu_p^i$ be the reduced log-ratio coordinate corresponding to $\pi_p^i$. Similarly let $t = \log(\lambda + 1)$. The reference action should be periodically updated to $\text{argmax}_i \mu_p^i$.

## Residual
For $i \neq R_p$

$$F_p^i(\mu, \lambda) = \mu_p^i - \lambda(U_p^i(\pi_{-p}) - U_p^{R_p}(\pi_{-p}))$$

and its partial derivatives wrt. $\mu$ are

```math
\frac{\partial F_p^i}{\partial\mu_q^j} = -\lambda\pi_q^j \left[ \left( \frac{\partial U_p^i}{\partial\pi_q^j} - \frac{\partial U_p^{R_p}}{\partial\pi_q^j} \right) - \left(U_p^i(\pi_{-p}) - U_p^{R_p}(\pi_{-p})\right) \right]
```

when $p\neq q$, or the identity matrix otherwise; while wrt. $t$ the formula is

```math
\frac{\partial F_p^i}{\partial t} = (1+\lambda)\left(U_p^{R_p}-U_p^i\right).
```

## Predictor

Using previous tangent $d\mu_{-1}$ and $dt_{-1}$ as a guide, the predictor tangent is obtained from

```math
\begin{bmatrix} F_\mu & F_t\\ d\mu_{-1}' & dt_{-1} \end{bmatrix} \begin{bmatrix} d\mu\\ dt \end{bmatrix}= \begin{bmatrix} 0\\ 1 \end{bmatrix}
```
The result is normalized. The quadratic predictor for a step size $\Delta s$ is

```math
\begin{aligned}
\hat{\mu} &= \mu + d\mu\Delta s + \frac{\Delta s^2}{2\Delta s_{-1}}(d\mu - d\mu_{-1}) \\
\hat{t} &= t + dt\Delta s + \frac{\Delta s^2}{2\Delta s_{-1}}(dt - dt_{-1})
\end{aligned}
```

## Pseudo-Arclength Constraint

Given the prediction ($\hat{\mu}$, $\hat{t}$), the arclength constraint is

```math
g(\mu,t) = (\mu-\hat{\mu})'\hat{d\mu} + (t - \hat{t})\hat{dt} = 0
```

with the partial derivatives

```math
\begin{aligned} g_\mu &= d\mu'\\ g_t &= dt \end{aligned}
```

## Corrector

The newton corrections $\mu \gets \mu + \Delta\mu$, $t \gets t + \Delta t$ are given by

```math
\begin{bmatrix} F_\mu & F_t\\ g_\mu & g_t \end{bmatrix} \begin{bmatrix} \Delta \mu\\ \Delta t \end{bmatrix}=- \begin{bmatrix} F\\ g \end{bmatrix}
```