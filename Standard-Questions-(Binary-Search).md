Find any position of a target number in a sorted array. Return -1 if target does not exist.

Given [1, 2, 2, 4, 5, 5].

For target = 2, return 1 or 2.

For target = 5, return 4 or 5.

For target = 6, return -1.

---
    def findPosition(self, A, target):
        # Write your code here
        if len(A)==0, return -1
        start=0
        end=len(A)-1
        while (start + 1 < end):
              mid=start + (start-end)/2
              if A[mid]==target: return mid
              elif A[mid]<target: start=mid
              else: end=mid
        if A[start] != target and A[end] != target: return -1
        if a[start] == target: return start
        else: return end

---
first position: 

        if nums[left] == target :

            return left

        elif nums[right] == target :

            return right

        return -1;
---
last position: 

        if nums[right] == target :

            return right

        elif nums[left] == target :

            return left

        return -1;




