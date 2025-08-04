This document describes the algorithm used to estimate the total workload required to maintain a specific desired retention rate over a given learning period. The core of this algorithm is a dynamic programming (DP) approach based on the Markov Decision Process (MDP) framework.

## **1. Problem Formulation**

Our goal is to calculate the expected total cost (i.e., workload) of learning a new card and reviewing it over a finite time horizon. This problem is modeled as a finite-horizon stochastic dynamic programming problem.

### **1.1. State Space**

The state of a memory item (e.g., a flashcard) at any given time is defined by its memory properties and the current time.

-   **Stability ($$S$$)**: Represents how stable a memory is. A higher $$S$$ means the memory will last longer. $$S \in [S_{min}, S_{max}]$$.
-   **Difficulty ($$D$$)**: Represents the intrinsic difficulty of the memory item. $$D \in [D_{min}, D_{max}]$$.
-   **Time ($$t$$)**: Represents the time in days since the start of learning. $$t \in \{0, 1, ..., T_{max}\}$$, where $$T_{max}$$ is the total learning span.

Therefore, the state of the system at any moment can be represented by the tuple $$(s, d, t)$$.

### **1.2. Policy**

The algorithm evaluates a fixed review policy. This policy determines the next review interval based on a predefined **Desired Retention ($$DR$$)**.

For a card with stability $$s$$, the next review interval, $$ivl$$, is determined by a function:

$$
ivl = f_{ivl}(s, DR; \theta)
$$

where $$\theta$$ represents a set of parameters for the FSRS memory model. This interval $$ivl$$ is chosen such that the probability of successfully recalling the item at the time of review is approximately $$DR$$.

### **1.3. State Transitions**

When a memory item is reviewed after an interval $$ivl$$, its state transitions stochastically. The path of this transition depends on the user's feedback (grade).

1.  **Retrievability**: After an interval $$ivl$$, the probability of successful recall, or retrievability $$r$$, is given by a power forgetting curve function $$\mathcal{R}$$:

$$
r = \mathcal{R}(s, ivl; \theta)
$$

2.  **Grade Probabilities**: The user's grade $$g \in \{1, 2, 3, 4\}$$ is a random variable whose probability depends on the retrievability $$r$$.
    -   Grade `1` (Again) corresponds to a failed recall:
    $$p(g=1 | s) = 1 - r$$
    -   Grades `2, 3, 4` (Hard, Good, Easy) correspond to a successful recall. Their probability is the product of the retrievability and the conditional probability of giving a specific grade, given a successful recall, $$p(g|\text{recall})$$:
    $$p(g | s) = r \cdot p(g|\text{recall}), \quad \text{for } g \in \{2, 3, 4\}$$

3.  **Memory State Update**: After a review, the new stability $$s'$$ and difficulty $$d'$$ depend on the current $$s, d$$, the user's grade $$g$$, and the retrievability $$r$$ at the moment of review. This is defined by the state transition functions:
    - $$s' = f_S(s, d, r, g; \theta)$$
    - $$d' = f_D(d, g; \theta)$$

### **1.4. Cost Function**

Each review incurs a certain cost (workload), which depends on the user's grade $$g$$. We define an immediate cost function $$c(g)$$.

## **2. Dynamic Programming Solution**

We use **Backward Induction** to solve for the expected total cost.

### **2.1. Value Function (Cost-to-Go Function)**

We define a value function $$C(s, d, t)$$, which represents the **future expected total cost** from time $$t$$ until the end of the learning period ($$T_{max}$$), for a memory item in state $$(s, d)$$.

### **2.2. Bellman Equation**

According to our fixed policy, when in state $$(s, d)$$, we schedule a review after an interval of $$ivl = f_{ivl}(s, DR; \theta)$$. This review will occur at time $$t+ivl$$. The value function $$C(s, d, t)$$ can therefore be calculated by taking the expectation over all possible review outcomes (i.e., grades $$g$$).

This forms the Bellman equation for our algorithm:

$$
C(s, d, t) = \mathbb{E}_{g} \left[ c(g) + C(s'_g, d'_g, t + ivl) \right]
$$

Expanding the expectation, we get:

$$
C(s, d, t) = \sum_{g=1}^{4} p(g|s) \cdot \left( c(g) + C(f_S(s,d,r,g;\theta), f_D(d,g;\theta), t + f_{ivl}(s,R;\theta)) \right)
$$

### **2.3. Boundary Conditions**

The boundary condition for the algorithm is defined for times beyond the horizon. Any review scheduled to occur at or after $$T_{max}$$ has a future cost of zero.

$$
C(s, d, t) = 0, \quad \forall s, d, \text{ if } t \ge T_{max}
$$

### **2.4. Solution Process**

The algorithm iterates backward in time, starting from $$t = T_{max}-1$$ down to $$t=0$$. At each time step $$t$$, it iterates through all possible states $$(s, d)$$ and computes $$C(s, d, t)$$ using the future values $$C(\cdot, \cdot, t')$$ (where $$t' > t$$) that have already been computed.

## **3. Initial Cost Calculation**

The DP process described above calculates the future expected cost for an **existing** memory item. To find the total expected cost for learning a **new card**, we must account for the initial learning event plus the subsequent future expected cost.

The initial state of a new card, $$(s_{init}, d_{init})$$, depends on the grade given during its first-ever review, $$g_{init}$$. This initial grade has a probability distribution $$p_{init}(g_{init})$$.

Therefore, the total expected cost for a new card, $$\mathcal{C}_{total}$$, is the expectation over all possible initial grades:

$$
\mathcal{C}_ {total} = \mathbb{E}_ {g_{init}} \left[ c_{init}(g_{init}) + C(s_{init}(g_{init}), d_{init}(g_{init}), t=0) \right]
$$

This expands to:

$$
\mathcal{C}_ {total} = \sum_ {g_{init}=1}^{4} p_{init}(g_{init}) \cdot \left( c_{init}(g_{init}) + C(f_{S, init}(g_{init};\theta), f_{D, init}(g_{init};\theta), 0) \right)
$$

where $$c_{init}(g_{init})$$ is the cost of the initial learning event, and $$f_{S, init}$$ and $$f_{D, init}$$ are functions that determine the initial stability and difficulty from the initial grade.

This value, $$\mathcal{C}_{total}$$, is the final expected workload output by the algorithm.

## **4. Analysis of Cost over Time**

The value function $$C(s, d, t)$$ can be used to determine the expected cost for learning processes of specific durations and over specific intervals.

### **4.1. Duration-Dependent Cost Function**

The value function $$C(s, d, t)$$ represents the cost of a process with a remaining duration of $$(T_{max} - t)$$ days. For practical analysis, we define a duration-dependent cost function, $$V(s, d, k)$$, which is the total expected cost for a process starting in state $$(s, d)$$ and continuing for a duration of exactly $$k$$ days.

This function $$V$$ is related to $$C$$ by a change of variable:

$$
V(s, d, k) = C(s, d, T_{max} - k)
$$

### **4.2. Marginal and Interval Cost**

Using the function $$V$$, the expected cost incurred on a specific day `k` of a learning process (the marginal cost) is the difference between the cost of a k-day and a (k-1)-day process:

$$
\text{Cost of Day k} = V(s, d, k) - V(s, d, k-1)
$$

The cumulative cost over an arbitrary interval $$[t_a, t_b]$$ (inclusive, where $$1 \le t_a \le t_b$$) is the sum of the marginal costs for each day in that period. This sum telescopes to a simple expression:

$$
\mathcal{C}_ {interval}(s, d, [t_a, t_b]) = \sum_{k=t_a}^{t_b} [V(s, d, k) - V(s, d, k-1)] = V(s, d, t_b) - V(s, d, t_a-1)
$$

This allows the expected cost for any interval to be calculated with two lookups from the pre-computed value function, after converting the duration `k` back to the time index `t`.

## **5. Application: Cost for a Card Between Reviews**

This section extends the analysis to a card that is currently between two review events (i.e., "in-flight").

### **5.1. Problem Definition**

We consider a card with a known state $$(S, D)$$ and review schedule defined by:
-   $$\Delta t_{past}$$: Time elapsed since the last review.
-   $$\Delta t_{future}$$: Time remaining until the next scheduled review.

The objective is to compute the total expected cost, $$\mathcal{C}_{future}$$, over a future period of `t` days.

### **5.2. Calculation**

The calculation is contingent upon the single, upcoming review event scheduled in $$\Delta t_{future}$$ days. If this event falls outside the target period ($$\Delta t_{future} > t$$), no cost is incurred.

If the event occurs within the period, the expected cost is the sum of the immediate review cost and the subsequent future cost, averaged over all possible outcomes (grades `g`). This is expressed as:

$$
\mathcal{C}_ {future} = \mathbf{1}_ {\\{\Delta t_{future} \le t\\}} \cdot \sum_{g=1}^{4} p(g|S, ivl) \cdot \left[ c(g) + V(s'_ g, d'_ g, t - \Delta t_{future} - ivl'_k) \right]
$$

where the terms are defined as:
-   $$\mathbf{1}_{\\{\cdot\\}}$$ is the indicator function.
-   $$ivl = \Delta t_{past} + \Delta t_{future}$$ is the total interval governing the upcoming review.
-   $$p(g|S, ivl)$$ is the probability of receiving grade `g`, calculated as per Section 1.3 using the total interval $$ivl$$.
-   $$s'_g, d'_g$$ are the new stability and difficulty after a review with grade `g`.
-   $$ivl'_ k = f_{ivl}(s'_ k, DR; \theta)$$ is the new interval calculated from the new state $$(s'_k, d'_k)$$.
-   $$V(s, d, k)$$ is the duration-dependent cost function defined in Section 4. The boundary condition $$V(s, d, k \le 0) = 0$$ applies.