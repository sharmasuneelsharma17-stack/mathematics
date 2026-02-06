# Multi-Objective Differential Evolution with Directional Generation

This repository documents a **multi-objective differential evolution (MODE)** algorithm that integrates a **directional generation mechanism** for multi-objective optimization problems. The method combines classical differential evolution operators with a directional search step to guide offspring toward promising regions of the Pareto front.

## Overview

Multi-objective differential evolution extends DE by maintaining a population of candidate solutions and selecting survivors based on Pareto dominance and diversity. The **directional generation mechanism** augments offspring creation with a direction vector derived from elite solutions, steering candidates toward balanced trade-offs across objectives.

## Algorithm Outline

1. **Initialize** a population of size `N` within variable bounds.
2. **Evaluate** objective vectors for all individuals.
3. **Iterate** until termination criteria are met:
   1. **Mutation**: create a mutant vector using DE strategies (e.g., `DE/rand/1`).
   2. **Crossover**: combine parent and mutant to generate trial candidates.
   3. **Directional Generation**:
      - Select a set of elite solutions from the current non-dominated front.
      - Compute a direction vector toward the centroid (or a weighted reference) of the elite set.
      - Adjust trial vectors along this direction with a controlled step size.
   4. **Selection**:
      - Use Pareto dominance to select survivors.
      - Apply diversity preservation (e.g., crowding distance).
4. **Return** the final non-dominated set as the approximate Pareto front.

## Key Components

- **Directional Vector**: encourages convergence by leveraging the structure of elite solutions.
- **Adaptive Step Size**: prevents premature convergence by scaling direction steps based on spread/diversity.
- **Diversity Preservation**: ensures the population samples the Pareto front uniformly.

## Potential Extensions

- Dynamic reference point selection for direction vectors.
- Constraint handling via feasibility rules or penalty functions.
- Hybridization with local search for exploitation in late stages.

## Suggested Pseudocode

```
Initialize population P
Evaluate objectives for P
while stopping condition not met:
    for each individual x in P:
        v = mutation(x, P)
        u = crossover(x, v)
        u = directional_generation(u, elite(P))
        evaluate u
        P = selection(P, u)
return non_dominated(P)
```

## References

If you implement or extend this algorithm, cite foundational work on differential evolution and multi-objective optimization, and document any specific directional generation strategy used.
