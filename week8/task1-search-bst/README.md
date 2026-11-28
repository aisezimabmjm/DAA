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
