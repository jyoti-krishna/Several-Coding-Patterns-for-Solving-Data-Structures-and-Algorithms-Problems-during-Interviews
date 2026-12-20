# Pattern 17: Backtracking

## Overview
Backtracking is an algorithmic technique for solving problems recursively by trying to build a solution incrementally, one piece at a time, and removing (backtracking) any solution that fails to satisfy the constraints of the problem at any point in time.

It is essentially an optimized depth-first search (DFS) over a state-space tree where invalid branches are **pruned** early.

## How to Identify This Pattern
- You need to find **all possible** solutions, permutations, combinations, or paths.
- The problem involves making a sequence of choices under specific constraints (e.g., placing queens, filling a board, partitioning a string).
- The input size is usually small (e.g., $n \le 20$), signaling an exponential time complexity ($O(2^n)$ or $O(n!)$).

## General Template (C++)

```cpp
void backtrack(State& currentState, Result& results) {
    // 1. Base case: valid solution found
    if (isSolution(currentState)) {
        results.push_back(currentState);
        return;
    }

    // 2. Iterate through all possible choices
    for (auto& choice : getChoices(currentState)) {
        // 3. Prune invalid choices
        if (!isValid(choice, currentState)) continue;

        // 4. Make a choice
        makeChoice(choice, currentState);

        // 5. Explore further
        backtrack(currentState, results);

        // 6. Undo the choice (Backtrack)
        undoChoice(choice, currentState);
    }
}
