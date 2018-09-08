Find the contiguous subarray within an array (containing at least one number) which has the largest sum.

---
For example, given the array [-2,1,-3,4,-1,2,1,-5,4],
the contiguous subarray [4,-1,2,1] has the largest sum = 6.

---
**动态规划问题**

[[http://blog.csdn.net/qqxx6661/article/details/78167981]]

        maxs=nums[0]
        sums=nums[0]
        
        for i in range(1:len(nums)):            
            if sums<=0: sums=0
            sums=sums+nums[i]
            maxs=max(sums,maxs)
        return maxs
        
注意开始位置定义maxs，保留第一个元素很重要！（reason why we write if sums<=0 fast then sums+=nums[i]）