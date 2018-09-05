Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.

(i.e.,  [0,1,2,4,5,6,7] might become  [4,5,6,7,0,1,2]).

Find the minimum element.

You may assume no duplicate exists in the array.

Example 1:

Input: [3,4,5,1,2] 
Output: 1
Example 2:

Input: [4,5,6,7,0,1,2]
Output: 0
---
        if len(nums)==0: return -1
        left=0
        right=len(nums)-1
        target = nums[-1]
        while left+1<right:
            mid=left+(right-left)/2
            if nums[mid]<=target: right=mid
            else: left=mid
        return min(nums[left],nums[right])

pay attention to nums[mid]<=target



