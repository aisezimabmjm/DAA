# Task 2: Range Sum of BST (LeetCode 938)

## 1. Problem
Given the root of a Binary Search Tree and two integers `low` and `high`, we need to calculate and return the sum of values of all nodes within the inclusive range `[low, high]`.

## 2. Approach
I used a pruned recursive Depth-First Search (DFS). Instead of visiting every single node, I use the BST ordering property to skip subtrees that cannot contain valid numbers:
1. If `root == null`, return `0`.
2. If `root.val < low`, all values in the left subtree are even smaller than `low`, so I skip `root.left` and only recurse on `root.right`.
3. If `root.val > high`, all values in the right subtree are even larger than `high`, so I skip `root.right` and only recurse on `root.left`.
4. If `low <= root.val <= high`, I include `root.val` in the sum and explore both subtrees.

### Written Tracing
**Example:** Tree `[10, 5, 15, 3, 7, null, 18]`, `low = 7`, `high = 15`
```text
      10
     /  \
    5    15
   / \     \
  3   7     18
Call 1: rangeSumBST(node=10, 7, 15) -> 10 is in range. Compute 10 + left(5) + right(15).
Call 2 (left of 10): rangeSumBST(node=5, 7, 15) -> 5 < 7, skip left child (3), check right (7).
Call 3 (right of 5): rangeSumBST(node=7, 7, 15) -> 7 is in range. Children are null (0). Returns 7.
Call 4 (right of 10): rangeSumBST(node=15, 7, 15) -> 15 is in range. Left is null, check right (18).
Call 5 (right of 15): rangeSumBST(node=18, 7, 15) -> 18 > 15, skip right child. Left is null. Returns 0.
Final Result: 10 + 7 + 15 = 32.
Challenges Faced
My initial idea was a standard traversal visiting every node and checking if (root.val >= low && root.val <= high). It worked, but it wasted time exploring branches that were out of bounds. Adding pruning (root.val < low and root.val > high) improved efficiency, though I had to make sure I used strict < and > so boundary values equal to low or high were still included.
3. Complexity
Time Complexity: O(n) in the worst case, where n is the number of nodes in the tree.
Why: If [low, high] covers all values in the tree, every node must be visited once. On average, pruning skips large parts of the tree.
Space Complexity: O(h), where h is the height of the tree (O(log n) for a balanced tree, O(n) for a skewed tree).
Why: Space is used by the recursion call stack, which grows up to the height h of the tree.
4. Reflection / Improvement
Is there a more efficient approach? Asymptotically, O(n) time is already optimal because every valid node must be visited at least once.
What would you need to change? Replace recursion with an iterative approach using an explicit Stack or Queue, pushing only valid child branches.
Improved complexity: Time complexity stays O(n) and Space Complexity remains O(h), but it avoids call stack overflow on extremely deep trees.
