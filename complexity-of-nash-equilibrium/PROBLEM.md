---
name: Computational Complexity of Nash Equilibrium in General Games
contributor: Simina Brânzei
rating: Hard
---

## Polynomial-Time Nash Equilibrium Computation in General Games

### Problem Description

In non-cooperative game theory, a finite game in normal form consists of a set of players $N=\{1,\ldots,n\}$, where each player $i \in N$ has a finite set of pure strategies $S_i$.

When each player $j \in N$ chooses a strategy $a_j \in S_j$, the joint strategy vector $\boldsymbol{a}=(a_1,\ldots,a_n) \in \prod_{j=1}^n S_j$ determines the outcome. Player $i$'s payoff for an outcome $\boldsymbol{a}$ is given by their utility $u_i(\boldsymbol{a})$, where $u_i : \prod_{j=1}^n S_j \to \mathbb{R}$ is the player's **utility function**.

Players can randomize over their strategy choices. A **mixed strategy** $x_i$ for player $i$ is a probability distribution over their set of pure strategies $S_i$, represented by a vector $x_i = (x_{i,a_i})\_{a_i \in S_i} \in \Delta(S_i)$ where $x_{i,a_i} \geq 0$ and $\sum_{a_i \in S_i} x_{i,a_i} = 1$. Under a mixed strategy profile $x=(x_1,\ldots,x_n)$, player $i$'s expected utility is given by:

$$
u_i(x) = \sum_{\boldsymbol{a} \in \prod S_j} \left( \prod_{j=1}^n x_{j, a_j} \right) u_i(\boldsymbol{a}).
$$

A **Nash equilibrium** is a mixed strategy profile $x^{\ast}=(x_1^{\ast},\ldots,x_n^{\ast})$ such that no player can gain by unilaterally deviating to another strategy:

$$
u_i(x_i^{\ast}, x_{-i}^{\ast}) \geq u_i(x_i, x_{-i}^{\ast}) \quad \text{for all } i \in N \text{ and } x_i \in \Delta(S_i).
$$

By Nash's existence theorem (1950), every finite game possesses at least one Nash equilibrium. For an approximation parameter $\varepsilon > 0$, an **$\varepsilon$-approximate Nash equilibrium** is a profile $x^{\ast}$ where no player can increase their expected payoff by more than $\varepsilon$ via a unilateral deviation:

$$
u_i(x_i^{\ast}, x_{-i}^{\ast}) \geq u_i(x_i, x_{-i}^{\ast}) - \varepsilon \quad \text{for all } i \in N \text{ and } x_i \in \Delta(S_i).
$$

### Known Results

**Hardness Results:**

- **3-Player and Multi-Player Games:** Daskalakis, Goldberg, and Papadimitriou (2006, 2009) proved that computing a Nash equilibrium in 4-player games is **PPAD-complete**. Daskalakis and Papadimitriou (2006) extended this to 3-player games.
- **2-Player (Bimatrix) Games:** Chen and Deng (2006) showed that computing an exact Nash equilibrium remains PPAD-complete even for 2-player games. Chen, Deng, and Teng (2009) further showed that computing an $\varepsilon$-approximate Nash equilibrium is PPAD-hard already for $\varepsilon = 1/\mathrm{poly}(n)$, so no fully polynomial-time approximation scheme exists unless PPAD $\subseteq$ P.
- **Inapproximability Bounds:** Rubinstein (SICOMP 2018) proved that computing an $\varepsilon$-approximate Nash equilibrium is PPAD-hard for some constant $\varepsilon > 0$ in $n$-player games, even for polymatrix and degree-3 graphical games in which each player has two actions. For 2-player games, Rubinstein (FOCS 2016) showed that, assuming the Exponential Time Hypothesis for PPAD (ETH for PPAD), finding an $\varepsilon$-approximate Nash equilibrium for a constant $\varepsilon > 0$ requires quasi-polynomial time $n^{\log^{1-o(1)} n}$, nearly matching the algorithm of Lipton, Markakis, and Mehta below.

**Positive Results:**

- **Two-Player Zero-Sum Games:** Efficiently solvable in polynomial time via linear programming (von Neumann, 1928).
- **Sub-exponential Approximations:** Lipton, Markakis, and Mehta (2003) provided an $n^{O(\log n/\varepsilon^2)}$ quasi-polynomial time algorithm for $\varepsilon$-approximate equilibria in 2-player games.
- **Anonymous Games:** Daskalakis and Papadimitriou (2007, 2015) constructed a polynomial-time approximation scheme (PTAS) for anonymous games with a bounded number of actions.

### Research Goal

Does there exist an algorithm for finding an $\varepsilon$-Nash equilibrium of an $n$-player game whose running time is polynomial in the description size of the game and $\log(1/\varepsilon)$?

### Key References

* Chen, Xi, Xiaotie Deng, and Shang-Hua Teng. "Settling the complexity of computing two-player Nash equilibria." *Journal of the ACM* 56.3 (2009).
* Daskalakis, Constantinos. "The complexity of Nash equilibria." PhD dissertation, UC Berkeley (2008).
* Daskalakis, Constantinos, Paul W. Goldberg, and Christos H. Papadimitriou. "The complexity of computing a Nash equilibrium." *SIAM Journal on Computing* 39.1 (2009): 195-259.
* Daskalakis, Constantinos, and Christos H. Papadimitriou. "Three-player games are hard." *Engineering Stochastic Local Search Algorithms* (2006): 81-87.
* Daskalakis, Constantinos, and Christos H. Papadimitriou. "A polynomial-time approximation scheme for anonymous games." *STOC* (2007).
* Lipton, Richard J., Evangelos Markakis, and Aranyak Mehta. "Playing games with simple strategies." *EC* (2003).
* Rubinstein, Aviad. "Inapproximability of Nash equilibrium." *SIAM Journal on Computing* 47.3 (2018): 917-959. (Conference version: STOC 2015.)
* Rubinstein, Aviad. "Settling the complexity of computing approximate two-player Nash equilibria." *FOCS* (2016).
