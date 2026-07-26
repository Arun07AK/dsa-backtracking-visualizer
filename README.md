# Backtracking Visualizer

An interactive, single-file visualizer for the backtracking pattern. Watch the recursion
stack grow, the decision tree unfold, and the **choose → recurse → un-choose** heartbeat
run one step at a time.

**Live:** https://arun07ak.github.io/dsa-backtracking-visualizer/

## Tabs

| Tab | Problem |
|---|---|
| Subsets | every partial state is a solution |
| Combinations (n,k) | complete when `len(state) == k` |
| Combination Sum | reuse allowed, sorted break-prune |
| Combination Sum II | no reuse, duplicate-skip + break |
| **Palindrome Partitioning** | the choice is *where to cut*, not which element |
| Word Search | the same template on a grid |
| Recursion × Iteration | binary include/skip vs. the for-loop shape |

Every tab is the same universal template with three knobs swapped out:
`is_complete?`, `available choices`, and `reuse an element?`

## Notes

Single self-contained HTML file — no build step, no dependencies, no framework.
Just open `index.html`.
