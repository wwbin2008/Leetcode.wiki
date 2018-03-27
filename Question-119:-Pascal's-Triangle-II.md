Given an index k, return the kth row of the Pascal's triangle.

For example, given k = 3,
Return [1,3,3,1].

Note:
Could you optimize your algorithm to use only O(k) extra space?

---
could use last question's solution.

用到一个小小的trick，即：每一行的结果可以由上一行和上一行的偏移相加得到.