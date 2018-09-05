A peak element is an element that is greater than its neighbors.

Given an input array nums, where nums[i] ≠ nums[i+1], find a peak element and return its index.

The array may contain multiple peaks, in that case return the index to any one of the peaks is fine.

You may imagine that nums[-1] = nums[n] = -∞.

Example 1:

Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element and your function should return the index number 2.
Example 2:

Input: nums = [1,2,1,3,5,6,4]
Output: 1 or 5 
Explanation: Your function can return either index number 1 where the peak element is 2, 
             or index number 5 where the peak element is 6.

---
解题思路

   /\
  /  \/\   /\
 /      \/   \
/             \

从上图可以看出，一条上升的边和一条下降的边之间至少夹着一个顶点元素。由于左右两边各有一个无穷小的元素，所以起始的时候最左边的边是上升的，最右边的边是下降的。要求时间复杂度为log(n)，我们可以通过二分搜索来判断。我们取中点和它后面的一个点，如果这两个点构成的边是上升的，那我们就把中点左边的点抛弃掉，这时候仍然满足最左边的边是上升的，最右边的边是下降的；如果两个点构成的边是下降的，那么该把中点右边的点抛弃掉，这样仍然满足上面的要求，保证左右两个点之间至少有一个顶点元素。至于如何在两点中选择新的左右节点，我们要尽可能使新的左右节点靠近顶点元素，因为最终的终止条件是左右节点重合。所以选择新的左节点时，应该选中点的后一个节点，而选新的右节点时，选择中点。

    def findPeak(self, A):
        # write your code here
        start, end = 1, len(A) - 2
        while start + 1 <  end:
            mid = (start + end) / 2
            if A[mid] < A[mid - 1]:
                end = mid
            elif A[mid] < A[mid + 1]:
                start = mid
            else:
                end = mid

        if A[start] < A[end]:
            return end
        else:
            return start

skip the first and last element (infinity). determine in last step

