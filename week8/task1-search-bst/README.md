# Task 1: Search in a Binary Search Tree (LeetCode 700)

## 1. Problem
Given the root of a Binary Search Tree (BST) and a target integer `val`, we need to find the node whose value equals `val` and return the subtree rooted at that node. If no such node exists in the tree, we return `null`.

## 2. Approach
My solution uses recursion by taking advantage of the main property of a Binary Search Tree: for any node, all values in its left subtree are smaller, and all values in its right subtree are larger.

At each step, I compare the target `val` with the current node's value:
1. If `root == null` (we hit a dead end) or `root.val == val`, I return `root`.
2. If `val < root.val`, I recursively search only the left child (`root.left`).
3. Otherwise (`val > root.val`), I recursively search only the right child (`root.right`).

### Written Tracing
**Example:** Tree `[4, 2, 7, 1, 3]`, `val = 2`
```text
      4
     / \
    2   7
   / \
  1   3
Challenges Faced
At first, I considered copying subarrays with Arrays.copyOfRange() for every recursive call, which would waste memory and time. Switching to left and right index boundaries avoided extra array allocations. I also used left + (right - left) / 2 instead of (left + right) / 2 to avoid potential integer overflow.
3. Complexity
Time Complexity: O(n), where n is the length of nums.
Why: Each element in the array is visited once to create a single TreeNode, with O(1) work per node.
Space Complexity: O(log n) auxiliary stack space (or O(n) including the output tree itself).
Why: Because the array is split in half at each step, the resulting tree is height-balanced with height log(n), so the recursion stack depth is O(log n).
4. Reflection / Improvement
Is there a more efficient approach? Asymptotically, O(n) time and O(log n) auxiliary stack space are already optimal because every element must be processed once to build n nodes.
What would you need to change? If recursion were disallowed, we could build the tree iteratively using a Queue or Stack storing index ranges (left, right) along with parent node references.
Improved complexity: Time complexity stays O(n) and auxiliary space remains O(log n) (or O(n) for a BFS queue), so the recursive index-based approach is already optimal.
