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

The algorithm evaluates a fixed review policy. This policy determines the next review interval based on a predefined **Desired Retention ($$R$$)**.

For a card with stability $$s$$, the next review interval, $$ivl$$, is determined by a function:

$$
ivl = f_{ivl}(s, R; \theta)
$$

where $$\theta$$ represents a set of parameters for the FSRS memory model. This interval $$ivl$$ is chosen such that the probability of successfully recalling the item at the time of review is approximately $$R$$.

### **1.3. State Transitions**

When a memory item is reviewed after an interval $$ivl$$, its state transitions stochastically. The path of this transition depends on the user's feedback (rating).

1.  **Probability of Recall**: After an interval $$ivl$$, the probability of successful recall (i.e., retention) is given by a power forgetting curve function $$\mathcal{R}$$:

$$
p(\text{recall}) = \mathcal{R}(s, ivl; \theta)
$$

2.  **Rating Probabilities**: The user's rating $$k \in \{1, 2, 3, 4\}$$ is a random variable.
    -   Rating `1` (Again) corresponds to a failed recall. Its probability is:
$$p(k=1 | s) = 1 - \mathcal{R}(s, f_{ivl}(s, R; \theta); \theta)$$
    -   Ratings `2, 3, 4` (Hard, Good, Easy) correspond to a successful recall. Their probability is the product of the recall probability and the conditional probability of giving a specific rating, given a successful recall, $$p(k|\text{recall})$$:
$$p(k | s) = \mathcal{R}(s, f_{ivl}(s, R; \theta); \theta) \cdot p(k|\text{recall}), \quad \text{for } k \in \{2, 3, 4\}$$

3.  **Memory State Update**: After a review, the new stability $$s'$$ and difficulty $$d'$$ depend on the current $$s, d$$ and the user's rating $$k$$. This is defined by the state transition functions:
    - $$s' = f_S(s, d, k; \theta)$$
    - $$d' = f_D(d, k; \theta)$$

### **1.4. Cost Function**

Each review incurs a certain cost (workload), which depends on the user's rating $$k$$. We define an immediate cost function $$c(k)$$.

## **2. Dynamic Programming Solution**

We use **Backward Induction** to solve for the expected total cost.

### **2.1. Value Function (Cost-to-Go Function)**

We define a value function $$C(s, d, t)$$, which represents the **future expected total cost** from time $$t$$ until the end of the learning period ($$T_{max}$$), for a memory item in state $$(s, d)$$.

### **2.2. Bellman Equation**

According to our fixed policy, when in state $$(s, d)$$, we schedule a review after an interval of $$ivl = f_{ivl}(s, R; \theta)$$. This review will occur at time $$t+ivl$$. The value function $$C(s, d, t)$$ can therefore be calculated by taking the expectation over all possible review outcomes (i.e., ratings $$k$$).

This forms the Bellman equation for our algorithm:

$$
C(s, d, t) = \mathbb{E}_{k} \left[ c(k) + C(s'_k, d'_k, t + ivl) \right]
$$

Expanding the expectation, we get:

$$
C(s, d, t) = \sum_{k=1}^{4} p(k|s) \cdot \left( c(k) + C(f_S(s,d,k;\theta), f_D(d,k;\theta), t + f_{ivl}(s,R;\theta)) \right)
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

The initial state of a new card, $$(s_{init}, d_{init})$$, depends on the rating given during its first-ever review, $$k_{init}$$. This initial rating has a probability distribution $$p_{init}(k_{init})$$.

Therefore, the total expected cost for a new card, $$\mathcal{C}_{total}$$, is the expectation over all possible initial ratings:

$$
\mathcal{C}_ {total} = \mathbb{E}_ {k_{init}} \left[ c_{init}(k_{init}) + C(s_{init}(k_{init}), d_{init}(k_{init}), t=0) \right]
$$

This expands to:

$$
\mathcal{C}_ {total} = \sum_ {k_{init}=1}^{4} p_{init}(k_{init}) \cdot \left( c_{init}(k_{init}) + C(f_{S, init}(k_{init};\theta), f_{D, init}(k_{init};\theta), 0) \right)
$$

where $$c_{init}(k_{init})$$ is the cost of the initial learning event, and $$f_{S, init}$$ and $$f_{D, init}$$ are functions that determine the initial stability and difficulty from the initial rating.

This value, $$\mathcal{C}_{total}$$, is the final expected workload output by the algorithm.

## **4. Calculation of Cost for a Specific Duration**

The value function $$C(s, d, t)$$ derived from the backward induction possesses a precise interpretation essential for further analysis. This allows for the exact calculation of expected costs over learning processes of arbitrary durations.

### **4.1. The Interpretation of the Value Function**

The value function $$C(s, d, t)$$ represents the total expected cost for a learning process initiated from state $$(s, d)$$ that runs for a total duration of $$(T_{max} - t)$$ days. The index `t` thus corresponds to the start time of a process relative to the end of the horizon, $$T_{max}$$. A smaller index `t` corresponds to a longer process duration, with $$C(s, d, 0)$$ representing the cost over the full horizon.

### **4.2. The Duration-Dependent Cost Function**

For clarity and practical application, it is useful to define a cost function explicitly in terms of the process duration. Let $$V(s, d, k)$$ be the total expected cost of a learning process for a card starting in state $$(s, d)$$ and continuing for a duration of exactly $$k$$ days.

This function $$V$$ is directly related to the computed value function $$C$$ through a change of variable. The cost of a k-day process is equivalent to the cost of a process starting at time $$t = T_{max} - k$$ and running to completion. Therefore:

$$
V(s, d, k) = C(s, d, T_{max} - k)
$$

This equation provides the formal transformation from the algorithm's backward-indexed value function to a more intuitive forward-duration cost function.

### **4.3. Applications of the Duration-Dependent Cost Function**

#### **4.3.1. Total Cost for a Given Duration**

To determine the total expected cost for a process of an arbitrary duration `k` (where $$k \le T_{max}$$), one can directly apply the transformation formula. The cost is obtained by a lookup in the pre-computed $$C$$ matrix:

$$
\text{Total Cost for k days} = V(s, d, k) = C(s, d, T_{max} - k)
$$

#### **4.3.2. Marginal Cost of the k-th Day**

Furthermore, it is possible to determine the expected cost incurred on a specific day of the process. The marginal cost of the `k`-th day is defined as the difference between the total cost of a `k`-day process and the total cost of a `(k-1)`-day process.

$$
\text{Marginal Cost of Day k} = V(s, d, k) - V(s, d, k-1)
$$

By substituting the transformation formula, we can express this marginal cost in terms of the original value function $$C$$:

$$
\text{Marginal Cost of Day k} = C(s, d, T_{max} - k) - C(s, d, T_{max} - (k-1))
$$

$$
= C(s, d, T_{max} - k) - C(s, d, T_{max} - k + 1)
$$

This demonstrates that the marginal cost for any day of a learning process can be calculated exactly and efficiently by differencing two adjacent values from the pre-computed value function matrix.

#### **4.3.3. Cost over a Specific Interval**

The formalism can be extended to compute the expected cost over any arbitrary interval $$[t_a, t_b]$$ (inclusive, where $$1 \le t_a \le t_b \le T_{max}$$) within a learning process. The cost over this interval is the sum of the marginal costs for each day within it.

$$
\text{Cost over Interval } [t_a, t_b] = \sum_{k=t_a}^{t_b} (\text{Marginal Cost of Day k})
$$

Substituting the expression for marginal cost yields a telescoping sum:

$$
\sum_{k=t_a}^{t_b} [V(s, d, k) - V(s, d, k-1)]
$$

$$
= [V(s, d, t_a) - V(s, d, t_a-1)] + [V(s, d, t_a+1) - V(s, d, t_a)] + \dots + [V(s, d, t_b) - V(s, d, t_b-1)]
$$

The intermediate terms cancel, simplifying the expression to:

$$
\text{Cost over Interval } [t_a, t_b] = V(s, d, t_b) - V(s, d, t_a-1)
$$

This elegant result shows that the expected cost over any interval is the difference between the total costs of two processes with durations corresponding to the interval's end and start points. In terms of the original value function $$C$$, the formula is:

$$
\text{Cost over Interval } [t_a, t_b] = C(s, d, T_{max} - t_b) - C(s, d, T_{max} - (t_a-1))
$$