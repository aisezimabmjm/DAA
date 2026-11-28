# Task 3: Convert Sorted Array to Binary Search Tree (LeetCode 108)

## 1. Problem
Given an integer array `nums` sorted in strictly ascending order, we need to construct and return a height-balanced Binary Search Tree (where the depth of the two subtrees of every node never differs by more than 1).

## 2. Approach
To keep the BST height-balanced, the left and right subtrees of every node should have roughly the same number of elements. Since `nums` is already sorted, choosing the middle element as the root ensures that half of the remaining numbers go to the left subtree and half go to the right subtree.

I used a divide-and-conquer recursive helper method `build(nums, left, right)` with index pointers:
1. If `left > right`, the current subarray is empty, so return `null`.
2. Compute the middle index `mid = left + (right - left) / 2` and create a `TreeNode` with `nums[mid]`.
3. Recursively build `root.left` from `[left, mid - 1]`.
4. Recursively build `root.right` from `[mid + 1, right]`.
5. Return `root`.

### Written Tracing
**Example:** `nums = [-10, -3, 0, 5, 9]` (indices `0` to `4`)
* **Call 1:** `build(nums, 0, 4)` -> `mid = 2`, creates root `0`.
  * Left: `build(nums, 0, 1)`, Right: `build(nums, 3, 4)`.
* **Call 2 (left):** `build(nums, 0, 1)` -> `mid = 0`, creates node `-10`.
  * Left: `build(nums, 0, -1)` -> `null`.
  * Right: `build(nums, 1, 1)` -> `mid = 1`, creates node `-3`.
* **Call 3 (right):** `build(nums, 3, 4)` -> `mid = 3`, creates node `5`.
  * Left: `build(nums, 3, 2)` -> `null`.
  * Right: `build(nums, 4, 4)` -> `mid = 4`, creates node `9`.
* **Resulting Tree:**
```text
      0
     / \
   -10  5
     \   \
     -3   9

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
