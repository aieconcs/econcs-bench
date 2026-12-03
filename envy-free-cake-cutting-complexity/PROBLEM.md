---
name: Complexity of Envy-Free Cake Cutting
contributor: Ariel Procaccia
status: resolved-preprint
claims:
  - ref: "Haris Aziz, Simina Brânzei, Alireza Farhadi, MohammadTaghi Hajiaghayi, Simon Mackenzie, Ariel D. Procaccia, Alexandros Psomas, Prasanna Ramakrishnan, Nisarg Shah, Mashbat Suzuki, and Qilin Ye (contributors). Tight Deterministic Bounds for Exact Envy-Free Cake Cutting."
    url: https://hexagonmath.org/2612.00180
    date: 2026-12-02
    venue: Hexagon preprint
    outcome: resolved
    ai_assisted: true
    lean: partial
  - ref: "Qilin Ye and Yannan Bai. Cutting Down the Tower: Single-Exponential Envy-Free Cake Cutting."
    url: https://arxiv.org/abs/2609.05191
    date: 2026-09-04
    venue: arXiv preprint
    outcome: partial
    ai_assisted: true
    lean: none
  - ref: "Simon Mackenzie and Mashbat Suzuki. Exact Envy-Free Cake Cutting with Polynomial Expected Queries."
    url: https://arxiv.org/abs/2610.28535
    date: 2026-10-20
    venue: arXiv preprint
    outcome: partial
    ai_assisted: true
    lean: none
  - ref: "Alireza Farhadi and Mohammadtaghi Hajiaghayi. The Query Complexity of Envy-Free Division: Cake, Chores, and Mixed Resources."
    url: https://arxiv.org/abs/2611.11424
    date: 2026-11-08
    venue: arXiv preprint
    outcome: partial
    ai_assisted: true
    lean: full
---

## The Complexity of Envy-Free Cake Cutting

> [!NOTE]
> **Status: resolved (preprint).** *Tight Deterministic Bounds for Exact
> Envy-Free Cake Cutting* ([Hexagon:2612.00180](https://hexagonmath.org/2612.00180),
> December 2026) shows that the deterministic query complexity of exact
> envy-free cake cutting in the RW model is $\Theta(n^3)$. It gives a
> deterministic protocol that returns a complete, exactly envy-free allocation
> using $O(n^3)$ queries, and a matching $\Omega(n^3)$ lower bound for
> deterministic protocols that holds even for valuations with smooth densities
> arbitrarily close to uniform. The manuscript intentionally lists contributors
> rather than human authors (Aziz, Brânzei, Farhadi, Hajiaghayi, Mackenzie,
> Procaccia, Psomas, Ramakrishnan, Shah, Suzuki, and Ye); its proofs were
> developed primarily by GPT-6.2 Astra. Earlier steps: Ye and Bai
> ([arXiv:2609.05191](https://arxiv.org/abs/2609.05191)) gave the first
> single-exponential deterministic bound, $n^{O(1)}2^n$; Mackenzie and Suzuki
> ([arXiv:2610.28535](https://arxiv.org/abs/2610.28535)) gave a randomized
> protocol using $\widetilde{O}(n^{30})$ expected queries; and Farhadi and
> Hajiaghayi ([arXiv:2611.11424](https://arxiv.org/abs/2611.11424)) improved this
> to $O(n^{12}\log n)$ expected queries and extended the $\Omega(n^2)$ lower bound
> to randomized protocols.
> *Qualifications:* the tight $\Theta(n^3)$ bound is for deterministic
> protocols; for randomized protocols, the best known lower bound is
> $\Omega(n^2)$. Not yet peer reviewed. The lower bound and two intermediate
> upper bounds are formalized in Lean
> ([repository](https://github.com/YQL-Skorpion/cubic-EF-cake-cutting-slop)); the
> formalization of the final $O(n^3)$ deterministic upper bound is in progress.
> Farhadi and Hajiaghayi also report a
> [Lean formalization](https://github.com/farhadi94/envy-free-division) of their
> results.

### Problem Description

In the **fair division of a divisible heterogeneous resource**, the resource — called the "cake" — is represented by the interval $[0,1]$. There is a set $N=\{1,\ldots,n\}$ of agents, where each agent $i$ has a nonatomic value measure $v\_i$ over subsets of the cake. The value measure is assumed to be additive and normalized so that $v\_i([0,1])=1$.

An allocation of the cake is denoted $A=(A\_1,A\_2,\ldots,A\_n)$, where the pieces $A\_i$ are pairwise disjoint and their union is the entire cake.

An allocation is **envy-free (EF)** if every agent weakly prefers their own piece to that of every other agent:

$$
v_i(A_i)\geq v_i(A_j)
\qquad \text{for all } i,j\in N.
$$

The standard model for studying the complexity of cake cutting is the **Robertson-Webb (RW) model**, in which an algorithm can access valuations only through two types of oracle queries:

* **Cut Query:** $\mathrm{Cut}\_i(x,\alpha)$ asks agent $i$ to identify a point $y\geq x$ such that $v\_i([x,y])=\alpha$.

* **Eval Query:** $\mathrm{Eval}\_i(x,y)$ asks agent $i$ to report the value $v\_i([x,y])$.

The complexity of a cake-cutting algorithm is measured by the number of RW queries it performs.

### Known Results

* For two agents (cut-and-choose) and three agents (Selfridge-Conway), envy-free allocations can be found using a bounded number of RW queries.

* For decades, it was unknown whether a finite envy-free protocol exists for an arbitrary number of agents.

* Aziz and Mackenzie (2016) resolved this question by designing the first finite envy-free protocol for any number of agents, but its query complexity is

$$
O\left(n^{n^{n^{n^{n^n}}}}\right).
$$

* On the lower-bound side, Procaccia (2009) proved a lower bound of $\Omega(n^2)$.

### Research Goal

Close the enormous gap between the upper bound and the lower bound. Any improvement of the lower bound would be a good first step.

### Key References

* Haris Aziz and Simon Mackenzie. "A Discrete and Bounded Envy-Free Cake Cutting Protocol for Any Number of Agents." *FOCS* (2016).

* Ariel D. Procaccia. "Thou Shalt Covet Thy Neighbor's Cake." *IJCAI* (2009).
