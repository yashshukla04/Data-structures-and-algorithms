# 167. Two Sum II - Input Array Is Sorted

Platform: LeetCode | Difficulty: Medium | Pattern: Two Pointers

* Approach
Given a sorted 1-indexed array `numbers` and a `target`, place one pointer (`left`) at the start (`0`) and one pointer (`right`) at the end (`numbers.length - 1`).
* If `numbers[left] + numbers[right] == target`, return `[left + 1, right + 1]` (1-based indices).
* If the sum is less than `target`, move `left` right to increase the sum.
* If the sum is greater than `target`, move `right` left to decrease the sum.

* Complexity
* **Time Complexity:** $O(n)$ — each pointer moves at most once across the array.
* **Space Complexity:** $O(1)$ — uses constant extra space.
