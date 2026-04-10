# 🔢 LeetCode 15: 3Sum (C++)

An optimized implementation to find all unique triplets in an array that sum up to zero, utilizing sorting and the two-pointer technique.

## 📖 Problem Description
Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.

The solution set **must not** contain duplicate triplets.

### Example
- **Input:** `nums = [-1,0,1,2,-1,-4]`
- **Output:** `[[-1,-1,2],[-1,0,1]]`

## 🛠️ Technical Approach
This solution optimizes the brute-force $O(n^3)$ approach to **$O(n^2)$**:
1. **Sorting:** First, we sort the array. This is crucial for using the two-pointer approach and for easily skipping duplicate values.
2. **Fixed Element:** We iterate through the array, fixing one element `nums[i]` at a time.
3. **Two-Pointer Search:** For each fixed element, we use two pointers (`left` and `right`) to find pairs that sum to `-nums[i]`.
4. **Duplicate Handling:** 
   - We skip `nums[i]` if it's the same as the previous element.
   - Inside the while loop, after finding a valid triplet, we increment `left` and decrement `right` past any identical values to ensure the result set is unique.

## 📊 Complexity Analysis
- **Time Complexity:** $O(n^2)$ — The sorting takes $O(n \log n)$, and the nested loops (one `for` and one `while`) take $O(n^2)$.
- **Space Complexity:** $O(\log n)$ or $O(n)$ — Depending on the implementation of the sorting algorithm, excluding the space required for the output list.

## 💡 Key Edge Cases Handled
- **Small Arrays:** Correctly handles inputs with fewer than 3 elements.
- **All Zeros:** `[0, 0, 0, 0]` correctly returns `[[0, 0, 0]]`.
- **Duplicate Elements:** Robustly avoids duplicate triplets in the output using value comparisons.
