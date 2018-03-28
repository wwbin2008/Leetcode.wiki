Rotate an array of n elements to the right by k steps.

For example, with n = 7 and k = 3, the array [1,2,3,4,5,6,7] is rotated to [5,6,7,1,2,3,4].

---
Many ways to solve this problem.

1.brute force, move one step, repeat k times

2.could define an extra array, when do loops loop from behind. But this method is not space o(1).

i in range(len(nums)-1,k-1,-1)

3.Using Cyclic Replacements

4.Using Reverse

[[https://leetcode.com/problems/rotate-array/solution/]]